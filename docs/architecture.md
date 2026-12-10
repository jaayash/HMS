# Architecture

How HMS is designed and why. Folder-level detail is in [`folder_structure.md`](folder_structure.md); how to write code inside this design is in [`coding_guidelines.md`](coding_guidelines.md). Decisions referenced as `D#` are in [`decisions.md`](decisions.md).

---

## 1. Big picture

```mermaid
flowchart LR
    UI["HMS.UI<br/>React + TypeScript SPA"] -- "HTTPS / JSON<br/>JWT bearer + refresh cookie" --> API["HMS.Api<br/>Hms.WebApi (ASP.NET Core)"]
    API --> DB[("SQL Server<br/>HmsDb<br/>one schema per module")]
```

- **Two deployables:** the React app (static files) and the API (one ASP.NET Core process).
- **One database** with a schema per module.
- **Modular monolith** (D1): the backend runs as one process, but internally it is split into modules with hard boundaries, so a module could later become its own service.

### Why a modular monolith

| | Modular monolith (chosen) | Microservices |
|---|---|---|
| Deploy | One API | Many services + gateway |
| Transactions | Local DB transactions within a module | Sagas / eventual consistency |
| Debugging | One process, one debugger | Distributed tracing |
| Boundaries | Enforced by project references and tests | Enforced by the network |
| Cost for a solo learner | Low | High |

We still design for extraction: modules talk only through `Contracts`, have their own DbContext and schema, and have no cross-module FKs. Extracting a module later means replacing in-process calls with HTTP/messaging, not untangling shared tables.

---

## 2. Modules

| Module | Code | Schema | Responsibility |
|---|---|---|---|
| Identity | IAM | `identity` | Login, tokens, users, roles, permissions |
| Staff | STF | `staff` | Departments, staff profiles, doctors |
| Patients | PAT | `patients` | Patient records, allergies, conditions |
| Appointments | APT | `appointments` | Schedules, slots, bookings, check-in, queue |
| Clinical | CLN | `clinical` | Consultations, vitals, diagnoses, prescriptions |
| Laboratory | LAB | `lab` | Test catalog, orders, results, verification |
| Pharmacy | PHR | `pharmacy` | Medicines, batches, stock ledger, dispensing |
| Billing | BIL | `billing` | Services, invoices, payments, refunds |
| Audit | AUD | `audit` | Audit log, system settings |
| Reporting | DSH | none | Dashboard and reports, built from other modules' contracts |

### Module dependencies (through Contracts only)

```mermaid
flowchart TD
    APT[Appointments] --> PAT[Patients]
    APT --> STF[Staff]
    CLN[Clinical] --> APT
    CLN --> PAT
    CLN --> PHR[Pharmacy]
    LAB[Laboratory] --> CLN
    PHR --> CLN
    BIL[Billing] --> PAT
    BIL --> CLN
    BIL --> LAB
    BIL --> PHR
    STF --> IAM[Identity]
    DSH[Reporting] --> APT & BIL & LAB & PHR & PAT
```

An arrow means "calls the other module's `I{Module}Module` interface". Clinical ↔ Pharmacy both ways is allowed because each only references the other's **Contracts** project, which has no dependencies, so there is no project cycle.

---

## 3. Inside a module: Clean Architecture

Every module has four projects (D9):

```mermaid
flowchart LR
    Infra[Infrastructure] --> App[Application]
    App --> Dom[Domain]
    App --> Con[Contracts]
    App --> OtherCon["Other module's Contracts"]
    Infra --> SharedInfra[Shared.Infrastructure]
    Dom --> Kernel[Shared.Kernel]
```

| Layer | Contains | Doesn't contain |
|---|---|---|
| **Domain** | Entities with behaviour (`appointment.CheckIn()`), enums, domain exceptions, business invariants | EF Core, HTTP, DTOs |
| **Application** | Command/query handlers (use cases), DTOs, validators, repository interfaces, the `I{Module}Module` implementation | EF Core, SQL, controllers |
| **Infrastructure** | `{Module}DbContext`, EF configurations, migrations, repository implementations, `Add{Module}Module()` | Business rules |
| **Contracts** | `I{Module}Module` interface, small DTOs it returns, integration events | Anything else; no dependencies at all |

### The dependency rule

Dependencies point **inward**: Infrastructure → Application → Domain. The inner layers define interfaces (`IPatientRepository`) and the outer layers implement them. Because of this, business rules can be unit-tested without a database, and the database technology could change without touching them.

---

## 4. Host: `Hms.WebApi`

The only runnable backend project. It:

1. Registers each module: `builder.Services.AddPatientsModule(builder.Configuration);`
2. Hosts the **controllers**, grouped by module (`Controllers/Patients/PatientsController.cs`). Controllers are thin: they map HTTP to a command/query, call the handler and map the result to a status code (D18).
3. Configures cross-cutting middleware in this order:

```text
Exception handling (ProblemDetails)
→ Serilog request logging + correlation ID
→ HTTPS redirection
→ CORS (UI origin only)
→ Rate limiting (login)
→ Authentication (JWT bearer)
→ Authorization (permission policies)
→ Controllers
```

---

## 5. Module communication

### 5.1 Synchronous: module contracts

When a module needs an answer **now**, it calls another module's public interface.

```csharp
// Hms.Modules.Patients.Contracts
public interface IPatientsModule
{
    Task<PatientSummary?> GetPatientSummaryAsync(int patientId, CancellationToken cancellationToken);
}
```

Appointments' `BookAppointmentCommandHandler` injects `IPatientsModule` to check the patient exists and is active. It never touches `PatientsDbContext`.

Rules:

- Return small contract DTOs (`PatientSummary`), never entities.
- Data is only ever changed by the module that owns it. If Clinical needs an appointment marked `InProgress`, it calls `IAppointmentsModule.MarkInProgressAsync(...)`, and the Appointments module runs its own rules and saves.
- No call chains longer than one hop inside a request where avoidable.

### 5.2 Asynchronous: integration events

When something **happened** and other modules may react, the owning module publishes an event after its transaction commits.

| Event | Published by | Consumed by |
|---|---|---|
| `ConsultationCompleted` | Clinical | Appointments (marks the appointment `Completed`), Billing (consultation fee becomes billable) |
| `PrescriptionDispensed` | Pharmacy | Clinical (updates `QuantityDispensed`, prescription status) |
| `LabResultVerified` | Laboratory | Reporting (counts) |
| `PaymentRecorded` | Billing | Reporting |

- **v1:** an in-process event bus in `Shared.Infrastructure`, dispatched after `SaveChangesAsync` succeeds.
- **Later:** the Transactional Outbox: save the event in the same transaction, and a background worker publishes it (to RabbitMQ if a module is ever extracted). Event names are past tense (`naming_conventions.md`).

### 5.3 Cross-module transactions

Each module saves in its own transaction. If a workflow spans modules (consultation completed → appointment completed, via `ConsultationCompleted`), the first module commits and the second reacts to the event. We accept that the second step happens a moment later (eventual consistency) and make handlers **idempotent**, so running one twice is harmless.

---

## 6. Data

- One SQL Server database `HmsDb`, one schema and one DbContext per module (D10). Full design in [`database_design.md`](database_design.md).
- Every DbContext uses the same connection string, its own `HasDefaultSchema`, and its own migrations history table.
- No FKs or navigation properties across schemas (D11). IDs from other modules are plain `int`s.
- `AuditableEntityInterceptor` (shared) fills `CreatedAt/By`, `UpdatedAt/By`, and writes audit-log entries.
- Optimistic concurrency with `rowversion` on contested records; serializable transactions for booking and stock.

---

## 7. Security

### 7.1 Authentication (D6)

```mermaid
sequenceDiagram
    participant UI as React
    participant API as Hms.WebApi
    UI->>API: POST /auth/login (username, password)
    API-->>UI: 200 { accessToken (15 min) } + Set-Cookie refresh_token (HttpOnly, Secure, SameSite=Strict, 7 days)
    UI->>API: GET /patients (Authorization: Bearer accessToken)
    API-->>UI: 200
    Note over UI: access token expires
    UI->>API: GET /patients → 401
    UI->>API: POST /auth/refresh (cookie sent automatically)
    API-->>UI: new accessToken + rotated refresh cookie
    UI->>API: retry GET /patients
```

- The access token is a JWT kept **in memory** in the React app (not in localStorage), so an XSS bug can't simply read it from storage.
- The refresh token is random, stored **hashed** in `identity.RefreshTokens`, rotated on each use. If an already-used token is presented again, its whole chain is revoked (reuse detection).
- Passwords, lockout and hashing come from ASP.NET Core Identity (D16).

### 7.2 Authorization (D7)

- Permissions are strings like `Patients.Create`, defined as constants in each module's Contracts (`PatientsPermissions.Create`).
- Roles are bundles of permissions stored in `identity.RolePermissions`. At login, the user's effective permissions go into the JWT as `permission` claims.
- Controllers use `[HasPermission(PatientsPermissions.Create)]`, which maps to a policy checked by a custom `PermissionAuthorizationHandler`.
- Row-level rules (only the assigned doctor edits a consultation) are checked in the handler, because they need data.

### 7.3 Other

HTTPS everywhere, CORS limited to the UI origin, rate limiting on `/auth/login`, secrets in user secrets/env vars, no PII or tokens in logs.

---

## 8. Cross-cutting

| Concern | Approach |
|---|---|
| Validation | FluentValidation validators per command, run before the handler; also Zod on the UI |
| Errors | Handlers return `Result<T>` for expected failures; middleware turns unexpected exceptions into a 500 ProblemDetails |
| Logging | Serilog, structured, correlation ID, no sensitive data |
| Time | `TimeProvider` injected (testable); UTC everywhere |
| API docs | Built-in OpenAPI + Scalar UI in Development |
| Health | `/health` with a DB check |
| Config | `appsettings.json` + user secrets (dev) + environment variables (prod) |
| Caching | `HybridCache`: in-memory in v1, Redis as the second level later (D30). See 8.1 |

### 8.1 Caching (D30)

We cache data that is **read on almost every request but changes rarely**. Everything else is read from SQL Server.

| Cached | Key | Expiry | Cleared when |
|---|---|---|---|
| Permissions per role | `identity:role-permissions:{roleId}` | 30 min | A role's permissions are edited |
| Departments list | `staff:departments` | 1 h | A department is created/edited |
| Lab test catalog | `lab:tests` | 1 h | A test is created/edited |
| Medicine catalog (search source) | `pharmacy:medicines` | 30 min | A medicine is created/edited |
| Billing service catalog | `billing:services` | 1 h | A service is created/edited |
| System settings | `audit:settings` | 1 h | Settings are saved |

Rules:

- **Never cache** patient records, clinical notes, lab results, stock quantities or invoice balances. They change often, must be exact, and are sensitive.
- A module caches **its own data only**, with keys prefixed by the module name.
- The write handler that changes the data removes the related key (`cache.RemoveAsync(...)`) after `SaveChangesAsync` succeeds. Expiry is only a safety net.
- Code uses `HybridCache.GetOrCreateAsync(key, factory, ...)`. `HybridCache` also prevents a "stampede", where many requests rebuild the same entry at once.

```mermaid
flowchart LR
    H[Handler] --> L1["L1: in-memory<br/>(per API instance)"]
    L1 -- miss --> L2["L2: Redis<br/>(after v1)"]
    L2 -- miss --> DB[(SQL Server)]
```

**Why `HybridCache` first:** we write the caching code once, now. Adding Redis later is one configuration line (`AddStackExchangeRedisCache`), with no handler changes, and it avoids running Redis on Windows before we have Docker. Redis becomes necessary when there is more than one API instance, because each instance's in-memory cache would otherwise hold different data.

---

## 9. Frontend architecture (HMS.UI)

| Concern | Choice |
|---|---|
| Build | Vite + React + TypeScript (strict) |
| Routing | React Router, with route guards based on `/auth/me` permissions |
| Server state | TanStack Query (caching, loading/error states, invalidation): everything that comes from the API |
| Client state | Zustand (D29): `authStore` (access token **in memory only**, current user, permissions) and `uiStore` (sidebar, theme, saved filters; persisted to localStorage) |
| HTTP | Axios instance: reads the token from `authStore`; on 401 calls `/auth/refresh` once, then retries |
| Forms | React Hook Form + Zod |
| UI kit | Tailwind CSS + shadcn/ui, Lucide icons, Recharts for charts |
| Structure | Feature folders that mirror backend modules (`features/patients`) |

The UI hides what the user can't do, but **the API is the real security boundary**.

---

## 10. Testing and enforcement

- Unit tests for domain rules and handlers; integration tests through `WebApplicationFactory` against a test SQL Server database. See [`testing_strategy.md`](testing_strategy.md).
- **Architecture tests** (NetArchTest) fail the build if:
  - Domain references EF Core or ASP.NET Core;
  - a module references another module's non-Contracts project;
  - a controller depends on a DbContext.

---

## 11. Future evolution

| Stage | Adds |
|---|---|
| v1 | Modular monolith, in-process events |
| v1.x | Outbox + background worker, Docker Compose, CI pipeline |
| v2 (only if needed) | Extract a module (e.g. Notifications or Reporting) into a service with RabbitMQ and an API gateway |
