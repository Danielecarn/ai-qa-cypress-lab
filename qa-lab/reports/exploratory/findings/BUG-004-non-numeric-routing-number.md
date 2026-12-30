# BUG-004 — Non-Numeric Routing Number Accepted

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-004 |
| Module | Bank Accounts |
| Feature | Bank Account Creation |
| Defect type | Functional / Input Validation |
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

The application accepts routing numbers containing alphabetic
characters and special characters during bank account creation.

The validation checks whether the routing number contains exactly
nine characters but does not verify whether those characters are
numeric digits.

Consequently, invalid routing numbers are accepted and persisted
in the database.

## 4. Preconditions

- The application is running locally.
- The tester is authenticated.
- The tester has access to the Bank Accounts page.

## 5. Steps to Reproduce

1. Access the Bank Accounts page.
2. Click CREATE.
3. Enter a valid bank name.
4. Enter `abcdefghi` in the Routing Number field.
5. Enter a valid numeric account number.
6. Click SAVE.
7. Verify that the bank account appears in the account list.
8. Inspect the newly created record in the local database.
9. Repeat the scenario using `123asd@#$` as the routing number.

## 6. Expected Result

The application should accept only routing numbers composed of
exactly nine numeric digits.

Routing numbers containing alphabetic or special characters
should be rejected with appropriate validation feedback, and
invalid records should not be persisted.

## 7. Actual Result

Bank accounts containing non-numeric routing numbers are
successfully created.

Database inspection confirms the persistence of the following
invalid values:

| Record ID | Routing Number |
|---|---|
| hUw5cwKfP | abcdefghi |
| YfVDZ9APl | 123asd@#$ |

Both values satisfy the length constraint but violate the
candidate numeric-only validation requirement.

## 8. Impact

- Invalid banking information is persisted.
- Routing number data integrity is compromised.
- Downstream operations relying on valid routing numbers may fail.
- Invalid records may require subsequent correction.

## 9. Evidence

- Session: SESSION-003.
- Observations: OBS-BA-003; OBS-BA-014; OBS-BA-015;
  OBS-BA-019; OBS-BA-020; OBS-BA-022; OBS-BA-023;
  OBS-BA-024.
- [Database inspection log](../evidence/SESSION-003/database-inspection.log).

## 10. Root Cause Analysis

The frontend Yup validation schema applies a length constraint
and mandatory field validation to the routing number but does
not enforce a numeric-only format.

The GraphQL schema accepts the routing number as a non-null
string without additional format constraints.

The GraphQL creation resolver delegates persistence to the
database layer without explicit numeric validation.

The REST validator also lacks numeric-only validation, although
invalid REST creation requests were not independently verified
during this session.

### Source Code References

- `src/components/BankAccountForm.tsx:9-18`
- `backend/graphql/schema.graphql:5-8`
- `backend/graphql/resolvers/Mutation.ts:4-6`
- `backend/database.ts:265-283`
- `backend/validators.ts:33-37`

## 11. Suggested Resolution

- Enforce exactly nine numeric digits in the frontend.
- Apply equivalent validation to backend creation operations.
- Reject invalid routing numbers before persistence.
- Preserve leading zeros by retaining the string representation.
- Maintain consistent validation rules across REST and GraphQL.

## 12. Regression Test Candidates

- Create a bank account with a valid nine-digit routing number.
- Reject an empty routing number.
- Reject routing numbers containing fewer than nine digits.
- Reject routing numbers containing more than nine digits.
- Reject alphabetic routing numbers.
- Reject mixed alphanumeric routing numbers.
- Reject routing numbers containing special characters.
- Preserve leading zeros in valid routing numbers.
- Verify that invalid routing numbers are not persisted.
- Verify consistent validation across REST and GraphQL.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-002 |
| Session | SESSION-003 |
| Finding | FIND-BA-001 |
| Requirement | REQ-BA-007 |
| Scenario | SCN-BA-003 |
| Observations | OBS-BA-003; OBS-BA-014; OBS-BA-015; OBS-BA-019; OBS-BA-020; OBS-BA-022; OBS-BA-023; OBS-BA-024 |