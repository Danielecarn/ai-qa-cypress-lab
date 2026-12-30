# Exploratory Testing Summary

## 1. Report Information

| Attribute | Value |
|---|---|
| Project | AI-Assisted QA Cypress Lab |
| Application | Cypress Real World App |
| Phase | Lab 02 — Exploratory Testing |
| Tester | Daniele Carnauba |
| Environment | Local development |
| Approach | Risk-based Exploratory Testing |
| AI assistance | ChatGPT |
| AI usage model | Human-in-the-loop |
| Status | Completed |

## 2. Objective

The exploratory testing phase aimed to investigate application
behavior, identify defects, discover candidate requirements,
evaluate existing automated test coverage, and derive additional
regression test scenarios.

The investigation focused on selected application workflows
rather than exhaustively reproducing scenarios already covered
by the existing automated test suite.

AI assistance was used to support test planning, technical
investigation, requirement discovery, defect classification,
and documentation.

## 3. Scope

| Module ID | Module | Features |
|---|---|---|
| MOD-001 | Authentication | Login, session persistence, registration, username validation, password validation, and logout |
| MOD-002 | Bank Accounts | Account creation, input validation, duplicate prevention, persistence, soft deletion, and resource ownership |

## 4. Testing Approach

The exploratory testing activities combined:

- Session-based exploratory testing.
- Risk-based test prioritization.
- Manual UI testing.
- Controlled REST API testing.
- Boundary value analysis.
- Equivalence partitioning.
- Negative testing.
- State transition testing.
- Data integrity testing.
- Authorization testing.
- Database inspection.
- Frontend and backend source code review.
- Existing automated test coverage analysis.

## 5. Exploratory Charters

| Charter ID | Module | Document |
|---|---|---|
| CH-001 | Authentication | [Authentication Charter](charters/CH-001-authentication.md) |
| CH-002 | Bank Accounts | [Bank Accounts Charter](charters/CH-002-bank-accounts.md) |

## 6. Exploratory Sessions

| Session ID | Feature | Status | Document |
|---|---|---|---|
| SESSION-001 | Authentication — Login | Completed | [Session Report](sessions/SESSION-001-authentication.md) |
| SESSION-002 | Authentication — Registration | Completed | [Session Report](sessions/SESSION-002-authentication-registration.md) |
| SESSION-003 | Bank Accounts | Completed | [Session Report](sessions/SESSION-003-bank-accounts.md) |

## 7. Consolidated Results

### 7.1 Session Metrics

| Metric | SESSION-001 | SESSION-002 | SESSION-003 | Total |
|---|---:|---:|---:|---:|
| Observations | 7 | 17 | 49 | 73 |
| Distinct findings | 1 | 3 | 12 | 16 |
| Confirmed defects | 0 | 3 | 6 | 9 |
| Bug reports | 0 | 3 | 6 | 9 |
| Candidate requirements | 5 | 9 | 17 | 31 |
| Candidate test scenarios | 5 | 7 | 19 | 31 |
| Potential edge cases | 2 | 5 | 12 | 19 |
| Evidence files | 0 | 9 | 15 | 24 |

### 7.2 Defect Distribution by Module

| Module | Confirmed Defects |
|---|---:|
| Authentication | 3 |
| Bank Accounts | 6 |
| Total | 9 |

### 7.3 Finding Distribution

| Classification | SESSION-001 | SESSION-002 | SESSION-003 | Total |
|---|---:|---:|---:|---:|
| Confirmed defects | 0 | 3 | 6 | 9 |
| Potential defects | 0 | 0 | 0 | 0 |
| Coverage gaps | 1 | 0 | 4 | 5 |
| Improvements | 0 | 0 | 2 | 2 |
| Total | 1 | 3 | 12 | 16 |

## 8. Confirmed Defects

| Bug ID | Module | Description | Bug Report |
|---|---|---|---|
| BUG-001 | Authentication | Duplicate username accepted | [Bug Report](findings/BUG-001-duplicate-username.md) |
| BUG-002 | Authentication | Whitespace-only username accepted | [Bug Report](findings/BUG-002-whitespace-only-username.md) |
| BUG-003 | Authentication | Password sanitization causes credential inconsistency | [Bug Report](findings/BUG-003-password-sanitization.md) |
| BUG-004 | Bank Accounts | Non-numeric routing number accepted | [Bug Report](findings/BUG-004-non-numeric-routing-number.md) |
| BUG-005 | Bank Accounts | Whitespace-only bank name accepted | [Bug Report](findings/BUG-005-whitespace-only-bank-name.md) |
| BUG-006 | Bank Accounts | Non-numeric account number accepted | [Bug Report](findings/BUG-006-non-numeric-account-number.md) |
| BUG-007 | Bank Accounts | Unauthorized cross-user bank account retrieval | [Bug Report](findings/BUG-007-unauthorized-bank-account-retrieval.md) |
| BUG-008 | Bank Accounts | Soft deletion does not update modification timestamp | [Bug Report](findings/BUG-008-soft-delete-modification-timestamp.md) |
| BUG-009 | Bank Accounts | Duplicate bank account number accepted | [Bug Report](findings/BUG-009-duplicate-bank-account-number.md) |

## 9. Main Risks Identified

| Risk | Quality Attribute | Related Defects |
|---|---|---|
| Duplicate user identities | Data Integrity | BUG-001 |
| Persistence of invalid usernames | Functional Suitability; Data Integrity | BUG-002 |
| Inconsistent credential handling | Functional Suitability; Security | BUG-003 |
| Persistence of invalid banking identifiers | Data Integrity | BUG-004; BUG-006 |
| Persistence of meaningless bank names | Data Integrity | BUG-005 |
| Unauthorized access to another user's banking information | Security | BUG-007 |
| Inaccurate record modification history | Traceability; Data Integrity | BUG-008 |
| Duplicate bank account records | Data Integrity | BUG-009 |

## 10. Automated Test Coverage Opportunities

| Area | Identified Opportunity | Source |
|---|---|---|
| Authentication | Strengthen Remember me and session persistence verification | SESSION-001 |
| Registration | Expand negative validation and duplicate username scenarios | SESSION-002 |
| Password handling | Verify credential consistency after registration | SESSION-002 |
| Bank account creation | Expand negative input validation coverage | SESSION-003 |
| Account uniqueness | Verify duplicate account number prevention | SESSION-003 |
| Account listing | Validate ownership of every returned record | SESSION-003 |
| Account creation API | Compare submitted, returned, and persisted values | SESSION-003 |
| Account deletion API | Verify persisted soft-delete state and mutation results | SESSION-003 |
| Authorization | Expand unauthenticated and cross-user API scenarios | SESSION-003 |
| Data integrity | Verify leading zeros and modification timestamps | SESSION-003 |

## 11. Improvement Opportunities

| Improvement | Area | Source |
|---|---|---|
| Correct the REST deletion test context description | Test Maintainability | FIND-BA-010 |
| Provide an explicit cancellation action in the bank account creation form | Usability | FIND-BA-012 |

Improvement opportunities are documented separately from
confirmed application defects.

## 12. Evidence and Traceability

### 12.1 Evidence Inventory

| Evidence Type | SESSION-001 | SESSION-002 | SESSION-003 | Total |
|---|---:|---:|---:|---:|
| Screenshots | 0 | 7 | 8 | 15 |
| Verification logs | 0 | 2 | 7 | 9 |
| Total | 0 | 9 | 15 | 24 |

Manual observations without separate evidence files are
documented in their respective session reports.

### 12.2 Traceability Audit

| Verification | Result |
|---|---|
| Local Markdown links checked | 53 |
| Broken local links | 0 |
| Local link integrity | 100% |
| Bug report files present | 9 |
| Verification logs ignored by Git | 0 |
| Unnecessary macOS metadata files | Removed |

The link audit verified the existence of referenced local
files before the creation of this consolidated report.

It did not independently validate the semantic correctness
of every requirement, scenario, or observation reference.

## 13. AI Assistance

### 13.1 AI-Assisted Activities

| Activity | AI Contribution |
|---|---|
| Test planning | Suggested exploratory scenarios and risk-based priorities |
| Test data design | Suggested boundary values and invalid input combinations |
| Technical investigation | Assisted in interpreting frontend and backend implementations |
| Database inspection | Assisted in preparing verification commands |
| Coverage analysis | Supported the identification of missing automated assertions and scenarios |
| Requirement discovery | Suggested candidate requirements based on observed behavior |
| Defect classification | Assisted in distinguishing defects, observations, coverage gaps, and improvements |
| Test design | Suggested regression scenarios and edge cases |
| Documentation | Assisted in structuring charters, sessions, and bug reports |
| Documentation review | Supported consistency and traceability checks |

### 13.2 Human Validation

All application interactions, manual test executions,
database inspections, and evidence collection were performed
by the tester.

AI-generated suggestions were reviewed against actual
application behavior, source code, and available evidence.

The tester retained responsibility for test execution,
defect confirmation, business requirement definition,
and final documentation decisions.

### 13.3 AI Assistance Limitations

- AI did not independently execute tests against the application.
- AI depended on information and execution results supplied
  by the tester.
- Suggested scenarios required human review and prioritization.
- Some authorization testing guidance introduced unnecessary
  complexity and required scope adjustment.
- AI-generated candidate requirements do not automatically
  represent official application specifications.
- No quantitative productivity improvement was measured.

## 14. Scope Limitations

- Only selected Authentication and Bank Accounts workflows
  were explored.
- The exploration did not cover every application module.
- Existing automated tests were not exhaustively reproduced.
- REST and GraphQL cross-user deletion authorization scenarios
  were deferred to the automated testing phase.
- Some backend validation scenarios require controlled
  runtime verification.
- Account number uniqueness across different users and reuse
  after soft deletion were not evaluated.
- Duplicate account number validation using exclusively valid
  numeric identifiers requires independent regression testing.
- Some expected behaviors were established as laboratory
  requirements rather than official application specifications.

## 15. Next Steps

- Consolidate and prioritize candidate regression scenarios.
- Establish requirement-to-test traceability.
- Design automated regression test cases.
- Implement automated tests for confirmed defects.
- Strengthen existing API test assertions.
- Expand negative input validation coverage.
- Expand object-level authorization coverage.
- Verify deferred backend scenarios.
- Document automated execution results.
- Evaluate the contribution and limitations of AI-assisted
  test design and implementation.

## 16. Conclusion

The exploratory testing phase produced 73 documented
observations across three sessions and identified 16 distinct
findings, including nine confirmed application defects,
five automated test coverage gaps, and two improvement
opportunities.

The investigation also identified candidate requirements,
regression test scenarios, edge cases, automated coverage
gaps, and improvement opportunities.

These results provide a documented foundation for the
subsequent test design and automation phases.

AI assistance supported technical investigation and
documentation while maintaining human responsibility
for execution, evidence collection, and defect confirmation.