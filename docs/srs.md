# Software Requirements Specification (SRS)

**Product:** HMS: Clinic & Hospital Management System, v1
**Related:** [`prd.md`](prd.md) (what and why) · [`database_design.md`](database_design.md) · [`api_specification.md`](api_specification.md)

---

## 1. Introduction

### 1.1 Purpose

This document lists the **testable** requirements for HMS v1. Every feature we build should trace back to an ID here, and every critical rule should have a test.

### 1.2 Requirement IDs

| Prefix | Meaning | Example |
|---|---|---|
| `FR-{MOD}-nn` | Functional requirement | `FR-PAT-03` |
| `BR-{MOD}-nn` | Business rule (must be enforced by the backend) | `BR-APT-02` |
| `NFR-nn` | Non-functional requirement | `NFR-05` |

Module codes: `IAM` Identity & Access, `STF` Staff & Departments, `PAT` Patients, `APT` Appointments, `CLN` Clinical, `LAB` Laboratory, `PHR` Pharmacy, `BIL` Billing, `DSH` Dashboard & Reports, `AUD` Audit & Settings.

Priority: **M** = must have for v1, **S** = should have, **C** = could have.

### 1.3 Definitions

| Term | Meaning |
|---|---|
| Patient number | Human-readable unique ID, format `PAT-{yyyy}-{00001}` |
| Slot | A bookable time window in a doctor's schedule |
| FEFO | First Expired, First Out: dispense the batch that expires soonest |
| Verified result | A lab result approved by an authorized reviewer; only verified results are final |
| Soft delete | Marking a record inactive instead of physically deleting it |

---

## 2. Overall description

- **Users:** the seven roles in `prd.md` section 4. Permissions are assigned to roles; users get the union of their roles' permissions.
- **Environment:** a browser SPA (React) talks to a REST API (ASP.NET Core) backed by SQL Server.
- **Assumptions:** single hospital, single timezone and currency (NPR) from system settings, English UI.

---

## 3. Functional requirements

### 3.1 Identity & Access (IAM)

| ID | Requirement | Pri |
|---|---|---|
| FR-IAM-01 | Users log in with username or email and password. | M |
| FR-IAM-02 | Successful login returns a short-lived access token and sets a refresh token in an HttpOnly cookie. | M |
| FR-IAM-03 | The client can refresh the access token; refresh tokens rotate on each use and can be revoked (logout). | M |
| FR-IAM-04 | Accounts lock after 5 failed logins for 15 minutes (configurable). | M |
| FR-IAM-05 | Users can change their own password. | M |
| FR-IAM-06 | Super Admin can create, edit, activate and deactivate users. | M |
| FR-IAM-07 | Super Admin can assign multiple roles to a user. | M |
| FR-IAM-08 | Super Admin can view and edit which permissions each role has. | S |
| FR-IAM-09 | `GET /auth/me` returns the current user, roles and effective permissions, so the UI can adapt. | M |
| FR-IAM-10 | Forgot-password flow (reset by Super Admin in v1; self-service email reset is out of scope). | S |

### 3.2 Staff & Departments (STF)

| ID | Requirement | Pri |
|---|---|---|
| FR-STF-01 | Admin can create, edit and deactivate departments. | M |
| FR-STF-02 | Admin can create staff profiles linked to a user account (employee code, phone, designation, joining date). | M |
| FR-STF-03 | Admin can register a staff member as a doctor (department, license number, specialization, consultation fee). | M |
| FR-STF-04 | Doctors can be listed and filtered by department, specialization and availability. | M |
| FR-STF-05 | Doctor availability can be toggled (for example, on leave). | S |

### 3.3 Patients (PAT)

| ID | Requirement | Pri |
|---|---|---|
| FR-PAT-01 | Receptionist can register a patient with demographics and an emergency contact. | M |
| FR-PAT-02 | The system generates a unique patient number on registration. | M |
| FR-PAT-03 | Patients can be searched by number, name or phone, with pagination and sorting. | M |
| FR-PAT-04 | Patient details can be edited, with optimistic concurrency. | M |
| FR-PAT-05 | Patients can be deactivated, not deleted. | M |
| FR-PAT-06 | Clinical staff can record allergies and pre-existing conditions. | M |
| FR-PAT-07 | The patient profile shows appointments, consultations, prescriptions, lab results and invoices, each subject to the viewer's permissions. | M |
| FR-PAT-08 | Possible duplicates (same phone + similar name / DOB) are shown as a warning during registration. | S |

### 3.4 Appointments (APT)

| ID | Requirement | Pri |
|---|---|---|
| FR-APT-01 | Admin can define a doctor's recurring weekly schedule (day, start, end, slot length, effective dates). | M |
| FR-APT-02 | The system lists available slots for a doctor on a date. | M |
| FR-APT-03 | Receptionist can book an appointment for a patient with a doctor in a free slot. | M |
| FR-APT-04 | Appointments can be rescheduled and cancelled (with reason). | M |
| FR-APT-05 | Receptionist can check a patient in; the doctor sees a queue of checked-in patients. | M |
| FR-APT-06 | Appointments can be marked No-Show. | S |
| FR-APT-07 | Appointments can be viewed as a list and as a day/week calendar per doctor. | S |

### 3.5 Clinical (CLN)

| ID | Requirement | Pri |
|---|---|---|
| FR-CLN-01 | The doctor can start a consultation from a checked-in appointment. | M |
| FR-CLN-02 | The doctor can record vital signs, chief complaint, symptoms, examination notes, diagnosis summary, treatment plan and follow-up date. | M |
| FR-CLN-03 | The doctor can attach one or more diagnoses from a master list, with at most one primary diagnosis. | M |
| FR-CLN-04 | The doctor can create a prescription with items (medicine, dosage, frequency, duration, quantity, instructions). | M |
| FR-CLN-05 | The doctor can order lab tests from the consultation (creates a lab order in the Laboratory module). | M |
| FR-CLN-06 | The doctor completes the consultation, which also completes the appointment. | M |
| FR-CLN-07 | Completed consultations can only be changed through an amendment that keeps the original and records who changed what. | S |
| FR-CLN-08 | The doctor can view a patient's full consultation history. | M |

### 3.6 Laboratory (LAB)

| ID | Requirement | Pri |
|---|---|---|
| FR-LAB-01 | Admin can manage the lab test catalog (code, name, sample type, price, reference range, unit). | M |
| FR-LAB-02 | Lab staff see a worklist of pending lab orders. | M |
| FR-LAB-03 | Lab staff mark samples as collected. | M |
| FR-LAB-04 | Lab technician enters results per ordered test and submits them. | M |
| FR-LAB-05 | An authorized reviewer verifies submitted results. | M |
| FR-LAB-06 | The doctor and patient profile show verified results; a printable lab report shows the verifier and time. | M |
| FR-LAB-07 | Technicians can be assigned to order items. | C |

### 3.7 Pharmacy (PHR)

| ID | Requirement | Pri |
|---|---|---|
| FR-PHR-01 | Pharmacist can manage the medicine catalog. | M |
| FR-PHR-02 | Pharmacist can receive stock as batches (batch number, expiry, purchase/selling price, quantity). | M |
| FR-PHR-03 | Pharmacist sees active prescriptions waiting to be dispensed. | M |
| FR-PHR-04 | Pharmacist dispenses a prescription fully or partially, choosing batches (FEFO suggested). | M |
| FR-PHR-05 | Every stock change is recorded in a stock ledger (received, dispensed, adjustment, return, reversal, expired). | M |
| FR-PHR-06 | The system shows low-stock and expiring-soon (default 90 days) lists. | M |
| FR-PHR-07 | Pharmacist can record a stock adjustment with a reason. | S |

### 3.8 Billing (BIL)

| ID | Requirement | Pri |
|---|---|---|
| FR-BIL-01 | Admin can manage the service catalog (code, name, category, default price). | M |
| FR-BIL-02 | Accountant can create a draft invoice for a patient, optionally linked to an appointment. | M |
| FR-BIL-03 | Consultation fees, lab tests and dispensed medicines can be added as invoice lines. | M |
| FR-BIL-04 | The backend calculates line totals, subtotal, discount, tax and total. | M |
| FR-BIL-05 | Draft invoices can be issued; issued invoices can't be edited, only cancelled. | M |
| FR-BIL-06 | Accountant records payments (cash, card, bank transfer, digital wallet), including partial payments. | M |
| FR-BIL-07 | Accountant records refunds against a payment. | M |
| FR-BIL-08 | Invoices can be printed / downloaded as PDF. | S |
| FR-BIL-09 | Outstanding balances can be listed per patient. | M |

### 3.9 Dashboard & Reports (DSH)

| ID | Requirement | Pri |
|---|---|---|
| FR-DSH-01 | The dashboard shows role-relevant cards: today's appointments, queue, pending lab orders, low stock, today's revenue. | M |
| FR-DSH-02 | Reports: patient registrations, appointments, doctor activity, lab volume, stock, revenue and outstanding payments, filtered by date range. | S |
| FR-DSH-03 | Reports can be exported to CSV. | C |

### 3.10 Audit & Settings (AUD)

| ID | Requirement | Pri |
|---|---|---|
| FR-AUD-01 | Create/update/delete of important records and security events (login, failed login, role change) are written to the audit log. | M |
| FR-AUD-02 | Super Admin can search the audit log by user, entity and date. | M |
| FR-AUD-03 | Super Admin can edit system settings (hospital name, address, phone, currency, timezone, default slot length, number prefixes). | M |

---

## 4. Business rules

The backend enforces these rules; the UI may also check them for a better experience.

### Patients

| ID | Rule |
|---|---|
| BR-PAT-01 | Patient number is unique and never reused. |
| BR-PAT-02 | First name, last name, gender and phone are required. |
| BR-PAT-03 | Date of birth cannot be in the future. |
| BR-PAT-04 | Duplicate detection only warns; it never merges records automatically. |
| BR-PAT-05 | Patients are never physically deleted. |

### Appointments

| ID | Rule |
|---|---|
| BR-APT-01 | The doctor must be active and available, and belong to the selected department. |
| BR-APT-02 | The appointment must fall inside the doctor's schedule for that day. |
| BR-APT-03 | No two active appointments (Scheduled, CheckedIn, InProgress) of the same doctor may overlap. This is checked again inside a transaction when saving. |
| BR-APT-04 | End time must be later than start time. |
| BR-APT-05 | Cancelled and no-show appointments free their slot. |
| BR-APT-06 | Only Scheduled appointments can be rescheduled or cancelled; Completed ones cannot. |
| BR-APT-07 | Allowed status flow: Scheduled → CheckedIn → InProgress → Completed; Scheduled → Cancelled / NoShow. |

### Clinical

| ID | Rule |
|---|---|
| BR-CLN-01 | Only the assigned doctor (or a user with an override permission) can start or edit the consultation. |
| BR-CLN-02 | A consultation can only start for a CheckedIn appointment; one consultation per appointment. |
| BR-CLN-03 | At most one primary diagnosis per consultation. |
| BR-CLN-04 | Vital signs are validated against sensible ranges and never auto-corrected. |
| BR-CLN-05 | Completed consultations are not overwritten; corrections create an amendment. |
| BR-CLN-06 | Prescriptions and lab orders must reference the consultation they were created in. |

### Laboratory

| ID | Rule |
|---|---|
| BR-LAB-01 | Results can only be entered for tests that were ordered. |
| BR-LAB-02 | Results must be Submitted before they can be Verified. |
| BR-LAB-03 | A technician cannot verify their own result. |
| BR-LAB-04 | Changes after verification create an Amended result with history. |
| BR-LAB-05 | Price is copied to the order item at order time (later catalog price changes don't affect it). |

### Pharmacy

| ID | Rule |
|---|---|
| BR-PHR-01 | Expired batches cannot be dispensed. |
| BR-PHR-02 | Available quantity can never go negative. |
| BR-PHR-03 | Dispensed quantity per item cannot exceed the prescribed quantity still outstanding. |
| BR-PHR-04 | The dispensing record, batch quantity update and stock ledger entry are saved in one transaction. |
| BR-PHR-05 | Stock is never silently edited; every change is a ledger entry. |
| BR-PHR-06 | Prescription status follows the dispensing: Active → PartiallyDispensed → Dispensed. |

### Billing

| ID | Rule |
|---|---|
| BR-BIL-01 | All amounts are calculated by the backend; client-sent totals are ignored. |
| BR-BIL-02 | Money is `decimal(18,2)`; amounts are never negative. |
| BR-BIL-03 | Payment amount must be > 0 and ≤ outstanding balance. |
| BR-BIL-04 | Refund amount must be > 0 and ≤ (payment amount − already refunded). |
| BR-BIL-05 | Issued invoices are never deleted or edited; they can be cancelled with a reason. |
| BR-BIL-06 | Invoice status follows payments: Issued → PartiallyPaid → Paid; Refunded when fully refunded. |

### Security and privacy

| ID | Rule |
|---|---|
| BR-SEC-01 | Every endpoint except login/refresh requires authentication. |
| BR-SEC-02 | Every endpoint checks a specific permission, not just a role. |
| BR-SEC-03 | Admin roles do not get clinical permissions by default. |
| BR-SEC-04 | Receptionists and accountants cannot see clinical notes. |
| BR-SEC-05 | No passwords, tokens or clinical notes in logs or audit values. |

---

## 5. Workflows

### 5.1 Appointment booking

```mermaid
flowchart TD
    A[Select patient] --> B[Select department and doctor]
    B --> C[Select date]
    C --> D[Load available slots]
    D --> E{Slot chosen}
    E --> F[Submit booking]
    F --> G[Re-check overlap inside transaction]
    G -->|Taken| D
    G -->|Free| H[Save, generate appointment number]
```

### 5.2 Visit lifecycle

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> CheckedIn: reception check-in
    Scheduled --> Cancelled
    Scheduled --> NoShow
    CheckedIn --> InProgress: doctor starts consultation
    InProgress --> Completed: doctor completes consultation
```

### 5.3 Lab result

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: technician submits
    Submitted --> Verified: reviewer verifies
    Verified --> Amended: correction
```

### 5.4 Dispensing

Prescription is active → pharmacist picks items and quantities → system suggests FEFO batches → validate expiry and stock → in one transaction, save the dispensing, reduce batch stock, write ledger entries and update prescription status.

### 5.5 Billing

Draft invoice → add lines → backend calculates totals → issue → record payments (partial allowed) → status updates → optional refund.

---

## 6. Permissions

Permission format: `Module.Action` (see `naming_conventions.md`). Default role assignments:

| Permission | SA | Admin | Recep | Doctor | Lab | Pharm | Acct |
|---|---|---|---|---|---|---|---|
| `Users.Manage`, `Roles.Manage`, `Settings.Manage`, `AuditLogs.View` | ✔ | | | | | | |
| `Departments.Manage`, `Staff.Manage`, `Doctors.Manage`, `Schedules.Manage` | ✔ | ✔ | | | | | |
| `Patients.View` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| `Patients.Create`, `Patients.Edit` | ✔ | ✔ | ✔ | | | | |
| `Patients.ViewClinical` | | | | ✔ | | | |
| `Appointments.View` | ✔ | ✔ | ✔ | ✔ | | | |
| `Appointments.Book`, `Appointments.Cancel`, `Appointments.CheckIn` | ✔ | ✔ | ✔ | | | | |
| `Consultations.Manage`, `Prescriptions.Create`, `LabOrders.Create` | | | | ✔ | | | |
| `LabResults.Enter` | | | | | ✔ | | |
| `LabResults.Verify` | | | | ✔ | ✔ | | |
| `LabTests.Manage` | ✔ | ✔ | | | | | |
| `Medicines.Manage`, `Stock.Manage`, `Prescriptions.Dispense` | | | | | | ✔ | |
| `Services.Manage` | ✔ | ✔ | | | | | ✔ |
| `Invoices.Manage`, `Payments.Record`, `Invoices.Refund` | | | | | | | ✔ |
| `Reports.View` | ✔ | ✔ | | | | | ✔ |

Super Admin can change these mappings (FR-IAM-08). The full list lives in code as constants and is seeded.

---

## 7. Non-functional requirements

| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Performance | Typical API reads < 500 ms with realistic test data (10k patients, 50k appointments). |
| NFR-02 | Performance | Lists are always paginated (default 20, max 100). |
| NFR-03 | Security | HTTPS only; JWT access tokens ≤ 15 min; refresh tokens hashed in DB, rotated, 7-day lifetime. |
| NFR-04 | Security | Passwords hashed by ASP.NET Core Identity; minimum 8 chars with complexity. |
| NFR-05 | Security | Login endpoint rate-limited; CORS allows only the UI origin. |
| NFR-06 | Security | Secrets are never in source control (user secrets / environment variables). |
| NFR-07 | Integrity | PK/FK/unique/check constraints within each module; transactions for multi-row business operations. |
| NFR-08 | Integrity | Optimistic concurrency (`rowversion`) on Patients, Appointments, MedicineBatches, Invoices. |
| NFR-09 | Auditability | Created/updated timestamps and user on important records; audit log for sensitive actions. |
| NFR-10 | Time | All timestamps stored in UTC; UI shows hospital timezone. |
| NFR-11 | Maintainability | Modular monolith rules from `architecture.md`, enforced by architecture tests. |
| NFR-12 | Observability | Structured logging (Serilog), correlation ID per request, `/health` endpoint. |
| NFR-13 | Errors | Consistent `ProblemDetails` error responses; no stack traces to clients. |
| NFR-14 | Usability | Responsive for desktop and tablet; loading, empty and error states on every page; keyboard accessible forms. |
| NFR-15 | Testability | Every business rule (BR-*) marked critical has an automated test. |
| NFR-16 | Backup | Documented SQL Server backup and restore procedure, tested once before v1. |

---

## 8. Traceability

Each feature commit or task should mention the requirement IDs it implements (e.g. in the commit body: `Implements FR-APT-03, BR-APT-03`). Test names map to rules, e.g. `BookAppointment_WhenSlotOverlaps_ReturnsConflict` → BR-APT-03.
