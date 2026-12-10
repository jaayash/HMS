# Coding Guidelines

How we write code in HMS. Names follow [`naming_conventions.md`](naming_conventions.md); where code goes follows [`folder_structure.md`](folder_structure.md). When in doubt, copy the pattern of the Patients module.

---

## 1. Principles

1. **Understand before adding.** Every pattern here has a reason; if a reason doesn't apply, ask before using the pattern.
2. **One page at a time, UI and API together (D31).** Build a page in the UI, then the backend that page needs, connect them, and only then move to the next page.
3. **No speculative abstractions.** No generic base repository, no interface with one implementation "just in case". Add it when a second use appears.
4. **Business rules live in Domain or Application, never in controllers, EF configuration or the UI.**
5. **The backend is the source of truth.** Never trust client-side validation, totals or permissions.
6. **Make invalid states hard to represent.** Entities protect their own rules; setters are private.

---

## 2. Building a feature: the page-by-page recipe (D31)

We work in **slices**. A slice is one UI page (or one action on a page) plus exactly the backend it needs. A slice is finished when the page works against the real API, and only then do we start the next one.

Example slice: *Register patient page* (FR-PAT-01, FR-PAT-02, BR-PAT-01..03).

```mermaid
flowchart LR
    A["0. Contract<br/>endpoint + DTO"] --> B["1. UI page<br/>on mock data"]
    B --> C["2. Backend<br/>for that page"]
    C --> D["3. Connect<br/>real API, test"]
    D --> E[Next page]
```

| Step | Where | What | Commit |
|---|---|---|---|
| **0. Contract** | `srs.md`, `api_specification.md`, approved mockup | Pick the page and its requirement IDs. Write down the endpoint(s) and request/response shape the page needs. Fix the API spec if the page needs something it doesn't have. | `docs` only if the spec changed |
| **1. UI** | `HMS.UI/src/features/{feature}/` | `types` (mirror the DTOs) → `api` function → TanStack hook → Zod schema → components → page → route. Data comes from an **MSW mock handler** returning sample data in exactly the contract's shape. Build loading, empty, error and validation states. | `feat(ui): add register patient page` |
| **2. Backend** | `HMS.Api/src/Modules/{Module}/` | Domain (entity, rules, errors) → Infrastructure (configuration, migration, check in SSMS) → Application (command, validator, handler, DTO, repository interface) → repository → controller with `[HasPermission]` → tests → verify with `.http` / Scalar. | one or more `feat({module}): ...` and `test({module}): ...` |
| **3. Connect** | both | Turn the mock off for that endpoint, run the API and the UI together, walk through the page (happy path, validation error, conflict, no permission). Fix any mismatch between the TS types and the C# DTO. | `feat({module}): connect register patient page to api` (if anything changed) |

**Why UI first, then backend:**
- The page shows what data and actions are really needed, so the API returns what the screen uses, no more and no less.
- You see the feature working on screen early.
- Agreeing the contract in step 0 is what makes building the two halves separately safe.

**Why not build the whole backend first:** it's easy to build endpoints the UI never uses, and mismatches only show up at the end.

**Pages that need no new backend** (e.g. a layout change) skip steps 2–3. **Backend-only work** (e.g. the shared infrastructure in Milestone 1) is done as its own slice, verified with tests and `.http` requests.

### Mocking with MSW

[MSW (Mock Service Worker)](https://mswjs.io) intercepts the UI's HTTP requests in the browser and returns mock responses. The UI code (axios call, hook, page) is **the same** with or without mocks, so step 3 changes no UI code.

```ts
// features/patients/mocks/patientHandlers.ts
export const patientHandlers = [
  http.post(`${API}/patients`, async ({ request }) => {
    const body = (await request.json()) as RegisterPatientRequest;
    return HttpResponse.json({ patientId: 1, patientNumber: 'PAT-2026-00001', ...body }, { status: 201 });
  }),
];
```

- Mocks run only when `VITE_USE_MOCKS=true` (development).
- Once a slice is connected, its handlers move to tests only (the same handlers are reused by Vitest, see `testing_strategy.md`).
- Mock data is made up; never real patient data.

### 2.1 Domain entity

```csharp
namespace Hms.Modules.Patients.Domain.Patients;

public sealed class Patient : AuditableEntity
{
    private Patient() { } // for EF Core

    public int PatientId { get; private set; }
    public string PatientNumber { get; private set; } = string.Empty;
    public string FirstName { get; private set; } = string.Empty;
    public string LastName { get; private set; } = string.Empty;
    public DateOnly? DateOfBirth { get; private set; }
    public bool IsActive { get; private set; }
    public byte[] RowVersion { get; private set; } = [];

    public static Patient Register(string patientNumber, string firstName, string lastName, DateOnly? dateOfBirth, DateOnly today)
    {
        if (dateOfBirth > today)
        {
            throw new DomainException(PatientErrors.DateOfBirthInFuture); // BR-PAT-03
        }

        return new Patient
        {
            PatientNumber = patientNumber,
            FirstName = firstName.Trim(),
            LastName = lastName.Trim(),
            DateOfBirth = dateOfBirth,
            IsActive = true,
        };
    }

    public void Deactivate() => IsActive = false; // BR-PAT-05: never deleted
}
```

- **Private setters + factory/methods:** the only way to change a patient is through methods that enforce the rules.
- **Private constructor:** EF Core uses it; our code must use `Register(...)`.
- **No EF attributes** (`[Key]`, `[MaxLength]`) on entities; mapping lives in configuration classes.

### 2.2 EF configuration

```csharp
namespace Hms.Modules.Patients.Infrastructure.Persistence.Configurations;

internal sealed class PatientConfiguration : IEntityTypeConfiguration<Patient>
{
    public void Configure(EntityTypeBuilder<Patient> builder)
    {
        builder.ToTable("Patients");
        builder.HasKey(p => p.PatientId);

        builder.Property(p => p.PatientNumber).HasMaxLength(30).IsRequired();
        builder.HasIndex(p => p.PatientNumber).IsUnique();

        builder.Property(p => p.FirstName).HasMaxLength(80).IsRequired();
        builder.Property(p => p.LastName).HasMaxLength(80).IsRequired();
        builder.Property(p => p.RowVersion).IsRowVersion();
    }
}
```

Every length, required flag, index and relationship is explicit, so the migration matches `database_design.md`.

### 2.3 Application: command, validator, handler

```csharp
public sealed record RegisterPatientCommand(
    string FirstName, string LastName, DateOnly? DateOfBirth, string Gender, string Phone);

public sealed class RegisterPatientCommandValidator : AbstractValidator<RegisterPatientCommand>
{
    public RegisterPatientCommandValidator()
    {
        RuleFor(c => c.FirstName).NotEmpty().MaximumLength(80);
        RuleFor(c => c.LastName).NotEmpty().MaximumLength(80);
        RuleFor(c => c.Phone).NotEmpty().MaximumLength(20);
    }
}

internal sealed class RegisterPatientCommandHandler(
    IValidator<RegisterPatientCommand> validator,
    IPatientRepository patientRepository,
    IPatientNumberGenerator patientNumberGenerator,
    TimeProvider timeProvider)
    : ICommandHandler<RegisterPatientCommand, Result<PatientDto>>
{
    public async Task<Result<PatientDto>> HandleAsync(RegisterPatientCommand command, CancellationToken cancellationToken)
    {
        var validation = await validator.ValidateAsync(command, cancellationToken);
        if (!validation.IsValid)
        {
            return Result.ValidationFailure<PatientDto>(validation.ToErrorDictionary());
        }

        var today = DateOnly.FromDateTime(timeProvider.GetUtcNow().UtcDateTime);
        var patientNumber = await patientNumberGenerator.NextAsync(cancellationToken);

        var patient = Patient.Register(patientNumber, command.FirstName, command.LastName, command.DateOfBirth, today);

        patientRepository.Add(patient);
        await patientRepository.SaveChangesAsync(cancellationToken);

        return PatientMapper.ToDto(patient);
    }
}
```

- **Handlers are plain classes** implementing `ICommandHandler<TCommand, TResult>` or `IQueryHandler<TQuery, TResult>` (D5). No MediatR.
- **Validation** (shape: required, length, format) runs first in the handler. **Business rules** (state, uniqueness, overlaps) live in the entity or handler.
- **Primary constructors** for dependency injection keep handlers short.
- **`TimeProvider`**, not `DateTime.UtcNow`, so tests can control time.

### 2.4 Repositories (D15)

```csharp
public interface IPatientRepository
{
    Task<Patient?> GetByIdAsync(int patientId, CancellationToken cancellationToken);
    void Add(Patient patient);
    Task SaveChangesAsync(CancellationToken cancellationToken);
}
```

- One repository per **aggregate** (Patient, Appointment, Invoice), not per table.
- Repositories return entities for **commands**. For **queries** (lists, details screens), use a read service (`IPatientQueries`) that projects straight to DTOs with `AsNoTracking()` and `Select(...)`, so we never load whole entities just to display them.
- No generic `IRepository<T>`.

### 2.5 Controller

```csharp
[ApiController]
[Route("api/v1/patients")]
public sealed class PatientsController : ControllerBase
{
    [HttpPost]
    [HasPermission(PatientsPermissions.Create)]
    public async Task<IActionResult> Register(
        RegisterPatientCommand command,
        [FromServices] ICommandHandler<RegisterPatientCommand, Result<PatientDto>> handler,
        CancellationToken cancellationToken)
    {
        var result = await handler.HandleAsync(command, cancellationToken);

        return result.ToCreatedResult(this, nameof(GetById), patient => new { patientId = patient.PatientId });
    }
}
```

Controllers do three things only: bind the request, call one handler and translate the `Result` into an HTTP response. No `DbContext`, no `if` business logic, no try/catch.

---

## 3. Errors: `Result` vs exceptions

| Situation | Use | Becomes |
|---|---|---|
| Validation failed | `Result.ValidationFailure(...)` | 400 |
| Not found | `Result.Failure(PatientErrors.NotFound)` | 404 |
| Business rule / conflict (slot taken, over-payment) | `Result.Failure(AppointmentErrors.Overlap)` | 409 / 422 |
| Entity invariant broken (should never happen if the handler checks) | `throw new DomainException(...)` | 422 via the exception handler |
| Concurrency (`DbUpdateConcurrencyException`) | Caught in the handler → `Result.Failure(CommonErrors.Concurrency)` | 409 |
| Bug, DB down, anything unexpected | Let it throw | 500, logged, generic message to the client |

**Errors are defined once per module:**

```csharp
public static class PatientErrors
{
    public static readonly Error NotFound = Error.NotFound("Patients.NotFound", "Patient was not found.");
    public static readonly Error DateOfBirthInFuture = Error.Validation("Patients.DateOfBirthInFuture", "Date of birth cannot be in the future.");
}
```

Never catch an exception just to log and rethrow; never swallow exceptions.

---

## 4. EF Core rules

- **Reads:** `AsNoTracking()` + `Select` into a DTO. Never return entities from the API.
- **Lists:** always paginate (`Skip/Take` after `OrderBy`); max page size 100.
- **N+1:** watch the SQL log in Development; use projection or `Include` deliberately.
- **Transactions:** one `SaveChangesAsync` is already a transaction. Use an explicit transaction (`BeginTransactionAsync`, serializable where needed) only for check-then-write rules like appointment overlap and stock.
- **Concurrency:** `rowversion` on contested tables; the client sends `rowVersion` back on update.
- **Raw SQL:** only for reports or proven performance problems, always parameterized (`FromSql($"...")`), never string-concatenated.
- **Migrations:** descriptive names, reviewed before applying, committed with the code. Never edit an applied migration.
- **Cross-module:** never inject another module's DbContext or repository.
- **Caching:** only through `HybridCache`, only for the data listed in `architecture.md` §8.1, and the write handler removes the key after saving. Never cache patient or clinical data.

---

## 5. Async, DI, logging

- `async` all the way; every I/O method ends in `Async` and takes a `CancellationToken` as its last parameter.
- Never `.Result` or `.Wait()`.
- Service lifetimes: DbContexts, repositories and handlers are **scoped**; stateless helpers can be singletons.
- Classes are `sealed` and `internal` by default. Make them public only when another project needs them (Contracts, DTOs used by controllers).
- Logging with `ILogger<T>` and **message templates**: `logger.LogInformation("Patient {PatientId} registered", patient.PatientId);`, not string interpolation.
- Never log names, phone numbers, clinical notes, passwords or tokens. Log IDs.

---

## 6. Security in code

- Every controller action has `[HasPermission(...)]` or an explicit `[AllowAnonymous]` with a comment explaining why.
- Row-level checks (assigned doctor, own result) happen in the handler using `ICurrentUser`.
- Money is calculated server-side from catalog prices and quantities; client-sent totals are ignored.
- No secrets in `appsettings.json`. Use `dotnet user-secrets` locally.

---

## 7. Frontend patterns

### 7.1 Data flow

```text
patientApi.ts (axios call, typed)  →  usePatients.ts (TanStack Query hook)  →  PatientListPage.tsx (UI)
```

```ts
// features/patients/api/patientApi.ts
export async function getPatients(params: PatientListParams): Promise<PagedResult<PatientListItem>> {
  const { data } = await httpClient.get<PagedResult<PatientListItem>>('/patients', { params });
  return data;
}

// features/patients/hooks/usePatients.ts
export function usePatients(params: PatientListParams) {
  return useQuery({
    queryKey: ['patients', 'list', params],
    queryFn: () => getPatients(params),
    placeholderData: keepPreviousData,
  });
}
```

### 7.2 Which state goes where (D29)

| Data | Tool | Example |
|---|---|---|
| Comes from the API | **TanStack Query** | patients, appointments, invoices, `/auth/me` |
| Exists only in the browser, shared across pages | **Zustand** store in `src/stores/` | access token, sidebar collapsed, theme |
| Used by one component only | `useState` | dialog open, selected tab |
| Form input | React Hook Form | patient registration fields |
| Shareable view state | URL search params | `?page=2&search=ram&status=Paid` |

```ts
// stores/authStore.ts
interface AuthState {
  accessToken: string | null;
  user: CurrentUser | null;
  setSession: (accessToken: string, user: CurrentUser) => void;
  clearSession: () => void;
}

export const useAuthStore = create<AuthState>()((set) => ({
  accessToken: null,
  user: null,
  setSession: (accessToken, user) => set({ accessToken, user }),
  clearSession: () => set({ accessToken: null, user: null }),
}));

// api/httpClient.ts: works outside React components
httpClient.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken;
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

- **Never copy API data into Zustand.** Two copies drift apart and you lose TanStack Query's invalidation.
- `authStore` is **not persisted** (the token stays in memory, D6). After a page reload, the app calls `/auth/refresh`, and the HttpOnly cookie gets a new token.
- Select only what a component needs, `useAuthStore((s) => s.user)`, so it re-renders only when that piece changes.
- One store per concern, kept small. No store per feature unless a feature really has shared client-only state.

### 7.3 Rules

- Components never call axios directly; they use hooks.
- Forms: React Hook Form + Zod schema; show server `errors` from ProblemDetails on the matching fields.
- After a mutation, invalidate the related query keys (`['patients']`).
- Every page handles **loading**, **empty**, **error** and **no-permission** states.
- Use `usePermission('Patients.Create')` to hide or disable actions, while remembering that the API still enforces it.
- No `any`. Types for API data live in `features/*/types/` and mirror the backend DTOs.
- Format dates and money with shared helpers (`formatDate`, `formatCurrency`) using the hospital timezone/currency.

---

## 8. Comments and docs

- Code should explain **what**; comments explain **why** (a rule ID, a non-obvious trade-off).
- Reference requirement IDs at the rule: `// BR-APT-03: overlap re-checked inside the transaction`.
- Public Contracts interfaces get XML doc comments.
- When a decision changes, update `decisions.md` in the same commit.

---

## 9. Definition of done (per feature)

- [ ] Requirement IDs identified and satisfied
- [ ] Domain rules in the entity/handler, not the controller
- [ ] Validation + correct status codes (400/403/404/409/422)
- [ ] `[HasPermission]` on every action
- [ ] EF configuration explicit; migration reviewed; checked in SSMS
- [ ] Unit tests for business rules, integration test for the happy path and one failure
- [ ] No sensitive data in logs
- [ ] Builds with no warnings; all tests pass
- [ ] UI: loading / empty / error states; form errors shown per field
- [ ] Docs updated if behaviour or a decision changed

---

## 10. Working with Claude (teaching mode)

For every step Claude:

1. says what is being built and why (one or two sentences);
2. writes the code in a small step;
3. explains the **logic**, **why this approach** (and the alternative not chosen) and any **gotchas**;
4. shows how to verify it (command, request, SSMS check);
5. stops for questions before moving on.

Jayash reviews, asks for deeper explanations where needed, and does all pushing and merging.
