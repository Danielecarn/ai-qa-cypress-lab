# BUG-009 — Duplicate Bank Account Number Accepted

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-009 |
| Module | Bank Accounts |
| Feature | Bank Account Creation |
| Defect type | Functional / Data Integrity |
| Severity | Medium |
| Priority | Medium |
| Status | Open |
| Reported by | Daniele Carnauba |
| Report date | 2026-12-30 |
| Detection method | Exploratory Testing |
| Reproduction status | Confirmed |

## 2. Environment

| Attribute | Value |
|---|---|
| Application | Cypress Real World App |
| Environment | Local development |
| Browser | Google Chrome |
| Operating system | macOS |
| Frontend URL | http://localhost:3000 |
| Backend URL | http://localhost:3001 |

## 3. Description

The application allows an authenticated user to register
multiple active bank accounts containing the same account number.

No explicit account number uniqueness validation was identified
in the inspected frontend or backend creation paths.

Consequently, multiple records containing identical banking
details are accepted and persisted with different record IDs,
violating the account number uniqueness requirement established
for this laboratory.

## 4. Preconditions

- The application is running locally.
- The tester is authenticated.
- The tester has access to the Bank Accounts page.
- The authenticated user has an existing active bank account.

## 5. Steps to Reproduce

1. Access the Bank Accounts page.
2. Click CREATE.
3. Enter a valid bank name.
4. Enter a valid routing number.
5. Enter an account number already associated with an active
   bank account belonging to the authenticated user.
6. Click SAVE.
7. Verify whether the new bank account appears in the account list.
8. Repeat the registration using identical banking details.
9. Inspect the corresponding records in the local database.

## 6. Expected Result

The application should prevent the registration of an active
bank account when the same account number is already associated
with another active bank account belonging to the authenticated
user.

Appropriate validation feedback should be displayed, and no
duplicate bank account record should be persisted.

## 7. Actual Result

Multiple bank accounts containing identical banking details
were successfully created for the same authenticated user.

Database inspection confirmed three active records containing
identical banking details and different record IDs.

| Record ID | Account Number | Deleted |
|---|---|---|
| ux7tYNAkL | 1234213@#as | false |
| nHXd0RvOz | 1234213@#as | false |
| _-cOy49tL | 1234213@#as | false |

All three records belong to the same user.

The account number used during the exploratory reproduction
also contains invalid characters, which are documented
separately in BUG-006.

The observed records demonstrate that identical account
numbers can be persisted multiple times for the same user.

## 8. Impact

- Duplicate banking information is persisted.
- Bank account data integrity is compromised.
- Multiple records may represent the same bank account.
- Account selection may become ambiguous for the user.
- Duplicate records may require subsequent correction.
- Downstream operations may be affected by inconsistent
  bank account identification.

## 9. Evidence

- Session: SESSION-003.
- Observations: OBS-BA-004; OBS-BA-019; OBS-BA-020;
  OBS-BA-024; OBS-BA-025.
- [Database inspection log](../evidence/SESSION-003/database-inspection.log).

## 10. Root Cause Analysis

The frontend Yup validation schema applies required-field
and string length constraints but does not enforce account
number uniqueness.

The GraphQL creation resolver delegates account creation
to the database layer without explicitly checking whether
the account number already exists for the authenticated user.

The database creation function generates a new record ID
and persists the supplied banking details without performing
duplicate account number detection.

The REST creation validator also lacks explicit uniqueness
validation. Duplicate registration through direct REST requests
was not independently verified during this session.

### Source Code References

- `src/components/BankAccountForm.tsx:9-18`
- `backend/graphql/resolvers/Mutation.ts:4-6`
- `backend/database.ts:258-283`
- `backend/bankaccount-routes.ts:41-48`
- `backend/validators.ts:33-37`

## 11. Suggested Resolution

- Enforce account number uniqueness among active bank accounts
  belonging to the same user.
- Implement centralized backend uniqueness validation before
  persisting new bank account records.
- Display appropriate validation feedback when a duplicate
  account number is submitted.
- Prevent duplicate records from being persisted.
- Maintain consistent uniqueness validation across REST
  and GraphQL creation operations.
- Define the applicable business rules for account number
  reuse after soft deletion and across different users.

## 12. Regression Test Candidates

- Create a bank account using a unique valid account number.
- Reject registration using an account number already associated
  with an active bank account belonging to the same user.
- Reject duplicate account numbers when all banking details
  are identical.
- Reject duplicate account numbers when the bank name differs.
- Reject duplicate account numbers when the routing number differs.
- Accept distinct valid account numbers for the same user.
- Verify that appropriate validation feedback is displayed.
- Verify that duplicate records are not persisted.
- Verify consistent uniqueness validation across REST and GraphQL.

Additional regression scenarios involving different users and
previously deleted bank accounts require business rule confirmation.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-002 |
| Session | SESSION-003 |
| Finding | FIND-BA-002 |
| Requirement | REQ-BA-016 |
| Scenario | SCN-BA-005 |
| Edge Case | EDGE-BA-006 |
| Observations | OBS-BA-004; OBS-BA-019; OBS-BA-020; OBS-BA-024; OBS-BA-025 |