# Roadmap

A planning guide, not a deadline. Jayash merges `dev` → `main` and tags it at the end of each milestone.

**How a milestone is built (D31):** as a list of **page slices**. For each page: contract → UI page on mock data → backend for that page → connect → next page (`coding_guidelines.md` §2). The slice lists below give the order.

---

## Phase 0: Planning (current)

| Step | Output | Status |
|---|---|---|
| 0.1 Docs | prd, srs, architecture, folder structure, database, API, coding, naming, testing, git, roadmap, decisions | ✅ drafted |
| 0.2 Repo setup | `HMS.Api` solution skeleton, `.editorconfig`, `.gitignore`, first commit, `dev` branch, GitHub remote | ✅ done |
| 0.3 UI design | Interactive artifact mockups (`ui_design.md` §8), reviewed and approved | ⏳ next |

## Phase 1: Foundation

### Milestone 1: Foundation and authentication (`v0.1.0`)

| # | Slice | UI | API |
|---|---|---|---|
| 1.0 | Groundwork (both halves) | Create `HMS.UI` with Vite + React + TS + Tailwind + shadcn/ui, MSW, axios `httpClient`, TanStack Query, Zustand `uiStore` | Shared Kernel (`Entity`, `AuditableEntity`, `Result`, `Error`, `PagedResult`); Shared Infrastructure (ProblemDetails, Serilog, auditable interceptor, current user, permission authorization, `HybridCache` in-memory); OpenAPI + Scalar, `/health`, CORS; architecture tests |
| 1.1 | **Login page** | Login form, `authStore`, error states | Identity tables in `identity` schema, seed roles/permissions/Super Admin, `POST /auth/login` |
| 1.2 | **App shell + session** | Sidebar, topbar, user menu, protected routes, refresh on reload, logout | `GET /auth/me`, `POST /auth/refresh` (rotation), `POST /auth/logout` |
| 1.3 | **Permission-filtered menu + 403 page** | Menu filtered by permissions, `usePermission`, 403 page | `[HasPermission]` policies, 401/403 integration tests |
| 1.4 | **Change password dialog** | Dialog from the user menu | `POST /auth/change-password` |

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
| 3 | Patients. Slices: patient list + search → register patient (with duplicate warning) → patient profile → edit patient → allergies & conditions | `v0.3.0` |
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

- Docker Compose (API + SQL Server + Redis + UI), GitHub Actions CI
- Redis as the second-level `HybridCache` (D30): one configuration line, no handler changes
- Outbox pattern + background worker
- Notifications module (email/SMS)
- Extract one module into a service with RabbitMQ (learning exercise)
- Inpatient module (admissions, wards, beds)
