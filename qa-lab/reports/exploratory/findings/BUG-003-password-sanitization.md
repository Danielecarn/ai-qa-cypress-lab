# BUG-003 — Password Sanitization Causes Authentication Failure

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-003 |
| Module | Authentication |
| Feature | User Registration and Sign In |
| Defect type | Functional / Input Validation / Security-related |
| Severity | High |
| Priority | High |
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

The registration form accepts passwords composed exclusively of whitespace when the minimum length requirement is satisfied.

The backend removes whitespace from the submitted password without revalidating its length or content. The resulting empty string is hashed and persisted.

Consequently, authentication fails when the user submits the original password accepted during registration.

## 4. Preconditions

- The application is running locally.
- The tester is not authenticated.
- A username that does not already exist is available for registration.

## 5. Steps to Reproduce

1. Access the Sign In page.
2. Click the Sign Up link.
3. Enter a valid first name.
4. Enter a valid last name.
5. Enter a unique username.
6. Enter exactly four spaces in the Password field.
7. Enter exactly four spaces in the Confirm Password field.
8. Click Sign Up.
9. Access the Sign In page.
10. Enter the registered username.
11. Enter the same four spaces in the Password field.
12. Click Sign In.

## 6. Expected Result

The application should reject passwords that violate the defined password policy.

If a password is accepted during registration, its value should be preserved consistently during hashing and authentication.

The application should not create an account whose stored password differs from the password accepted during registration.

## 7. Actual Result

Registration is completed successfully.

Authentication using the original four-space password fails, displaying the following message:

> Username or password is invalid

A subsequent bcrypt comparison against the persisted password hash returned:

```json
{
  "matchesFourSpaces": false,
  "matchesEmptyPassword": true
}
```

This confirms that the persisted hash corresponds to an empty string rather than the password submitted during registration.

## 8. Impact

- Users may be unable to authenticate using their registered credentials.
- The minimum password length requirement is not consistently enforced.
- Password sanitization changes the submitted credential.
- An account is created with a password hash corresponding to an empty string.
- Frontend and backend validation rules are inconsistent.

## 9. Evidence

- Session: SESSION-002.
- Observations: OBS-AUTH-REG-009; OBS-AUTH-REG-016; OBS-AUTH-REG-017.
- [Password hash verification log](../evidence/SESSION-002/password-hash-verification.log).
- Authentication error observed during manual execution: "Username or password is invalid".

## 10. Root Cause Analysis

The frontend validates password presence and a minimum length of four characters. It does not explicitly reject whitespace-only passwords.

The backend applies `trim()` to the password without subsequently validating its length or content.

The `createUser()` function hashes the sanitized password using bcrypt.

For the tested input, the backend transforms four spaces into an empty string before hashing.

Authentication using the original password subsequently fails because it does not correspond to the persisted password hash.

### Source Code References

- `src/components/SignUpForm.tsx:50-55`
- `backend/validators.ts:43`
- `backend/helpers.ts:115`
- `backend/user-routes.ts:41-48`
- `backend/database.ts:178-202`
- `backend/auth.ts`

## 11. Suggested Resolution

- Avoid silently trimming or modifying submitted passwords.
- Define an explicit password validation policy.
- Enforce password validation independently at the backend level.
- Reject passwords that violate the defined policy before hashing.
- Ensure consistency between registration and authentication behavior.

## 12. Regression Test Candidates

- Verify registration with passwords containing three, four, and five characters.
- Attempt registration with a whitespace-only password.
- Verify that invalid passwords do not result in persisted user records.
- Verify authentication using the original accepted password.
- Verify that password handling does not silently modify accepted credentials.
- Verify backend password validation through direct API requests.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-001 |
| Session | SESSION-002 |
| Finding | FIND-AUTH-004 |
| Requirement | REQ-AUTH-013 |
| Scenarios | SCN-AUTH-009; SCN-AUTH-010 |
| Edge case | EDGE-AUTH-006 |
| Observations | OBS-AUTH-REG-009; OBS-AUTH-REG-011; OBS-AUTH-REG-012; OBS-AUTH-REG-013; OBS-AUTH-REG-014; OBS-AUTH-REG-016; OBS-AUTH-REG-017 |