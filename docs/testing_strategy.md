# Testing Strategy

**Goal:** confidence that the critical rules work, not 100% coverage. Test as we build each feature, not at the end.

---

## 1. Test pyramid

| Level | Tool | Tests | Speed |
|---|---|---|---|
| Unit | xUnit, FluentAssertions (or Shouldly), NSubstitute | Entity rules, handlers with fake repositories, validators, calculators | ms |
| Integration | `WebApplicationFactory` + SQL Server test database (Testcontainers or LocalDB) | Real HTTP → handler → EF → SQL; permissions; concurrency | seconds |
| Architecture | NetArchTest.Rules | Module boundaries and layer rules | ms |
| Frontend unit/component | Vitest + React Testing Library + MSW | Forms, hooks, guards, states | ms |
| End-to-end | Manual checklist (Playwright later) | Full patient journey | minutes |

Most tests are unit tests; a smaller set of integration tests covers each endpoint's happy path, one failure and its permissions.

---

## 2. Projects

```text
HMS.Api/tests/
├── Modules/Hms.Modules.{Module}.UnitTests/
├── Hms.IntegrationTests/
└── Hms.ArchitectureTests/
```

Test class: `{ClassUnderTest}Tests`. Test method: `Method_Scenario_ExpectedResult` (`naming_conventions.md` §2.4).

---

## 3. Must-have tests (mapped to business rules)

| Area | Test | Rule |
|---|---|---|
| Patients | Rejects future date of birth | BR-PAT-03 |
| Patients | Generates unique sequential patient numbers | BR-PAT-01 |
| Patients | Duplicate check warns, doesn't block | BR-PAT-04 |
| Appointments | Rejects overlapping booking | BR-APT-03 |
| Appointments | Two concurrent bookings for one slot → exactly one succeeds | BR-APT-03 |
| Appointments | Cancelled slot can be rebooked | BR-APT-05 |
| Appointments | Rejects booking outside schedule | BR-APT-02 |
| Appointments | Invalid status transitions rejected | BR-APT-07 |
| Clinical | Only assigned doctor can edit consultation | BR-CLN-01 |
| Clinical | At most one primary diagnosis | BR-CLN-03 |
| Lab | Cannot verify before submit | BR-LAB-02 |
| Lab | Technician cannot verify own result | BR-LAB-03 |
| Pharmacy | Rejects expired batch | BR-PHR-01 |
| Pharmacy | Rejects insufficient stock | BR-PHR-02 |
| Pharmacy | Partial dispensing updates status | BR-PHR-06 |
| Pharmacy | Failed dispensing leaves stock unchanged | BR-PHR-04 |
| Billing | Totals calculated correctly (discount, tax, rounding) | BR-BIL-01 |
| Billing | Partial payments update status | BR-BIL-06 |
| Billing | Rejects payment above balance | BR-BIL-03 |
| Billing | Rejects refund above refundable amount | BR-BIL-04 |
| Security | No token → 401; missing permission → 403 | BR-SEC-01/02 |
| Security | Refresh token rotation; reused token revokes chain | FR-IAM-03 |
| Architecture | Domain has no EF/ASP.NET references | NFR-11 |
| Architecture | Modules reference only other modules' Contracts | NFR-11 |

---

## 4. Integration test database

- A separate database (`HmsDb_Tests`), never the development database.
- Migrations are applied once per test run; data is reset between tests (Respawn).
- Each test seeds only what it needs, through the API or small builders.

---

## 5. Frontend

- Zod schemas: valid and invalid inputs.
- Forms: required fields, server validation errors displayed on fields.
- `ProtectedRoute` and `usePermission`: hidden/visible by permission.
- Data pages: loading, empty and error states (API mocked with MSW).

---

## 6. Manual end-to-end checklist (before each milestone merge)

1. Log in as each role and check the sidebar and blocked pages.
2. Register a patient, then search for them.
3. Book an appointment, try to double-book, then check in.
4. As the doctor: consultation, vitals, diagnosis, prescription, lab order, complete.
5. As lab staff: collect the sample, enter a result, verify it as another user.
6. As the pharmacist: dispense partially, then fully; check the stock ledger.
7. As the accountant: invoice, partial payment, full payment, refund.
8. Check the patient profile shows the whole history, and the audit log shows the actions.

---

## 7. Running tests

From `HMS.Api/`:

```powershell
dotnet test Hms.slnx
```

From `HMS.UI/`:

```powershell
npm test
```

All tests must pass before a commit is proposed.
