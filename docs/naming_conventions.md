# Naming Conventions

**Project:** HMS: Clinic & Hospital Management System
**Stack:** ASP.NET Core · EF Core (Code First) · SQL Server · React + TypeScript

This document defines how we name files, folders, classes, functions, database objects, API routes and everything else in this project. Follow it everywhere so the codebase stays consistent and easy to read.

---

## Table of Contents

1. [Case Styles](#1-case-styles)
2. [C# Backend](#2-c-backend)
3. [Database (EF Core Code First)](#3-database-ef-core-code-first)
4. [REST API](#4-rest-api)
5. [React + TypeScript Frontend](#5-react--typescript-frontend)
6. [Git, Config and Infrastructure](#6-git-config-and-infrastructure)
7. [Enforcing the Rules](#7-enforcing-the-rules)
8. [Quick Cheat Sheet](#8-quick-cheat-sheet)

---

## 1. Case Styles

| Style | Example | Used for |
|---|---|---|
| **PascalCase** | `PatientRepository` | C# types, methods, properties · React components · DB tables and columns |
| **camelCase** | `patientId` | C# parameters and locals · TS variables and functions · JSON fields |
| **_camelCase** | `_patientRepository` | C# private fields |
| **kebab-case** | `lab-orders` | URLs · frontend folders · Git branches · Docker names |
| **UPPER_SNAKE_CASE** | `MAX_PAGE_SIZE` | TS constants · environment variables |
| **snake_case** | `patient_id` | Not used in this project |

> **Why different styles?** Each language has its own community standard. We follow the standard inside each language, and the translation between them (C# `PatientId` ↔ JSON `patientId`) happens automatically.

---

## 2. C# Backend

### 2.1 General rules

| Element | Style | Example |
|---|---|---|
| Namespace / project | PascalCase, dot-separated | `Hms.Modules.Patients.Application` |
| Folder | PascalCase | `Features/Patients/Commands/` |
| File | Same name as the class, **one class per file** | `PatientRepository.cs` |
| Class, record, struct | PascalCase, noun | `Patient`, `InvoiceCalculator` |
| Interface | `I` + PascalCase | `IPatientsModule`, `IPatientRepository` |
| Method | PascalCase, verb | `RegisterPatient()`, `CalculateTotal()` |
| Async method | Ends with `Async` | `GetByIdAsync()`, `SaveChangesAsync()` |
| Property | PascalCase | `FirstName`, `TotalAmount` |
| Private field | `_camelCase` | `_dbContext`, `_logger` |
| Parameter / local variable | camelCase | `patientId`, `invoiceTotal` |
| Constant | PascalCase (**not** UPPER_SNAKE in C#) | `MaxPageSize` |
| Enum type | PascalCase, **singular** | `AppointmentStatus` |
| Enum value | PascalCase | `AppointmentStatus.CheckedIn` |
| Generic type parameter | `T` or `T` + descriptive name | `T`, `TEntity`, `TResponse` |
| Boolean | Reads as a yes/no question | `IsActive`, `HasAllergies`, `CanBeCancelled` |

### 2.2 Example

```csharp
namespace Hms.Modules.Patients.Infrastructure.Persistence.Repositories;

internal sealed class PatientRepository : IPatientRepository
{
    private const int MaxSearchResults = 50;

    private readonly PatientsDbContext _dbContext;

    public PatientRepository(PatientsDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task<Patient?> GetByIdAsync(int patientId, CancellationToken cancellationToken)
    {
        return await _dbContext.Patients
            .FirstOrDefaultAsync(p => p.PatientId == patientId, cancellationToken);
    }
}
```

> Only Infrastructure uses a `DbContext`. Application code works through interfaces like `IPatientRepository` (see `coding_guidelines.md` §2.4).

### 2.3 Naming patterns for common file types

| Kind | Pattern | Example |
|---|---|---|
| Entity | Singular noun | `Patient`, `LabOrderItem` |
| EF configuration | `{Entity}Configuration` | `PatientConfiguration` |
| DbContext | `{Module}DbContext` | `PatientsDbContext`, `BillingDbContext` |
| Command | Verb + Noun + `Command` | `RegisterPatientCommand` |
| Command handler | `{Command}Handler` | `RegisterPatientCommandHandler` |
| Query | `Get` + Noun + `Query` | `GetPatientByIdQuery`, `GetPatientsQuery` |
| Query handler | `{Query}Handler` | `GetPatientByIdQueryHandler` |
| Validator | `{Thing}Validator` | `RegisterPatientCommandValidator` |
| API request body | Verb + Noun + `Request` | `CreateInvoiceRequest` |
| API response | Noun + `Response` or `Dto` | `PatientDetailsResponse`, `PatientDto` |
| Controller | **Plural** + `Controller` | `PatientsController`, `LabOrdersController` |
| Integration event | Noun + **past-tense** verb | `PatientRegistered`, `PaymentRecorded` |
| Event consumer | `{Event}Consumer` | `PrescriptionIssuedConsumer` |
| Module contract | `I{Module}Module` | `IPatientsModule` |
| Extension class | `{Thing}Extensions` | `ServiceCollectionExtensions` |
| DI registration method | `Add{Module}Module` | `AddPatientsModule()` |
| Controller action | PascalCase verb, matches the use case | `Register()`, `GetById()`, `CheckIn()` |
| Middleware | `{Purpose}Middleware` | `ExceptionHandlingMiddleware` |
| Exception | `{Reason}Exception` | `AppointmentOverlapException` |
| Interceptor | `{Purpose}Interceptor` | `AuditableEntityInterceptor` |
| Mapper | `{Entity}Mapper` | `PatientMapper` |

> **Commands vs. events**
> - **Commands** are imperative. They are instructions: `CancelAppointment`
> - **Events** are past tense. They are facts that already happened: `AppointmentCancelled`

### 2.4 Tests

| Element | Pattern | Example |
|---|---|---|
| Test project | `{Project}.UnitTests` / `{Project}.IntegrationTests` | `Hms.Modules.Patients.UnitTests` |
| Test class | `{ClassUnderTest}Tests` | `InvoiceCalculatorTests` |
| Test method | `Method_Scenario_ExpectedResult` | see below |

```csharp
[Fact]
public void CalculateTotal_WithDiscount_ReturnsReducedTotal() { }

[Fact]
public async Task BookAppointment_WhenSlotOverlaps_ReturnsConflict() { }
```

---

## 3. Database (EF Core Code First)

EF Core generates table and column names from C# names, so the C# rules mostly decide this. These are the extra rules.

| Element | Convention | Example |
|---|---|---|
| Schema | lowercase, one per module | `patients`, `billing`, `lab` |
| Table | PascalCase, **plural** | `patients.Patients`, `billing.InvoiceItems` |
| Column | PascalCase (same as the property) | `FirstName`, `CreatedAt` |
| Primary key | `{Entity}Id` | `PatientId`, `InvoiceId` |
| Foreign key | Same name as the referenced PK | `Appointments.PatientId` |
| Index | `IX_{Table}_{Columns}` (EF default) | `IX_Patients_Phone` |
| Unique index | `IX_{Table}_{Columns}` + `.IsUnique()` | `IX_Patients_PatientNumber` |
| Check constraint | `CK_{Table}_{Rule}` | `CK_Appointments_EndAfterStart` |
| Sequence | `{Thing}Numbers` | `PatientNumbers`, `InvoiceNumbers` |
| Migration | PascalCase, describes the change | `AddPatientAllergies` |
| UTC timestamp | Ends with `At` | `CreatedAt`, `VerifiedAt` |
| Date only | Ends with `Date` | `DateOfBirth`, `ExpiryDate` |
| Rowversion | `RowVersion` | `RowVersion` |

### 3.1 Primary key decision

We use `PatientId` instead of `Id`. It is clearer in SQL joins and matches the foreign key name in child tables.

### 3.2 Migration names

| ✅ Good | ❌ Bad |
|---|---|
| `InitialPatients` | `Initial` |
| `AddPatientAllergies` | `Update1` |
| `AddRowVersionToMedicineBatches` | `Fix` |
| `AddCheckConstraintToAppointments` | `Test` |

---

## 4. REST API

| Element | Convention | Example |
|---|---|---|
| URL path | lowercase **kebab-case**, plural nouns | `/api/v1/lab-orders` |
| Route parameter | `{camelCase}` | `/patients/{patientId}/allergies` |
| Non-CRUD action | kebab-case verb at the end | `PATCH /appointments/{appointmentId}/check-in` |
| Query string | camelCase | `?page=1&pageSize=20&sortBy=lastName` |
| JSON fields | camelCase (ASP.NET Core default) | `{ "patientId": 1, "firstName": "Ram" }` |
| Enum values in JSON | Strings, PascalCase | `"status": "CheckedIn"` |

### 4.1 Return enums as strings

```csharp
builder.Services
    .AddControllers()
    .AddJsonOptions(options =>
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()));
```

### 4.2 Examples

```http
GET    /api/v1/patients?page=1&pageSize=20&search=ram
GET    /api/v1/patients/{patientId}
POST   /api/v1/patients
PATCH  /api/v1/appointments/{appointmentId}/check-in
POST   /api/v1/laboratory/order-items/{orderItemId}/results
GET    /api/v1/pharmacy/low-stock
```

---

## 5. React + TypeScript Frontend

### 5.1 Files and folders

| Element | Convention | Example |
|---|---|---|
| Folder | lowercase **kebab-case** | `features/lab-orders/`, `components/common/` |
| Component file | PascalCase `.tsx` (same as the component) | `PatientTable.tsx` |
| Page component | `{Name}Page.tsx` | `PatientListPage.tsx` |
| Hook file | `use` + PascalCase `.ts` | `usePatients.ts` |
| API file | camelCase + `Api.ts` | `patientApi.ts` |
| Zod schema file | camelCase + `Schema.ts` | `patientSchema.ts` |
| Types file | `{feature}.types.ts` | `patient.types.ts` |
| Utility file | camelCase `.ts` | `formatDate.ts`, `calculateAge.ts` |
| Test file | Same name + `.test` | `PatientTable.test.tsx` |

> **Rule:** if a file exports a component, use PascalCase. Otherwise, use camelCase.

### 5.2 Example feature folder

```text
features/
└── patients/
    ├── api/
    │   └── patientApi.ts
    ├── components/
    │   ├── PatientForm.tsx
    │   ├── PatientHeader.tsx
    │   └── PatientTable.tsx
    ├── hooks/
    │   ├── usePatient.ts
    │   └── usePatients.ts
    ├── pages/
    │   ├── PatientCreatePage.tsx
    │   ├── PatientDetailsPage.tsx
    │   └── PatientListPage.tsx
    ├── schemas/
    │   └── patientSchema.ts
    └── types/
        └── patient.types.ts
```

### 5.3 Code

| Element | Convention | Example |
|---|---|---|
| Component | PascalCase | `function PatientTable() {}` |
| Variable / function | camelCase | `patientList`, `formatCurrency()` |
| Hook | `use` + PascalCase | `usePatient(patientId)` |
| Type / interface | PascalCase, **no `I` prefix** | `type Patient`, `interface PatientTableProps` |
| Props type | `{Component}Props` | `PatientFormProps` |
| Boolean | `is` / `has` / `can` / `should` | `isLoading`, `hasError` |
| Event handler (inside component) | `handle` + Event | `handleSubmit`, `handleDeleteClick` |
| Event prop (passed in) | `on` + Event | `onSubmit`, `onPatientSelect` |
| Constant | UPPER_SNAKE_CASE | `DEFAULT_PAGE_SIZE` |
| Zod schema | camelCase + `Schema` | `patientSchema` |
| Form values type | PascalCase + `FormValues` | `PatientFormValues` |
| TanStack Query key | Array starting with the feature name | `['patients', patientId]` |
| Union type for enums | PascalCase type, values match the API | `type AppointmentStatus = 'Scheduled' \| 'CheckedIn'` |

> **C# vs TypeScript interfaces:** C# uses the `I` prefix (`IPatientRepository`). TypeScript does **not** (`PatientTableProps`).

### 5.4 Example

```tsx
import { useState } from 'react';
import type { Patient } from '../types/patient.types';

const DEFAULT_PAGE_SIZE = 20;

interface PatientTableProps {
  patients: Patient[];
  onPatientSelect: (patientId: number) => void;
}

export function PatientTable({ patients, onPatientSelect }: PatientTableProps) {
  const [isExpanded, setIsExpanded] = useState(false);

  const handleRowClick = (patientId: number) => {
    onPatientSelect(patientId);
  };

  return (
    <table>
      {/* ... */}
    </table>
  );
}
```

```ts
// patientSchema.ts
import { z } from 'zod';

export const patientSchema = z.object({
  firstName: z.string().min(1),
  lastName: z.string().min(1),
  phone: z.string().min(7),
});

export type PatientFormValues = z.infer<typeof patientSchema>;
```

---

## 6. Git, Config and Infrastructure

| Element | Convention | Example |
|---|---|---|
| Git branch | `type/kebab-case` | `feature/patient-registration`, `fix/invoice-rounding` |
| Commit message | Conventional Commits, lowercase | `feat(patients): add allergy endpoint` |
| Frontend env variable | UPPER_SNAKE with `VITE_` prefix | `VITE_API_BASE_URL` |
| `appsettings.json` sections | PascalCase | `ConnectionStrings:HmsDb`, `Jwt:Issuer` |
| Docker service / container | kebab-case | `hms-api`, `hms-ui`, `billing-service`, `sql-server` |
| RabbitMQ queue | kebab-case | `prescription-issued` |
| Permission | `Module.Action`, PascalCase | `Patients.View`, `Invoices.Refund` |

### 6.1 Branch prefixes

> **Not used yet.** We currently work with `main` + `dev` only (see `decisions.md` D8). The prefixes below apply if we start using short-lived branches later.

| Prefix | Purpose |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fix |
| `refactor/` | Code restructuring without behaviour change |
| `test/` | Adding or updating tests |
| `docs/` | Documentation only |
| `chore/` | Tooling, dependencies, config |

### 6.2 Commit types

```text
feat(patients): add patient registration endpoint
fix(billing): correct rounding on invoice totals
refactor(scheduling): extract slot availability service
test(pharmacy): add partial dispensing tests
docs: update naming conventions
chore: upgrade EF Core packages
```

### 6.3 MassTransit kebab-case queues

```csharp
services.AddMassTransit(x =>
{
    x.SetKebabCaseEndpointNameFormatter();
});
```

---

## 7. Enforcing the Rules

| Area | Tool | What it does |
|---|---|---|
| C# | `.editorconfig` | IDE warnings for naming violations (e.g. a private field without `_`) |
| TypeScript | ESLint `@typescript-eslint/naming-convention` | Lint errors for naming violations |
| Formatting | Prettier (frontend), `dotnet format` (backend) | Consistent formatting |
| CI | Build pipeline | Fail pull requests that break the rules |

---

## 8. Quick Cheat Sheet

| Area | Element | Style | Example |
|---|---|---|---|
| C# | Class / method / property | PascalCase | `PatientRepository.GetByIdAsync()` |
| C# | Private field | _camelCase | `_dbContext` |
| C# | Parameter / local | camelCase | `patientId` |
| C# | Interface | IPascalCase | `IPatientsModule` |
| C# | Constant | PascalCase | `MaxPageSize` |
| C# | Folder | PascalCase | `Features/Patients/` |
| DB | Schema | lowercase | `patients` |
| DB | Table | Plural PascalCase | `Patients` |
| DB | Column | PascalCase | `FirstName` |
| API | URL | kebab-case | `/api/v1/lab-orders/{orderId}` |
| API | JSON field | camelCase | `"firstName"` |
| React | Component file | PascalCase.tsx | `PatientTable.tsx` |
| React | Hook | useCamelCase | `usePatients` |
| React | Folder | kebab-case | `lab-orders/` |
| TS | Variable / function | camelCase | `formatCurrency` |
| TS | Type | PascalCase | `PatientFormValues` |
| TS | Constant | UPPER_SNAKE_CASE | `DEFAULT_PAGE_SIZE` |
| Git | Branch | type/kebab-case | `feature/lab-results` |
| Env | Variable | UPPER_SNAKE_CASE | `VITE_API_BASE_URL` |
