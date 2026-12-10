# Folder Structure

The target layout of the repository. Folders are created **when a feature needs them**, not ahead of time. What exists today is marked ✅.

---

## 1. Repository root

```text
HMS/                                   ✅ git repo root
├── .editorconfig                      ✅ formatting + C# naming rules (applies to both halves)
├── .gitignore                         ✅
├── CLAUDE.md                          ✅ instructions for Claude
├── README.md                          ✅ project intro, how to run
├── docs/                              ✅ all documentation
├── HMS.Api/                           ✅ backend: everything .NET
└── HMS.UI/                            frontend: everything React
```

**Why split at the root:** each half builds on its own with its own tools (`dotnet` in `HMS.Api`, `npm` in `HMS.UI`), opens in its own editor (Visual Studio / VS Code), and can get its own CI job later. Shared things (docs, git config, editorconfig) stay at the root.

---

## 2. `docs/`

```text
docs/
├── prd.md                    what and why
├── srs.md                    numbered requirements and business rules
├── architecture.md           system design
├── folder_structure.md       this file
├── database_design.md        tables per schema
├── api_specification.md      endpoints and conventions
├── ui_design.md              design system and page map
├── coding_guidelines.md      how we write code
├── naming_conventions.md     naming rules
├── testing_strategy.md       what and how we test
├── git_workflow.md           branches and commits
├── roadmap.md                milestones
├── decisions.md              decision log
├── ui-mockups/               links / exports of the UI design artifacts
└── archive/
    └── prd_draft_v1.md       original long draft
```

---

## 3. `HMS.Api/` (backend)

```text
HMS.Api/
├── Hms.slnx                                  ✅ solution: open this in Visual Studio
├── global.json                               ✅ pins .NET SDK 10
├── Directory.Build.props                     ✅ net10.0, nullable, implicit usings for every project
├── Directory.Packages.props                  ✅ all NuGet versions (Central Package Management)
│
├── src/
│   ├── Bootstrapper/
│   │   └── Hms.WebApi/                       ✅ the runnable API
│   │       ├── Controllers/
│   │       │   ├── Identity/
│   │       │   │   ├── AuthController.cs
│   │       │   │   └── UsersController.cs
│   │       │   ├── Patients/
│   │       │   │   └── PatientsController.cs
│   │       │   └── {Module}/...
│   │       ├── Extensions/                   pipeline + service registration helpers
│   │       ├── Properties/launchSettings.json ✅
│   │       ├── appsettings.json              ✅ no secrets
│   │       ├── Hms.WebApi.http               ✅ quick requests from VS / VS Code
│   │       └── Program.cs                    ✅
│   │
│   ├── Shared/
│   │   ├── Hms.Shared.Kernel/                ✅ pure C#, no packages
│   │   │   ├── Domain/
│   │   │   │   ├── Entity.cs
│   │   │   │   ├── AuditableEntity.cs
│   │   │   │   └── DomainException.cs
│   │   │   ├── Results/
│   │   │   │   ├── Result.cs
│   │   │   │   └── Error.cs
│   │   │   └── Pagination/
│   │   │       ├── PagedResult.cs
│   │   │       └── PageRequest.cs
│   │   │
│   │   └── Hms.Shared.Infrastructure/        ✅ technical code reused by all modules
│   │       ├── Persistence/
│   │       │   ├── Interceptors/AuditableEntityInterceptor.cs
│   │       │   └── ModuleDbContext.cs        base class: schema, conventions
│   │       ├── Authorization/
│   │       │   ├── HasPermissionAttribute.cs
│   │       │   └── PermissionAuthorizationHandler.cs
│   │       ├── Errors/
│   │       │   ├── GlobalExceptionHandler.cs
│   │       │   └── ResultExtensions.cs       Result → IActionResult / ProblemDetails
│   │       ├── Events/
│   │       │   ├── IEventBus.cs
│   │       │   └── InProcessEventBus.cs
│   │       └── CurrentUser/
│   │           ├── ICurrentUser.cs
│   │           └── HttpCurrentUser.cs
│   │
│   └── Modules/
│       ├── Identity/                         ✅ projects exist (empty)
│       ├── Staff/
│       ├── Patients/                         ← full example below
│       ├── Appointments/
│       ├── Clinical/
│       ├── Laboratory/
│       ├── Pharmacy/
│       ├── Billing/
│       ├── Audit/
│       └── Reporting/
│
└── tests/
    ├── Modules/
    │   ├── Hms.Modules.Patients.UnitTests/
    │   ├── Hms.Modules.Appointments.UnitTests/
    │   └── ...
    ├── Hms.IntegrationTests/                 WebApplicationFactory + test database
    └── Hms.ArchitectureTests/                enforces module boundaries
```

### 3.1 One module in full: Patients

```text
Modules/Patients/
├── Hms.Modules.Patients.Domain/
│   ├── Patients/
│   │   ├── Patient.cs                        entity with behaviour (Deactivate(), UpdateContact())
│   │   ├── PatientAllergy.cs
│   │   ├── PatientCondition.cs
│   │   └── Gender.cs                         enum
│   └── PatientErrors.cs                      Error constants: Patients.NotFound, ...
│
├── Hms.Modules.Patients.Application/
│   ├── Abstractions/
│   │   ├── IPatientRepository.cs
│   │   └── IPatientNumberGenerator.cs
│   ├── Patients/
│   │   ├── RegisterPatient/
│   │   │   ├── RegisterPatientCommand.cs
│   │   │   ├── RegisterPatientCommandHandler.cs
│   │   │   └── RegisterPatientCommandValidator.cs
│   │   ├── UpdatePatient/
│   │   ├── GetPatientById/
│   │   │   ├── GetPatientByIdQuery.cs
│   │   │   └── GetPatientByIdQueryHandler.cs
│   │   ├── GetPatients/
│   │   └── PatientDto.cs                     DTOs shared by this feature folder
│   ├── Allergies/
│   │   └── AddAllergy/ ...
│   ├── PatientsModule.cs                     implements IPatientsModule
│   └── DependencyInjection.cs                AddPatientsApplication(): registers handlers, validators
│
├── Hms.Modules.Patients.Infrastructure/
│   ├── Persistence/
│   │   ├── PatientsDbContext.cs              HasDefaultSchema("patients")
│   │   ├── Configurations/
│   │   │   ├── PatientConfiguration.cs
│   │   │   ├── PatientAllergyConfiguration.cs
│   │   │   └── PatientConditionConfiguration.cs
│   │   ├── Repositories/PatientRepository.cs
│   │   ├── PatientNumberGenerator.cs         uses the PatientNumbers sequence
│   │   └── Migrations/                       generated by dotnet ef
│   └── PatientsModuleExtensions.cs           AddPatientsModule(): DbContext + repos + application
│
└── Hms.Modules.Patients.Contracts/
    ├── IPatientsModule.cs
    ├── PatientSummary.cs
    ├── PatientsPermissions.cs                "Patients.View", "Patients.Create", ...
    └── Events/PatientRegistered.cs
```

**Organizing Application by feature ("vertical slices"):** everything for one use case (command, handler, validator) sits in one folder, so a change touches one place. The alternative, `Commands/`, `Handlers/`, `Validators/` folders, spreads one feature over three places.

---

## 4. `HMS.UI/` (frontend)

Created with Vite when we start the frontend.

```text
HMS.UI/
├── package.json
├── vite.config.ts                    dev proxy /api → HMS.Api
├── tsconfig.json                     strict
├── eslint.config.js                  incl. naming-convention rule
├── components.json                   shadcn/ui config
├── .env.example                      VITE_API_BASE_URL=https://localhost:7165/api/v1, VITE_USE_MOCKS=true
├── index.html
├── public/
│   └── favicon.svg
└── src/
    ├── main.tsx
    ├── app/
    │   ├── App.tsx
    │   ├── router.tsx                all routes, lazy-loaded per feature
    │   ├── providers.tsx             QueryClientProvider, Toaster, session bootstrap (refresh on load)
    │   └── ProtectedRoute.tsx        requires login + optional permission
    ├── api/
    │   ├── httpClient.ts             axios instance, token + refresh interceptor
    │   └── queryClient.ts
    ├── components/
    │   ├── ui/                       shadcn/ui generated (button.tsx, dialog.tsx, ...)
    │   ├── common/                   DataTable.tsx, StatusBadge.tsx, EmptyState.tsx, PageHeader.tsx
    │   └── layout/                   AppShell.tsx, Sidebar.tsx, Topbar.tsx
    ├── features/                     one folder per backend module
    │   ├── auth/
    │   │   ├── api/authApi.ts
    │   │   ├── hooks/useLogin.ts, useLogout.ts, usePermission.ts
    │   │   └── pages/LoginPage.tsx
    │   ├── dashboard/
    │   ├── patients/
    │   │   ├── api/patientApi.ts
    │   │   ├── components/PatientTable.tsx, PatientForm.tsx, PatientHeader.tsx
    │   │   ├── hooks/usePatients.ts, usePatient.ts, useRegisterPatient.ts
    │   │   ├── mocks/patientHandlers.ts    MSW handlers: sample data in the API contract shape
    │   │   ├── pages/PatientListPage.tsx, PatientCreatePage.tsx, PatientDetailsPage.tsx
    │   │   ├── schemas/patientSchema.ts
    │   │   └── types/patient.types.ts
    │   ├── appointments/
    │   ├── consultations/
    │   ├── lab-orders/
    │   ├── pharmacy/
    │   ├── billing/
    │   ├── reports/
    │   └── administration/
    ├── mocks/                        MSW setup (D31): browser.ts combines each feature's handlers
    ├── stores/                       Zustand, client-only state (D29)
    │   ├── authStore.ts              access token (memory only), user, permissions
    │   └── uiStore.ts                sidebar, theme, saved filters (persisted)
    ├── hooks/                        shared hooks: useDebounce.ts, usePagination.ts
    ├── lib/                          utils: formatDate.ts, formatCurrency.ts, cn.ts
    ├── types/                        shared types: PagedResult.ts, ProblemDetails.ts
    └── styles/globals.css            Tailwind + design tokens
```

---

## 5. Where does X go?

| I'm adding... | Put it in |
|---|---|
| A new table for Patients | `Patients.Domain` (entity) + `Patients.Infrastructure/Persistence/Configurations` + migration |
| A new endpoint | Handler in `{Module}.Application/{Feature}/`, action in `Hms.WebApi/Controllers/{Module}/` |
| Something another module needs to ask Patients | Method on `IPatientsModule` (Contracts), implemented in `PatientsModule` (Application) |
| A business rule | The entity in Domain if it only needs the entity's own data; otherwise the handler |
| Code used by every module (technical) | `Hms.Shared.Infrastructure` |
| A tiny generic type (Result, PagedResult) | `Hms.Shared.Kernel` |
| A NuGet package | Version in `Directory.Packages.props`, `<PackageReference>` without a version in the `.csproj` |
| A React page | `HMS.UI/src/features/{feature}/pages/` + route in `app/router.tsx` |
| A reusable React component | `components/common/` (app-specific) or `components/ui/` (shadcn primitives) |
| A doc | `docs/`, lowercase `snake_case.md` |
