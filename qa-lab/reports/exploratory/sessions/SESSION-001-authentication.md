# Exploratory Testing Session — Authentication

## 1. Session Information

| Attribute | Value |
|---|---|
| Session ID | SESSION-001 |
| Charter ID | CH-001 |
| Module | Authentication |
| Tester | Daniele Carnauba |
| Execution date | 2026-12-30 |
| Start time | 11:50 |
| End time | 12:45 |
| Planned duration | 45 minutes |
| Actual duration | 55 minutes |
| Browser | Google Chrome |
| Environment | Local development |
| Status | Completed |
| Template provenance | AI-assisted |
| Observation provenance | Manual execution |

## 2. Session Objective

Explore authentication-related workflows, identify potential defects and coverage gaps, and document relevant application behavior.

## 3. Preconditions

- Application is running locally.
- Frontend and backend are available.
- Test accounts are available.
- Browser is ready.
- Test data state is known.

## 4. Exploration Log

| Observation ID | Action | Test Data | Expected Behavior | Actual Behavior | Classification | Evidence |
|---|---|---|---|---|---|---|
| OBS-AUTH-001 | Attempt to sign in with empty credentials. | Empty username and password. | Prevent form submission and display validation feedback. | The Sign In button was disabled and the message "Username is required" was displayed. | PASS | Not provided |
| OBS-AUTH-002 | Attempt to sign in with an incorrect password. | Incorrect password. | Reject authentication and display an error message. | The message "Username or password is invalid" was displayed. | PASS | Not provided |
| OBS-AUTH-003 | Attempt to sign in with an incorrect username. | Incorrect username. | Reject authentication and display an error message. | The message "Username or password is invalid" was displayed. | PASS | Not provided |
| OBS-AUTH-004 | Log in with Remember me enabled and explicitly log out. | Valid credentials; Remember me enabled. | Terminate the authenticated session. | The user was no longer authenticated after logout. | PASS | Not provided |
| OBS-AUTH-005 | Log in without Remember me, close the browser tab, and reopen the application. | Valid credentials; Remember me disabled. | Observe session persistence within the browser session. | The application reopened with the user still authenticated. This behavior is consistent with session cookies remaining valid when only a browser tab is closed. | OBSERVATION | Not provided |
| OBS-AUTH-006 | Log in without Remember me and inspect the authentication cookie and request payload. | Valid credentials; Remember me disabled. | Create a session cookie without an explicit expiration date. | The remember attribute was absent from the request payload, and the cookie expiration displayed Session. | PASS | Chrome DevTools |
| OBS-AUTH-007 | Log in with Remember me and inspect the authentication cookie and request payload. | Valid credentials; Remember me enabled. | Create a persistent cookie with a 30-day lifetime. | The payload contained remember: ["on"], and the cookie expiration was 2027-01-29T15:38:24.000Z, consistent with a 30-day lifetime. | PASS | Chrome DevTools; backend/auth.ts:39-47 |

## 5. Candidate Requirements

| Candidate ID | Description | Source | Validation Status |
|---|---|---|---|
| REQ-AUTH-001 | The application shall prevent authentication form submission when required credentials are missing. | OBS-AUTH-001 | Validated |
| REQ-AUTH-002 | The application shall reject authentication attempts with invalid credentials and display a generic error message. | OBS-AUTH-002; OBS-AUTH-003 | Validated |
| REQ-AUTH-003 | The application shall terminate the authenticated session when the user explicitly logs out. | OBS-AUTH-004 | Validated |
| REQ-AUTH-004 | The application shall create a session cookie without an explicit expiration date when Remember me is disabled. | OBS-AUTH-006; backend/auth.ts:43 | Validated |
| REQ-AUTH-005 | The application shall configure the authentication cookie with a 30-day lifetime when Remember me is enabled. | OBS-AUTH-007; backend/auth.ts:41 | Validated |

## 6. Candidate Test Scenarios

| Scenario ID | Description | Test Technique | Priority |
|---|---|---|---|
| SCN-AUTH-001 | Attempt authentication with a valid password and an incorrect username. | Negative Testing | High |
| SCN-AUTH-002 | Verify that explicit logout terminates a session created with Remember me enabled. | State Transition Testing | High |
| SCN-AUTH-003 | Verify that authentication without Remember me creates a session cookie. | Decision Table Testing | High |
| SCN-AUTH-004 | Verify that authentication with Remember me creates a persistent cookie with a 30-day lifetime. | Decision Table Testing | High |
| SCN-AUTH-005 | Compare cookie expiration settings with Remember me enabled and disabled. | Decision Table Testing | High |

## 7. Potential Edge Cases

| Edge Case ID | Description | Observed Behavior | Follow-up Required |
|---|---|---|---|
| EDGE-AUTH-001 | Close and reopen a browser tab after authentication without Remember me. | The user remained authenticated within the browser session. | No defect indicated by this behavior alone. |
| EDGE-AUTH-002 | Alternate between authentication with Remember me enabled and disabled after explicit logout. | The latest cookie inspections showed the expected expiration settings for both configurations. | Consider a regression test for session transitions. |

## 8. Findings

| Finding ID | Description | Classification | Reproduction Status | Evidence |
|---|---|---|---|---|
| FIND-AUTH-001 | The existing Remember me test does not explicitly validate the 30-day cookie lifetime or compare cookie expiration settings with Remember me disabled. | COVERAGE_GAP | Identified through test code inspection | auth.spec.ts; OBS-AUTH-006; OBS-AUTH-007 |

## 9. Open Questions

| Question ID | Question | Status |
|---|---|---|
| Q-AUTH-001 | Does the application invalidate the server-side authenticated session when the 30-day cookie lifetime expires? | Open |

## 10. Session Metrics

| Metric | Value |
|---|---|
| Actual session duration | Completed |
| Total observations | 7 |
| Passed observations | 6 |
| General observations | 1 |
| Candidate requirements | 5 |
| Candidate test scenarios | 5 |
| Potential edge cases | 2 |
| Potential defects | 0 |
| Confirmed defects | 0 |
| Identified coverage gaps | 1 |


## 11. Session Summary

The session exceeded the planned duration by 10 minutes due to
additional investigation of the Remember me functionality, including
cookie inspection, HTTP request analysis, and source code review.

### Areas Explored

- Authentication form validation.
- Authentication with invalid credentials.
- Login and logout behavior.
- Remember me functionality.
- Authentication cookie expiration.
- Login request payload inspection.
- Authentication source code review.

### Main Observations

- The application prevented form submission when required
  credentials were missing.
- Invalid credentials resulted in a generic authentication
  error message.
- Explicit logout terminated the authenticated session.
- Closing and reopening a browser tab did not terminate
  the authenticated session.
- Authentication without Remember me created a session cookie.
- Authentication with Remember me created a persistent cookie
  with a configured lifetime of 30 days.
- The existing Remember me automated test does not explicitly
  validate the cookie lifetime or compare both configurations.
- No defects were confirmed during the session.

### Limitations

- Testing was limited to the local development environment
  using Google Chrome.
- User registration and additional authentication edge cases
  were not explored during this session.
- Session behavior after the actual 30-day expiration period
  was not evaluated.
- Cross-browser and mobile authentication behavior were
  not evaluated.

### Recommended Follow-up

- Explore user registration and input validation.
- Investigate additional authentication edge cases.
- Verify access to protected routes after logout.
- Review the existing automated test coverage for
  authentication.
- Develop automated regression tests to validate cookie
  expiration with Remember me enabled and disabled.
- Evaluate session behavior after cookie expiration.

## 12. AI Assistance Record

| Tool | Activity | Impact on Reference Data |
|---|---|---|
| ChatGPT | Assisted with session persistence investigation, source code interpretation, and exploratory result consolidation. | No direct impact on reference data. All observed results were obtained through manual execution and verified by the tester. |

## 13. Review

| Attribute | Value |
|---|---|
| Reviewed by | Daniele Carnauba |
| Review date | 2026-12-30 |
| Review type | Self-review with AI assistance |
| Final status | Reviewed |