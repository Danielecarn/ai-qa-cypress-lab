# BUG-002 — Whitespace-Only Username Registration

## 1. Bug Information

| Attribute | Value |
|---|---|
| Bug ID | BUG-002 |
| Module | Authentication |
| Feature | User Registration |
| Defect type | Functional / Input Validation |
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

The application accepts registration requests containing a username composed exclusively of whitespace characters.

During backend validation, whitespace is removed without verifying whether the resulting username is empty. Consequently, a user record is persisted with an empty username despite the field being mandatory.

## 4. Preconditions

- The application is running locally.
- The tester is not authenticated.

## 5. Steps to Reproduce

1. Access the Sign In page.
2. Click the Sign Up link.
3. Enter a valid first name.
4. Enter a valid last name.
5. Enter only spaces in the Username field.
6. Enter a valid password.
7. Enter the matching password in the Confirm Password field.
8. Click Sign Up.
9. Inspect the newly created user record in the local database.

## 6. Expected Result

The application should reject usernames containing only whitespace, display appropriate validation feedback, and prevent the creation of the user record.

## 7. Actual Result

Registration is completed successfully.

Database inspection confirms that the newly created user has an empty username.

The following record was identified:

```json
{
  "id": "YSJNSzIjT",
  "username": "",
  "firstName": "teste",
  "lastName": "teste"
}
```

## 8. Impact

- Invalid user records are persisted.
- The mandatory username requirement is violated.
- Account identification and subsequent authentication may be compromised.
- Additional data integrity issues may occur in features that rely on usernames.

## 9. Evidence

- Session: SESSION-002.
- Observations: OBS-AUTH-REG-006; OBS-AUTH-REG-015.
- [Registration screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-006.png).
- [Database inspection log](../evidence/SESSION-002/database-inspection.log).

## 10. Root Cause Analysis

The frontend uses the Yup `required()` validation without explicitly rejecting whitespace-only usernames.

The backend applies `isString()` and `trim()` to the username but does not verify that the resulting string is non-empty.

The `createUser()` function persists the received username without additional validation.

### Source Code References

- `src/components/SignUpForm.tsx:49`
- `backend/validators.ts:42`
- `backend/helpers.ts:115`
- `backend/user-routes.ts:41-48`
- `backend/database.ts:178-202`

## 11. Suggested Resolution

- Reject whitespace-only usernames in the frontend.
- Validate that the username remains non-empty after backend normalization.
- Enforce mandatory username validation before persistence.
- Maintain consistent validation rules between frontend and backend.

## 12. Regression Test Candidates

- Register a user with a valid username.
- Attempt registration with an empty username.
- Attempt registration with a whitespace-only username.
- Verify that invalid usernames are not persisted.
- Verify appropriate validation feedback.
- Verify username normalization when leading or trailing spaces are submitted.

## 13. Traceability

| Artifact | Reference |
|---|---|
| Charter | CH-001 |
| Session | SESSION-002 |
| Finding | FIND-AUTH-003 |
| Requirement | REQ-AUTH-010 |
| Scenario | SCN-AUTH-007 |
| Edge case | EDGE-AUTH-005 |
| Observations | OBS-AUTH-REG-006; OBS-AUTH-REG-011; OBS-AUTH-REG-012; OBS-AUTH-REG-013; OBS-AUTH-REG-014; OBS-AUTH-REG-015 |