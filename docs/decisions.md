# Decisions Log

Decisions that settle or override other docs. If a doc and this file disagree, **this file wins**, and the doc should be fixed. When a decision is replaced, it is struck through and points to the new one.

## Settled

| # | Date | Decision | Notes |
|---|---|---|---|
| D1 | 2026-11-22 | **Modular monolith with Clean Architecture.** | Microservices only if a module later needs independent deployment/scaling. See `architecture.md` §1. |
| D2 | 2026-11-22 | ~~One DbContext, one schema per module.~~ **Replaced by D10.** | |
| D3 | 2026-11-22 | ~~Real database FKs across modules.~~ **Replaced by D11.** | |
| D4 | 2026-11-22 | **Primary keys are `int IDENTITY`**, named `{Entity}Id`. | `bigint` for log tables. |
| D5 | 2026-11-22 | **Use cases are plain handler classes** (`ICommandHandler<,>`, `IQueryHandler<,>`) injected directly. No MediatR. | |
| D6 | 2026-11-22 | **Auth:** JWT access token in memory (15 min), refresh token in an HttpOnly Secure SameSite=Strict cookie (7 days), hashed in DB, rotated with reuse detection. | `architecture.md` §7.1 |
| D7 | 2026-11-22 | **Authorization is permission-based.** Endpoints require permissions (`Patients.Create`); roles are editable bundles of permissions. | Admin does not automatically get clinical permissions. Matrix in `srs.md` §6. |
| D8 | 2026-11-22 | **Git: `main` + `dev` only.** All work on `dev`. Jayash pushes and merges. | `git_workflow.md` |
| D9 | 2026-11-24 | ~~Projects per module with `Clinic.*` prefix.~~ **Replaced by D19** (same structure, `Hms.*` prefix). | |
| D10 | 2026-11-24 | **One DbContext per module** (`PatientsDbContext`), own schema and migration history, all in one SQL Server database `HmsDb`. | |
| D11 | 2026-11-24 | **No database FKs across modules.** Store the other module's ID as a plain `int`; validate through its `Contracts`. FKs inside a module are normal. | EF can't create FKs between DbContexts. |
| D12 | 2026-11-24 | **Controllers**, not minimal APIs. | |
| D13 | 2026-11-24 | **.NET 10** (SDK pinned in `global.json`), Central Package Management in `Directory.Packages.props`. | |
| D14 | 2026-11-24 | **`naming_conventions.md` is the naming standard.** Markdown docs are lowercase `snake_case.md`, except `CLAUDE.md` and `README.md`. | `CLAUDE.md` must stay uppercase for Claude Code to load it. |
| D15 | 2026-12-04 | **Repositories for commands, read services for queries.** Application defines `I{Aggregate}Repository` and `I{Module}Queries`; Infrastructure implements them with EF Core. Application has no EF Core reference. | `coding_guidelines.md` §2.4. Chosen as the recommended default; can be revisited. |
| D16 | 2026-12-04 | **ASP.NET Core Identity** for users, roles, password hashing and lockout, in the `identity` schema with tables renamed (`Users`, `Roles`, ...). Our own `Permissions`, `RolePermissions`, `RefreshTokens`. | `database_design.md` §3 |
| D17 | 2026-12-04 | **Seven roles:** SuperAdmin, Administrator, Receptionist, Doctor, LabTechnician, Pharmacist, Accountant. | |
| D18 | 2026-12-04 | **Controllers live in `Hms.WebApi/Controllers/{Module}/`.** | Simple to start. If a module is extracted, its controllers move with it. |
| D19 | 2026-12-04 | **Repo layout `HMS/` → `HMS.Api/` (backend) + `HMS.UI/` (frontend) + `docs/`.** Project prefix `Hms.*`: `Hms.Modules.{Module}.{Layer}`, shared `Hms.Shared.*`, host `Hms.WebApi`, solution `HMS.Api/Hms.slnx`. | `folder_structure.md` |
| D20 | 2026-12-04 | **Module list and schemas:** identity, staff, patients, appointments, clinical, `lab`, pharmacy, billing, audit, + Reporting (no schema). | `architecture.md` §2. Lab schema is `lab` (naming doc wins over PRD). |
| D21 | 2026-12-04 | **Prescriptions belong to Clinical** (written in the consultation). Pharmacy reads them via `IClinicalModule` and reports dispensing with a `PrescriptionDispensed` event. | `database_design.md` §7 |
| D22 | 2026-12-04 | **Stock ledger lives in Pharmacy** (`StockTransactions`); no separate Inventory module in v1. | |
| D23 | 2026-12-04 | **API responses are not wrapped** in `{ success, data }`. Status codes + DTOs; errors are RFC 9457 ProblemDetails with a `code`. | `api_specification.md` §1. Replaces the old PRD 6.11 envelope. |
| D24 | 2026-12-04 | **OpenAPI** via built-in `Microsoft.AspNetCore.OpenApi` + **Scalar** UI (Development only), not Swashbuckle. | The .NET 10 template no longer ships Swashbuckle. |
| D25 | 2026-12-04 | **Cross-module side effects use in-process integration events** after commit (v1). Outbox pattern later. | `architecture.md` §5.2 |
| D26 | 2026-12-04 | **v1 scope** as in `prd.md` §5. No inpatient, insurance, portal, notifications by SMS/email. Docker/CI are after v1. | `roadmap.md` |
| D27 | 2026-12-04 | **UI is designed first as interactive Claude artifact mockups**, approved screen by screen, then built in React. | `ui_design.md` §8 |
| D28 | 2026-12-04 | **Docs set:** prd, srs, architecture, folder_structure, database_design, api_specification, ui_design, coding_guidelines, naming_conventions, testing_strategy, git_workflow, roadmap, decisions. The original PRD is archived in `docs/archive/`. | |
| D29 | 2026-12-10 | **Zustand for client-only state** (auth token + current user in memory, UI preferences). **TanStack Query for all server data.** Server data is never copied into Zustand. | `architecture.md` §9, `coding_guidelines.md` §7.2. Zustand stores can be read outside React (axios interceptor). |
| D30 | 2026-12-10 | **Caching with .NET `HybridCache`**, in-memory in v1. **Redis** is added as the distributed layer after v1, together with Docker Compose; calling code doesn't change. Only reference data and permissions are cached, never patient or clinical records. | `architecture.md` §8.1 |
| D31 | 2026-12-10 | **Work page by page, UI and API together.** For each page: agree the endpoint contract → build the UI page on MSW mock data → build the backend for that page → connect and test → next page. | `coding_guidelines.md` §2. Replaces "backend first, then UI" per milestone. |

## Open

- Integration test database: Testcontainers (needs Docker) or SQL Server LocalDB.
- Dark mode in v1 or later.
- PDF library for invoices and lab reports (QuestPDF vs. others), decided in Milestone 6/8.
