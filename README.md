# HMS: Clinic & Hospital Management System

An outpatient clinic/hospital management system covering registration, appointments, consultations, lab, pharmacy and billing. It's built as a learning project with production habits.

| | |
|---|---|
| **Backend** | ASP.NET Core (.NET 10), EF Core Code First, SQL Server |
| **Frontend** | React + TypeScript (Vite), Tailwind, shadcn/ui, TanStack Query, Zustand |
| **Caching** | .NET HybridCache (in-memory), Redis later |
| **Architecture** | Modular monolith, Clean Architecture per module |

## Repository

```text
HMS/
├── docs/       documentation (start with docs/prd.md)
├── HMS.Api/    backend: Hms.slnx
└── HMS.UI/     frontend (not created yet)
```

## Documentation

| Doc | What it covers |
|---|---|
| [PRD](docs/prd.md) | What we're building and why |
| [SRS](docs/srs.md) | Numbered requirements, business rules, permissions |
| [Architecture](docs/architecture.md) | Modules, layers, communication, security |
| [Folder structure](docs/folder_structure.md) | Where everything goes |
| [Database design](docs/database_design.md) | Schemas and tables |
| [API specification](docs/api_specification.md) | Endpoints and conventions |
| [UI design](docs/ui_design.md) | Design system and pages |
| [Coding guidelines](docs/coding_guidelines.md) | How code is written |
| [Naming conventions](docs/naming_conventions.md) | Naming rules |
| [Testing strategy](docs/testing_strategy.md) | What and how we test |
| [Git workflow](docs/git_workflow.md) | Branches and commits |
| [Roadmap](docs/roadmap.md) | Milestones |
| [Decisions](docs/decisions.md) | Decision log |

## Getting started (backend)

Prerequisites: .NET SDK 10, SQL Server (Developer/Express) + SSMS, `dotnet-ef` tool.

```powershell
cd HMS.Api
dotnet build Hms.slnx
```

```powershell
dotnet run --project src/Bootstrapper/Hms.WebApi
```

The connection string is stored with user secrets, never in git. This step is set up in Milestone 1:

```powershell
dotnet user-secrets set "ConnectionStrings:HmsDb" "Server=localhost;Database=HmsDb;Trusted_Connection=True;TrustServerCertificate=True" --project src/Bootstrapper/Hms.WebApi
```

## Status

Phase 0, planning: docs drafted, backend skeleton in place, UI mockups next. See [roadmap](docs/roadmap.md).
