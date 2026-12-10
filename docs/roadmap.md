# Roadmap

A planning guide, not a deadline. Each milestone ends with a working, tested slice. Jayash then merges `dev` → `main` and tags it.

---

## Phase 0: Planning (current)

| Step | Output | Status |
|---|---|---|
| 0.1 Docs | prd, srs, architecture, folder structure, database, API, coding, naming, testing, git, roadmap, decisions | ✅ drafted |
| 0.2 Repo setup | `HMS.Api` solution skeleton, `.editorconfig`, `.gitignore`, first commit, `dev` branch, GitHub remote | ⏳ first commit pending |
| 0.3 UI design | Interactive artifact mockups (`ui_design.md` §8), reviewed and approved | ⏳ next |

## Phase 1: Foundation

### Milestone 1: Foundation and authentication (`v0.1.0`)

**Backend**
- Shared Kernel: `Entity`, `AuditableEntity`, `Result`, `Error`, `PagedResult`
- Shared Infrastructure: exception handler + ProblemDetails, Serilog, auditable interceptor, current user, permission authorization
- Identity module: Identity tables in `identity` schema, permissions, refresh tokens, seed roles/permissions/Super Admin
- Endpoints: login, refresh, logout, me, change password
- OpenAPI + Scalar, `/health`, CORS
- Architecture tests project

**Frontend**
- Vite + React + TS + Tailwind + shadcn/ui
- App shell (sidebar, topbar), login page, auth context, axios refresh interceptor, protected routes

**Acceptance**
1. Database created by migrations; roles and Super Admin seeded.
2. Login works; protected endpoint returns 401 without a token and 403 without permission.
3. Refresh rotation works; logout revokes.
4. UI logs in, shows the dashboard shell, logs out; menu filtered by permissions.

### Milestone 2: Admin, staff and departments (`v0.2.0`)
Users and roles UI, permission matrix, departments, staff profiles, doctors, system settings.

## Phase 2: Core clinical flow

| Milestone | Scope | Tag |
|---|---|---|
| 3 | Patients: register, search, profile, allergies, conditions, duplicate warning | `v0.3.0` |
| 4 | Appointments: schedules, slots, booking with overlap protection, calendar, check-in, queue | `v0.4.0` |
| 5 | Clinical: consultation workspace, vitals, diagnoses, prescriptions, completion | `v0.5.0` |

## Phase 3: Departments

| Milestone | Scope | Tag |
|---|---|---|
| 6 | Laboratory: test catalog, orders, sample, results, verification, report | `v0.6.0` |
| 7 | Pharmacy: medicines, batches, stock ledger, FEFO dispensing, alerts | `v0.7.0` |
| 8 | Billing: services, billable items, invoices, payments, refunds, PDF | `v0.8.0` |

## Phase 4: Finish v1

| Milestone | Scope | Tag |
|---|---|---|
| 9 | Dashboards per role, reports, audit log UI | `v0.9.0` |
| 10 | Hardening: full E2E checklist, performance with seed data, security review, backup/restore test | `v1.0.0` |

## After v1 (optional)

- Docker Compose (API + SQL Server + UI), GitHub Actions CI
- Outbox pattern + background worker
- Notifications module (email/SMS)
- Extract one module into a service with RabbitMQ (learning exercise)
- Inpatient module (admissions, wards, beds)
