# UI Design

The design brief for HMS.UI. The interactive mockups (Claude artifacts) are built from this document, and the React app is built from the approved mockups.

---

## 1. Design goals

1. **Fast for daily staff:** the receptionist and doctor repeat the same tasks all day, so we aim for few clicks, keyboard-friendly forms and search everywhere.
2. **Calm and clinical:** clean, neutral and modern SaaS look, not a dated admin panel.
3. **Role-aware:** each role sees its own dashboard and only the menu items it may use.
4. **Status at a glance:** consistent colored badges for every workflow state.
5. **Desktop first, tablet friendly**, usable on mobile.

---

## 2. Design system

### 2.1 Colors (tokens)

| Token | Light | Use |
|---|---|---|
| `--primary` | `#2563EB`-ish muted healthcare blue | Primary buttons, active nav, links |
| `--background` | `#F8FAFC` | Page background |
| `--surface` | `#FFFFFF` | Cards, tables, dialogs |
| `--border` | `#E2E8F0` | Card and input borders |
| `--text` | `#0F172A` | Main text |
| `--text-muted` | `#64748B` | Secondary text, labels |
| `--success` | green | Completed, Paid, Verified, In stock |
| `--warning` | amber | Pending, Partially paid, Low stock, Expiring |
| `--danger` | red | Cancelled, Overdue, Expired, Critical result |
| `--info` | blue | Scheduled, Checked in, In progress |

Dark mode: same tokens with dark values (a should-have, not v1-critical).

### 2.2 Typography and spacing

- Font: **Inter** (fallback: system UI).
- Sizes: 12 (meta), 14 (body, tables), 16 (inputs), 20 (section titles), 24–28 (page titles).
- 4px spacing scale; cards with 16–24px padding.
- Radius: 8px (inputs, buttons), 12px (cards).
- Shadows: very subtle; mostly borders.

### 2.3 Status badges

| Domain | Status → color |
|---|---|
| Appointment | Scheduled (info) · CheckedIn (info, filled) · InProgress (primary) · Completed (success) · Cancelled (danger) · NoShow (muted) |
| Lab result | Draft (muted) · Submitted (warning) · Verified (success) · Amended (info) |
| Prescription | Active (info) · PartiallyDispensed (warning) · Dispensed (success) · Cancelled (danger) |
| Invoice | Draft (muted) · Issued (info) · PartiallyPaid (warning) · Paid (success) · Cancelled (danger) · Refunded (muted) |
| Stock | In stock (success) · Low (warning) · Out / Expired (danger) |

### 2.4 Components (shadcn/ui based)

Button, Input, Select, Combobox (patient/doctor/medicine search), DatePicker, Dialog, Sheet (side panel), Tabs, DataTable (sorting, pagination, row actions), Badge, Card, StatCard, Toast, Skeleton, EmptyState, ConfirmDialog, Breadcrumbs, Avatar, Command palette (Ctrl+K: global patient search).

---

## 3. Layout

```text
┌────────────────────────────────────────────────────────────────────┐
│ ☰  HMS        [ 🔍 Search patients…  Ctrl+K ]        🔔   Dr. A ▾ │  Topbar
├──────────────┬─────────────────────────────────────────────────────┤
│ Dashboard    │  Breadcrumbs                                        │
│ Patients     │  Page title                       [Primary action]  │
│ Appointments │  ─────────────────────────────────────────────────  │
│ Queue        │                                                     │
│ Consultations│                 Page content                        │
│ Laboratory   │       (cards / table / form / tabs)                 │
│ Pharmacy     │                                                     │
│ Billing      │                                                     │
│ Reports      │                                                     │
│ ──────────── │                                                     │
│ Admin        │                                                     │
│ Settings     │                                                     │
└──────────────┴─────────────────────────────────────────────────────┘
```

- Sidebar: collapsible to icons; items filtered by permission.
- Topbar: global patient search, notifications (low stock, results ready), user menu (profile, change password, logout).
- Content max width ~1400px; tables use full width.

---

## 4. Page map

| Area | Page | Route | Main roles |
|---|---|---|---|
| Auth | Login | `/login` | all |
| Dashboard | Role dashboard | `/dashboard` | all |
| Patients | Patient list | `/patients` | Recep, Doctor, Admin |
| Patients | Register patient | `/patients/new` | Recep |
| Patients | Patient profile (tabs) | `/patients/:patientId` | all (tabs by permission) |
| Patients | Edit patient | `/patients/:patientId/edit` | Recep |
| Appointments | Appointment list | `/appointments` | Recep, Admin |
| Appointments | Calendar (day/week per doctor) | `/appointments/calendar` | Recep |
| Appointments | Book appointment | `/appointments/new` | Recep |
| Queue | Doctor queue / reception queue | `/queue` | Doctor, Recep |
| Consultations | Consultation workspace | `/consultations/:consultationId` | Doctor |
| Laboratory | Lab worklist | `/lab/orders` | Lab |
| Laboratory | Result entry / verification | `/lab/orders/:labOrderId` | Lab |
| Laboratory | Test catalog | `/lab/tests` | Admin |
| Pharmacy | Dispensing queue | `/pharmacy/dispensing` | Pharm |
| Pharmacy | Dispense prescription | `/pharmacy/dispensing/:prescriptionId` | Pharm |
| Pharmacy | Inventory (stock, low, expiring) | `/pharmacy/inventory` | Pharm |
| Pharmacy | Medicine catalog | `/pharmacy/medicines` | Pharm |
| Billing | Invoice list | `/billing/invoices` | Acct |
| Billing | Create invoice | `/billing/invoices/new` | Acct |
| Billing | Invoice details + payments | `/billing/invoices/:invoiceId` | Acct |
| Reports | Reports | `/reports` | Admin, Acct |
| Staff | Departments, doctors, schedules | `/staff/departments`, `/staff/doctors`, `/staff/doctors/:doctorId` | Admin |
| Admin | Users, roles & permissions, audit log | `/admin/users`, `/admin/roles`, `/admin/audit-logs` | SA |
| Settings | System settings | `/settings` | SA |
| Errors | 403 / 404 | `/forbidden`, `*` | all |

---

## 5. Key screens (what each mockup must show)

### 5.1 Login

Centered card with the hospital name and logo, username/email, password (show/hide) and a sign-in button. Shows "locked out" and "invalid credentials" errors inline.

### 5.2 Dashboard (per role)

- **Receptionist:** today's appointments by status, check-in list, quick "Register patient" / "Book appointment".
- **Doctor:** my queue (checked-in patients with wait time), today's schedule, recently verified lab results.
- **Lab:** pending orders, samples to collect, results awaiting verification.
- **Pharmacist:** prescriptions waiting, low-stock and expiring cards.
- **Accountant:** today's revenue, outstanding invoices, recent payments.
- **Admin:** totals (patients, appointments, revenue), charts by week/department.

### 5.3 Patient list

Search box (number, name, phone), filters (active/inactive), table (number, name, age/gender, phone, last visit, status), row click → profile, "Register patient" button.

### 5.4 Patient profile

Header card: name, number, age, gender, blood group, phone, allergy chips (red), status, actions (Edit, Book appointment).
Tabs: Overview · Appointments · Consultations · Prescriptions · Lab results · Invoices · Activity. Tabs the user can't access are hidden.

### 5.5 Book appointment

Step layout on one page: patient (search combobox) → department → doctor (cards with specialization, fee, availability) → date → slot grid (free / taken / past) → reason → confirm. Shows a conflict message if the slot was taken meanwhile.

### 5.6 Queue

Columns or a list per doctor: Checked in → In consultation → Done. Shows wait time; the doctor's "Start consultation" button.

### 5.7 Consultation workspace (most important doctor screen)

- **Left / top:** patient summary (allergies prominent, conditions, last visits).
- **Main:** sections for vitals (compact grid), complaint and notes, diagnoses (searchable, mark primary), prescription builder (medicine search, dosage, frequency, duration, quantity rows), lab orders (test picker).
- **Right:** previous consultations and lab results.
- **Footer:** Save draft, Complete consultation.

### 5.8 Lab worklist and result entry

The worklist table is filterable by status. The order page lists ordered tests, with result value, unit, reference range and an auto "High/Low" flag. It has Submit and Verify buttons; Verify is disabled for the person who entered the result.

### 5.9 Dispensing

The prescription items table has prescribed, dispensed-so-far and remaining columns. Each item shows a batch picker (FEFO suggested, expiry shown, expired disabled) and a quantity. A totals row and a Dispense button complete it.

### 5.10 Invoice

The billable items picker shows unbilled consultation, lab and pharmacy items. Below it are the lines table and the server-calculated totals, then Issue. The payments panel offers Add payment (method, amount ≤ balance), payment history and a Refund action. The page also has Print/PDF.

### 5.11 Admin: roles and permissions

The role list sits next to a permission matrix of checkboxes grouped by module.

---

## 6. States and feedback

| State | Pattern |
|---|---|
| Loading | Skeletons matching the layout (not spinners for whole pages) |
| Empty | Illustration/icon + one sentence + primary action |
| Error | Inline alert with retry; toast for failed mutations |
| Success | Toast ("Patient registered: PAT-2026-00012") |
| Validation | Field-level messages under inputs, from Zod and server ProblemDetails |
| Conflict (409) | Dialog explaining what changed, with "Reload" |
| No permission | Hidden nav item; direct URL → 403 page |

---

## 7. Accessibility

Labels on every input, visible focus rings, color is never the only signal (badges have text), contrast AA, full keyboard use of forms and tables, `aria-live` for toasts.

---

## 8. Mockup plan (Claude artifacts)

Interactive HTML mockups with fake sample data, built in this order. Each one is reviewed before the next:

1. **Design system sheet:** colors, type, buttons, inputs, badges, table, cards
2. **App shell:** sidebar + topbar + dashboard (receptionist and doctor variants)
3. **Patients:** list, register form, profile with tabs
4. **Appointments:** booking flow with slot grid, calendar, queue
5. **Consultation workspace**
6. **Lab:** worklist and result entry
7. **Pharmacy:** dispensing and inventory
8. **Billing:** invoice and payments
9. **Admin:** users, roles and permission matrix

Links to the approved mockups are recorded in `docs/ui-mockups/README.md`. Mockups use made-up data only, never real patient information.
