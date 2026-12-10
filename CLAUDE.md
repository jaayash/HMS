# CLAUDE.md: HMS (Clinic & Hospital Management System)

Read this first in every new chat. Then read, in this order:

1. `docs/decisions.md`: what has been decided. **It overrides every other doc.**
2. `docs/architecture.md` and `docs/folder_structure.md`: the design and where code goes.
3. `docs/coding_guidelines.md` and `docs/naming_conventions.md`: how code is written.
4. For the feature at hand: its requirements in `docs/srs.md`, tables in `docs/database_design.md`, endpoints in `docs/api_specification.md`, screens in `docs/ui_design.md`.
5. `docs/roadmap.md`: which milestone we're on.

## Project

- **What:** outpatient clinic/hospital management system. Learning project built with production habits.
- **Owner / only developer:** Jayash. Claude writes code and explains it; Jayash reviews, pushes and merges.
- **Backend:** `HMS.Api/` (solution `Hms.slnx`). ASP.NET Core .NET 10, controllers, EF Core Code First, SQL Server (inspected in SSMS).
- **Frontend:** `HMS.UI/`. React + TypeScript (Vite), Tailwind + shadcn/ui, TanStack Query (server data), Zustand (client-only state), React Hook Form + Zod.
- **Caching:** .NET `HybridCache`, in-memory now; Redis added after v1 (D30). Only reference data and permissions; never patient data.
- **Architecture:** modular monolith. Each module = `Hms.Modules.{Module}.Domain / Application / Infrastructure / Contracts`; host `Hms.WebApi`; shared `Hms.Shared.Kernel` and `Hms.Shared.Infrastructure`.

## How we work (teaching mode)

Jayash is learning. For every piece of work:

1. **Before coding:** say what we're building and why, in one or two sentences, with the requirement IDs (`FR-PAT-01`).
2. **Code in small steps, page by page (D31):** for each page, agree the endpoint contract → build the UI page on MSW mock data → build the backend that page needs → connect and test → then the next page. Within each half, one layer at a time. Never the whole app at once. Recipe: `docs/coding_guidelines.md` §2.
3. **After coding, explain:**
   - **Logic:** how it works, walking through the flow.
   - **Why this approach:** the reason, and the main alternative not chosen.
   - **Gotchas:** non-obvious EF Core, async, concurrency or security behaviour.
4. **Keep it short.** Jayash asks when they want more depth.
5. **Show how to verify:** the command, the `.http` request or Scalar call, what to look for in SSMS.
6. **Ask when unclear.** If a doc is wrong or two docs conflict, say so and propose a fix; never work around it silently.
7. **When something is decided,** record it in `docs/decisions.md` (and fix the affected doc) in the same change.

## Git rules (details in `docs/git_workflow.md`)

- Branches: `main` (stable, updated only by Jayash merging `dev`) and `dev` (all work).
- Claude commits **only on `dev`**, only when asked or after asking "ready to commit?", and only when it builds and tests pass.
- Claude **never** pushes, merges, rebases, force-pushes, deletes branches, or creates/closes PRs.
- Conventional Commits with a module scope: `feat(patients): add register patient endpoint`. Small, focused commits; mention requirement IDs in the body.
- Migrations are committed with the change that caused them. Never edit an applied migration.
- Never stage secrets (connection strings with passwords, JWT keys, `.env`, user secrets).
- If the branch state looks wrong (not on `dev`, unrelated uncommitted changes), stop and tell Jayash.

## Non-negotiable code rules

- A module references another module **only through its `Contracts`**. No cross-module FKs, navigation properties, DbContexts or repositories.
- Domain has no EF Core / ASP.NET Core. Application has no EF Core; it uses repository / query interfaces implemented in Infrastructure.
- Controllers are thin: bind → call one handler → map `Result` to HTTP. Every action has `[HasPermission]` (or a commented `[AllowAnonymous]`).
- Never return entities from the API; use DTOs. Never trust client totals or permissions.
- Explicit Fluent API configuration; `decimal(18,2)` money; UTC; `rowversion` where contested; soft delete for important records.
- Async everywhere with `CancellationToken`. No secrets or patient data in logs.
- NuGet versions only in `HMS.Api/Directory.Packages.props`.
- Don't add abstractions or folders "for later".
- Frontend: strict TS, no `any`, feature folders, hooks for data, loading/empty/error states on every page. API data lives in TanStack Query only, never copied into Zustand.

## Commands

From `HMS.Api/`:

```powershell
dotnet build Hms.slnx
dotnet test Hms.slnx
dotnet run --project src/Bootstrapper/Hms.WebApi
```

From `HMS.UI/` (once created):

```powershell
npm run dev
npm test
```

Environment: Windows, PowerShell / Git Bash.

## Current status

- [x] Phase 0.1: documentation set drafted (`docs/`)
- [x] Backend skeleton: `Hms.slnx`, `Hms.WebApi`, shared projects, Identity module projects (empty, builds clean)
- [x] Phase 0.2: first commit, `dev` branch, GitHub remote (`github.com/jaayash/HMS`)
- [ ] Phase 0.3: UI mockups as Claude artifacts (`docs/ui_design.md` §8)
- [ ] Milestone 1: foundation and authentication
