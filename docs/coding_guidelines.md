# Coding Guidelines

How we write code in HMS. Names follow [`naming_conventions.md`](naming_conventions.md); where code goes follows [`folder_structure.md`](folder_structure.md). When in doubt, copy the pattern of the Patients module.

---

## 1. Principles

1. **Understand before adding.** Every pattern here has a reason; if a reason doesn't apply, ask before using the pattern.
2. **Small vertical steps.** Build one use case end to end (entity → handler → endpoint → test → UI) before starting the next.
3. **No speculative abstractions.** No generic base repository, no interface with one implementation "just in case". Add it when a second use appears.
4. **Business rules live in Domain or Application, never in controllers, EF configuration or the UI.**
5. **The backend is the source of truth.** Never trust client-side validation, totals or permissions.
6. **Make invalid states hard to represent.** Entities protect their own rules; setters are private.

---

## 2. Building a feature: the recipe

Example: *Register patient* (FR-PAT-01, FR-PAT-02, BR-PAT-01..03).

| Step | Where | What |
|---|---|---|
| 1 | `srs.md` | Find the requirement and business rule IDs |
| 2 | Domain | Entity + behaviour + domain errors |
| 3 | Infrastructure | EF configuration, add `DbSet`, migration, check in SSMS |
| 4 | Application | Command, validator, handler, DTO, repository interface |
| 5 | Infrastructure | Repository implementation, DI registration |
| 6 | WebApi | Controller action with `[HasPermission]` |
| 7 | Tests | Unit tests for rules, integration test for the endpoint |
| 8 | Verify | `.http` file / Scalar, SSMS |
| 9 | UI | api function → hook → schema → form/page → route |
| 10 | Commit | One commit per logical step, mentioning requirement IDs |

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

### 7.2 Rules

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
