# BUG-005 — Whitespace-Only Bank Name Accepted

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-005 |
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

The application accepts bank names composed exclusively of
whitespace characters during bank account creation.

The minimum length validation considers whitespace characters
when evaluating the bank name.

Consequently, a bank account containing no meaningful bank name
can be created and persisted in the database.

## 4. Preconditions

- The application is running locally.
- The tester is authenticated.
- The tester has access to the Bank Accounts page.

## 5. Steps to Reproduce

1. Access the Bank Accounts page.
2. Click CREATE.
3. Enter exactly five space characters in the Bank Name field.
4. Enter `123456789` in the Routing Number field.
5. Enter `1234567890` in the Account Number field.
6. Click SAVE.
7. Inspect the newly created bank account in the local database.

## 6. Expected Result

The application should reject bank names containing only
whitespace characters.

Appropriate validation feedback should be displayed, and the
invalid bank account should not be persisted.

## 7. Actual Result

The application successfully creates a bank account containing
a whitespace-only bank name.

Database inspection confirms that five space characters were
persisted as the bank name.

The following record was identified:

```json
{
  "id": "izLqFZrXF",
  "userId": "uBmeaz5pX",
  "bankName": "     ",
  "routingNumber": "123456789",
  "accountNumber": "1234567890",
  "isDeleted": false
}
```

## 8. Impact

- Bank accounts without meaningful names are persisted.
- The mandatory bank name requirement is violated in practice.
- Users may have difficulty identifying registered bank accounts.
- Banking data quality and usability are compromised.

## 9. Evidence

- Session: SESSION-003.
- Observations: OBS-BA-019; OBS-BA-021; OBS-BA-022;
  OBS-BA-023; OBS-BA-024.
- [Database inspection log](../evidence/SESSION-003/database-inspection.log).

## 10. Root Cause Analysis

The frontend Yup validation schema applies minimum length and
mandatory field validation without explicitly rejecting
whitespace-only bank names.

The GraphQL creation operation accepts a non-null string and
does not apply additional whitespace validation before
persistence.

The database creation function persists the received bank name
without additional normalization or validation.

The REST validator applies string validation and trimming but
does not explicitly reject an empty value after normalization.

The behavior of whitespace-only bank names submitted directly
through REST was not independently verified during this session.

### Source Code References

- `src/components/BankAccountForm.tsx:9-18`
- `backend/graphql/schema.graphql:5-8`
- `backend/graphql/resolvers/Mutation.ts:4-6`
- `backend/database.ts:265-283`
- `backend/validators.ts:33-37`

## 11. Suggested Resolution

- Normalize bank names before validation.
- Reject bank names containing only whitespace.
- Apply the minimum length constraint after normalization.
- Enforce mandatory bank name validation before persistence.
- Maintain consistent validation across frontend, REST, and GraphQL.

## 12. Regression Test Candidates

- Create a bank account with a valid bank name.
- Reject an empty bank name.
- Reject a whitespace-only bank name.
- Reject bank names containing fewer than five meaningful characters.
- Verify bank names at the minimum length boundary.
- Verify normalization of leading and trailing whitespace.
- Verify that invalid bank names are not persisted.
- Verify appropriate validation feedback.
- Verify consistent validation across REST and GraphQL.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-002 |
| Session | SESSION-003 |
| Finding | FIND-BA-003 |
| Requirement | REQ-BA-006 |
| Scenario | SCN-BA-002 |
| Observations | OBS-BA-019; OBS-BA-021; OBS-BA-022; OBS-BA-023; OBS-BA-024 |