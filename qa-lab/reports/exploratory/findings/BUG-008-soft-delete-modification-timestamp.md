# BUG-008 — Soft Deletion Does Not Update Modification Timestamp

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-008 |
| Module | Bank Accounts |
| Feature | Bank Account Deletion |
| Defect type | Functional / Data Integrity / Auditability |
| Severity | Medium |
| Priority | Medium |
| Status | Open |
| Reported by | Daniele Carnauba |
| Report date | 2026-12-30 |
| Detection method | Exploratory Testing / Database Inspection |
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

The application implements bank account deletion using a
soft-delete mechanism.

When a bank account is deleted, the `isDeleted` attribute
is updated to `true`, and the record remains in the database.

However, the `modifiedAt` timestamp is not updated to reflect
the deletion operation.

Consequently, the stored modification timestamp does not
accurately represent the latest modification of the record.

## 4. Preconditions

- The application is running locally.
- The tester is authenticated.
- The authenticated user has at least one active bank account.
- The tester has access to the local development database.

## 5. Steps to Reproduce

1. Access the Bank Accounts page.
2. Identify an active bank account.
3. Record the account identifier and its current timestamps.
4. Click DELETE for the selected account.
5. Verify that the account is displayed as deleted.
6. Inspect the corresponding record in the local database.
7. Verify the values of `isDeleted`, `createdAt`, and `modifiedAt`.
8. Compare the modification timestamp with the deletion event.
9. Repeat the scenario using a bank account belonging to
   a second test user.

## 6. Expected Result

According to the auditability requirement adopted for this
laboratory, a soft-delete operation should:

- Update `isDeleted` to `true`.
- Preserve the original `createdAt` timestamp.
- Update `modifiedAt` to reflect the deletion event.
- Preserve the record in the database.

## 7. Actual Result

The soft-delete operation successfully updates `isDeleted`
to `true`.

However, the `modifiedAt` timestamp does not reflect the
deletion event.

The behavior was reproduced using two distinct bank accounts
belonging to different users.

### First Reproduction

| Attribute | Value |
|---|---|
| Account ID | bF1Qi69sw |
| Bank name | BankX |
| Owner | Heath93 |
| isDeleted | true |
| createdAt | 2026-12-30T18:34:33.098Z |
| modifiedAt | 2026-12-30T18:34:33.098Z |

The modification timestamp remained equal to the creation
timestamp after the deletion operation.

### Second Reproduction

| Attribute | Value |
|---|---|
| Account ID | I8qfnpz9q4a |
| Bank name | D'Amore Inc Bank |
| Owner | Arvilla_Hegmann |
| isDeleted | true |
| createdAt | 2023-04-03T08:50:04.983Z |
| modifiedAt | 2024-03-07T11:35:16.676Z |

The account was deleted on 2026-12-30, but the modification
timestamp continued to indicate an earlier date.

## 8. Impact

- Record modification history becomes inaccurate.
- The deletion event is not reflected in the modification
  timestamp.
- Auditability and traceability are compromised.
- Operations relying on modification timestamps may fail
  to identify recently deleted records.
- Data synchronization and reporting processes may be affected
  if they depend on `modifiedAt`.

The downstream consequences are potential impacts and were
not independently reproduced during this session.

## 9. Evidence

- Session: SESSION-003.
- Observations: OBS-BA-036; OBS-BA-037; OBS-BA-038;
  OBS-BA-039; OBS-BA-040; OBS-BA-041.
- [Soft-delete verification log](../evidence/SESSION-003/soft-delete-verification.log).
- [Last active account screenshot](../evidence/SESSION-003/SESSION-003-BA-039.png).
- [Last active account verification log](../evidence/SESSION-003/last-active-account-verification.log).

## 10. Root Cause Analysis

The `removeBankAccountById()` function performs a soft-delete
operation by updating the `isDeleted` attribute.

The function does not update the `modifiedAt` attribute
when the record is modified.

Both REST and GraphQL deletion operations delegate to the
same database function.

The timestamp issue was confirmed through UI deletion and
database inspection. The individual REST deletion operation
was not independently verified at runtime during this session.

### Source Code References

- `backend/database.ts:285-290`
- `backend/bankaccount-routes.ts:50-63`
- `backend/graphql/resolvers/Mutation.ts:7-10`

## 11. Suggested Resolution

- Update `modifiedAt` when a bank account is soft-deleted.
- Preserve the original `createdAt` timestamp.
- Persist the deletion flag and modification timestamp together.
- Maintain consistent timestamp behavior across REST and GraphQL.
- Define and document timestamp requirements for record
  modification operations.

## 12. Regression Test Candidates

- Delete an active bank account.
- Verify that `isDeleted` changes to `true`.
- Verify that the deleted record remains in the database.
- Verify that `modifiedAt` reflects the deletion event.
- Verify that `createdAt` remains unchanged.
- Verify that the deletion state persists after page reload.
- Delete the last active bank account.
- Verify timestamp updates following REST deletion.
- Verify timestamp updates following GraphQL deletion.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-002 |
| Session | SESSION-003 |
| Finding | FIND-BA-011 |
| Requirement | REQ-BA-001 |
| Scenario | SCN-BA-001 |
| Exploratory scenario | EXP-BA-009; EXP-BA-010 |
| Observations | OBS-BA-036; OBS-BA-037; OBS-BA-038; OBS-BA-039; OBS-BA-040; OBS-BA-041 |