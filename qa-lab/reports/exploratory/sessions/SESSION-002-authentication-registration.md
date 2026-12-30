# Exploratory Testing Session — Authentication

## 1. Session Information

| Attribute | Value |
|---|---|
| Session ID | SESSION-002 |
| Charter ID | CH-001 |
| Module | Authentication |
| Tester | Daniele Carnauba |
| Execution date | 2026-12-30 |
| Start time | 12:50 |
| End time | 13:30 |
| Planned duration | 30 minutes |
| Actual duration | 40 minutes |
| Browser | Google Chrome |
| Environment | Local development |
| Status | Completed |
| Template provenance | AI-assisted |
| Observation provenance | Manual execution |

## 2. Session Objective

Explore user registration workflows and authentication edge cases,
with particular attention to required-field validation, username
uniqueness, whitespace handling, password validation, and session
invalidation across multiple browser tabs.

Identify potential defects and automated test coverage gaps,
investigate unexpected behavior through source code and database
inspection, and document findings to support future regression
testing and AI-assisted quality engineering activities.

## 3. Preconditions

- Application is running in the local development environment.
- Frontend is available at http://localhost:3000.
- Backend is available at http://localhost:3001.
- Google Chrome is available for manual testing.
- Existing test accounts and valid credentials are available.
- The registration page is accessible.
- The initial test data state is known.
- The local database is accessible for user record inspection.
- Frontend and backend source code are available for inspection.
- Node.js and project dependencies are available for technical
  verification.
- Multiple browser tabs can be opened to evaluate session
  invalidation.
- Test user creation is permitted in the local environment.

## 4. Exploration Log

| Observation ID | Action | Test Data | Expected Behavior | Actual Behavior | Classification | Evidence |
|---|---|---|---|---|---|---|
| OBS-AUTH-REG-001 | Click the Sign Up link on the Sign In page. | Unauthenticated user. | Navigate to the registration page. | The registration page was displayed successfully. | PASS | [Screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-001.png) |
| OBS-AUTH-REG-002 | Register a new user with an existing username and attempt to authenticate. | Existing username; valid registration fields. | Reject duplicate usernames and display appropriate feedback. | Registration redirected to the Sign In page without success or error feedback. The database contained two users with the same username and different IDs. Authentication accessed the original account. | CONFIRMED_DEFECT | [Database inspection log](../evidence/SESSION-002/database-inspection.log) |
| OBS-AUTH-REG-003 | Click the Sign In link on the registration page. | Unauthenticated user. | Navigate to the Sign In page. | The Sign In page was displayed successfully. | PASS | [Screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-003.png) |
| OBS-AUTH-REG-004 | Submit the registration form with empty required fields and interact with individual empty fields. | Empty registration fields. | Prevent registration and display required-field validation messages. | Required-field validation messages were displayed for first name, last name, username, password, and password confirmation. | PASS | [Screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-004.png) |
| OBS-AUTH-REG-005 | Register a user with names containing spaces. | Names containing non-whitespace characters and spaces. | Accept valid names containing spaces. | Registration was completed successfully. | PASS | [Screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-005.png) |
| OBS-AUTH-REG-006 | Register a user with a username containing only whitespace. | Whitespace-only username; valid first and last names. | Reject usernames without meaningful characters. | Registration was completed successfully. Subsequent database inspection confirmed that the username was stored as an empty string. | CONFIRMED_DEFECT | [Screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-006.png); [Database inspection log](../evidence/SESSION-002/database-inspection.log); OBS-AUTH-REG-015 |
| OBS-AUTH-REG-007 | Evaluate password length boundary values during registration. | Password lengths: 3, 4, and 5 characters. | Reject passwords shorter than four characters and accept passwords containing four or more characters when other validation rules are satisfied. | A three-character password was rejected with the message "Password must contain at least 4 characters". Registration was completed successfully using passwords containing four and five characters. | PASS | [Screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-007.png); Manual execution for four- and five-character passwords |
| OBS-AUTH-REG-008 | Enter different values in the password and confirmation fields. | Non-matching passwords. | Reject mismatched passwords and display validation feedback. | The message "Password does not match" was displayed. | PASS | [Screenshot](../evidence/SESSION-002/SESSION-002-AUTH-REG-008.png) |
| OBS-AUTH-REG-009 | Register a user with a password containing only whitespace. | Whitespace-only password. | Reject passwords containing no non-whitespace characters, subject to the password policy. | Registration was completed successfully. Subsequent verification confirmed that the password was transformed into an empty string before hashing. | CONFIRMED_DEFECT | Manual observation; [Password hash verification log](../evidence/SESSION-002/password-hash-verification.log); OBS-AUTH-REG-016 |
| OBS-AUTH-REG-010 | Log out from one browser tab while another authenticated tab remains open. | Two authenticated tabs in the same browser. | The other tab should no longer provide authenticated access. | The other tab redirected to the Sign In page. | PASS | Manual observation |
| OBS-AUTH-REG-011 | Inspect the registration form validation schema. | src/components/SignUpForm.tsx | Identify the validation rules associated with the observed registration behavior. | The schema validates required fields, minimum password length, and password confirmation. No explicit whitespace-only validation or username uniqueness check was identified in the inspected schema. | OBSERVATION | src/components/SignUpForm.tsx:46-55 |
| OBS-AUTH-REG-012 | Inspect backend registration, user persistence, and authentication lookup functions. | backend/user-routes.ts; backend/database.ts; backend/auth.ts | Identify the implementation associated with duplicate usernames and whitespace-only registration fields. | The createUser function generates unique identifiers and persists new records without an explicit username uniqueness check. The saveUser function appends records, and the getBy function returns the first matching record. Names are assigned directly, and passwords are hashed without additional validation inside createUser. | OBSERVATION | backend/user-routes.ts:41-48; backend/database.ts:121-129,178-202; backend/auth.ts:12-25 |
| OBS-AUTH-REG-013 | Inspect backend registration validation and sanitization rules. | backend/validators.ts | Identify validation rules associated with duplicate usernames and whitespace-only registration fields. | The backend validates field existence and data types and applies whitespace trimming. No explicit username uniqueness check, non-empty validation after trimming, or minimum password length validation was identified in the inspected validators. | OBSERVATION | backend/validators.ts:24-31,39-51 |
| OBS-AUTH-REG-014 | Inspect the backend validation middleware. | backend/helpers.ts | Determine how registration validation errors are handled. | The middleware executes the supplied validators, collects validation errors, and returns HTTP 422 when errors are present. Otherwise, the request proceeds to the next handler. No additional business validation is performed by the middleware itself. | OBSERVATION | backend/helpers.ts:115-125 |
| OBS-AUTH-REG-015 | Inspect persisted user records after registration tests. | Local database; user IDs, usernames, first names, and last names. | Verify the values persisted during registration. | Two records shared the same username and different IDs. One record contained an empty username. No empty first or last names were identified in the inspected records. | OBSERVATION | [Database inspection log](../evidence/SESSION-002/database-inspection.log) |
| OBS-AUTH-REG-016 | Verify the stored password hash using bcrypt comparison. | Registered user with a four-space password. | The stored password hash should correspond to the password submitted during registration. | bcrypt.compareSync returned false for four spaces and true for an empty string, confirming that the submitted password was transformed into an empty string before hashing. | OBSERVATION | [Password hash verification log](../evidence/SESSION-002/password-hash-verification.log) |
| OBS-AUTH-REG-017 | Attempt to authenticate using the same whitespace-only password submitted during registration. | Registered username; password containing four spaces. | Allow authentication using the credentials accepted during registration. | Authentication failed, and the message "Username or password is invalid" was displayed. | CONFIRMED_DEFECT | Manual execution; [Password hash verification log](../evidence/SESSION-002/password-hash-verification.log); OBS-AUTH-REG-016 |

## 5. Candidate Requirements

| Candidate ID | Description | Source | Validation Status |
|---|---|---|---|
| REQ-AUTH-006 | The application shall allow navigation between the Sign In and Sign Up pages. | OBS-AUTH-REG-001; OBS-AUTH-REG-003 | Validated |
| REQ-AUTH-007 | The application shall prevent registration with a username that already exists. | OBS-AUTH-REG-002 | Validated |
| REQ-AUTH-008 | The application shall require first name, last name, username, password, and password confirmation during registration. | OBS-AUTH-REG-004 | Validated |
| REQ-AUTH-009 | The application shall accept valid names containing spaces. | OBS-AUTH-REG-005 | Validated |
| REQ-AUTH-010 | The application shall reject usernames containing only whitespace. | OBS-AUTH-REG-006; OBS-AUTH-REG-015 | Validated |
| REQ-AUTH-011 | The application shall require passwords to contain at least four characters. | OBS-AUTH-REG-007 | validated |
| REQ-AUTH-012 | The application shall require the password and password confirmation to match. | OBS-AUTH-REG-008 | Validated |
| REQ-AUTH-013 | The application shall reject passwords containing only whitespace. | OBS-AUTH-REG-009 | Validated |
| REQ-AUTH-014 | Explicit logout shall invalidate authenticated access across browser tabs sharing the same session. | OBS-AUTH-REG-010 | Validated |

## 6. Candidate Test Scenarios

| Scenario ID | Description | Test Technique | Priority |
|---|---|---|---|
| SCN-AUTH-006 | Attempt to register a user with an existing username. | Negative Testing | High |
| SCN-AUTH-007 | Attempt to register a user with a whitespace-only username. | Equivalence Partitioning | High |
| SCN-AUTH-008 | Register a user with valid names containing spaces. | Equivalence Partitioning | Medium |
| SCN-AUTH-009 | Validate registration passwords with lengths of 3, 4, and 5 characters. | Boundary Value Analysis | High |
| SCN-AUTH-010 | Attempt to register a user with a whitespace-only password. | Equivalence Partitioning | High |
| SCN-AUTH-011 | Verify authentication behavior when duplicate usernames exist. | Negative Testing | High |
| SCN-AUTH-012 | Verify session invalidation across multiple browser tabs after logout. | State Transition Testing | High |

## 7. Potential Edge Cases

| Edge Case ID | Description | Observed Behavior | Follow-up Required |
|---|---|---|---|
| EDGE-AUTH-003 | Registration using an existing username. | Multiple users with the same username were stored. Defect confirmed in BUG-001. | Develop regression tests for username uniqueness. |
| EDGE-AUTH-004 | Authentication when multiple accounts share the same username. | Authentication accessed the original account. Source code inspection identified first-match lookup behavior. | Develop regression tests for account identification. |
| EDGE-AUTH-005 | Registration using a whitespace-only username. | Registration was accepted, and the username was persisted as an empty string. Defect confirmed in BUG-002. | Develop frontend and backend validation tests. |
| EDGE-AUTH-006 | Registration using a whitespace-only password. | Registration was accepted, the password was transformed into an empty string before hashing, and subsequent authentication failed. Defect confirmed in BUG-003. | Develop password validation and authentication consistency tests. |
| EDGE-AUTH-007 | Logout while multiple browser tabs share an authenticated session. | The other tab redirected to the Sign In page. | Consider automated regression coverage. |

## 8. Findings

| Finding ID | Description | Classification | Reproduction Status | Evidence | Bug Report |
|---|---|---|---|---|---|
| FIND-AUTH-002 | Registration accepts duplicate usernames due to the absence of a uniqueness check in the inspected registration flow. Authentication retrieves the first matching username, creating ambiguity in account identification. | CONFIRMED_DEFECT | Observed manually; duplicate records verified; root cause supported by source code analysis. | OBS-AUTH-REG-002; OBS-AUTH-REG-011; OBS-AUTH-REG-012; OBS-AUTH-REG-013; OBS-AUTH-REG-015 | [BUG-001](../findings/BUG-001-duplicate-username.md) |
| FIND-AUTH-003 | Registration accepts whitespace-only usernames. The backend trims whitespace without validating that the resulting username is non-empty. Database inspection confirmed that the user was persisted with an empty username. | CONFIRMED_DEFECT | Observed manually; persisted value verified; root cause supported by source code analysis. | OBS-AUTH-REG-006; OBS-AUTH-REG-011; OBS-AUTH-REG-012; OBS-AUTH-REG-013; OBS-AUTH-REG-015 | [BUG-002](../findings/BUG-002-whitespace-only-username.md) |
| FIND-AUTH-004 | Registration accepts whitespace-only passwords. Backend sanitization transforms the submitted password into an empty string before hashing. Subsequent authentication using the original password fails. | CONFIRMED_DEFECT | Observed manually; stored password verified using bcrypt; authentication failure confirmed. | OBS-AUTH-REG-009; OBS-AUTH-REG-011; OBS-AUTH-REG-012; OBS-AUTH-REG-013; OBS-AUTH-REG-014; OBS-AUTH-REG-016; OBS-AUTH-REG-017 | [BUG-003](../findings/BUG-003-password-sanitization.md) |

## 9. Open Questions

| Question ID | Question | Status | Resolution |
|---|---|---|---|
| Q-AUTH-002 | Does the backend enforce username uniqueness during registration? | Resolved | No explicit uniqueness validation was identified in the inspected registration flow. |
| Q-AUTH-003 | Is username uniqueness case-sensitive or case-insensitive? | Deferred | Username uniqueness is not currently enforced. Case sensitivity should be evaluated after the uniqueness validation is implemented. |
| Q-AUTH-004 | Does registration validation trim whitespace from the username? | Resolved | The backend applies trim() to the username, and database inspection confirmed that a whitespace-only username was persisted as an empty string. |
| Q-AUTH-005 | Can a user authenticate using a whitespace-only password after registration? | Resolved | Authentication failed when using the original four-space password. bcrypt comparison confirmed that the stored hash corresponds to an empty string. |
| Q-AUTH-006 | Are passwords containing exactly four and five characters accepted? | Resolved | Registration was completed successfully using passwords containing four and five characters. |
| Q-AUTH-007 | Does the backend independently validate registration fields? | Resolved | Backend validation exists but does not enforce all frontend validation rules. |

## 10. Session Metrics

| Metric | Value |
|---|---|
| Actual session duration | 40 minutes |
| Total observations | 17 |
| Passed observations | 7 |
| Informational observations | 6 |
| Observations associated with confirmed defects | 4 |
| Candidate requirements | 9 |
| Candidate test scenarios | 7 |
| Potential edge cases | 5 |
| Potential defects | 0 |
| Confirmed defects | 3 |
| Identified coverage gaps | Pending coverage review |

## 11. Session Summary

### Areas Explored

- Navigation between Sign In and Sign Up pages.
- Registration form validation.
- Duplicate username registration.
- Username whitespace handling.
- Password length and confirmation validation.
- Password sanitization and authentication consistency.
- Session invalidation across multiple browser tabs.
- Frontend and backend source code inspection.
- Database inspection and password hash verification.

### Main Observations

- Navigation between authentication pages worked as expected.
- Required-field validation messages were displayed.
- Passwords containing three characters were rejected by
  the registration form, while passwords containing four
  and five characters were accepted.
- Password confirmation mismatches were correctly identified.
- Logout invalidated authenticated access across the
  browser tabs tested.
- Duplicate usernames were accepted and persisted.
- Whitespace-only usernames were accepted and persisted
  as empty strings.
- Whitespace-only passwords were transformed into empty
  strings before hashing.
- Authentication failed when using the original
  whitespace-only password.
- Three distinct functional defects were confirmed.

### Limitations

- Testing was limited to the local development environment
  using Google Chrome.
- Username uniqueness case sensitivity was not evaluated because
  username uniqueness is not currently enforced.
- Cross-browser and mobile behavior were not evaluated.
- Full automated test coverage was not reviewed.
- Authentication using an empty password was not tested.

### Recommended Follow-up

- Review existing automated registration test coverage.
- Develop regression tests for username uniqueness.
- Develop regression tests for whitespace-only usernames.
- Develop regression tests for password validation and
  authentication consistency.
- Evaluate backend validation through direct API testing.
- Define the username case sensitivity policy and verify its
  enforcement after the username uniqueness defect is fixed.

## 12. AI Assistance Record

| Tool | Activity | Impact on Reference Data |
|---|---|---|
| ChatGPT | Session template preparation. | AI-assisted documentation structure. |
| ChatGPT | Source code interpretation and root cause analysis. | AI-assisted technical investigation based on tester-provided source code. |
| ChatGPT | Bug report preparation and regression test suggestions. | AI-assisted defect documentation based on manually confirmed findings. |

## 13. Review

| Attribute | Value |
|---|---|
| Reviewed by | Daniele Carnauba |
| Review date | 2026-12-30 |
| Review type | Self-review |
| Final status | Reviewed |