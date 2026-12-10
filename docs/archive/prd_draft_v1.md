# Clinic & Hospital Management System

## Technical Specification and Implementation Plan

| | |
|---|---|
| **Technology stack** | React + TypeScript, ASP.NET Core C#, EF Core, SQL Server |
| **Architecture** | Modular Monolith with Clean Architecture (microservices-ready) |
| **Scope** | Medium-sized clinic/hospital management system |
| **Database approach** | EF Core Code First |

> See `DECISIONS.md` for decisions that override this document.

---

# 1. Project Overview

## 1.1 Project objective

The system will centralize the day-to-day operations of a clinic or small hospital.

It will allow administrators to manage staff, doctors and departments; receptionists to register patients and book appointments; doctors to conduct consultations and prescribe medicines; laboratory staff to process tests; and accountants to generate bills and record payments.

The application will have a centralized database, role-based access control and a dashboard that displays operational information.

## 1.2 Main goals

1. Digitize patient registration and management.
2. Simplify appointment scheduling.
3. Maintain patient consultation and medical history.
4. Manage prescriptions and medicine inventory.
5. Handle laboratory test requests and results.
6. Manage invoices and payments.
7. Provide dashboards and reports.
8. Maintain accountability through audit logs.

## 1.3 Scope boundaries

To keep this project manageable, we will build a clinic/hospital **outpatient** management system first.

| Included in version 1 | Not included in version 1 |
|---|---|
| Patient registration | Inpatient admissions and bed allocation |
| Doctor and staff management | Operation theatre management |
| Department management | Insurance claim processing |
| Appointment scheduling | PACS / medical imaging infrastructure |
| Outpatient consultations | Electronic health record interoperability |
| Diagnoses and prescriptions | Online patient portal |
| Laboratory requests and results | Mobile application |
| Pharmacy medicine inventory | Real payment gateway integration |
| Billing and payments | |
| Reports and audit logs | |

The excluded items can become future extensions rather than distractions during initial development.

---

# 2. User Roles and Permissions

The system has seven primary roles. A Super Admin can assign multiple roles to a user if necessary.

| Role | Responsibilities |
|---|---|
| Super Admin | System configuration, users, roles and global settings |
| Administrator | Hospital operations, departments, doctors and reports |
| Receptionist | Patient registration and appointment management |
| Doctor | Consultations, diagnoses and prescriptions |
| Lab Technician | Lab orders, test processing and results |
| Accountant | Billing, invoices and payments |
| Pharmacist | Medicine inventory and dispensing |

## Permission examples

| Action | Admin | Receptionist | Doctor | Lab | Accountant | Pharmacist |
|---|---|---|---|---|---|---|
| Register patients | Yes | Yes | No | No | No | No |
| Book appointments | Yes | Yes | No | No | No | No |
| Conduct consultation | Yes* | No | Yes | No | No | No |
| Create prescription | Yes* | No | Yes | No | No | No |
| Process lab results | Yes* | No | No | Yes | No | No |
| Generate invoices | Yes | No | No | No | Yes | No |
| Dispense medicines | Yes* | No | No | No | No | Yes |
| View reports | Yes | Limited | Own patients | Lab only | Finance only | Inventory only |

\* Administrative access should not automatically grant clinical authority. Clinical actions should require explicit permissions and an appropriately authorized user.

---

# 3. Functional Module Breakdown

The application is divided into ten functional areas.

## 3.1 Dashboard

- Total patients
- Today's appointments
- Completed consultations
- Pending lab requests
- Revenue summary
- Recent activity
- Doctor availability

## 3.2 Patient Management

- Register patients
- Generate unique patient numbers
- Edit patient information
- Search patients
- View patient history
- Manage emergency contacts
- View previous appointments and invoices

## 3.3 Doctor & Appointment Management

- Manage doctors
- Manage departments
- Configure doctor schedules
- Book appointments
- Reschedule and cancel appointments
- Manage appointment status
- Prevent double booking
- Track patient queues

## 3.4 Consultation & Medical Records

- Patient medical history
- Record vital signs
- Consultation notes
- Diagnosis
- Doctor recommendations
- Follow-up dates
- Medical record history

## 3.5 Prescription & Pharmacy

- Medicine catalog
- Prescription creation
- Dosage and frequency
- Medicine batches
- Expiry dates
- Stock management
- Dispensing medicines
- Low-stock alerts

## 3.6 Laboratory Management

- Manage lab tests
- Receive doctor test requests
- Assign lab technicians
- Record test results
- Review and approve results
- Generate laboratory reports

## 3.7 Billing & Payments

- Service catalog
- Generate invoices
- Add consultation and laboratory charges
- Record payments
- Partial payments
- Outstanding balances
- Invoice printing
- Refund tracking

## 3.8 Staff & Access Management

- User registration
- Role assignment
- Permission management
- Account activation and deactivation
- Password changes
- Staff profiles

## 3.9 Reports & Analytics

- Patient registration reports
- Appointment reports
- Doctor performance
- Lab reports
- Pharmacy stock reports
- Revenue reports
- Outstanding payment reports

## 3.10 Audit & System Configuration

- User activity logs
- Record creation and modification history
- System settings
- Appointment configuration
- Invoice numbering
- Backup and operational settings

---

# 4. Database Design -- EF Core Code First

The database should be designed before implementing controllers or React
pages. EF Core migrations will create and evolve the SQL Server
database. SQL Server Management Studio (SSMS) will be used to inspect
generated tables, relationships, indexes, constraints and data.

## 4.1 Database design principles

1.  Use `int IDENTITY` primary keys for most entities.
2.  Use foreign keys to enforce relational integrity.
3.  Store monetary values as `decimal(18,2)`.
4.  Add unique constraints to patient and staff identifiers.
5.  Store timestamps consistently in UTC; handle hospital-local time at
    the application boundary.
6.  Add `CreatedAt`, `UpdatedAt`, `CreatedBy` and `UpdatedBy` where
    appropriate.
7.  Archive or soft-delete important records rather than physically
    deleting them.
8.  Use SQL Server `rowversion` for concurrency-sensitive records.

The initial implementation targets one hospital installation.
Multi-tenancy is deliberately excluded from the first version.

## 4.2 Logical relationship overview

``` text
DEPARTMENTS
    |
    |---- DOCTORS
    |       |---- DOCTOR_SCHEDULES
    |       |---- APPOINTMENTS
    |
PATIENTS
    |---- EMERGENCY_CONTACTS (optional future extension)
    |---- PATIENT_ALLERGIES
    |---- PATIENT_CONDITIONS
    |---- APPOINTMENTS
    |       |---- CONSULTATIONS
    |                  |---- VITAL_SIGNS
    |                  |---- CONSULTATION_DIAGNOSES
    |                  |---- PRESCRIPTIONS
    |                  |---- LAB_ORDERS
    |
    |---- INVOICES
              |---- INVOICE_ITEMS
              |---- PAYMENTS

PRESCRIPTIONS
    |---- PRESCRIPTION_ITEMS
              |---- MEDICINES
              |---- DISPENSING_ITEMS

LAB_ORDERS
    |---- LAB_ORDER_ITEMS
              |---- LAB_TESTS
              |---- LAB_RESULTS

USERS
    |---- USER_ROLES ---- ROLES ---- ROLE_PERMISSIONS ---- PERMISSIONS
    |---- AUDIT_LOGS
```

This is a conceptual overview. The detailed schema below defines the
actual relationships and cardinalities.

## 4.3 Complete database schema

Notation:

-   **PK** -- Primary Key
-   **FK** -- Foreign Key
-   **UQ** -- Unique constraint
-   **NN** -- Not null
-   **IX** -- Index

### Group A -- Authentication and authorization

#### 1. AppUsers

Stores application login accounts.

  Column                SQL type        Constraints
  --------------------- --------------- -------------------------
  UserId                int             PK, Identity
  Username              nvarchar(50)    NN, UQ
  Email                 nvarchar(150)   NN, UQ
  PasswordHash          nvarchar(500)   NN
  FullName              nvarchar(150)   NN
  IsActive              bit             NN, Default 1
  IsLocked              bit             NN, Default 0
  FailedLoginAttempts   int             NN, Default 0
  LastLoginAt           datetime2       Nullable
  CreatedAt             datetime2       NN
  UpdatedAt             datetime2       Nullable
  CreatedBy             int             FK → AppUsers, Nullable
  UpdatedBy             int             FK → AppUsers, Nullable

> Implementation note: the recommended implementation later in this
> document uses ASP.NET Core Identity with a custom `AppUser` extending
> `IdentityUser<int>`. Identity's standard schema should be used rather
> than independently recreating password and account-security
> functionality. The conceptual user fields can be mapped to Identity
> properties or additional profile properties.

#### 2. Roles

  Column        SQL type        Constraints
  ------------- --------------- --------------
  RoleId        int             PK, Identity
  RoleName      nvarchar(50)    NN, UQ
  Description   nvarchar(250)   Nullable
  CreatedAt     datetime2       NN

Initial roles: SuperAdmin, Administrator, Receptionist, Doctor,
LabTechnician, Accountant and Pharmacist.

#### 3. Permissions

  Column           SQL type        Constraints
  ---------------- --------------- --------------
  PermissionId     int             PK, Identity
  PermissionName   nvarchar(100)   NN, UQ
  Module           nvarchar(50)    NN
  Description      nvarchar(250)   Nullable

Examples: `Patients.View`, `Patients.Create`, `Appointments.Cancel`,
`Consultations.Create`, `Invoices.Refund`.

#### 4. UserRoles

Many-to-many relationship between users and roles.

  Column       SQL type    Constraints
  ------------ ----------- -------------------------
  UserId       int         PK, FK → AppUsers
  RoleId       int         PK, FK → Roles
  AssignedAt   datetime2   NN
  AssignedBy   int         FK → AppUsers, Nullable

Composite primary key: `(UserId, RoleId)`.

#### 5. RolePermissions

Many-to-many relationship between roles and permissions.

  Column         SQL type   Constraints
  -------------- ---------- ----------------------
  RoleId         int        PK, FK → Roles
  PermissionId   int        PK, FK → Permissions

Composite primary key: `(RoleId, PermissionId)`.

#### 6. RefreshTokens

Stores refresh token sessions.

  Column              SQL type        Constraints
  ------------------- --------------- ------------------------------
  RefreshTokenId      int             PK, Identity
  UserId              int             FK → AppUsers, NN
  TokenHash           nvarchar(500)   NN
  ExpiresAt           datetime2       NN
  CreatedAt           datetime2       NN
  RevokedAt           datetime2       Nullable
  ReplacedByTokenId   int             FK → RefreshTokens, Nullable
  CreatedByIp         nvarchar(50)    Nullable

Never store plaintext refresh tokens. Store their cryptographic hashes.

### Group B -- Hospital organization and patients

#### 7. Departments

  Column           SQL type        Constraints
  ---------------- --------------- ---------------
  DepartmentId     int             PK, Identity
  DepartmentName   nvarchar(100)   NN, UQ
  Description      nvarchar(250)   Nullable
  IsActive         bit             NN, Default 1
  CreatedAt        datetime2       NN

Examples: Cardiology, Orthopedics, Dermatology and General Medicine.

#### 8. StaffProfiles

Contains employee information linked to an application user.

  Column         SQL type        Constraints
  -------------- --------------- -----------------------
  StaffId        int             PK, Identity
  UserId         int             FK → AppUsers, UQ, NN
  EmployeeCode   nvarchar(30)    NN, UQ
  Phone          nvarchar(20)    NN
  Address        nvarchar(300)   Nullable
  Designation    nvarchar(100)   NN
  JoiningDate    date            NN
  IsActive       bit             NN
  CreatedAt      datetime2       NN

#### 9. Doctors

Additional professional information for doctors.

  Column            SQL type        Constraints
  ----------------- --------------- ----------------------------
  DoctorId          int             PK, Identity
  StaffId           int             FK → StaffProfiles, UQ, NN
  DepartmentId      int             FK → Departments, NN
  LicenseNumber     nvarchar(100)   NN, UQ
  Specialization    nvarchar(100)   NN
  ConsultationFee   decimal(18,2)   NN, Default 0
  Qualification     nvarchar(250)   Nullable
  IsAvailable       bit             NN, Default 1

A doctor must have an associated staff profile.

#### 10. Patients

The main patient information table.

  Column                  SQL type        Constraints
  ----------------------- --------------- -------------------
  PatientId               int             PK, Identity
  PatientNumber           nvarchar(30)    NN, UQ
  FirstName               nvarchar(80)    NN
  LastName                nvarchar(80)    NN
  DateOfBirth             date            Nullable
  Gender                  nvarchar(20)    NN
  BloodGroup              nvarchar(5)     Nullable
  Phone                   nvarchar(20)    NN, IX
  Email                   nvarchar(150)   Nullable
  Address                 nvarchar(300)   Nullable
  EmergencyContactName    nvarchar(150)   Nullable
  EmergencyContactPhone   nvarchar(20)    Nullable
  RegistrationDate        datetime2       NN
  IsActive                bit             NN, Default 1
  CreatedAt               datetime2       NN
  UpdatedAt               datetime2       Nullable
  RowVersion              rowversion      Concurrency token

`PatientNumber` can be generated using a format such as
`PAT-2026-00001`.

#### 11. PatientAllergies

  Column        SQL type        Constraints
  ------------- --------------- -------------------
  AllergyId     int             PK, Identity
  PatientId     int             FK → Patients, NN
  AllergyName   nvarchar(150)   NN
  Reaction      nvarchar(250)   Nullable
  Severity      nvarchar(30)    Nullable
  Notes         nvarchar(500)   Nullable
  RecordedAt    datetime2       NN
  RecordedBy    int             FK → AppUsers, NN

#### 12. PatientConditions

Stores relevant pre-existing medical conditions.

  Column          SQL type        Constraints
  --------------- --------------- -------------------
  ConditionId     int             PK, Identity
  PatientId       int             FK → Patients, NN
  ConditionName   nvarchar(150)   NN
  DiagnosedDate   date            Nullable
  Status          nvarchar(30)    NN
  Notes           nvarchar(500)   Nullable
  RecordedAt      datetime2       NN
  RecordedBy      int             FK → AppUsers, NN

### Group C -- Doctor scheduling and appointments

#### 13. DoctorSchedules

Defines recurring working hours for doctors.

  Column                SQL type   Constraints
  --------------------- ---------- ------------------
  ScheduleId            int        PK, Identity
  DoctorId              int        FK → Doctors, NN
  DayOfWeek             tinyint    NN, Check 0--6
  StartTime             time       NN
  EndTime               time       NN
  SlotDurationMinutes   int        NN, Check \> 0
  EffectiveFrom         date       NN
  EffectiveTo           date       Nullable
  IsActive              bit        NN

Add a check constraint requiring `EndTime > StartTime` and an index on
`(DoctorId, DayOfWeek, EffectiveFrom)`.

#### 14. Appointments

  Column              SQL type        Constraints
  ------------------- --------------- ----------------------
  AppointmentId       int             PK, Identity
  AppointmentNumber   nvarchar(30)    NN, UQ
  PatientId           int             FK → Patients, NN
  DoctorId            int             FK → Doctors, NN
  DepartmentId        int             FK → Departments, NN
  AppointmentDate     date            NN
  StartTime           time            NN
  EndTime             time            NN
  Status              nvarchar(30)    NN
  Reason              nvarchar(500)   Nullable
  Notes               nvarchar(500)   Nullable
  BookedBy            int             FK → AppUsers, NN
  CreatedAt           datetime2       NN
  UpdatedAt           datetime2       Nullable
  RowVersion          rowversion      Concurrency token

Appointment statuses: `Scheduled`, `CheckedIn`, `InProgress`,
`Completed`, `Cancelled`, `NoShow`.

Create indexes on `(DoctorId, AppointmentDate, StartTime)` and
`(PatientId, AppointmentDate)`.

The application must prevent overlapping appointments for the same
doctor. A simple unique index on doctor and start time is insufficient
because appointment durations can differ. Enforce this with
transaction-safe application logic.

### Group D -- Consultation and medical records

#### 15. Consultations

One consultation is associated with an appointment.

  Column             SQL type         Constraints
  ------------------ ---------------- ---------------------------
  ConsultationId     int              PK, Identity
  AppointmentId      int              FK → Appointments, UQ, NN
  PatientId          int              FK → Patients, NN
  DoctorId           int              FK → Doctors, NN
  ChiefComplaint     nvarchar(1000)   NN
  Symptoms           nvarchar(1500)   Nullable
  ExaminationNotes   nvarchar(2000)   Nullable
  DiagnosisSummary   nvarchar(1500)   Nullable
  TreatmentPlan      nvarchar(2000)   Nullable
  FollowUpDate       date             Nullable
  Status             nvarchar(30)     NN
  StartedAt          datetime2        NN
  CompletedAt        datetime2        Nullable
  CreatedAt          datetime2        NN

Statuses: `InProgress`, `Completed`, `Amended`.

#### 16. VitalSigns

  Column                   SQL type       Constraints
  ------------------------ -------------- ----------------------------
  VitalSignId              int            PK, Identity
  ConsultationId           int            FK → Consultations, UQ, NN
  BloodPressureSystolic    smallint       Nullable
  BloodPressureDiastolic   smallint       Nullable
  HeartRate                smallint       Nullable
  TemperatureCelsius       decimal(4,1)   Nullable
  WeightKg                 decimal(6,2)   Nullable
  HeightCm                 decimal(6,2)   Nullable
  OxygenSaturation         decimal(5,2)   Nullable
  RespiratoryRate          smallint       Nullable
  RecordedAt               datetime2      NN
  RecordedBy               int            FK → AppUsers, NN

Add sensible validation ranges in the application. These measurements
are clinical data and should not be silently corrected or replaced with
invented values.

#### 17. Diagnoses

Master list of diagnosis terms.

  Column          SQL type        Constraints
  --------------- --------------- --------------
  DiagnosisId     int             PK, Identity
  DiagnosisCode   nvarchar(30)    UQ, Nullable
  DiagnosisName   nvarchar(200)   NN
  Description     nvarchar(500)   Nullable
  IsActive        bit             NN

#### 18. ConsultationDiagnoses

Many-to-many bridge between consultations and diagnoses.

  Column           SQL type        Constraints
  ---------------- --------------- ------------------------
  ConsultationId   int             PK, FK → Consultations
  DiagnosisId      int             PK, FK → Diagnoses
  IsPrimary        bit             NN, Default 0
  Notes            nvarchar(500)   Nullable

Composite primary key: `(ConsultationId, DiagnosisId)`. A consultation
should have at most one primary diagnosis.

### Group E -- Pharmacy and prescriptions

#### 19. Medicines

  Column          SQL type        Constraints
  --------------- --------------- ---------------
  MedicineId      int             PK, Identity
  MedicineName    nvarchar(200)   NN
  GenericName     nvarchar(200)   Nullable
  Manufacturer    nvarchar(150)   Nullable
  Strength        nvarchar(50)    Nullable
  DosageForm      nvarchar(50)    Nullable
  UnitOfMeasure   nvarchar(30)    NN
  ReorderLevel    decimal(12,2)   NN, Default 0
  IsActive        bit             NN

#### 20. MedicineBatches

Tracks individual medicine batches.

  Column              SQL type        Constraints
  ------------------- --------------- --------------------
  BatchId             int             PK, Identity
  MedicineId          int             FK → Medicines, NN
  BatchNumber         nvarchar(80)    NN
  ExpiryDate          date            NN
  PurchasePrice       decimal(18,2)   NN
  SellingPrice        decimal(18,2)   NN
  QuantityReceived    decimal(12,2)   NN
  QuantityAvailable   decimal(12,2)   NN
  ReceivedAt          datetime2       NN
  IsActive            bit             NN

Unique constraint: `(MedicineId, BatchNumber)`.

#### 21. Prescriptions

  Column               SQL type         Constraints
  -------------------- ---------------- ------------------------
  PrescriptionId       int              PK, Identity
  ConsultationId       int              FK → Consultations, NN
  PatientId            int              FK → Patients, NN
  DoctorId             int              FK → Doctors, NN
  PrescriptionNumber   nvarchar(30)     NN, UQ
  Instructions         nvarchar(1000)   Nullable
  PrescribedAt         datetime2        NN
  Status               nvarchar(30)     NN

Statuses: `Active`, `PartiallyDispensed`, `Dispensed`, `Cancelled`.

#### 22. PrescriptionItems

  Column               SQL type        Constraints
  -------------------- --------------- ------------------------
  PrescriptionItemId   int             PK, Identity
  PrescriptionId       int             FK → Prescriptions, NN
  MedicineId           int             FK → Medicines, NN
  Dosage               nvarchar(100)   NN
  Frequency            nvarchar(100)   NN
  DurationDays         int             NN, Check \> 0
  Quantity             decimal(12,2)   NN, Check \> 0
  Instructions         nvarchar(500)   Nullable

#### 23. Dispensing

Represents a pharmacy dispensing transaction.

  Column             SQL type        Constraints
  ------------------ --------------- ------------------------
  DispensingId       int             PK, Identity
  PrescriptionId     int             FK → Prescriptions, NN
  DispensingNumber   nvarchar(30)    NN, UQ
  DispensedBy        int             FK → AppUsers, NN
  DispensedAt        datetime2       NN
  Notes              nvarchar(500)   Nullable

#### 24. DispensingItems

  Column               SQL type        Constraints
  -------------------- --------------- ----------------------------
  DispensingItemId     int             PK, Identity
  DispensingId         int             FK → Dispensing, NN
  PrescriptionItemId   int             FK → PrescriptionItems, NN
  BatchId              int             FK → MedicineBatches, NN
  QuantityDispensed    decimal(12,2)   NN, Check \> 0
  UnitPrice            decimal(18,2)   NN
  LineTotal            decimal(18,2)   NN

The dispensing system must support partial dispensing and maintain the
relationship between dispensed quantities and the original prescription.

### Group F -- Laboratory management

#### 25. LabTests

Master list of laboratory tests.

  Column                   SQL type        Constraints
  ------------------------ --------------- --------------
  LabTestId                int             PK, Identity
  TestCode                 nvarchar(30)    NN, UQ
  TestName                 nvarchar(200)   NN
  Description              nvarchar(500)   Nullable
  SampleType               nvarchar(100)   Nullable
  Price                    decimal(18,2)   NN
  NormalRangeDescription   nvarchar(300)   Nullable
  Unit                     nvarchar(30)    Nullable
  IsActive                 bit             NN

#### 26. LabOrders

A lab order created by a doctor during consultation.

  Column           SQL type        Constraints
  ---------------- --------------- ------------------------
  LabOrderId       int             PK, Identity
  ConsultationId   int             FK → Consultations, NN
  PatientId        int             FK → Patients, NN
  DoctorId         int             FK → Doctors, NN
  OrderNumber      nvarchar(30)    NN, UQ
  OrderedAt        datetime2       NN
  Status           nvarchar(30)    NN
  Notes            nvarchar(500)   Nullable

Statuses: `Pending`, `SampleCollected`, `Processing`, `Completed`,
`Cancelled`.

#### 27. LabOrderItems

  Column                 SQL type        Constraints
  ---------------------- --------------- ------------------------------
  LabOrderItemId         int             PK, Identity
  LabOrderId             int             FK → LabOrders, NN
  LabTestId              int             FK → LabTests, NN
  AssignedTechnicianId   int             FK → StaffProfiles, Nullable
  PriceAtOrder           decimal(18,2)   NN
  Status                 nvarchar(30)    NN
  SampleCollectedAt      datetime2       Nullable
  CompletedAt            datetime2       Nullable

#### 28. LabResults

  Column           SQL type         Constraints
  ---------------- ---------------- ----------------------------
  LabResultId      int              PK, Identity
  LabOrderItemId   int              FK → LabOrderItems, UQ, NN
  ResultValue      nvarchar(500)    Nullable
  ResultUnit       nvarchar(50)     Nullable
  ReferenceRange   nvarchar(200)    Nullable
  Interpretation   nvarchar(500)    Nullable
  ResultNotes      nvarchar(1000)   Nullable
  EnteredBy        int              FK → AppUsers, NN
  EnteredAt        datetime2        NN
  VerifiedBy       int              FK → AppUsers, Nullable
  VerifiedAt       datetime2        Nullable
  Status           nvarchar(30)     NN

Statuses: `Draft`, `Submitted`, `Verified`, `Amended`.

A result should be verified by an authorized person before being treated
as final.

### Group G -- Billing and payments

#### 29. Services

Defines chargeable hospital services.

  Column         SQL type        Constraints
  -------------- --------------- --------------
  ServiceId      int             PK, Identity
  ServiceCode    nvarchar(30)    NN, UQ
  ServiceName    nvarchar(150)   NN
  Category       nvarchar(80)    NN
  Description    nvarchar(300)   Nullable
  DefaultPrice   decimal(18,2)   NN
  IsActive       bit             NN

Examples: consultation fee, CBC test, X-ray service and other clinic
services.

#### 30. Invoices

  Column           SQL type        Constraints
  ---------------- --------------- -----------------------------
  InvoiceId        int             PK, Identity
  InvoiceNumber    nvarchar(30)    NN, UQ
  PatientId        int             FK → Patients, NN
  AppointmentId    int             FK → Appointments, Nullable
  InvoiceDate      datetime2       NN
  SubTotal         decimal(18,2)   NN
  DiscountAmount   decimal(18,2)   NN, Default 0
  TaxAmount        decimal(18,2)   NN, Default 0
  TotalAmount      decimal(18,2)   NN
  PaidAmount       decimal(18,2)   NN, Default 0
  Status           nvarchar(30)    NN
  CreatedBy        int             FK → AppUsers, NN
  CreatedAt        datetime2       NN
  RowVersion       rowversion      Concurrency token

Statuses: `Draft`, `Issued`, `PartiallyPaid`, `Paid`, `Cancelled`,
`Refunded`.

#### 31. InvoiceItems

  Column           SQL type        Constraints
  ---------------- --------------- -------------------------
  InvoiceItemId    int             PK, Identity
  InvoiceId        int             FK → Invoices, NN
  ServiceId        int             FK → Services, Nullable
  Description      nvarchar(250)   NN
  Quantity         decimal(12,2)   NN
  UnitPrice        decimal(18,2)   NN
  DiscountAmount   decimal(18,2)   NN, Default 0
  TaxAmount        decimal(18,2)   NN, Default 0
  LineTotal        decimal(18,2)   NN

#### 32. Payments

  Column                 SQL type        Constraints
  ---------------------- --------------- -------------------
  PaymentId              int             PK, Identity
  InvoiceId              int             FK → Invoices, NN
  PaymentNumber          nvarchar(30)    NN, UQ
  Amount                 decimal(18,2)   NN
  PaymentMethod          nvarchar(30)    NN
  TransactionReference   nvarchar(100)   Nullable
  PaymentDate            datetime2       NN
  ReceivedBy             int             FK → AppUsers, NN
  Notes                  nvarchar(500)   Nullable

Payment methods: `Cash`, `Card`, `BankTransfer`, `DigitalWallet`.

#### 33. Refunds

  Column         SQL type        Constraints
  -------------- --------------- -------------------
  RefundId       int             PK, Identity
  PaymentId      int             FK → Payments, NN
  RefundNumber   nvarchar(30)    NN, UQ
  Amount         decimal(18,2)   NN
  Reason         nvarchar(500)   NN
  RefundedAt     datetime2       NN
  ProcessedBy    int             FK → AppUsers, NN
  Status         nvarchar(30)    NN

Refunds should be recorded as separate financial transactions rather
than deleting or modifying the original payment.

### Group H -- System audit

#### 34. AuditLogs

  Column       SQL type        Constraints
  ------------ --------------- -------------------------
  AuditLogId   bigint          PK, Identity
  UserId       int             FK → AppUsers, Nullable
  Action       nvarchar(100)   NN
  EntityName   nvarchar(100)   NN
  EntityId     nvarchar(100)   Nullable
  OldValues    nvarchar(max)   Nullable
  NewValues    nvarchar(max)   Nullable
  IpAddress    nvarchar(50)    Nullable
  CreatedAt    datetime2       NN

Do not store passwords, access tokens, refresh tokens or unnecessary
medical information in audit logs.

#### 35. SystemSettings

  Column         SQL type         Constraints
  -------------- ---------------- -------------------------
  SettingId      int              PK, Identity
  SettingKey     nvarchar(100)    NN, UQ
  SettingValue   nvarchar(1000)   NN
  Description    nvarchar(250)    Nullable
  UpdatedAt      datetime2        NN
  UpdatedBy      int              FK → AppUsers, Nullable

Examples: HospitalName, HospitalAddress, HospitalPhone, DefaultCurrency,
TimeZone, AppointmentSlotDuration and InvoicePrefix.

**35 core tables are defined.** An additional stock ledger table is
recommended in Section 13, bringing the proposed total to 36.

## 4.4 Important database constraints

  Table                   Constraint
  ----------------------- --------------------------------------------------
  AppUsers                Username and Email unique
  StaffProfiles           EmployeeCode unique
  Doctors                 LicenseNumber unique
  Patients                PatientNumber unique
  DoctorSchedules         EndTime greater than StartTime
  Appointments            EndTime greater than StartTime
  Appointments            Valid appointment status
  Consultations           AppointmentId unique
  VitalSigns              ConsultationId unique
  ConsultationDiagnoses   Composite primary key
  MedicineBatches         MedicineId + BatchNumber unique
  MedicineBatches         QuantityAvailable between 0 and QuantityReceived
  PrescriptionItems       Quantity and DurationDays positive
  LabResults              LabOrderItemId unique
  Invoices                All monetary amounts nonnegative
  Payments                Amount greater than zero
  Refunds                 Amount greater than zero

Some business rules require application services and database
transactions; a database constraint alone cannot enforce every rule.

## 4.5 Important relationships

  Parent         Child               Relationship
  -------------- ------------------- --------------------
  Department     Doctors             One-to-many
  AppUser        StaffProfile        One-to-one
  StaffProfile   Doctor              One-to-zero-or-one
  Patient        Appointments        One-to-many
  Doctor         Appointments        One-to-many
  Appointment    Consultation        One-to-zero-or-one
  Consultation   VitalSigns          One-to-zero-or-one
  Consultation   Prescriptions       One-to-many
  Prescription   PrescriptionItems   One-to-many
  Medicine       PrescriptionItems   One-to-many
  Medicine       MedicineBatches     One-to-many
  Prescription   Dispensing          One-to-many
  LabOrder       LabOrderItems       One-to-many
  LabOrderItem   LabResult           One-to-zero-or-one
  Patient        Invoices            One-to-many
  Invoice        InvoiceItems        One-to-many
  Invoice        Payments            One-to-many
  Payment        Refunds             One-to-many
  Role           Permissions         Many-to-many

Explicitly configure relationships in EF Core rather than relying
entirely on conventions.

------------------------------------------------------------------------

# 5. EF Core Code First Implementation Plan

This is a major learning objective in moving from the previous
Dapper/database-first Student Management System to EF Core Code First.

## 5.1 Backend technology choices

  Technology                     Purpose
  ------------------------------ -------------------------------
  .NET 10 LTS                    Backend runtime
  ASP.NET Core Web API           REST API
  EF Core 10                     ORM
  SQL Server                     Database
  FluentValidation               Request validation
  Manual mapping or AutoMapper   DTO mapping
  ASP.NET Core Identity          Authentication infrastructure
  JWT Bearer                     API authentication
  Serilog                        Structured logging
  Swagger / OpenAPI              API documentation
  xUnit                          Unit and integration tests

Use .NET 10 LTS and compatible EF Core 10 packages.

## 5.2 Clean Architecture folder structure

``` text
ClinicManagement/
│
├── ClinicManagement.sln
│
├── src/
│   ├── ClinicManagement.Domain/
│   │   ├── Entities/
│   │   ├── Enums/
│   │   ├── Common/
│   │   └── Exceptions/
│   │
│   ├── ClinicManagement.Application/
│   │   ├── Interfaces/
│   │   ├── DTOs/
│   │   ├── Features/
│   │   │   ├── Patients/
│   │   │   │   ├── Commands/
│   │   │   │   ├── Queries/
│   │   │   │   └── Validators/
│   │   │   ├── Appointments/
│   │   │   ├── Consultations/
│   │   │   ├── Pharmacy/
│   │   │   ├── Laboratory/
│   │   │   └── Billing/
│   │   └── Behaviors/
│   │
│   ├── ClinicManagement.Infrastructure/
│   │   ├── Persistence/
│   │   │   ├── ApplicationDbContext.cs
│   │   │   ├── Configurations/
│   │   │   ├── Migrations/
│   │   │   └── Seed/
│   │   ├── Repositories/
│   │   ├── Services/
│   │   └── Identity/
│   │
│   └── ClinicManagement.API/
│       ├── Controllers/
│       ├── Middleware/
│       ├── Extensions/
│       ├── Filters/
│       ├── Program.cs
│       └── appsettings.json
│
├── tests/
│   ├── ClinicManagement.UnitTests/
│   └── ClinicManagement.IntegrationTests/
│
└── frontend/
    └── clinic-frontend/
```

### Dependency direction

``` text
API
 |
 v
Application --------> Domain
 |
 v
Infrastructure -----> Application
 |
 v
Domain
```

The key principle is that Domain should not depend on EF Core, SQL
Server or ASP.NET Core. Application defines interfaces; Infrastructure
implements them.

## 5.3 Example: Code First entity

``` csharp
namespace ClinicManagement.Domain.Entities;

public class Patient
{
    public int PatientId { get; set; }

    public string PatientNumber { get; set; } = string.Empty;

    public string FirstName { get; set; } = string.Empty;

    public string LastName { get; set; } = string.Empty;

    public DateOnly? DateOfBirth { get; set; }

    public string Gender { get; set; } = string.Empty;

    public string? BloodGroup { get; set; }

    public string Phone { get; set; } = string.Empty;

    public string? Email { get; set; }

    public string? Address { get; set; }

    public DateTime RegistrationDate { get; set; }

    public bool IsActive { get; set; } = true;

    public DateTime CreatedAt { get; set; }

    public DateTime? UpdatedAt { get; set; }

    public byte[] RowVersion { get; set; } = [];

    // Navigation properties

    public ICollection<Appointment> Appointments
        { get; set; } = new List<Appointment>();

    public ICollection<PatientAllergy> Allergies
        { get; set; } = new List<PatientAllergy>();
}
```

## 5.4 Fluent API configuration

Keep database configuration separate from the entity.

``` csharp
using ClinicManagement.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace ClinicManagement.Infrastructure.Persistence.Configurations;

public class PatientConfiguration
    : IEntityTypeConfiguration<Patient>
{
    public void Configure(EntityTypeBuilder<Patient> builder)
    {
        builder.ToTable("Patients");

        builder.HasKey(p => p.PatientId);

        builder.Property(p => p.PatientNumber)
            .HasMaxLength(30)
            .IsRequired();

        builder.HasIndex(p => p.PatientNumber)
            .IsUnique();

        builder.Property(p => p.FirstName)
            .HasMaxLength(80)
            .IsRequired();

        builder.Property(p => p.LastName)
            .HasMaxLength(80)
            .IsRequired();

        builder.Property(p => p.Phone)
            .HasMaxLength(20)
            .IsRequired();

        builder.Property(p => p.Email)
            .HasMaxLength(150);

        builder.Property(p => p.Address)
            .HasMaxLength(300);

        builder.Property(p => p.RowVersion)
            .IsRowVersion();

        builder.HasMany(p => p.Appointments)
            .WithOne(a => a.Patient)
            .HasForeignKey(a => a.PatientId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

## 5.5 ApplicationDbContext

``` csharp
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(
        DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }

    public DbSet<Patient> Patients => Set<Patient>();

    public DbSet<Doctor> Doctors => Set<Doctor>();

    public DbSet<Appointment> Appointments => Set<Appointment>();

    public DbSet<Consultation> Consultations => Set<Consultation>();

    public DbSet<Invoice> Invoices => Set<Invoice>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        modelBuilder.ApplyConfigurationsFromAssembly(
            typeof(ApplicationDbContext).Assembly);
    }
}
```

For the Identity-based implementation, derive the context from the
appropriate `IdentityDbContext<AppUser, AppRole, int>` type instead of
plain `DbContext`, and retain the same configuration-discovery approach.

## 5.6 Migrations workflow

``` bash
# Create the solution and projects first
dotnet new sln -n ClinicManagement

# Create the initial migration
dotnet ef migrations add InitialCreate \
  --project src/ClinicManagement.Infrastructure \
  --startup-project src/ClinicManagement.API

# Apply migration to SQL Server
dotnet ef database update \
  --project src/ClinicManagement.Infrastructure \
  --startup-project src/ClinicManagement.API

# Generate SQL script for inspection
dotnet ef migrations script \
  --project src/ClinicManagement.Infrastructure \
  --startup-project src/ClinicManagement.API
```

For subsequent changes:

1.  Modify the entity or configuration.
2.  Generate a new migration.
3.  Inspect the generated migration.
4.  Review the SQL.
5.  Apply the migration.
6.  Verify the database in SSMS.

Do not casually edit an already-applied migration. Create a new
migration for subsequent schema changes.

## 5.7 EF Core features to demonstrate

  Feature                 Where it will be used
  ----------------------- -----------------------------------------
  Include / ThenInclude   Patient details with appointments
  Projection              Dashboard summaries
  AsNoTracking            Read-only reports
  Pagination              Patient and appointment lists
  Transactions            Invoice payment and pharmacy dispensing
  Concurrency tokens      Appointments, stock and invoices
  Global query filters    Soft-deleted records
  Value conversions       Enum storage
  Interceptors            Audit timestamps
  Compiled queries        Only if profiling justifies them
  Raw SQL                 Selected complex reports when justified

Learning rule: use LINQ and EF Core first, inspect the generated SQL,
and introduce raw SQL only when there is a specific reason.

------------------------------------------------------------------------

# 6. API Endpoint Specification

Base URL: `/api/v1`

All endpoints should use DTOs rather than returning EF Core entities
directly.

## 6.1 Authentication

  Method   Endpoint                  Description
  -------- ------------------------- ----------------------
  POST     `/auth/login`             Login
  POST     `/auth/refresh`           Refresh access token
  POST     `/auth/logout`            Revoke refresh token
  GET      `/auth/me`                Current user
  POST     `/auth/change-password`   Change password

## 6.2 Dashboard

  ---------------------------------------------------------------------------------
  Method                  Endpoint                          Description
  ----------------------- --------------------------------- -----------------------
  GET                     `/dashboard/summary`              Main dashboard metrics

  GET                     `/dashboard/appointments`         Today's appointments

  GET                     `/dashboard/revenue`              Revenue summary

  GET                     `/dashboard/patient-statistics`   Patient registration
                                                            statistics

  GET                     `/dashboard/lab-statistics`       Laboratory statistics
  ---------------------------------------------------------------------------------

## 6.3 Patients

  Method   Endpoint                                 Description
  -------- ---------------------------------------- ---------------------
  GET      `/patients`                              List patients
  GET      `/patients/{id}`                         Patient details
  POST     `/patients`                              Register patient
  PUT      `/patients/{id}`                         Update patient
  PATCH    `/patients/{id}/status`                  Activate/deactivate
  GET      `/patients/{id}/appointments`            Appointment history
  GET      `/patients/{id}/medical-history`         Medical history
  GET      `/patients/{id}/invoices`                Invoice history
  POST     `/patients/{id}/allergies`               Add allergy
  GET      `/patients/{id}/allergies`               List allergies
  DELETE   `/patients/{id}/allergies/{allergyId}`   Archive allergy

Patient listing should support `page`, `pageSize`, `search`, `sortBy`
and `sortOrder`.

## 6.4 Departments and doctors

  Method   Endpoint                                 Description
  -------- ---------------------------------------- -------------------
  GET      `/departments`                           List departments
  POST     `/departments`                           Create department
  PUT      `/departments/{id}`                      Update department
  GET      `/doctors`                               List doctors
  GET      `/doctors/{id}`                          Doctor details
  POST     `/doctors`                               Register doctor
  PUT      `/doctors/{id}`                          Update doctor
  GET      `/doctors/{id}/schedules`                Get schedules
  POST     `/doctors/{id}/schedules`                Add schedule
  PUT      `/doctors/{id}/schedules/{scheduleId}`   Update schedule

## 6.5 Appointments

  Method   Endpoint                            Description
  -------- ----------------------------------- ------------------------
  GET      `/appointments`                     Appointment list
  GET      `/appointments/{id}`                Appointment details
  POST     `/appointments`                     Book appointment
  PUT      `/appointments/{id}`                Reschedule appointment
  PATCH    `/appointments/{id}/check-in`       Patient check-in
  PATCH    `/appointments/{id}/cancel`         Cancel appointment
  PATCH    `/appointments/{id}/complete`       Complete appointment
  GET      `/appointments/available-slots`     Get available slots
  GET      `/appointments/doctor/{doctorId}`   Doctor's appointments

## 6.6 Consultations

  --------------------------------------------------------------------------------------
  Method                  Endpoint                               Description
  ----------------------- -------------------------------------- -----------------------
  POST                    `/consultations`                       Start consultation

  GET                     `/consultations/{id}`                  Consultation details

  PUT                     `/consultations/{id}`                  Update consultation

  POST                    `/consultations/{id}/vitals`           Record vital signs

  POST                    `/consultations/{id}/diagnoses`        Add diagnoses

  GET                     `/consultations/patient/{patientId}`   Patient consultation
                                                                 history

  PATCH                   `/consultations/{id}/complete`         Complete consultation
  --------------------------------------------------------------------------------------

## 6.7 Prescriptions and pharmacy

  Method   Endpoint                               Description
  -------- -------------------------------------- -----------------------
  POST     `/prescriptions`                       Create prescription
  GET      `/prescriptions/{id}`                  Prescription details
  GET      `/prescriptions/patient/{patientId}`   Patient prescriptions
  POST     `/pharmacy/dispensings`                Dispense prescription
  GET      `/pharmacy/dispensings/{id}`           Dispensing details
  GET      `/pharmacy/medicines`                  Medicine catalog
  POST     `/pharmacy/medicines`                  Add medicine
  PUT      `/pharmacy/medicines/{id}`             Update medicine
  POST     `/pharmacy/batches`                    Add stock batch
  GET      `/pharmacy/stock`                      Current stock
  GET      `/pharmacy/low-stock`                  Low-stock alerts
  GET      `/pharmacy/expiring-stock`             Expiring batches

## 6.8 Laboratory

  ------------------------------------------------------------------------------------------
  Method                  Endpoint                                   Description
  ----------------------- ------------------------------------------ -----------------------
  GET                     `/laboratory/tests`                        List tests

  POST                    `/laboratory/tests`                        Add test

  PUT                     `/laboratory/tests/{id}`                   Update test

  POST                    `/laboratory/orders`                       Create lab order

  GET                     `/laboratory/orders`                       List lab orders

  GET                     `/laboratory/orders/{id}`                  Order details

  PATCH                   `/laboratory/orders/{id}/collect-sample`   Mark sample collected

  POST                    `/laboratory/order-items/{id}/results`     Enter results

  PATCH                   `/laboratory/results/{id}/verify`          Verify results

  GET                     `/laboratory/orders/{id}/report`           Generate report
  ------------------------------------------------------------------------------------------

## 6.9 Billing

  Method   Endpoint                            Description
  -------- ----------------------------------- ------------------
  GET      `/billing/services`                 List services
  POST     `/billing/services`                 Create service
  POST     `/billing/invoices`                 Create invoice
  GET      `/billing/invoices`                 List invoices
  GET      `/billing/invoices/{id}`            Invoice details
  PATCH    `/billing/invoices/{id}/issue`      Issue invoice
  POST     `/billing/invoices/{id}/payments`   Record payment
  GET      `/billing/invoices/{id}/payments`   Payment history
  POST     `/billing/payments/{id}/refunds`    Record refund
  GET      `/billing/invoices/{id}/pdf`        Download invoice

## 6.10 Administration and reports

  Method   Endpoint                    Description
  -------- --------------------------- --------------------
  GET      `/admin/users`              List users
  POST     `/admin/users`              Create user
  PUT      `/admin/users/{id}`         Update user
  PUT      `/admin/users/{id}/roles`   Assign roles
  GET      `/admin/roles`              List roles
  GET      `/admin/permissions`        List permissions
  GET      `/admin/audit-logs`         Audit history
  GET      `/reports/revenue`          Revenue report
  GET      `/reports/appointments`     Appointment report
  GET      `/reports/patients`         Patient report
  GET      `/reports/pharmacy`         Pharmacy report
  GET      `/reports/laboratory`       Laboratory report

## 6.11 API response conventions

Successful response:

``` json
{
  "success": true,
  "message": "Patient registered successfully",
  "data": {
    "patientId": 101,
    "patientNumber": "PAT-2026-00101",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

Paginated response:

``` json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "pageSize": 10,
    "totalRecords": 120,
    "totalPages": 12
  }
}
```

Errors should follow a consistent format, preferably ASP.NET Core
`ProblemDetails` with validation details where appropriate.

All timestamps should use ISO 8601. The API should expose UTC timestamps
and the frontend should display them in the hospital's configured
timezone.

------------------------------------------------------------------------

# 7. Frontend Architecture -- React + TypeScript

The frontend should look like a modern SaaS healthcare application
rather than a traditional HTML admin panel.

## 7.1 Frontend technology choices

  Technology        Purpose
  ----------------- -------------------------------
  React             UI framework
  TypeScript        Type safety
  Vite              Development and build tooling
  React Router      Routing
  TanStack Query    Server-state management
  Axios             API communication
  React Hook Form   Form management
  Zod               Form validation
  Tailwind CSS      Styling
  shadcn/ui         Reusable UI components
  Recharts          Charts and graphs
  Lucide React      Icons
  date-fns          Date manipulation

## 7.2 Design direction

Use a modern, clean healthcare dashboard style:

-   Primary color: muted healthcare blue.
-   Background: light grey or off-white.
-   Cards: white with subtle borders.
-   Typography: Inter.
-   Status colors: green, amber, red and blue.
-   Rounded corners: 8--12px.
-   Sidebar navigation with collapsible sections.
-   Responsive layouts for desktop, tablet and mobile.

## 7.3 Application layout

``` text
┌──────────────────────────────────────────────────────────────┐
│ LOGO         Search patients...       Notifications   Profile│
├──────────────┬───────────────────────────────────────────────┤
│              │                                               │
│ Dashboard    │                 Page Content                  │
│              │                                               │
│ Patients     │                                               │
│ Appointments │                                               │
│ Doctors      │                                               │
│ Departments  │                                               │
│              │                                               │
│ Consultation │                                               │
│ Laboratory   │                                               │
│ Pharmacy     │                                               │
│ Billing      │                                               │
│ Reports      │                                               │
│              │                                               │
│ Settings     │                                               │
│              │                                               │
└──────────────┴───────────────────────────────────────────────┘
```

Sidebar items should be filtered based on user permissions. Hiding a
menu item is not security; the backend must enforce authorization.

## 7.4 Complete frontend page map

  Module           Page                     Route
  ---------------- ------------------------ ----------------------------------
  Authentication   Login                    `/login`
  Authentication   Forgot password          `/forgot-password`
  Dashboard        Overview                 `/dashboard`
  Patients         Patient list             `/patients`
  Patients         Register patient         `/patients/new`
  Patients         Patient details          `/patients/:id`
  Patients         Edit patient             `/patients/:id/edit`
  Patients         Medical history          `/patients/:id/history`
  Appointments     Appointment list         `/appointments`
  Appointments     Calendar                 `/appointments/calendar`
  Appointments     Book appointment         `/appointments/new`
  Doctors          Doctor list              `/doctors`
  Doctors          Doctor profile           `/doctors/:id`
  Doctors          Doctor schedule          `/doctors/:id/schedule`
  Departments      Department list          `/departments`
  Consultation     Consultation workspace   `/consultations/:id`
  Consultation     Consultation history     `/consultations/history`
  Prescriptions    Prescription list        `/prescriptions`
  Prescriptions    Prescription details     `/prescriptions/:id`
  Laboratory       Test catalog             `/laboratory/tests`
  Laboratory       Lab orders               `/laboratory/orders`
  Laboratory       Result entry             `/laboratory/orders/:id/results`
  Pharmacy         Medicine catalog         `/pharmacy/medicines`
  Pharmacy         Inventory                `/pharmacy/inventory`
  Pharmacy         Dispensing               `/pharmacy/dispensing`
  Billing          Invoice list             `/billing/invoices`
  Billing          Invoice details          `/billing/invoices/:id`
  Billing          Create invoice           `/billing/invoices/new`
  Billing          Payments                 `/billing/payments`
  Reports          Reports dashboard        `/reports`
  Administration   Users                    `/admin/users`
  Administration   Roles and permissions    `/admin/roles`
  Administration   Audit logs               `/admin/audit-logs`
  Settings         System settings          `/settings`

## 7.5 Patient details page

This is one of the most frequently used pages.

**Patient header** - Patient number. - Full name. - Age, calculated from
date of birth. - Gender. - Phone number. - Blood group. - Status.

**Tabs** 1. Overview 2. Appointments 3. Medical history 4. Diagnoses 5.
Prescriptions 6. Laboratory results 7. Invoices 8. Activity history

This page will require multiple API calls. TanStack Query can manage
loading, caching and invalidation.

## 7.6 React folder structure

``` text
src/
│
├── api/
│   ├── axiosInstance.ts
│   ├── authApi.ts
│   └── endpoints.ts
│
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx
│
├── components/
│   ├── ui/
│   ├── common/
│   ├── tables/
│   ├── forms/
│   └── layout/
│
├── features/
│   ├── auth/
│   ├── dashboard/
│   ├── patients/
│   ├── appointments/
│   ├── doctors/
│   ├── consultations/
│   ├── prescriptions/
│   ├── laboratory/
│   ├── pharmacy/
│   ├── billing/
│   ├── reports/
│   └── administration/
│
├── hooks/
├── layouts/
├── routes/
├── types/
├── utils/
├── styles/
└── main.tsx
```

Each feature should contain its own components, API functions, types,
hooks and validation schemas.

Example:

``` text
features/patients/
    components/
        PatientTable.tsx
        PatientForm.tsx
        PatientHeader.tsx
        PatientTabs.tsx

    hooks/
        usePatients.ts
        usePatient.ts

    api/
        patientApi.ts

    schemas/
        patientSchema.ts

    types/
        patient.types.ts

    pages/
        PatientListPage.tsx
        PatientCreatePage.tsx
        PatientDetailsPage.tsx
```

------------------------------------------------------------------------

# 8. Important Business Workflows

This is what separates a proper hospital management application from a
collection of CRUD pages.

## Workflow 1 -- Patient registration

``` mermaid
flowchart TD
    A[Receptionist opens registration] --> B[Enter patient details]
    B --> C{Validate information}
    C -->|Invalid| D[Show validation errors]
    D --> B
    C -->|Valid| E[Generate patient number]
    E --> F[Save patient using EF Core]
    F --> G[Return patient details]
    G --> H[Open patient profile]
```

Rules:

-   Patient number must be unique.
-   Mandatory fields must be validated.
-   Date of birth cannot be in the future.
-   Duplicate patient warnings should use phone number and identifying
    information.
-   Duplicate detection should not automatically merge records.
-   Registration should record who created it.

## Workflow 2 -- Appointment booking

``` mermaid
flowchart TD
    A[Select patient] --> B[Select department]
    B --> C[Select doctor]
    C --> D[Select appointment date]
    D --> E[Fetch available slots]
    E --> F{Slot available?}
    F -->|No| G[Choose another slot]
    G --> D
    F -->|Yes| H[Confirm appointment]
    H --> I[Revalidate slot inside transaction]
    I --> J{Still available?}
    J -->|No| G
    J -->|Yes| K[Save appointment]
    K --> L[Generate appointment number]
```

Rules:

-   Doctor must be active.
-   Doctor must belong to the selected department.
-   Appointment must fall within the doctor's working schedule.
-   Appointment must not overlap another active appointment.
-   Appointment end time must be later than start time.
-   Cancelled appointments should release the slot.
-   A completed appointment cannot be cancelled through the normal
    cancellation endpoint.

## Workflow 3 -- Consultation

``` text
Patient checks in
       |
       v
Doctor opens appointment
       |
       v
Start consultation
       |
       v
Record vital signs
       |
       v
Record symptoms and examination
       |
       v
Add diagnosis
       |
       v
Create prescription / lab orders
       |
       v
Save consultation
       |
       v
Complete consultation
```

Rules:

-   Only authorized doctors can create clinical records.
-   The doctor must be assigned to the appointment or have an explicit
    override permission.
-   Consultation should only be started for an eligible appointment.
-   A completed consultation cannot be casually overwritten.
-   Corrections to signed clinical records should create an auditable
    amendment.
-   Prescriptions and lab orders must reference the correct
    consultation.

## Workflow 4 -- Laboratory processing

``` text
Doctor creates lab order
       |
       v
Lab receives order
       |
       v
Sample collected
       |
       v
Technician enters results
       |
       v
Authorized reviewer verifies results
       |
       v
Result marked final
       |
       v
Doctor can review results
```

Rules:

-   Only ordered tests can receive results.
-   Results cannot be verified without being submitted.
-   A technician cannot verify their own results unless a specifically
    approved policy allows it.
-   Changes after verification must be recorded.
-   Final reports should show the verifier and verification timestamp.

## Workflow 5 -- Prescription and pharmacy dispensing

``` text
Doctor creates prescription
       |
       v
Prescription sent to pharmacy
       |
       v
Pharmacist checks availability
       |
       v
Select medicine batch
       |
       v
Validate expiry and quantity
       |
       v
Record dispensing transaction
       |
       v
Reduce stock
       |
       v
Update prescription status
```

Rules:

-   Expired batches cannot be dispensed.
-   Available quantity cannot become negative.
-   Partial dispensing must be supported.
-   Dispensing should follow FEFO (First Expired, First Out) where
    practical.
-   Stock updates and dispensing records must be committed in the same
    transaction.
-   Reversals must be recorded as stock movements, not silent quantity
    edits.

## Workflow 6 -- Billing and payments

``` text
Create invoice
      |
      v
Add service items
      |
      v
Calculate subtotal, discounts and taxes
      |
      v
Issue invoice
      |
      v
Record payment
      |
      v
Recalculate outstanding balance
      |
      v
Update invoice status
      |
      v
Generate printable invoice
```

Rules:

-   Invoice totals must be calculated by the backend.
-   Never trust frontend-calculated amounts.
-   Payment amount must be positive.
-   Payments cannot exceed the outstanding amount, except through an
    explicitly designed overpayment policy.
-   Partial payments must be supported.
-   Refunds must not exceed the remaining refundable payment amount.
-   Issued invoices must not be physically deleted.

For the initial project, use NPR as the default currency, with a
configurable hospital setting.

------------------------------------------------------------------------

# 9. Security and Non-Functional Requirements

Because this system handles medical and financial information, security
is a core requirement.

## 9.1 Security requirements

  -----------------------------------------------------------------------
  Area                                Requirement
  ----------------------------------- -----------------------------------
  Authentication                      JWT access tokens and refresh-token
                                      rotation

  Passwords                           ASP.NET Core Identity password
                                      hashing or equivalent secure
                                      password hashing

  Authorization                       Role-based and permission-based
                                      access

  API protection                      Validate authentication and
                                      authorization on every protected
                                      endpoint

  Input validation                    Server-side validation for every
                                      write operation

  SQL security                        EF Core parameterized queries; no
                                      unsafe SQL concatenation

  Data transport                      HTTPS

  Audit                               Record sensitive operations

  Secrets                             Keep credentials outside source
                                      control

  Refresh tokens                      Hash, rotate and revoke

  Login security                      Rate limiting and account lockout

  CORS                                Explicitly allow the frontend
                                      origin
  -----------------------------------------------------------------------

Use ASP.NET Core Identity rather than manually implementing password
hashing, account lockout and password-reset mechanisms. Custom
application tables can be adjusted to use Identity's user model.

For the React application, prefer an architecture where refresh tokens
are stored in secure, HttpOnly, SameSite cookies. Protect cookie-based
refresh endpoints against CSRF. Keep short-lived access tokens in memory
where possible.

## 9.2 Medical information protection

-   Receptionists should not automatically have access to detailed
    clinical notes.
-   Pharmacists should only see the prescription information needed for
    dispensing.
-   Lab technicians should only access the lab work they are authorized
    to process.
-   Financial staff should not have unrestricted access to medical
    histories.
-   Sensitive records should have audit trails.
-   Patient records should not be permanently deleted through ordinary
    application workflows.
-   Avoid displaying sensitive patient information in notifications and
    application logs.

This project is a learning implementation, not a certified clinical
system. Real-world deployment requires jurisdiction-specific privacy,
health-data, security and clinical governance reviews.

## 9.3 Non-functional requirements

  -----------------------------------------------------------------------
  Requirement                         Target
  ----------------------------------- -----------------------------------
  Performance                         Normal API reads should generally
                                      complete within 500 ms under
                                      development/test loads

  Scalability                         Support a small-to-medium clinic
                                      workload

  Reliability                         Database transactions for critical
                                      operations

  Maintainability                     Clean Architecture and modular
                                      features

  Usability                           Responsive desktop and tablet
                                      interface

  Availability                        Graceful handling of API and
                                      database failures

  Security                            Authentication, authorization and
                                      audit trails

  Data integrity                      PK/FK, constraints and
                                      transactional writes

  Backup                              Scheduled database backups

  Observability                       Structured logs and health checks
  -----------------------------------------------------------------------

Performance numbers are development targets, not guarantees. Measure
them under representative test data.

------------------------------------------------------------------------

# 10. Testing Strategy

Testing should be taken seriously. The goal is not 100% code coverage;
it is confidence that critical operations work correctly.

## 10.1 Backend testing

  -----------------------------------------------------------------------
  Test type               Tool                    What to test
  ----------------------- ----------------------- -----------------------
  Unit tests              xUnit                   Business logic and
                                                  calculations

  Validator tests         xUnit                   DTO validation

  Integration tests       WebApplicationFactory   API behavior

  Database tests          SQL Server test         EF mappings,
                          database                constraints and
                                                  transactions

  Authorization tests     Integration tests       Permissions and access
                                                  restrictions
  -----------------------------------------------------------------------

Important scenarios:

### Patient

-   Register valid patient.
-   Reject missing mandatory information.
-   Reject future date of birth.
-   Detect possible duplicate patient.

### Appointments

-   Reject overlapping appointments.
-   Allow cancelled slots to be reused.
-   Reject booking outside working hours.
-   Handle two concurrent booking requests.

### Pharmacy

-   Reject expired batch.
-   Reject insufficient stock.
-   Allow partial dispensing.
-   Ensure failed dispensing does not change stock.

### Billing

-   Calculate invoice totals correctly.
-   Handle partial payments.
-   Reject excessive payments.
-   Reject refunds beyond the refundable amount.

### Laboratory

-   Reject result verification before submission.
-   Prevent unauthorized result verification.
-   Record result amendments.

## 10.2 Frontend testing

Use Vitest and React Testing Library.

Test: - Login validation. - Patient registration form. - Appointment
booking. - Protected routes. - Role-based navigation. - API error
handling. - Loading states. - Empty states. - Pagination and filtering.

## 10.3 Manual testing

Use Swagger UI or an API client such as Postman for API testing.

Complete an entire patient journey:

1.  Register a patient.
2.  Book an appointment.
3.  Check in the patient.
4.  Conduct a consultation.
5.  Create a prescription.
6.  Order laboratory tests.
7.  Enter and verify results.
8.  Generate an invoice.
9.  Record payment.
10. Verify the complete patient history.

If this journey works correctly, the major modules are connected.

------------------------------------------------------------------------

# 11. Development Roadmap

A reasonable initial plan is 12 weeks, assuming consistent part-time
development alongside work. This is a planning estimate, not a deadline.

  -------------------------------------------------------------------------
  Week                    Focus                   Deliverables
  ----------------------- ----------------------- -------------------------
  1                       Requirements and        Finalize requirements, ER
                          architecture            diagrams, solution
                                                  structure, Git
                                                  repository, SQL Server
                                                  connection and initial
                                                  entities

  2                       EF Core and             DbContext, Fluent API
                          authentication          configurations, initial
                                                  Code First migration,
                                                  seed roles/permissions,
                                                  login, refresh tokens and
                                                  authorization policies

  3                       Hospital administration Departments CRUD, staff
                                                  CRUD, doctor CRUD, doctor
                                                  schedules and user
                                                  management

  4                       Patient management      Registration, listing,
                                                  search/filtering, patient
                                                  profile, allergies,
                                                  conditions and patient
                                                  history

  5                       Appointment management  Booking, available slots,
                                                  doctor calendars,
                                                  rescheduling,
                                                  cancellation, check-in
                                                  and concurrency handling

  6                       Consultation            Consultation workspace,
                                                  vital signs, diagnoses,
                                                  medical notes, follow-ups
                                                  and consultation history

  7                       Prescription and        Medicine catalog,
                          pharmacy                batches, stock
                                                  management,
                                                  prescriptions,
                                                  dispensing, low-stock and
                                                  expiry alerts

  8                       Laboratory              Test catalog, lab orders,
                                                  sample collection, result
                                                  entry, verification and
                                                  printable reports

  9                       Billing                 Service catalog,
                                                  invoices, invoice items,
                                                  payments, refunds and
                                                  printable invoices

  10                      Frontend completion     Dashboard, reports,
                                                  navigation/permissions,
                                                  UI polish, responsive
                                                  layouts and error/loading
                                                  states

  11                      Testing and hardening   Unit tests, integration
                                                  tests, security tests,
                                                  workflow testing, bug
                                                  fixes and audit logging

  12                      Deployment              Docker configuration,
                                                  production settings,
                                                  backup strategy, CI/CD
                                                  pipeline, documentation
                                                  and demo preparation
  -------------------------------------------------------------------------

------------------------------------------------------------------------

# 12. Git and Development Workflow

Use a feature-oriented branching workflow similar to the Azure DevOps
workflow used at work.

``` text
main
  |
  ├── feature/authentication
  ├── feature/patient-management
  ├── feature/doctor-management
  ├── feature/appointments
  ├── feature/consultations
  ├── feature/pharmacy
  ├── feature/laboratory
  └── feature/billing
```

Example commit history:

``` text
feat: add patient entity
feat: configure patient EF mapping
feat: add patient registration endpoint
test: add patient registration tests
feat: add patient listing API
feat: add patient search and pagination
feat: implement patient registration form
fix: handle duplicate patient numbers
```

For every feature:

1.  Create a branch.
2.  Implement the backend.
3.  Add tests.
4.  Test the API.
5.  Implement the frontend.
6.  Test the complete workflow.
7.  Commit and merge.

Do not wait until the end to test everything.

------------------------------------------------------------------------

# 13. Additional Implementation Decisions

## A. Use ASP.NET Core Identity for authentication

Use ASP.NET Core Identity with a custom `AppUser` class extending
`IdentityUser<int>`.

The standard Identity schema provides user, role, user-role and
role-claim infrastructure. Extend it with staff information and
application-specific permissions.

This is preferable to reinventing password hashing, lockout and
password-reset mechanisms.

## B. Add an inventory transaction ledger

Add the following table to the original 35-table schema.

### 36. StockTransactions

  Column               SQL type        Constraints
  -------------------- --------------- --------------------------
  StockTransactionId   bigint          PK, Identity
  BatchId              int             FK → MedicineBatches, NN
  TransactionType      nvarchar(30)    NN
  Quantity             decimal(12,2)   NN
  ReferenceType        nvarchar(50)    Nullable
  ReferenceId          int             Nullable
  Notes                nvarchar(500)   Nullable
  PerformedBy          int             FK → AppUsers, NN
  CreatedAt            datetime2       NN

Transaction types: - StockReceived - Dispensed - Adjustment - Return -
Reversal - Expired

This provides an auditable history of every inventory change.

`MedicineBatches.QuantityAvailable` becomes the current stock balance,
while `StockTransactions` records how that balance changed. Both must be
updated atomically.

## C. Avoid unnecessary stored procedures

Since this project is about learning EF Core, use LINQ for normal CRUD
and business operations.

Use stored procedures or raw SQL selectively for: - Complex reports. -
Performance-sensitive aggregations. - Specialized database operations.

Do not force stored procedures into every module simply because they
were used in the previous Dapper project.

## D. Keep clinical and financial records immutable where appropriate

A completed consultation, verified lab result or issued invoice should
not be casually overwritten.

Use amendment, reversal and cancellation workflows with appropriate
permissions and audit records.

------------------------------------------------------------------------

# 14. Definition of Done

Use this checklist to determine when the project is complete.

## Backend

-   [ ] Clean Architecture solution established.
-   [ ] EF Core Code First database created.
-   [ ] All core entities and relationships configured.
-   [ ] Authentication and authorization working.
-   [ ] All core REST APIs implemented.
-   [ ] Validation and global exception handling.
-   [ ] Critical business transactions implemented.
-   [ ] Unit and integration tests.

## Frontend

-   [ ] Modern responsive dashboard.
-   [ ] Authentication and protected routes.
-   [ ] Patient management.
-   [ ] Doctor and appointment management.
-   [ ] Consultation and medical history.
-   [ ] Prescription and pharmacy screens.
-   [ ] Laboratory workflows.
-   [ ] Billing and reports.
-   [ ] Loading, error and empty states.

## Engineering

-   [ ] Git branches and meaningful commits.
-   [ ] API documentation.
-   [ ] Audit logging.
-   [ ] Concurrency handling.
-   [ ] Database backup and restore tested.
-   [ ] Docker setup.
-   [ ] CI/CD pipeline.
-   [ ] Project README and architecture documentation.

## End-to-end

-   [ ] Complete patient journey works.
-   [ ] Concurrent appointment booking tested.
-   [ ] Partial dispensing tested.
-   [ ] Partial payment and refund tested.
-   [ ] Role restrictions tested.
-   [ ] No critical bugs in core workflows.

------------------------------------------------------------------------

# 15. First Development Milestone

Although the final application has 36 tables, do not create all 36
entities and controllers on day one.

Build incrementally, ensuring each module works before moving forward.

## Milestone 1 -- Project foundation, database and authentication

### Backend

-   Create the .NET solution.
-   Set up four Clean Architecture projects.
-   Configure SQL Server.
-   Configure EF Core.
-   Set up ASP.NET Core Identity.
-   Create the initial migrations.
-   Configure Swagger.
-   Implement login and refresh tokens.
-   Seed initial roles and permissions.

### Frontend

-   Create React + TypeScript using Vite.
-   Install Tailwind and shadcn/ui.
-   Configure React Router.
-   Create the main dashboard layout.
-   Create the login page.
-   Configure Axios.
-   Implement protected routes.

### Initial database scope

-   AppUsers / Identity tables.
-   Roles and permissions.
-   Departments.
-   StaffProfiles.
-   Doctors.

### Milestone 1 acceptance criteria

1.  The backend runs successfully.
2.  EF Core creates the SQL Server database.
3.  Initial roles are seeded.
4.  An administrator can log in.
5.  An authenticated request can access a protected API.
6.  An unauthorized request receives HTTP 401.
7.  A user without permission receives HTTP 403.
8.  The React frontend can authenticate and display the dashboard.

------------------------------------------------------------------------

# Final Development Principles

Follow these three rules throughout the project:

1.  **Understand before implementing.** Understand the architecture, EF
    Core mappings, relationships and business logic as each module is
    built.
2.  **Build incrementally.** Work on one feature at a time rather than
    generating the entire application at once.
3.  **Write production-minded code.** Use DTOs, validation, error
    handling, transactions, tests and proper Git commits from the
    beginning.

The goal is not to finish 36 tables as quickly as possible. It is to
understand how a real application is designed, developed, tested and
maintained.

**Next step:** Begin Milestone 1 by setting up the solution and database
foundation: project structure, NuGet packages, project references, EF
Core configuration and the first migration.

---

# 16. Architecture Decision: Modular Monolith First, Microservices Later

## 16.1 Architecture recommendation

The initial implementation will use a **Modular Monolith with Clean Architecture**. The backend will be deployed as one application, but its business capabilities will be divided into well-defined modules. Each module owns its business rules, application use cases, persistence logic, and public contracts.

This is the recommended starting point because it provides clear boundaries without requiring distributed infrastructure. It also keeps local development, debugging, testing, deployment, and database transactions manageable. Microservices should be considered later only when there is a genuine need for independent deployment, scaling, operational isolation, or team ownership.

**Architecture decision:** Build a well-structured modular monolith first. Treat microservice extraction as a possible future evolution, not a mandatory first milestone.

## 16.2 Modular monolith vs. microservices

| Concern | Modular monolith | Microservices |
|---|---|---|
| Deployment | One backend deployment | Multiple independently deployed services |
| Runtime | Usually one application process | Multiple service processes |
| Database | Can use one database with module-owned schemas/tables | Each service owns its data |
| Communication | In-process interfaces and events | HTTP/gRPC and asynchronous messaging |
| Transactions | Local transactions are practical | Distributed workflows require eventual consistency or coordination |
| Scaling | Scale the application as a whole | Scale individual services |
| Operations | Lower operational overhead | More deployment, monitoring, networking, and resilience work |
| Best fit | Initial version and moderate team size | Independent scaling, deployment, ownership, or availability needs |

## 16.3 Business module boundaries

Organize the system around business capabilities rather than only technical layers.

| Module | Responsibilities | Main data owned |
|---|---|---|
| Identity & Access | Users, roles, permissions, authentication policies | Identity users, roles, claims, permissions |
| Patients | Registration, demographics, contacts, addresses, identifiers | Patients, patient contacts, patient addresses |
| Staff & Departments | Staff profiles, doctors, departments, specializations | Staff, doctors, departments |
| Appointments | Doctor schedules, booking, cancellation, rescheduling, status | Appointments, schedules, statuses |
| Clinical | Consultations, vitals, diagnoses, clinical notes | Consultations, vitals, diagnoses |
| Laboratory | Test catalog, orders, sample tracking, results | Lab tests, lab orders, lab results |
| Pharmacy | Medicine catalog, batches, prescriptions, dispensing | Medicines, batches, prescriptions, dispensing records |
| Billing | Invoices, invoice items, payments, refunds | Invoices, invoice items, payments, refunds |
| Inventory | Suppliers, stock receipts, adjustments, stock ledger | Suppliers, stock transactions and inventory records |
| Notifications | Email/SMS/in-app notifications and delivery status | Notification records and delivery attempts |
| Reporting | Operational dashboards and reports | Read models, aggregates, reporting projections |

### Module boundary rules

1. A module may access and modify its own tables through its own persistence implementation.
2. Other modules must not directly modify that module's tables.
3. Other modules should not depend on another module's internal entities or repositories.
4. Cross-module operations use an explicitly defined public interface or event contract.
5. Avoid cross-module EF Core navigation properties that tightly couple modules.
6. A module may store another module's identifier, such as `PatientId`, without owning that record.
7. Keep shared code small and generic; do not put module-specific business logic in a large `Shared` project.
8. Document and test cross-module dependencies.

## 16.4 Proposed solution and folder structure

This is the target logical structure. Create folders and projects as the implementation requires them; do not create empty abstractions prematurely.

```text
ClinicHospitalManagement/
│
├── src/
│   ├── ClinicHospital.API/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Extensions/
│   │   └── Program.cs
│   │
│   ├── ClinicHospital.Domain/
│   │   ├── Common/
│   │   └── Modules/
│   │       ├── Patients/
│   │       ├── Appointments/
│   │       ├── Clinical/
│   │       ├── Laboratory/
│   │       ├── Pharmacy/
│   │       ├── Billing/
│   │       └── Inventory/
│   │
│   ├── ClinicHospital.Application/
│   │   ├── Common/
│   │   └── Modules/
│   │       ├── Patients/
│   │       │   ├── Commands/
│   │       │   ├── Queries/
│   │       │   ├── DTOs/
│   │       │   ├── Validators/
│   │       │   └── Interfaces/
│   │       ├── Appointments/
│   │       ├── Clinical/
│   │       ├── Laboratory/
│   │       ├── Pharmacy/
│   │       ├── Billing/
│   │       └── Inventory/
│   │
│   ├── ClinicHospital.Infrastructure/
│   │   ├── Persistence/
│   │   │   ├── Configurations/
│   │   │   └── Migrations/
│   │   ├── Modules/
│   │   │   ├── Patients/
│   │   │   ├── Appointments/
│   │   │   ├── Clinical/
│   │   │   ├── Laboratory/
│   │   │   ├── Pharmacy/
│   │   │   ├── Billing/
│   │   │   └── Inventory/
│   │   └── Services/
│   │
│   └── ClinicHospital.Shared/
│       ├── Results/
│       ├── Exceptions/
│       └── Events/
│
├── tests/
│   ├── ClinicHospital.UnitTests/
│   ├── ClinicHospital.IntegrationTests/
│   └── ClinicHospital.ArchitectureTests/
│
├── frontend/
│   └── clinic-hospital-ui/
│
├── docs/
│   ├── architecture/
│   ├── api/
│   └── decisions/
│
└── README.md
```

### Project responsibilities

| Project | Responsibility |
|---|---|
| `ClinicHospital.API` | HTTP endpoints, request/response mapping, authentication middleware, API composition |
| `ClinicHospital.Domain` | Entities, value objects, business rules, domain events |
| `ClinicHospital.Application` | Use cases, commands, queries, DTOs, validation, module contracts |
| `ClinicHospital.Infrastructure` | EF Core, SQL Server, repository implementations, external integrations |
| `ClinicHospital.Shared` | Small generic primitives; avoid module-specific business rules |
| Test projects | Unit, integration, and architecture-boundary tests |

### Dependency direction

```text
API ---------------> Application
Infrastructure ----> Application
Infrastructure ----> Domain
Application -------> Domain
Domain ------------> No outer project
```

The Domain project must not depend on EF Core, ASP.NET Core, SQL Server, or the API project. Infrastructure implements interfaces defined by the inner layers.

## 16.5 Organizing a module

Example Patient module organization:

```text
Patients/
├── Domain/
│   ├── Entities/Patient.cs
│   ├── ValueObjects/
│   └── Events/
├── Application/
│   ├── Commands/RegisterPatient/
│   ├── Queries/GetPatientById/
│   ├── DTOs/
│   └── Contracts/IPatientLookup.cs
└── Infrastructure/
    ├── Persistence/PatientDbContext.cs
    ├── Persistence/PatientConfiguration.cs
    ├── Persistence/PatientRepository.cs
    └── DependencyInjection.cs
```

Apply the same pattern to other modules as they are implemented. The API layer can have controllers grouped by module, while use cases and persistence stay in their respective layers.

## 16.6 Example request flow

Patient registration should follow this flow:

```text
React UI
   |
   | POST /api/v1/patients
   v
PatientsController
   |
   v
RegisterPatientCommand / Handler
   |
   +--> Validate request
   +--> Apply patient business rules
   +--> Use IPatientRepository
   |
   v
PatientRepository (Infrastructure)
   |
   v
PatientDbContext (EF Core)
   |
   v
SQL Server
```

The controller should remain thin. It should not contain database queries or complex business rules.

Illustrative public contract:

```csharp
public interface IPatientLookup
{
    Task<bool> PatientExistsAsync(
        Guid patientId,
        CancellationToken cancellationToken);
}
```

The Patient module implements this contract. Other modules depend on the contract, not on the Patient module's internal repository or entity implementation.

## 16.7 Module-to-module communication

### A. Synchronous communication through public interfaces

Use this when a module needs an immediate answer to continue its own use case. Example: Appointment verifies that a patient exists before booking.

```text
Appointment module
       |
       | calls IPatientLookup
       v
Patient module
       |
       | returns true / false
       v
Appointment module continues booking
```

Rules:

- Depend on a public contract, not another module's repository.
- Return only the information required by the caller.
- Avoid exposing internal entity types.
- Avoid circular module dependencies.

### B. Asynchronous communication through events

Use events when another module needs to react to something that has already happened.

```csharp
public record AppointmentBookedEvent(
    Guid AppointmentId,
    Guid PatientId,
    Guid DoctorId,
    DateTime AppointmentDate);
```

Possible consumers include Notifications (send confirmation) and Reporting (update an appointment count). The Appointment module should not need to know how these consumers perform their work.

### Domain events vs. integration events

- **Domain event:** An internal fact that occurred within a module, such as `PatientRegisteredDomainEvent`.
- **Integration event:** A message intended for another module or external service, such as `AppointmentBookedIntegrationEvent`.

Do not publish an integration event before the transaction recording the business change has committed. For the modular monolith, begin with an in-process event dispatcher. Later, the dispatcher can publish messages through RabbitMQ or Azure Service Bus.

For reliable publishing, implement the **Transactional Outbox Pattern**: save the business change and an outbox record in the same database transaction, then publish pending outbox records through a background worker.

## 16.8 Database strategy for the modular monolith

Start with one SQL Server database. Use separate schemas to make module ownership visible.

```sql
CREATE SCHEMA patients;
CREATE SCHEMA appointments;
CREATE SCHEMA clinical;
CREATE SCHEMA laboratory;
CREATE SCHEMA pharmacy;
CREATE SCHEMA billing;
CREATE SCHEMA inventory;
CREATE SCHEMA notifications;
```

Example table ownership:

| Schema | Example tables |
|---|---|
| `patients` | Patients, PatientContacts, PatientAddresses |
| `appointments` | Appointments, DoctorSchedules, AppointmentStatuses |
| `clinical` | Consultations, Vitals, Diagnoses |
| `laboratory` | LabTests, LabOrders, LabResults |
| `pharmacy` | Medicines, MedicineBatches, Prescriptions, DispensingRecords |
| `billing` | Invoices, InvoiceItems, Payments, Refunds |
| `inventory` | Suppliers, StockTransactions |
| `notifications` | Notifications, NotificationDeliveries |

### DbContext approach

A practical progression:

1. For the first working milestone, one DbContext is acceptable if it keeps development simple.
2. As module boundaries become established, introduce separate DbContexts for modules that own distinct schemas and persistence concerns.
3. Keep EF Core configurations close to the module that owns the entity.
4. Multiple DbContexts against one database require care with migration history and deployment ordering.
5. Avoid cross-module EF navigation properties and direct cross-module table updates.
6. Use module contracts or events for cross-module operations.

Illustrative context:

```csharp
public sealed class PatientDbContext : DbContext
{
    public PatientDbContext(
        DbContextOptions<PatientDbContext> options)
        : base(options)
    {
    }

    public DbSet<Patient> Patients => Set<Patient>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasDefaultSchema("patients");
        modelBuilder.ApplyConfigurationsFromAssembly(
            typeof(PatientDbContext).Assembly);
    }
}
```

A separate schema does not by itself enforce a module boundary. The codebase must enforce ownership too. A Billing record may store `PatientId` without owning the Patient record. In a modular monolith, validate it through a Patient module contract where required. In a future microservices architecture, Billing may use a local reference or replicated read model rather than querying the Patient database directly.

## 16.9 Future microservices architecture

If a genuine need arises, selected modules can be extracted into independent services.

```text
ClinicHospital/
├── API-Gateway/
├── Services/
│   ├── IdentityService/
│   ├── PatientService/
│   ├── AppointmentService/
│   ├── ClinicalService/
│   ├── LaboratoryService/
│   ├── PharmacyService/
│   ├── BillingService/
│   ├── InventoryService/
│   └── NotificationService/
├── Messaging/
│   └── RabbitMQ or Azure Service Bus
└── Frontend/
    └── clinic-hospital-ui/
```

Each service owns its data. Other services must not query or modify its database directly.

| Service | Example data store |
|---|---|
| Patient Service | PatientDB |
| Appointment Service | AppointmentDB |
| Clinical Service | ClinicalDB |
| Laboratory Service | LaboratoryDB |
| Pharmacy Service | PharmacyDB |
| Billing Service | BillingDB |
| Inventory Service | InventoryDB |
| Identity Service | IdentityDB |

A service may use its own database or schema/database technology appropriate to its requirements. The important rule is exclusive data ownership, not that every service must use a different database engine.

### Service communication

- **Synchronous:** HTTP REST or gRPC when an immediate response is required.
- **Asynchronous:** RabbitMQ or Azure Service Bus for events and background workflows.
- **Gateway:** A client-facing entry point for routing, authentication integration, rate limiting, and other cross-cutting API concerns.

Do not introduce a gateway or broker into the first modular-monolith milestone unless there is a concrete learning or functional reason.

## 16.10 Distributed workflow example

Scenario: A doctor completes a consultation and requests a laboratory test.

### Modular monolith

1. Clinical module saves the consultation.
2. Clinical invokes a Laboratory public interface or records an internal event.
3. Laboratory creates the lab order.
4. If the modules share an appropriate transaction boundary and database context, a local transaction may be used.

### Microservices

1. Clinical Service saves the consultation in its own database.
2. Clinical Service publishes `LabTestRequested`.
3. Laboratory Service consumes the event.
4. Laboratory Service creates the lab order in its own database.
5. Laboratory Service publishes `LabOrderCreated`.
6. Other services update their own state or read models.

The microservices workflow is eventually consistent. The lab order may not exist at the exact instant the consultation is committed. Production implementation must account for message retries, dead-letter queues, idempotent consumers, duplicate delivery, event versioning, timeouts, transient failures, Outbox/Inbox patterns, monitoring, tracing, and compensation or Saga workflows where required.

## 16.11 Technology choices

| Concern | Initial modular monolith | Possible later evolution |
|---|---|---|
| Frontend | React + TypeScript | Same frontend, gateway-backed APIs |
| Backend | ASP.NET Core Web API | Independent ASP.NET Core services |
| Architecture | Modular Monolith + Clean Architecture | Microservices with bounded contexts |
| ORM | EF Core | EF Core per service where appropriate |
| Database | SQL Server, module-owned schemas | Service-owned databases |
| Authentication | ASP.NET Core Identity and suitable cookie/token strategy | Central identity provider |
| Validation | FluentValidation or equivalent | Same per service |
| Logging | Structured logging with Serilog | Centralized log aggregation |
| API documentation | OpenAPI / Swagger | OpenAPI per service and gateway documentation |
| Background work | .NET hosted services / worker | Independent worker services |
| Messaging | In-process event dispatcher initially | RabbitMQ or Azure Service Bus |
| Caching | Add only where needed | Redis where justified |
| Containers | Optional for local dependencies | Docker and orchestration as deployment needs grow |
| Testing | xUnit, integration tests, architecture tests | Contract and service integration tests |

## 16.12 Suggested implementation stages

### Stage 1 — Establish the modular monolith

- Create the solution and project references.
- Implement Identity & Access.
- Implement Patients.
- Implement Staff & Departments.
- Implement Appointments.
- Implement Clinical.
- Implement Laboratory.
- Implement Pharmacy.
- Implement Billing.
- Implement Inventory.
- Add Notifications and Reporting as needed.
- Use SQL Server and EF Core Code First.
- Add unit and integration tests.
- Keep module dependencies explicit.

### Stage 2 — Improve modularity and reliability

- Add module-level public contracts.
- Add domain events and integration-event contracts.
- Add an in-process event dispatcher.
- Add background workers.
- Add an Outbox table and reliable event publishing.
- Add structured logging, health checks, and metrics.
- Add architecture tests to prevent forbidden project references.
- Add Docker Compose for repeatable local dependencies if useful.

### Stage 3 — Extract services only when justified

Potential extraction candidates:

- **Notification Service:** when notification delivery becomes an independent background workload.
- **Reporting Service:** when reporting workloads need separate scaling or read models.
- **Laboratory Service:** when it needs independent deployment, integrations, or operational ownership.
- **Identity Service:** when multiple applications need a shared identity platform.

Do not extract a module merely because it exists. Consider independent deployment needs, scaling pressure, team ownership, availability requirements, and the cost of distributed consistency.

## 16.13 Architecture testing and definition of done

Add architecture tests to verify that:

- Domain does not reference Infrastructure or API.
- Application does not reference Infrastructure or API.
- A module does not reference another module's internal implementation.
- Controllers do not access DbContext directly.
- Cross-module calls use approved contracts.
- Module-owned tables are changed only by their owning module's persistence implementation.

For each module feature, the definition of done should include:

- Business rules implemented in the correct module.
- Request validation and error handling.
- Database constraints and indexes where appropriate.
- Authorization checks.
- Unit tests for business rules.
- Integration tests for persistence and API behavior.
- OpenAPI documentation.
- Logging without exposing sensitive patient information.
- Audit requirements considered for clinical and financial operations.

## 16.14 Architecture decision record

**Decision:** Use a Modular Monolith with Clean Architecture for the initial release.

**Context:** The project is a medium-scope learning and portfolio application. Starting with distributed services would introduce deployment, network, data-consistency, and operational complexity before the business modules are proven.

**Consequences:**

- One backend deployment initially.
- Explicit business modules and ownership.
- One SQL Server database initially, with schema separation where useful.
- In-process communication for internal module interactions.
- Events and Outbox can be introduced as reliability needs grow.
- Selected modules may later be extracted into microservices.
- Extraction requires independent data ownership and replacement of in-process calls with network or messaging contracts.

**Review trigger:** Revisit this decision only when a module has a concrete requirement for independent deployment, scaling, operational isolation, or team ownership.

---

# 17. Additional Architecture Learning Checklist

Use this checklist while implementing the project. It is a learning tracker, not a requirement to implement every technology immediately.

## Architecture fundamentals

- [ ] Monolithic architecture
- [ ] Modular monolith
- [ ] Clean Architecture
- [ ] Domain-Driven Design fundamentals
- [ ] Bounded contexts
- [ ] Dependency Inversion Principle
- [ ] Separation of concerns

## Module design

- [ ] Module boundaries and ownership
- [ ] Public contracts and interfaces
- [ ] Database schema ownership
- [ ] Domain entities and value objects
- [ ] Domain events
- [ ] Integration events
- [ ] CQRS fundamentals
- [ ] Architecture tests

## Distributed systems

- [ ] REST and gRPC communication
- [ ] Message brokers
- [ ] RabbitMQ or Azure Service Bus
- [ ] Eventual consistency
- [ ] Transactional Outbox
- [ ] Inbox and idempotent consumers
- [ ] Retries, timeouts, and dead-letter queues
- [ ] Saga pattern

## Production engineering

- [ ] Docker and Docker Compose
- [ ] API Gateway
- [ ] Background workers
- [ ] Structured centralized logging
- [ ] Distributed tracing
- [ ] Health checks and metrics
- [ ] CI/CD
- [ ] Independent service deployment

---

# 18. Updated Project Architecture Summary

The project will be implemented as a **Modular Monolith using Clean Architecture**, with React + TypeScript on the frontend, ASP.NET Core Web API on the backend, EF Core Code First for persistence, and SQL Server as the initial database.

The backend will be divided into business modules such as Patients, Appointments, Clinical, Laboratory, Pharmacy, Billing, Inventory, Identity, Notifications, and Reporting. Each module will own its business logic and data access. Cross-module interactions will use public interfaces and events rather than direct access to another module's repositories or tables.

The initial deployment will be one backend application. Microservices concepts will be introduced gradually through events, background workers, an Outbox Pattern, messaging, observability, and containerization. Only modules with a clear operational or business reason will be extracted into independent services later.

**Primary engineering goal:** Build strong module boundaries first. A modular monolith with clean boundaries is a better foundation for future microservices than a prematurely distributed system with tightly coupled services.
