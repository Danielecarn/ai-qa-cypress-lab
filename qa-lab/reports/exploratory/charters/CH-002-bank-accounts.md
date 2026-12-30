# CH-002 — Bank Accounts Exploratory Testing Charter

## 1. Charter Information

| Attribute | Value |
|---|---|
| Charter ID | CH-002 |
| Module ID | MOD-002 |
| Module | Bank Accounts |
| Testing approach | Session-Based Test Management (SBTM) |
| Priority | High |
| Planned duration | 30 minutes |
| Tester | Daniele Carnauba |
| Status | Planned |
| Charter provenance | AI-assisted |

## 2. Mission

Explore bank account management workflows to identify functional defects, input validation inconsistencies, data integrity issues, and potential automated test coverage gaps.

Pay particular attention to account creation, duplicate records, whitespace handling, numeric field validation, persistence, soft deletion, and account ownership.

## 3. Scope

### In Scope

- Bank account list navigation.
- Bank account creation.
- Required-field validation.
- Bank name validation.
- Routing number validation.
- Account number validation.
- Duplicate bank account registration.
- Data persistence after page reload.
- Soft deletion behavior.
- Empty bank account list behavior.
- Bank account visibility across user accounts.

### Out of Scope

- Real banking integrations.
- External financial services.
- Performance and load testing.
- Comprehensive security testing.
- Cross-browser testing.
- Mobile-specific behavior.
- Source code modifications.
- Defect resolution.

## 4. Test Techniques

- Exploratory Testing.
- Positive Testing.
- Negative Testing.
- Equivalence Partitioning.
- Boundary Value Analysis.
- State Transition Testing.
- Error Guessing.
- Risk-Based Testing.
- Basic Access Control Testing.

## 5. Existing Automated Coverage

The existing UI test specification is located at:

`cypress/tests/ui/bankaccounts.spec.ts`

The inspected specification contains four automated tests covering:

- Successful bank account creation.
- Required-field and input length validation.
- Bank account soft deletion.
- Empty bank account list behavior using a modified GraphQL response.

The exploratory session should prioritize behaviors not explicitly covered by the inspected UI specification.

Potential coverage gaps must be verified against the remaining automated test suite before being classified as confirmed coverage gaps.

## 6. Exploration Areas

### Account Creation and Persistence

- Create a bank account using valid test data.
- Reload the page and verify that the account remains available.
- Attempt to register a duplicate bank account.

### Bank Name Validation

- Test whitespace-only bank names.
- Explore minimum-length boundary values.
- Observe validation feedback and submission behavior.

### Routing and Account Number Validation

- Explore numeric length restrictions.
- Test non-numeric characters and special characters.
- Verify the handling of leading zeros.

### Account Deletion and State Management

- Delete an existing bank account.
- Reload the page and inspect the resulting account state.
- Explore the behavior after deleting the last active account.

### Account Ownership

- Create an account using one test user.
- Authenticate as a different test user.
- Verify whether the first user's account is visible.

## 7. Risks

| Risk | Potential Impact |
|---|---|
| Invalid bank account data accepted | Data integrity issues |
| Duplicate bank account records | Account management ambiguity |
| Incorrect numeric validation | Invalid or altered banking identifiers |
| Inconsistent persistence | Unexpected account state |
| Incorrect soft deletion behavior | Deleted accounts remain available for unintended operations |
| Incorrect account ownership enforcement | Unauthorized account visibility |

## 8. Environment and Resources

- Cypress Real World App.
- Local development environment.
- Google Chrome.
- Frontend: http://localhost:3000.
- Backend: http://localhost:3001.
- Existing seeded test users.
- Synthetic bank account data.
- Browser Developer Tools.
- Local database and source code, when required.

## 9. Evidence Collection

Record each observation in SESSION-003.

Collect relevant evidence, including:

- Screenshots.
- Validation messages.
- Network request and response observations.
- Sanitized database inspection results.
- Source code references when technical investigation is required.

Store evidence in:

`qa-lab/reports/exploratory/evidence/SESSION-003/`

Do not store real financial information, passwords, authentication tokens, session cookies, or unnecessary personal information.

## 10. Expected Deliverables

- Completed exploratory session report.
- Documented observations and evidence.
- Candidate functional requirements.
- Candidate test scenarios.
- Identified edge cases.
- Potential or confirmed defects, when applicable.
- Individual bug reports for confirmed defects.
- Recommendations for automated regression coverage.

## 11. Exit Criteria

The session may be completed when:

- The planned timebox has been reached or the selected exploration objectives have been sufficiently investigated.
- Executed scenarios and observed behaviors have been documented.
- Relevant evidence has been preserved.
- Unexpected behavior has been classified.
- Unresolved questions and untested scenarios have been documented.
- The session report has been reviewed.