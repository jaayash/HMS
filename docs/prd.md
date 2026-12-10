# Product Requirements Document (PRD)

**Product:** HMS: Clinic & Hospital Management System
**Version:** 1.0 (v1 scope)
**Owner:** Jayash
**Status:** Final draft

> The PRD says **what** we are building and **why**. Detailed, testable requirements are in [`srs.md`](srs.md). Technical design is in [`architecture.md`](architecture.md). The original long draft is kept in [`archive/prd_draft_v1.md`](archive/prd_draft_v1.md).

---

## 1. Problem

Small clinics and hospitals often run on paper registers, spreadsheets and disconnected tools. Patient history is hard to find, appointments get double-booked, lab results and prescriptions go missing between departments, and billing is slow and error-prone.

## 2. Product vision

One web application that follows a patient through an outpatient visit, **registration → appointment → consultation → lab / pharmacy → billing**, with each staff member seeing only what their job needs.

## 3. Goals

| # | Goal | How we know it works |
|---|---|---|
| G1 | Digitize patient registration | Patients are registered once, have a unique number, and can be found by name, number or phone |
| G2 | Reliable appointment scheduling | No overlapping bookings for a doctor, even with simultaneous requests |
| G3 | Complete medical history | A doctor sees past consultations, diagnoses, prescriptions and lab results on one page |
| G4 | Pharmacy stock control | Stock never goes negative; every movement is traceable; expired stock can't be dispensed |
| G5 | Lab workflow | Orders flow from doctor to lab and back with verified results |
| G6 | Accurate billing | Backend-calculated invoices, partial payments and refunds, without deleting financial records |
| G7 | Operational visibility | Dashboard and reports per role |
| G8 | Accountability | Sensitive actions are audit-logged |

### Learning goals (project-specific)

This is also a learning project. It should demonstrate:

- a modular monolith with Clean Architecture;
- EF Core Code First with SQL Server;
- permission-based security;
- transactional business rules;
- a modern React + TypeScript frontend;
- a disciplined git workflow.

## 4. Users

| Role | Who | Main jobs |
|---|---|---|
| Super Admin | IT / system owner | Users, roles, permissions, system settings |
| Administrator | Hospital manager | Departments, doctors, schedules, reports |
| Receptionist | Front desk | Register patients, book and check in appointments |
| Doctor | Clinician | Consultations, diagnoses, prescriptions, lab orders |
| Lab Technician | Lab staff | Collect samples, enter and verify results |
| Pharmacist | Pharmacy staff | Medicine stock, dispensing |
| Accountant | Billing desk | Invoices, payments, refunds |

A user can hold more than one role. Admin access does **not** automatically include clinical actions.

## 5. Scope

### In scope for v1 (outpatient)

| Module | Summary |
|---|---|
| Identity & Access | Login, users, roles, permissions |
| Staff & Departments | Departments, staff profiles, doctors |
| Patients | Registration, demographics, allergies, conditions, history |
| Appointments | Doctor schedules, booking, rescheduling, check-in, queue |
| Clinical | Consultations, vital signs, diagnoses, prescriptions |
| Laboratory | Test catalog, orders, samples, results, verification |
| Pharmacy | Medicine catalog, batches, stock ledger, dispensing |
| Billing | Service catalog, invoices, payments, refunds |
| Dashboard & Reports | Role-based dashboards and reports |
| Audit & Settings | Audit trail, system settings |

### Out of scope for v1 (possible future extensions)

- Inpatient admissions, wards and beds
- Operation theatre management
- Insurance claims
- PACS / medical imaging
- EHR interoperability (HL7 / FHIR)
- Patient portal and mobile app
- Real payment gateway integration
- Multi-hospital / multi-tenant
- SMS / email notifications (in-app only in v1)

## 6. Key user journeys

1. **Walk-in visit:** Receptionist registers or finds the patient, then books a slot and checks the patient in. The doctor consults and prescribes. The pharmacist dispenses and the accountant bills.
2. **Lab visit:** The doctor orders tests. The lab collects the sample and enters results, and a reviewer verifies them. The doctor sees the verified results.
3. **Follow-up:** The doctor sets a follow-up date, the receptionist books it, and the doctor sees the full history at the next visit.
4. **Month end:** The administrator reviews appointment, revenue and stock reports.

The detailed steps and business rules for each journey are in `srs.md` section 5.

## 7. Constraints and assumptions

- One hospital installation, single timezone (configurable), currency **NPR** (configurable).
- Web app for desktop and tablet; mobile layout is responsive but not the priority.
- Stack is fixed: ASP.NET Core (.NET 10), EF Core Code First, SQL Server, React + TypeScript.
- This is a learning implementation, **not a certified clinical system**. A real deployment would need legal, privacy and clinical-governance review.

## 8. Success criteria for v1

- The full patient journey (register → book → check-in → consult → prescribe → lab → dispense → invoice → pay) works end to end.
- Concurrent appointment booking, partial dispensing, partial payment and refund are tested.
- Role restrictions are enforced by the API (401/403) and reflected in the UI.
- Every module follows the architecture and naming rules, with tests for its critical rules.

## 9. Related documents

| Document | Purpose |
|---|---|
| [`srs.md`](srs.md) | Numbered functional and non-functional requirements, business rules |
| [`architecture.md`](architecture.md) | System design, modules, communication, security design |
| [`folder_structure.md`](folder_structure.md) | Repository and project layout |
| [`database_design.md`](database_design.md) | Tables per module schema |
| [`api_specification.md`](api_specification.md) | REST endpoints and conventions |
| [`ui_design.md`](ui_design.md) | Design system, layout, page map |
| [`coding_guidelines.md`](coding_guidelines.md) | How code is written in this project |
| [`naming_conventions.md`](naming_conventions.md) | Naming rules |
| [`testing_strategy.md`](testing_strategy.md) | What and how we test |
| [`git_workflow.md`](git_workflow.md) | Branches and commits |
| [`roadmap.md`](roadmap.md) | Milestones |
| [`decisions.md`](decisions.md) | Decision log |
