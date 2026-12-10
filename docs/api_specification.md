# API Specification

**Base URL:** `https://localhost:{port}/api/v1`
**Style:** REST, JSON, controllers (D12)
**Docs at runtime:** OpenAPI document at `/openapi/v1.json`, UI at `/scalar` (Development only)

Permissions are from `srs.md` section 6. Every endpoint needs an authenticated user unless marked **public**.

---

## 1. Conventions

### 1.1 URLs

- **Paths:** lowercase, kebab-case, plural nouns: `/lab-orders`, `/patients/{patientId}/allergies`.
- **Route parameters:** camelCase and named after the ID: `{patientId}`, not `{id}`.
- **Actions that aren't CRUD:** a verb at the end, used with `PATCH` or `POST`: `/appointments/{appointmentId}/check-in`.

### 1.2 Methods

| Method | Use | Success status |
|---|---|---|
| GET | Read | 200 |
| POST | Create | 201 + `Location` header |
| PUT | Full update | 200 (or 204) |
| PATCH | State change / partial update | 200 |
| DELETE | Soft delete or archive only | 204 |

### 1.3 Lists

All list endpoints accept:

| Query param | Default | Notes |
|---|---|---|
| `page` | 1 | 1-based |
| `pageSize` | 20 | max 100 |
| `search` | — | free text where supported |
| `sortBy` | endpoint-specific | camelCase field name |
| `sortDirection` | `asc` | `asc` / `desc` |

Response:

```json
{
  "items": [ { "patientId": 1, "patientNumber": "PAT-2026-00001", "fullName": "Ram Sharma" } ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 120,
  "totalPages": 6
}
```

### 1.4 Single resources

Return the DTO directly, with no `{ success, data }` wrapper. The HTTP status code says whether it worked.

```json
{ "patientId": 101, "patientNumber": "PAT-2026-00101", "firstName": "Ram", "lastName": "Sharma" }
```

### 1.5 Errors (RFC 9457 ProblemDetails)

| Status | When |
|---|---|
| 400 | Validation failed (`errors` lists each field) |
| 401 | Not logged in / token expired |
| 403 | Logged in but missing the permission |
| 404 | Resource not found |
| 409 | Business conflict (slot taken, concurrency conflict, already verified) |
| 422 | Business rule violated (payment exceeds balance, expired batch) |
| 500 | Unexpected; details are logged, never returned |

```json
{
  "type": "https://hms.local/errors/appointment-overlap",
  "title": "The selected slot is no longer available.",
  "status": 409,
  "code": "Appointments.Overlap",
  "traceId": "00-4bf92f...-01"
}
```

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": { "firstName": ["First name is required."] }
}
```

### 1.6 Data formats

| Kind | Format |
|---|---|
| Field names | camelCase |
| Enums | strings: `"status": "CheckedIn"` |
| Timestamps | ISO 8601 UTC: `"2026-12-04T09:30:00Z"` |
| Dates | `"2026-12-04"` |
| Times | `"09:30"` |
| Money | number with 2 decimals; currency from settings |

### 1.7 Concurrency

Resources with `RowVersion` return it as a base64 `rowVersion` field. Updates must send it back. If someone else changed the record, the API returns **409**.

---

## 2. Auth: `/auth`

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| POST | `/auth/login` | public | Returns `{ accessToken, expiresAt, user }`, sets `refresh_token` HttpOnly cookie |
| POST | `/auth/refresh` | public (cookie) | Rotates the refresh cookie, returns a new access token |
| POST | `/auth/logout` | auth | Revokes the refresh token, clears the cookie |
| GET | `/auth/me` | auth | Current user, roles, permissions |
| POST | `/auth/change-password` | auth | Change own password |

## 3. Administration: `/admin`

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/admin/users` | `Users.Manage` |
| GET | `/admin/users/{userId}` | `Users.Manage` |
| POST | `/admin/users` | `Users.Manage` |
| PUT | `/admin/users/{userId}` | `Users.Manage` |
| PATCH | `/admin/users/{userId}/status` | `Users.Manage` |
| PUT | `/admin/users/{userId}/roles` | `Users.Manage` |
| POST | `/admin/users/{userId}/reset-password` | `Users.Manage` |
| GET | `/admin/roles` | `Roles.Manage` |
| PUT | `/admin/roles/{roleId}/permissions` | `Roles.Manage` |
| GET | `/admin/permissions` | `Roles.Manage` |
| GET | `/admin/audit-logs` | `AuditLogs.View` |
| GET | `/admin/settings` | `Settings.Manage` |
| PUT | `/admin/settings` | `Settings.Manage` |

## 4. Staff: `/departments`, `/staff`, `/doctors`

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/departments` | auth |
| POST | `/departments` | `Departments.Manage` |
| PUT | `/departments/{departmentId}` | `Departments.Manage` |
| PATCH | `/departments/{departmentId}/status` | `Departments.Manage` |
| GET | `/staff` | `Staff.Manage` |
| POST | `/staff` | `Staff.Manage` |
| PUT | `/staff/{staffId}` | `Staff.Manage` |
| GET | `/doctors?departmentId=&isAvailable=` | auth |
| GET | `/doctors/{doctorId}` | auth |
| POST | `/doctors` | `Doctors.Manage` |
| PUT | `/doctors/{doctorId}` | `Doctors.Manage` |
| PATCH | `/doctors/{doctorId}/availability` | `Doctors.Manage` |

## 5. Patients: `/patients`

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/patients?search=` | `Patients.View` |
| GET | `/patients/{patientId}` | `Patients.View` |
| GET | `/patients/duplicates?firstName=&lastName=&phone=&dateOfBirth=` | `Patients.Create` |
| POST | `/patients` | `Patients.Create` |
| PUT | `/patients/{patientId}` | `Patients.Edit` |
| PATCH | `/patients/{patientId}/status` | `Patients.Edit` |
| GET | `/patients/{patientId}/allergies` | `Patients.View` |
| POST | `/patients/{patientId}/allergies` | `Patients.ViewClinical` |
| DELETE | `/patients/{patientId}/allergies/{allergyId}` | `Patients.ViewClinical` (archives) |
| GET | `/patients/{patientId}/conditions` | `Patients.ViewClinical` |
| POST | `/patients/{patientId}/conditions` | `Patients.ViewClinical` |

The patient profile tabs use the other modules' endpoints filtered by `patientId` (e.g. `/appointments?patientId=`).

## 6. Appointments: `/appointments`, `/doctors/{doctorId}/schedules`

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/doctors/{doctorId}/schedules` | auth |
| POST | `/doctors/{doctorId}/schedules` | `Schedules.Manage` |
| PUT | `/doctors/{doctorId}/schedules/{scheduleId}` | `Schedules.Manage` |
| GET | `/appointments/available-slots?doctorId=&date=` | `Appointments.View` |
| GET | `/appointments?date=&doctorId=&patientId=&status=` | `Appointments.View` |
| GET | `/appointments/queue?doctorId=` | `Appointments.View` |
| GET | `/appointments/{appointmentId}` | `Appointments.View` |
| POST | `/appointments` | `Appointments.Book` |
| PUT | `/appointments/{appointmentId}/reschedule` | `Appointments.Book` |
| PATCH | `/appointments/{appointmentId}/check-in` | `Appointments.CheckIn` |
| PATCH | `/appointments/{appointmentId}/cancel` | `Appointments.Cancel` |
| PATCH | `/appointments/{appointmentId}/no-show` | `Appointments.CheckIn` |

## 7. Clinical: `/consultations`, `/prescriptions`, `/diagnoses`

| Method | Endpoint | Permission |
|---|---|---|
| POST | `/consultations` (body: `appointmentId`) | `Consultations.Manage` |
| GET | `/consultations/{consultationId}` | `Consultations.Manage` |
| GET | `/consultations?patientId=` | `Patients.ViewClinical` |
| PUT | `/consultations/{consultationId}` | `Consultations.Manage` |
| PUT | `/consultations/{consultationId}/vitals` | `Consultations.Manage` |
| PUT | `/consultations/{consultationId}/diagnoses` | `Consultations.Manage` |
| PATCH | `/consultations/{consultationId}/complete` | `Consultations.Manage` |
| POST | `/consultations/{consultationId}/amendments` | `Consultations.Manage` |
| GET | `/diagnoses?search=` | `Consultations.Manage` |
| POST | `/prescriptions` | `Prescriptions.Create` |
| GET | `/prescriptions/{prescriptionId}` | `Prescriptions.Create` or `Prescriptions.Dispense` |
| GET | `/prescriptions?patientId=&status=` | `Prescriptions.Create` or `Prescriptions.Dispense` |
| PATCH | `/prescriptions/{prescriptionId}/cancel` | `Prescriptions.Create` |

## 8. Laboratory: `/lab`

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/lab/tests` | auth |
| POST | `/lab/tests` | `LabTests.Manage` |
| PUT | `/lab/tests/{labTestId}` | `LabTests.Manage` |
| POST | `/lab/orders` | `LabOrders.Create` |
| GET | `/lab/orders?status=&patientId=` | `LabResults.Enter` or `Patients.ViewClinical` |
| GET | `/lab/orders/{labOrderId}` | `LabResults.Enter` or `Patients.ViewClinical` |
| PATCH | `/lab/orders/{labOrderId}/collect-sample` | `LabResults.Enter` |
| PUT | `/lab/order-items/{labOrderItemId}/result` | `LabResults.Enter` (save draft) |
| PATCH | `/lab/order-items/{labOrderItemId}/result/submit` | `LabResults.Enter` |
| PATCH | `/lab/order-items/{labOrderItemId}/result/verify` | `LabResults.Verify` |
| GET | `/lab/orders/{labOrderId}/report` | `Patients.ViewClinical` (PDF) |

## 9. Pharmacy: `/pharmacy`

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/pharmacy/medicines?search=` | auth |
| POST | `/pharmacy/medicines` | `Medicines.Manage` |
| PUT | `/pharmacy/medicines/{medicineId}` | `Medicines.Manage` |
| GET | `/pharmacy/medicines/{medicineId}/batches` | `Stock.Manage` |
| POST | `/pharmacy/batches` | `Stock.Manage` |
| POST | `/pharmacy/batches/{batchId}/adjustments` | `Stock.Manage` |
| GET | `/pharmacy/stock` | `Stock.Manage` |
| GET | `/pharmacy/stock/low` | `Stock.Manage` |
| GET | `/pharmacy/stock/expiring?days=90` | `Stock.Manage` |
| GET | `/pharmacy/stock-transactions?batchId=` | `Stock.Manage` |
| POST | `/pharmacy/dispensings` | `Prescriptions.Dispense` |
| GET | `/pharmacy/dispensings/{dispensingId}` | `Prescriptions.Dispense` |
| GET | `/pharmacy/dispensings/suggest-batches?prescriptionId=` | `Prescriptions.Dispense` (FEFO) |

## 10. Billing: `/billing`

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/billing/services` | auth |
| POST | `/billing/services` | `Services.Manage` |
| PUT | `/billing/services/{serviceId}` | `Services.Manage` |
| GET | `/billing/invoices?patientId=&status=&from=&to=` | `Invoices.Manage` |
| GET | `/billing/invoices/{invoiceId}` | `Invoices.Manage` |
| GET | `/billing/patients/{patientId}/billable-items` | `Invoices.Manage` (unbilled consultation/lab/dispensing items) |
| POST | `/billing/invoices` | `Invoices.Manage` |
| PUT | `/billing/invoices/{invoiceId}/items` | `Invoices.Manage` (draft only) |
| PATCH | `/billing/invoices/{invoiceId}/issue` | `Invoices.Manage` |
| PATCH | `/billing/invoices/{invoiceId}/cancel` | `Invoices.Manage` |
| POST | `/billing/invoices/{invoiceId}/payments` | `Payments.Record` |
| GET | `/billing/invoices/{invoiceId}/payments` | `Invoices.Manage` |
| POST | `/billing/payments/{paymentId}/refunds` | `Invoices.Refund` |
| GET | `/billing/invoices/{invoiceId}/pdf` | `Invoices.Manage` |

## 11. Dashboard and reports

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/dashboard/summary` | auth (cards filtered by permission) |
| GET | `/reports/patients?from=&to=` | `Reports.View` |
| GET | `/reports/appointments?from=&to=&doctorId=` | `Reports.View` |
| GET | `/reports/revenue?from=&to=` | `Reports.View` |
| GET | `/reports/outstanding` | `Reports.View` |
| GET | `/reports/lab?from=&to=` | `Reports.View` |
| GET | `/reports/stock` | `Reports.View` |

## 12. System

| Method | Endpoint | Permission |
|---|---|---|
| GET | `/health` | public (outside `/api/v1`) |
