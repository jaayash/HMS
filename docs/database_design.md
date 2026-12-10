# Database Design

**Database:** one SQL Server database, `HmsDb`
**Approach:** EF Core Code First, **one DbContext per module**, one schema per module (decisions D10, D11)
**Tool:** SSMS to inspect tables, keys, indexes and data after each migration

---

## 1. Rules

1. **Primary keys:** `int IDENTITY`, named `{Entity}Id` (`bigint` for high-volume logs).
2. **Foreign keys inside a module:** real FKs, `ON DELETE RESTRICT` (`DeleteBehavior.Restrict`) unless stated.
3. **References to another module:** a plain `int` column with the same name as the other PK (e.g. `PatientId`), **no FK, no navigation property**. Validated in code through the other module's `Contracts`. Shown below as `ref → schema.Table`.
4. **Money:** `decimal(18,2)`. **Quantities:** `decimal(12,2)`.
5. **Time:** `datetime2` in UTC for timestamps (`...At`), `date` for dates (`...Date`), `time` for clock times.
6. **Enums:** stored as `nvarchar(30)` strings (EF value conversion), so SSMS is readable.
7. **Soft delete:** `IsActive` (or a status) on important records; global query filters hide inactive rows where appropriate.
8. **Concurrency:** `RowVersion rowversion` where two users may edit at once.
9. **Audit columns:** tables marked **[A]** have `CreatedAt datetime2 NN`, `CreatedBy int NULL`, `UpdatedAt datetime2 NULL`, `UpdatedBy int NULL`, filled by `AuditableEntityInterceptor`. `CreatedBy/UpdatedBy` are refs to `identity.Users` (no FK).
10. **Human-readable numbers** (`PAT-2026-00001`, `APT-...`, `INV-...`) come from SQL Server **sequences** per module, never `MAX()+1`.

Notation: **PK** primary key · **FK** foreign key (same schema) · **UQ** unique · **NN** not null · **IX** index · **CK** check constraint.

---

## 2. Schemas overview

| Schema | Module | DbContext | Tables |
|---|---|---|---|
| `identity` | Identity & Access | `IdentityDbContext` | Users, Roles, UserRoles, UserClaims, RoleClaims, UserLogins, UserTokens, Permissions, RolePermissions, RefreshTokens |
| `staff` | Staff & Departments | `StaffDbContext` | Departments, StaffProfiles, Doctors |
| `patients` | Patients | `PatientsDbContext` | Patients, PatientAllergies, PatientConditions |
| `appointments` | Appointments | `AppointmentsDbContext` | DoctorSchedules, Appointments |
| `clinical` | Clinical | `ClinicalDbContext` | Consultations, VitalSigns, Diagnoses, ConsultationDiagnoses, Prescriptions, PrescriptionItems |
| `lab` | Laboratory | `LabDbContext` | LabTests, LabOrders, LabOrderItems, LabResults |
| `pharmacy` | Pharmacy | `PharmacyDbContext` | Medicines, MedicineBatches, StockTransactions, Dispensings, DispensingItems |
| `billing` | Billing | `BillingDbContext` | Services, Invoices, InvoiceItems, Payments, Refunds |
| `audit` | Audit & Settings | `AuditDbContext` | AuditLogs, SystemSettings |

Each DbContext has its own migration history table, e.g. `patients.__EFMigrationsHistory`.

```mermaid
flowchart LR
    identity --- staff
    staff -. DoctorId .-> appointments
    patients -. PatientId .-> appointments
    appointments -. AppointmentId .-> clinical
    clinical -. ConsultationId .-> lab
    clinical -. PrescriptionId .-> pharmacy
    patients -. PatientId .-> billing
```

Dotted lines are ID references across modules (no database FK).

---

## 3. `identity` schema

Built on **ASP.NET Core Identity** (`IdentityDbContext<User, Role, int>`), with tables renamed from `AspNet*` and moved to the `identity` schema (decision D16).

### identity.Users  [A]

Identity's user table, extended.

| Column | Type | Constraints |
|---|---|---|
| UserId | int | PK, identity (mapped from `Id`) |
| UserName / NormalizedUserName | nvarchar(256) | NN, UQ (normalized) |
| Email / NormalizedEmail | nvarchar(256) | NN, IX |
| PasswordHash | nvarchar(max) | Identity-managed |
| SecurityStamp, ConcurrencyStamp | nvarchar(max) | Identity-managed |
| LockoutEnd, LockoutEnabled, AccessFailedCount | — | Identity-managed (FR-IAM-04) |
| FullName | nvarchar(150) | NN |
| IsActive | bit | NN, default 1 |
| LastLoginAt | datetime2 | NULL |

### identity.Roles

| Column | Type | Constraints |
|---|---|---|
| RoleId | int | PK |
| Name / NormalizedName | nvarchar(256) | NN, UQ |
| Description | nvarchar(250) | NULL |

Seeded: `SuperAdmin, Administrator, Receptionist, Doctor, LabTechnician, Pharmacist, Accountant`.

### identity.UserRoles

| Column | Type | Constraints |
|---|---|---|
| UserId | int | PK, FK → Users |
| RoleId | int | PK, FK → Roles |

Identity also creates `UserClaims`, `RoleClaims`, `UserLogins`, `UserTokens`. These are unused in v1 but kept.

### identity.Permissions

| Column | Type | Constraints |
|---|---|---|
| PermissionId | int | PK |
| Name | nvarchar(100) | NN, UQ (e.g. `Patients.Create`) |
| Module | nvarchar(50) | NN |
| Description | nvarchar(250) | NULL |

### identity.RolePermissions

| Column | Type | Constraints |
|---|---|---|
| RoleId | int | PK, FK → Roles |
| PermissionId | int | PK, FK → Permissions |

### identity.RefreshTokens

| Column | Type | Constraints |
|---|---|---|
| RefreshTokenId | int | PK |
| UserId | int | NN, FK → Users, IX |
| TokenHash | nvarchar(200) | NN, UQ (SHA-256, never the raw token) |
| ExpiresAt | datetime2 | NN |
| CreatedAt | datetime2 | NN |
| CreatedByIp | nvarchar(50) | NULL |
| RevokedAt | datetime2 | NULL |
| ReplacedByTokenId | int | NULL, FK → RefreshTokens |

---

## 4. `staff` schema

### staff.Departments  [A]

| Column | Type | Constraints |
|---|---|---|
| DepartmentId | int | PK |
| Name | nvarchar(100) | NN, UQ |
| Description | nvarchar(250) | NULL |
| IsActive | bit | NN, default 1 |

### staff.StaffProfiles  [A]

| Column | Type | Constraints |
|---|---|---|
| StaffId | int | PK |
| UserId | int | NN, UQ, ref → identity.Users |
| EmployeeCode | nvarchar(30) | NN, UQ |
| FullName | nvarchar(150) | NN (copy for display) |
| Phone | nvarchar(20) | NN |
| Address | nvarchar(300) | NULL |
| Designation | nvarchar(100) | NN |
| JoiningDate | date | NN |
| IsActive | bit | NN, default 1 |

### staff.Doctors  [A]

| Column | Type | Constraints |
|---|---|---|
| DoctorId | int | PK |
| StaffId | int | NN, UQ, FK → StaffProfiles |
| DepartmentId | int | NN, FK → Departments, IX |
| LicenseNumber | nvarchar(100) | NN, UQ |
| Specialization | nvarchar(100) | NN |
| Qualification | nvarchar(250) | NULL |
| ConsultationFee | decimal(18,2) | NN, default 0, CK ≥ 0 |
| IsAvailable | bit | NN, default 1 |

---

## 5. `patients` schema

### patients.Patients  [A]

| Column | Type | Constraints |
|---|---|---|
| PatientId | int | PK |
| PatientNumber | nvarchar(30) | NN, UQ (sequence `PatientNumbers`) |
| FirstName | nvarchar(80) | NN, IX (with LastName) |
| LastName | nvarchar(80) | NN |
| DateOfBirth | date | NULL, CK ≤ today (app-enforced) |
| Gender | nvarchar(20) | NN (`Male`, `Female`, `Other`) |
| BloodGroup | nvarchar(5) | NULL |
| Phone | nvarchar(20) | NN, IX |
| Email | nvarchar(150) | NULL |
| Address | nvarchar(300) | NULL |
| EmergencyContactName | nvarchar(150) | NULL |
| EmergencyContactPhone | nvarchar(20) | NULL |
| IsActive | bit | NN, default 1 |
| RowVersion | rowversion | concurrency |

### patients.PatientAllergies  [A]

| Column | Type | Constraints |
|---|---|---|
| AllergyId | int | PK |
| PatientId | int | NN, FK → Patients |
| AllergyName | nvarchar(150) | NN |
| Reaction | nvarchar(250) | NULL |
| Severity | nvarchar(30) | NULL (`Mild`, `Moderate`, `Severe`) |
| Notes | nvarchar(500) | NULL |
| IsActive | bit | NN, default 1 |

### patients.PatientConditions  [A]

| Column | Type | Constraints |
|---|---|---|
| ConditionId | int | PK |
| PatientId | int | NN, FK → Patients |
| ConditionName | nvarchar(150) | NN |
| DiagnosedDate | date | NULL |
| Status | nvarchar(30) | NN (`Active`, `Resolved`) |
| Notes | nvarchar(500) | NULL |

---

## 6. `appointments` schema

### appointments.DoctorSchedules  [A]

| Column | Type | Constraints |
|---|---|---|
| ScheduleId | int | PK |
| DoctorId | int | NN, ref → staff.Doctors |
| DayOfWeek | tinyint | NN, CK 0–6 |
| StartTime | time | NN |
| EndTime | time | NN, CK `EndTime > StartTime` |
| SlotDurationMinutes | int | NN, CK > 0 |
| EffectiveFrom | date | NN |
| EffectiveTo | date | NULL |
| IsActive | bit | NN |

IX `(DoctorId, DayOfWeek, EffectiveFrom)`.

### appointments.Appointments  [A]

| Column | Type | Constraints |
|---|---|---|
| AppointmentId | int | PK |
| AppointmentNumber | nvarchar(30) | NN, UQ |
| PatientId | int | NN, ref → patients.Patients |
| DoctorId | int | NN, ref → staff.Doctors |
| DepartmentId | int | NN, ref → staff.Departments |
| AppointmentDate | date | NN |
| StartTime | time | NN |
| EndTime | time | NN, CK `EndTime > StartTime` |
| Status | nvarchar(30) | NN (`Scheduled`, `CheckedIn`, `InProgress`, `Completed`, `Cancelled`, `NoShow`) |
| Reason | nvarchar(500) | NULL |
| CancellationReason | nvarchar(500) | NULL |
| CheckedInAt | datetime2 | NULL |
| RowVersion | rowversion | concurrency |

IX `(DoctorId, AppointmentDate, StartTime)`, IX `(PatientId, AppointmentDate)`.
Overlap prevention (BR-APT-03) is in application code inside a serializable transaction; a unique index can't express "time ranges must not overlap".

---

## 7. `clinical` schema

### clinical.Consultations  [A]

| Column | Type | Constraints |
|---|---|---|
| ConsultationId | int | PK |
| AppointmentId | int | NN, UQ, ref → appointments.Appointments |
| PatientId | int | NN, IX, ref → patients.Patients |
| DoctorId | int | NN, ref → staff.Doctors |
| ChiefComplaint | nvarchar(1000) | NN |
| Symptoms | nvarchar(1500) | NULL |
| ExaminationNotes | nvarchar(2000) | NULL |
| DiagnosisSummary | nvarchar(1500) | NULL |
| TreatmentPlan | nvarchar(2000) | NULL |
| FollowUpDate | date | NULL |
| Status | nvarchar(30) | NN (`InProgress`, `Completed`, `Amended`) |
| StartedAt | datetime2 | NN |
| CompletedAt | datetime2 | NULL |

### clinical.VitalSigns  [A]

| Column | Type | Constraints |
|---|---|---|
| VitalSignId | int | PK |
| ConsultationId | int | NN, UQ, FK → Consultations |
| BloodPressureSystolic / Diastolic | smallint | NULL |
| HeartRate, RespiratoryRate | smallint | NULL |
| TemperatureCelsius | decimal(4,1) | NULL |
| WeightKg, HeightCm | decimal(6,2) | NULL |
| OxygenSaturation | decimal(5,2) | NULL |

### clinical.Diagnoses

| Column | Type | Constraints |
|---|---|---|
| DiagnosisId | int | PK |
| Code | nvarchar(30) | NULL, UQ (filtered, e.g. ICD-10) |
| Name | nvarchar(200) | NN |
| Description | nvarchar(500) | NULL |
| IsActive | bit | NN |

### clinical.ConsultationDiagnoses

| Column | Type | Constraints |
|---|---|---|
| ConsultationId | int | PK, FK → Consultations |
| DiagnosisId | int | PK, FK → Diagnoses |
| IsPrimary | bit | NN, default 0 |
| Notes | nvarchar(500) | NULL |

Filtered unique index on `(ConsultationId) WHERE IsPrimary = 1` enforces BR-CLN-03.

### clinical.Prescriptions  [A]

| Column | Type | Constraints |
|---|---|---|
| PrescriptionId | int | PK |
| PrescriptionNumber | nvarchar(30) | NN, UQ |
| ConsultationId | int | NN, FK → Consultations |
| PatientId | int | NN, IX, ref → patients.Patients |
| DoctorId | int | NN, ref → staff.Doctors |
| Instructions | nvarchar(1000) | NULL |
| Status | nvarchar(30) | NN (`Active`, `PartiallyDispensed`, `Dispensed`, `Cancelled`) |

### clinical.PrescriptionItems

| Column | Type | Constraints |
|---|---|---|
| PrescriptionItemId | int | PK |
| PrescriptionId | int | NN, FK → Prescriptions |
| MedicineId | int | NN, ref → pharmacy.Medicines |
| MedicineName | nvarchar(200) | NN (copied at prescribing time) |
| Dosage | nvarchar(100) | NN |
| Frequency | nvarchar(100) | NN |
| DurationDays | int | NN, CK > 0 |
| Quantity | decimal(12,2) | NN, CK > 0 |
| QuantityDispensed | decimal(12,2) | NN, default 0 (updated by a Pharmacy event) |
| Instructions | nvarchar(500) | NULL |

> **Why prescriptions live in Clinical:** the doctor writes them during the consultation. Pharmacy reads them through `IClinicalModule` and reports dispensing back with a `PrescriptionDispensed` event.

---

## 8. `lab` schema

### lab.LabTests  [A]

| Column | Type | Constraints |
|---|---|---|
| LabTestId | int | PK |
| TestCode | nvarchar(30) | NN, UQ |
| TestName | nvarchar(200) | NN |
| Description | nvarchar(500) | NULL |
| SampleType | nvarchar(100) | NULL |
| Price | decimal(18,2) | NN, CK ≥ 0 |
| ReferenceRange | nvarchar(300) | NULL |
| Unit | nvarchar(30) | NULL |
| IsActive | bit | NN |

### lab.LabOrders  [A]

| Column | Type | Constraints |
|---|---|---|
| LabOrderId | int | PK |
| OrderNumber | nvarchar(30) | NN, UQ |
| ConsultationId | int | NN, ref → clinical.Consultations |
| PatientId | int | NN, IX, ref → patients.Patients |
| DoctorId | int | NN, ref → staff.Doctors |
| OrderedAt | datetime2 | NN |
| Status | nvarchar(30) | NN (`Pending`, `SampleCollected`, `Processing`, `Completed`, `Cancelled`) |
| Notes | nvarchar(500) | NULL |

### lab.LabOrderItems

| Column | Type | Constraints |
|---|---|---|
| LabOrderItemId | int | PK |
| LabOrderId | int | NN, FK → LabOrders |
| LabTestId | int | NN, FK → LabTests |
| PriceAtOrder | decimal(18,2) | NN (BR-LAB-05) |
| AssignedTechnicianId | int | NULL, ref → staff.StaffProfiles |
| Status | nvarchar(30) | NN |
| SampleCollectedAt | datetime2 | NULL |
| CompletedAt | datetime2 | NULL |

### lab.LabResults  [A]

| Column | Type | Constraints |
|---|---|---|
| LabResultId | int | PK |
| LabOrderItemId | int | NN, UQ, FK → LabOrderItems |
| ResultValue | nvarchar(500) | NULL |
| ResultUnit | nvarchar(50) | NULL |
| ReferenceRange | nvarchar(200) | NULL |
| Interpretation | nvarchar(500) | NULL (`Normal`, `High`, `Low`, `Critical`, free text) |
| Notes | nvarchar(1000) | NULL |
| Status | nvarchar(30) | NN (`Draft`, `Submitted`, `Verified`, `Amended`) |
| EnteredBy | int | NN, ref → identity.Users |
| VerifiedBy | int | NULL, ref → identity.Users, CK `VerifiedBy <> EnteredBy` |
| VerifiedAt | datetime2 | NULL |

---

## 9. `pharmacy` schema

### pharmacy.Medicines  [A]

| Column | Type | Constraints |
|---|---|---|
| MedicineId | int | PK |
| Name | nvarchar(200) | NN, IX |
| GenericName | nvarchar(200) | NULL |
| Manufacturer | nvarchar(150) | NULL |
| Strength | nvarchar(50) | NULL |
| DosageForm | nvarchar(50) | NULL (`Tablet`, `Syrup`, ...) |
| UnitOfMeasure | nvarchar(30) | NN |
| ReorderLevel | decimal(12,2) | NN, default 0 |
| IsActive | bit | NN |

### pharmacy.MedicineBatches  [A]

| Column | Type | Constraints |
|---|---|---|
| BatchId | int | PK |
| MedicineId | int | NN, FK → Medicines |
| BatchNumber | nvarchar(80) | NN, UQ with MedicineId |
| ExpiryDate | date | NN, IX |
| PurchasePrice | decimal(18,2) | NN |
| SellingPrice | decimal(18,2) | NN |
| QuantityReceived | decimal(12,2) | NN, CK > 0 |
| QuantityAvailable | decimal(12,2) | NN, CK between 0 and QuantityReceived |
| ReceivedAt | datetime2 | NN |
| IsActive | bit | NN |
| RowVersion | rowversion | concurrency |

### pharmacy.StockTransactions

The ledger: one row per stock change (BR-PHR-05).

| Column | Type | Constraints |
|---|---|---|
| StockTransactionId | bigint | PK |
| BatchId | int | NN, FK → MedicineBatches, IX |
| TransactionType | nvarchar(30) | NN (`Received`, `Dispensed`, `Adjustment`, `Return`, `Reversal`, `Expired`) |
| Quantity | decimal(12,2) | NN (+ in, − out) |
| ReferenceType | nvarchar(50) | NULL (e.g. `Dispensing`) |
| ReferenceId | int | NULL |
| Notes | nvarchar(500) | NULL |
| PerformedBy | int | NN, ref → identity.Users |
| CreatedAt | datetime2 | NN |

### pharmacy.Dispensings  [A]

| Column | Type | Constraints |
|---|---|---|
| DispensingId | int | PK |
| DispensingNumber | nvarchar(30) | NN, UQ |
| PrescriptionId | int | NN, IX, ref → clinical.Prescriptions |
| PatientId | int | NN, ref → patients.Patients |
| DispensedAt | datetime2 | NN |
| Notes | nvarchar(500) | NULL |

### pharmacy.DispensingItems

| Column | Type | Constraints |
|---|---|---|
| DispensingItemId | int | PK |
| DispensingId | int | NN, FK → Dispensings |
| PrescriptionItemId | int | NN, ref → clinical.PrescriptionItems |
| BatchId | int | NN, FK → MedicineBatches |
| Quantity | decimal(12,2) | NN, CK > 0 |
| UnitPrice | decimal(18,2) | NN |
| LineTotal | decimal(18,2) | NN |

---

## 10. `billing` schema

### billing.Services  [A]

| Column | Type | Constraints |
|---|---|---|
| ServiceId | int | PK |
| Code | nvarchar(30) | NN, UQ |
| Name | nvarchar(150) | NN |
| Category | nvarchar(80) | NN (`Consultation`, `Lab`, `Pharmacy`, `Procedure`, `Other`) |
| Description | nvarchar(300) | NULL |
| DefaultPrice | decimal(18,2) | NN, CK ≥ 0 |
| IsActive | bit | NN |

### billing.Invoices  [A]

| Column | Type | Constraints |
|---|---|---|
| InvoiceId | int | PK |
| InvoiceNumber | nvarchar(30) | NN, UQ |
| PatientId | int | NN, IX, ref → patients.Patients |
| AppointmentId | int | NULL, ref → appointments.Appointments |
| InvoiceDate | datetime2 | NN |
| SubTotal | decimal(18,2) | NN, CK ≥ 0 |
| DiscountAmount | decimal(18,2) | NN, default 0, CK ≥ 0 |
| TaxAmount | decimal(18,2) | NN, default 0, CK ≥ 0 |
| TotalAmount | decimal(18,2) | NN, CK ≥ 0 |
| PaidAmount | decimal(18,2) | NN, default 0, CK ≥ 0 |
| RefundedAmount | decimal(18,2) | NN, default 0, CK ≥ 0 |
| Status | nvarchar(30) | NN (`Draft`, `Issued`, `PartiallyPaid`, `Paid`, `Cancelled`, `Refunded`) |
| CancellationReason | nvarchar(500) | NULL |
| RowVersion | rowversion | concurrency |

### billing.InvoiceItems

| Column | Type | Constraints |
|---|---|---|
| InvoiceItemId | int | PK |
| InvoiceId | int | NN, FK → Invoices |
| ServiceId | int | NULL, FK → Services |
| SourceType | nvarchar(30) | NULL (`Consultation`, `LabOrderItem`, `DispensingItem`) |
| SourceId | int | NULL (stops the same item being billed twice) |
| Description | nvarchar(250) | NN |
| Quantity | decimal(12,2) | NN, CK > 0 |
| UnitPrice | decimal(18,2) | NN, CK ≥ 0 |
| DiscountAmount | decimal(18,2) | NN, default 0 |
| TaxAmount | decimal(18,2) | NN, default 0 |
| LineTotal | decimal(18,2) | NN |

Filtered UQ `(SourceType, SourceId) WHERE SourceId IS NOT NULL`.

### billing.Payments  [A]

| Column | Type | Constraints |
|---|---|---|
| PaymentId | int | PK |
| PaymentNumber | nvarchar(30) | NN, UQ |
| InvoiceId | int | NN, FK → Invoices |
| Amount | decimal(18,2) | NN, CK > 0 |
| PaymentMethod | nvarchar(30) | NN (`Cash`, `Card`, `BankTransfer`, `DigitalWallet`) |
| TransactionReference | nvarchar(100) | NULL |
| PaidAt | datetime2 | NN |
| Notes | nvarchar(500) | NULL |

### billing.Refunds  [A]

| Column | Type | Constraints |
|---|---|---|
| RefundId | int | PK |
| RefundNumber | nvarchar(30) | NN, UQ |
| PaymentId | int | NN, FK → Payments |
| Amount | decimal(18,2) | NN, CK > 0 |
| Reason | nvarchar(500) | NN |
| RefundedAt | datetime2 | NN |

---

## 11. `audit` schema

### audit.AuditLogs

| Column | Type | Constraints |
|---|---|---|
| AuditLogId | bigint | PK |
| UserId | int | NULL, IX, ref → identity.Users |
| Action | nvarchar(100) | NN (`Created`, `Updated`, `Deleted`, `LoggedIn`, `LoginFailed`, `RoleChanged`, ...) |
| Module | nvarchar(50) | NN |
| EntityName | nvarchar(100) | NN, IX with EntityId |
| EntityId | nvarchar(100) | NULL |
| OldValues | nvarchar(max) | NULL (JSON, sensitive fields excluded) |
| NewValues | nvarchar(max) | NULL (JSON) |
| IpAddress | nvarchar(50) | NULL |
| CorrelationId | nvarchar(100) | NULL |
| CreatedAt | datetime2 | NN, IX |

### audit.SystemSettings

| Column | Type | Constraints |
|---|---|---|
| SettingId | int | PK |
| Key | nvarchar(100) | NN, UQ |
| Value | nvarchar(1000) | NN |
| Description | nvarchar(250) | NULL |
| UpdatedAt | datetime2 | NN |
| UpdatedBy | int | NULL, ref → identity.Users |

Seeded keys: `HospitalName`, `HospitalAddress`, `HospitalPhone`, `Currency` (`NPR`), `TimeZone` (`Asia/Kathmandu`), `DefaultSlotMinutes` (`15`), `PatientNumberPrefix` (`PAT`), `InvoiceNumberPrefix` (`INV`).

---

## 12. Migrations workflow

Run from `HMS.Api/`. Each module has its own migrations folder and history table.

```powershell
dotnet ef migrations add InitialPatients --project src/Modules/Patients/Hms.Modules.Patients.Infrastructure --startup-project src/Bootstrapper/Hms.WebApi --context PatientsDbContext --output-dir Persistence/Migrations
```

```powershell
dotnet ef database update --project src/Modules/Patients/Hms.Modules.Patients.Infrastructure --startup-project src/Bootstrapper/Hms.WebApi --context PatientsDbContext
```

For every schema change:

1. Change the entity or configuration.
2. Add a migration with a descriptive name (`AddPatientAllergies`, not `Update1`).
3. Read the generated migration and the SQL (`dotnet ef migrations script`).
4. Apply it.
5. Check the tables, keys and indexes in SSMS.
6. Commit the migration together with the code change.

Never edit a migration that has been applied; add a new one.

---

## 13. Table count

| Schema | Tables |
|---|---|
| identity | 10 (7 from Identity + Permissions, RolePermissions, RefreshTokens) |
| staff | 3 |
| patients | 3 |
| appointments | 2 |
| clinical | 6 |
| lab | 4 |
| pharmacy | 5 |
| billing | 5 |
| audit | 2 |
| **Total** | **40** |
