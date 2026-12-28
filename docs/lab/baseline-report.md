# Baseline Test Report

## 1. Objective

Establish a reference measurement of the original Cypress Real World App test suite before introducing AI-assisted quality engineering techniques.

## 2. Execution Metadata

| Attribute | Value |
|---|---|
| Baseline ID | BASELINE-001 |
| Execution date | 2026-12-28 |
| Branch | lab/01-environment-setup |
| Commit | ac056987cc64c848d4c3791475bb4fb9863db4f6 |
| Cypress version | 16.7.0 |
| Browser | Google Chrome |
| Execution mode | Headless |
| Desktop viewport | 1280 × 1000 |
| Configured retries | 2 |
| AI assistance in test execution | None |

## 3. Test Scope

Included:

- Original desktop UI tests.
- Original API tests.

Excluded:

- External authentication providers.
- Demonstration tests.
- Mobile tests.
- Component tests.
- Unit tests.

## 4. Consolidated Results

| Metric | UI | API | Total |
|---|---:|---:|---:|
| Specs | 7 | 9 | 16 |
| Tests | 58 | 51 | 109 |
| Passed | 58 | 51 | 109 |
| Failed | 0 | 0 | 0 |
| Pending | 0 | 0 | 0 |
| Skipped | 0 | 0 | 0 |
| Pass rate | 100% | 100% | 100% |
| Suite duration | 74s | 9s | 83s |

The consolidated duration represents the sum of the suite durations reported by Cypress, rather than the total elapsed time of both terminal commands.

## 5. UI Test Results

| Spec | Tests | Passed | Duration |
|---|---:|---:|---:|
| auth.spec.ts | 8 | 8 | 11s |
| bankaccounts.spec.ts | 4 | 4 | 7s |
| new-transaction.spec.ts | 10 | 10 | 16s |
| notifications.spec.ts | 7 | 7 | 10s |
| transaction-feeds.spec.ts | 20 | 20 | 18s |
| transaction-view.spec.ts | 6 | 6 | 5s |
| user-settings.spec.ts | 3 | 3 | 4s |

Total: 58 passed, 0 failed.

## 6. API Test Results

| Spec | Tests | Passed | Duration |
|---|---:|---:|---:|
| api-bankaccounts.spec.ts | 7 | 7 | 1s |
| api-banktransfers.spec.ts | 1 | 1 | 282ms |
| api-comments.spec.ts | 2 | 2 | 550ms |
| api-contacts.spec.ts | 4 | 4 | 745ms |
| api-likes.spec.ts | 2 | 2 | 341ms |
| api-notifications.spec.ts | 4 | 4 | 712ms |
| api-testdata.spec.ts | 8 | 8 | 1s |
| api-transactions.spec.ts | 10 | 10 | 1s |
| api-users.spec.ts | 13 | 13 | 1s |

Total: 51 passed, 0 failed.

Individual spec durations are reported with the precision displayed by Cypress and may not sum exactly to the reported suite duration.

## 7. Retry Analysis

Both execution logs were searched for the following terms:

- attempt
- retry
- retrying

No matching textual indicators were found.

This observation does not establish the absence of flaky tests. Repeated executions and attempt-level data collection are required for a reliable stability assessment.

## 8. Execution Evidence

Local execution logs:

- `qa-lab/reports/baseline/ui-desktop-run-001.log`
- `qa-lab/reports/baseline/api-run-001.log`

Structured baseline metrics:

- `qa-lab/reports/baseline/baseline-summary.csv`
- `qa-lab/reports/baseline/baseline-summary.json`

Raw logs must be reviewed for sensitive information before publication.

## 9. Findings

All 109 tests within the selected baseline scope passed successfully.

The API suite had a shorter reported execution duration than the UI suite. However, the two suites validate different aspects of the application and should not be considered interchangeable.

Test distribution and execution duration provide initial reference data for future test prioritization and regression selection experiments.

## 10. Limitations

- Only one complete execution per suite was included in this baseline.
- Flaky test frequency has not been established.
- Code coverage has not been measured.
- Requirement coverage has not been measured.
- Mutation testing has not been performed.
- Defect detection effectiveness has not been evaluated.
- No AI-generated tests were included.

A 100% pass rate does not establish that the application is defect-free.

## 11. Future AI Experiments

This baseline will support the following experiments:

- AI-assisted test generation.
- Automated test report generation.
- Intelligent log analysis.
- Flaky test detection.
- Risk-based regression selection.
- Test execution optimization.
- Self-healing test automation.
- Coverage and mutation analysis.
- Intelligent CI/CD quality gates.

## 12. Conclusion

The original local desktop UI and API test suites were successfully executed without final test failures.

The collected results establish an initial reference for subsequent quality engineering experiments and controlled comparisons involving AI-assisted testing.