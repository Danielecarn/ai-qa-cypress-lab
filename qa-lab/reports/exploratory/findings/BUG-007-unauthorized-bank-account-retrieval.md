# BUG-007 — Unauthorized Cross-User Bank Account Retrieval

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-007 |
| Module | Bank Accounts |
| Feature | Bank Account Retrieval |
| Defect type | Security / Authorization |
| Security category | OWASP API1:2023 — Broken Object Level Authorization (BOLA) |
| Severity | High |
| Priority | High |
| Status | Open |
| Reported by | Daniele Carnauba |
| Report date | 2026-12-30 |
| Detection method | Exploratory Testing / Static Analysis / API Testing |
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
| API endpoint | GET /bankAccounts/:bankAccountId |

## 3. Description

The REST bank account retrieval endpoint does not enforce
resource ownership validation.

An authenticated user can retrieve a bank account belonging
to another user.

Although authentication is enforced and the Bank Accounts
interface correctly isolates accounts by user, the individual
REST retrieval operation does not enforce equivalent
authorization restrictions.

This behavior represents a Broken Object Level Authorization
(BOLA) vulnerability.

## 4. Preconditions

- The application is running locally.
- Two distinct synthetic test users are available.
- A bank account belonging to the first user exists.
- The second user has an authenticated session.
- Testing is restricted to the authorized local laboratory.

### Test Data

| Attribute | Value |
|---|---|
| Account owner | Heath93 |
| Owner user ID | uBmeaz5pX |
| Non-owner | Arvilla_Hegmann |
| Non-owner user ID | GjWovtg2hr |
| Target bank account | QA Auth Read Bank |
| Target account ID | W7nU9i_al |

## 5. Steps to Reproduce

The defect was reproduced through a controlled API authorization
test using synthetic accounts in the local environment.

The test included three independent scenarios:

1. Authenticated retrieval of an account belonging to the
   current user.
2. Unauthenticated account retrieval.
3. Authenticated retrieval of an account belonging to a
   different test user.

The HTTP response status, returned account identifier, and
returned owner identifier were recorded for comparison.

The execution results are available in the associated
verification log and screenshot.

## 6. Expected Result

The REST API should enforce both authentication and resource
ownership validation.

Authenticated users should be permitted to retrieve only
bank accounts they are authorized to access.

Unauthenticated requests should be rejected with HTTP 401.

Authenticated requests targeting another user's bank account
should be rejected with HTTP 403 or HTTP 404, according to
the application's authorization policy.

Unauthorized account information should not be returned.

## 7. Actual Result

The API correctly rejects unauthenticated requests but
allows an authenticated user to retrieve an account belonging
to another user.

The following results were recorded:

| Scenario | HTTP Status | Returned Owner | Result |
|---|---|---|---|
| Positive control - Own account | 200 | GjWovtg2hr | PASS |
| Negative control - Unauthenticated | 401 | None | PASS |
| Cross-user account retrieval | 200 | uBmeaz5pX | FAIL |

The cross-user request returned the account identifier and
bank name belonging to Heath93 while the authenticated
session belonged to Arvilla_Hegmann.

Execution date: 2026-12-30T20:00:46.557Z.

## 8. Impact

- Resource ownership restrictions are bypassed.
- Bank account information is exposed to unauthorized users.
- Confidentiality and user data isolation are compromised.
- The API authorization behavior is inconsistent with the
  user interface restrictions.

Potential authorization weaknesses were also identified
through static analysis of REST and GraphQL deletion operations.

However, those operations were not verified at runtime and
are outside the confirmed scope of this bug report.

## 9. Evidence

- Session: SESSION-003.
- Observations: OBS-BA-026; OBS-BA-027; OBS-BA-028;
  OBS-BA-029; OBS-BA-045; OBS-BA-046; OBS-BA-047;
  OBS-BA-048.
- [Authorization test setup](../evidence/SESSION-003/authorization-test-setup.log).
- [Owner account listing](../evidence/SESSION-003/SESSION-003-BA-045-owner.png).
- [Non-owner account listing](../evidence/SESSION-003/SESSION-003-BA-045-non-owner.png).
- [REST authorization screenshot](../evidence/SESSION-003/SESSION-003-BA-046-rest-retrieval.png).
- [REST authorization verification log](../evidence/SESSION-003/rest-authorization-read-verification.log).

## 10. Root Cause Analysis

The REST bank account retrieval route applies authentication
middleware and account identifier validation.

However, the route retrieves the bank account using its
identifier without explicitly verifying whether the account
belongs to the authenticated user.

The `getBankAccountById()` function performs a lookup based
on the account identifier rather than combining the account
identifier with the authenticated user's identity.

The authentication middleware establishes the user's
authenticated identity but does not independently enforce
resource ownership.

Consequently, authentication succeeds while object-level
authorization is not enforced by the retrieval operation.

### Source Code References

- `backend/bankaccount-routes.ts:26-39`
- `backend/helpers.ts:98-113`
- `backend/database.ts:121-129`
- `backend/database.ts:251-256`

## 11. Suggested Resolution

- Enforce resource ownership validation before returning
  bank account information.
- Scope individual account retrieval to the authenticated
  user's authorized resources.
- Reject unauthorized access without exposing account details.
- Apply a consistent object-level authorization policy.
- Review equivalent authorization requirements for REST
  and GraphQL deletion operations.

## 12. Regression Test Candidates

- Verify successful retrieval of an account by its owner.
- Verify rejection of unauthenticated account retrieval.
- Verify rejection of cross-user account retrieval.
- Verify that unauthorized responses do not expose
  bank account information.
- Verify ownership of every account returned by REST listing.
- Verify ownership of every account returned by GraphQL listing.
- Verify authorization enforcement for REST deletion.
- Verify authorization enforcement for GraphQL deletion.

The deletion scenarios are deferred regression candidates
and do not represent confirmed deletion vulnerabilities.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-002 |
| Session | SESSION-003 |
| Finding | FIND-BA-005 |
| Requirement | REQ-BA-015 |
| Scenario | SCN-BA-009 |
| Exploratory scenario | EXP-BA-012b |
| Observations | OBS-BA-026; OBS-BA-027; OBS-BA-028; OBS-BA-029; OBS-BA-045; OBS-BA-046; OBS-BA-047; OBS-BA-048 |