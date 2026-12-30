# BUG-001 — Duplicate Username Registration

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-001 |
| Module | Authentication |
| Feature | User Registration |
| Defect type | Functional / Data Integrity |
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

The application allows new users to register with a username that already exists in the database.

The registration process creates a separate user record with a unique ID but an identical username. During authentication, the application retrieves the first matching user, resulting in ambiguity in account identification.

## 4. Preconditions

- The application is running locally.
- The database contains an existing user with the username `Heath93`.
- The tester is not authenticated.

## 5. Steps to Reproduce

1. Access the Sign In page.
2. Click the Sign Up link.
3. Enter a valid first name.
4. Enter a valid last name.
5. Enter `Heath93` in the Username field.
6. Enter the same password as the existing test account.
7. Enter the matching password in the Confirm Password field.
8. Click Sign Up.
9. Inspect the registered users in the local database.
10. Attempt to sign in using the submitted credentials.

## 6. Expected Result

The application should reject registration with an existing username, display appropriate validation feedback, and prevent the creation of a duplicate user record.

## 7. Actual Result

The application redirects the user to the Sign In page without displaying a success or error message.

Database inspection confirms that two users share the same username but have different IDs.

| User ID | Username |
|---|---|
| uBmeaz5pX | Heath93 |
| VANly6PmK | Heath93 |

Authentication using the submitted credentials accesses the original account rather than the newly registered account.

## 8. Impact

- Duplicate usernames compromise user data integrity.
- Authentication becomes ambiguous when multiple accounts share the same username.
- Newly registered users may be unable to access their intended accounts.

## 9. Evidence

- Session: SESSION-002.
- Observations: OBS-AUTH-REG-002; OBS-AUTH-REG-015.
- [Database inspection log](../evidence/SESSION-002/database-inspection.log).

## 10. Root Cause Analysis

The frontend validates username presence but does not explicitly check username uniqueness.

The backend validates the username type and trims whitespace without checking whether the username already exists.

The `createUser()` function creates a new user record, and `saveUser()` appends it to the database without enforcing username uniqueness.

During authentication, `getUserBy()` uses `getBy()`, which relies on `find()` to retrieve the first matching record.

### Source Code References

- `src/components/SignUpForm.tsx:46-55`
- `backend/validators.ts:39-51`
- `backend/user-routes.ts:41-48`
- `backend/database.ts:121-129`
- `backend/database.ts:178-202`
- `backend/auth.ts`

## 11. Suggested Resolution

- Enforce username uniqueness at the backend level.
- Reject duplicate registration requests before persisting user records.
- Display appropriate validation feedback on the registration form.
- Define whether username uniqueness is case-sensitive or case-insensitive.
- Consider a persistence-level uniqueness constraint where supported.

## 12. Regression Test Candidates

- Register a user with a unique username.
- Attempt registration with an existing username.
- Verify that duplicate registration does not create a new record.
- Verify appropriate validation feedback.
- Verify that authentication identifies the intended account.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-001 |
| Session | SESSION-002 |
| Finding | FIND-AUTH-002 |
| Requirement | REQ-AUTH-007 |
| Scenarios | SCN-AUTH-006; SCN-AUTH-011 |
| Edge cases | EDGE-AUTH-003; EDGE-AUTH-004 |
| Observations | OBS-AUTH-REG-002; OBS-AUTH-REG-011; OBS-AUTH-REG-012; OBS-AUTH-REG-013; OBS-AUTH-REG-014; OBS-AUTH-REG-015 |