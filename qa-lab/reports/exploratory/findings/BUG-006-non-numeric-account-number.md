# BUG-006 — Non-Numeric Account Number Accepted

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-006 |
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

The application accepts bank account numbers containing
alphabetic characters and special characters.

The validation enforces a minimum length of nine characters
and a maximum length of twelve characters but does not
verify whether the submitted value contains only numeric digits.

Consequently, invalid account numbers are accepted and
persisted in the database.

## 4. Preconditions

- The application is running locally.
- The tester is authenticated.
- The tester has access to the Bank Accounts page.

## 5. Steps to Reproduce

1. Access the Bank Accounts page.
2. Click CREATE.
3. Enter a valid bank name.
4. Enter a valid nine-digit routing number.
5. Enter `abcdefghi` in the Account Number field.
6. Click SAVE.
7. Verify that the bank account appears in the account list.
8. Inspect the newly created record in the local database.
9. Repeat the scenario using `1234213@#as` as the account number.

## 6. Expected Result

The application should accept only account numbers composed
of nine to twelve numeric digits.

Account numbers containing alphabetic or special characters
should be rejected with appropriate validation feedback.

Invalid account numbers should not be persisted.

## 7. Actual Result

Bank accounts containing non-numeric account numbers are
successfully created.

Database inspection confirms the persistence of the following
invalid values:

| Record ID | Account Number |
|---|---|
| IAUNHQ0zd | abcdefghi |
| h520sKQeT | 1234213@#as |

Both values satisfy the length constraints but violate the
candidate numeric-only validation requirement.

## 8. Impact

- Invalid bank account identifiers are persisted.
- Banking data integrity is compromised.
- Downstream operations requiring valid account numbers may fail.
- Invalid records may require subsequent correction.

## 9. Evidence

- Session: SESSION-003.
- Observations: OBS-BA-003; OBS-BA-016; OBS-BA-017;
  OBS-BA-019; OBS-BA-020; OBS-BA-022; OBS-BA-023;
  OBS-BA-024.
- [Database inspection log](../evidence/SESSION-003/database-inspection.log).

## 10. Root Cause Analysis

The frontend Yup validation schema applies minimum length,
maximum length, and mandatory field validation without
enforcing a numeric-only format.

The GraphQL schema accepts the account number as a non-null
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

- Enforce a numeric-only account number format.
- Maintain the existing length constraints.
- Apply equivalent validation to backend creation operations.
- Reject invalid account numbers before persistence.
- Preserve leading zeros by retaining the string representation.
- Maintain consistent validation across REST and GraphQL.

## 12. Regression Test Candidates

- Create a bank account with a valid numeric account number.
- Accept account numbers containing nine numeric digits.
- Accept account numbers containing twelve numeric digits.
- Reject account numbers containing fewer than nine digits.
- Reject account numbers containing more than twelve digits.
- Reject alphabetic account numbers.
- Reject mixed alphanumeric account numbers.
- Reject account numbers containing special characters.
- Preserve leading zeros in valid account numbers.
- Verify that invalid account numbers are not persisted.
- Verify consistent validation across REST and GraphQL.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-002 |
| Session | SESSION-003 |
| Finding | FIND-BA-004 |
| Requirement | REQ-BA-008 |
| Scenario | SCN-BA-004 |
| Observations | OBS-BA-003; OBS-BA-016; OBS-BA-017; OBS-BA-019; OBS-BA-020; OBS-BA-022; OBS-BA-023; OBS-BA-024 |