# Regression Scenario Prioritization

## 1. Document Information

| Attribute | Value |
|---|---|
| Project | AI-Assisted QA Cypress Lab |
| Application | Cypress Real World App |
| Phase | Lab 02 — Exploratory Testing |
| Author | Daniele Carnauba |
| Approach | Risk-based Test Prioritization |
| AI assistance | ChatGPT |
| AI usage model | Human-in-the-loop |
| Status | Approved |

## 2. Objective

This document prioritizes the candidate regression scenarios
identified during the exploratory testing phase.

The objective is to establish a risk-based automation backlog
that addresses confirmed defects, existing coverage gaps,
data integrity risks, and relevant application behaviors.

The prioritization also considers existing automated tests
to avoid unnecessary duplication of test coverage.

## 3. Reference Documents

| Document | Reference |
|---|---|
| Test Plan | [Test Plan](../../../docs/lab/test-plan.md) |
| Test Strategy | [Test Strategy](../../../docs/lab/test-strategy.md) |
| Exploratory Testing Summary | [Summary](exploratory-testing-summary.md) |
| Authentication — Login | [SESSION-001](sessions/SESSION-001-authentication.md) |
| Authentication — Registration | [SESSION-002](sessions/SESSION-002-authentication-registration.md) |
| Bank Accounts | [SESSION-003](sessions/SESSION-003-bank-accounts.md) |

## 4. Prioritization Criteria

### 4.1 Priority Levels

| Priority | Classification | Criteria |
|---|---|---|
| P0 | Critical | Security risks involving unauthorized access, modification, or exposure of user resources. |
| P1 | High | Confirmed functional defects, data integrity violations, and significant authentication risks. |
| P2 | Medium | Relevant coverage gaps, complementary validations, and important state transitions. |
| P3 | Low | Lower-risk scenarios, usability-related behaviors, or scenarios requiring limited additional coverage. |

The assigned priority represents the recommended regression
test implementation order rather than the severity of an
associated defect.

### 4.2 Automation Strategies

| Strategy | Description |
|---|---|
| NEW_TEST | Implement a new automated regression test. |
| ENHANCE_EXISTING | Extend an existing automated test or specification. |
| ALREADY_COVERED | Retain sufficient existing automated coverage without duplication. |
| MANUAL_ONLY | Retain the scenario as a manual verification activity. |
| DEFERRED | Postpone implementation until requirements or dependencies are clarified. |

### 4.3 Testing Layers

| Layer | Description |
|---|---|
| UI | Validate user interactions, visual feedback, and application workflows. |
| REST API | Validate REST contracts, business rules, authentication, and authorization. |
| GraphQL API | Validate GraphQL queries, mutations, business rules, and authorization. |
| Database | Verify persisted values, record state, timestamps, and data integrity. |

Database verification may be used as a supporting assertion
within UI or API automated tests rather than as a separate
end-to-end testing layer.

## 5. Regression Scenario Prioritization Matrix

### 5.1 Authentication — Login

| Scenario ID | Scenario | Requirement | Finding / Bug | Priority | Layer | Strategy |
|---|---|---|---|---|---|---|
| SCN-AUTH-001 | Reject authentication with an incorrect username and valid password. | REQ-AUTH-002 | N/A | P2 | UI | ENHANCE_EXISTING |
| SCN-AUTH-002 | Terminate a Remember me session after explicit logout. | REQ-AUTH-003; REQ-AUTH-005 | N/A | P1 | UI | ENHANCE_EXISTING |
| SCN-AUTH-003 | Verify session cookie creation without Remember me. | REQ-AUTH-004 | FIND-AUTH-001 | P2 | UI | ENHANCE_EXISTING |
| SCN-AUTH-004 | Verify persistent cookie creation with a 30-day lifetime. | REQ-AUTH-005 | FIND-AUTH-001 | P2 | UI | ENHANCE_EXISTING |
| SCN-AUTH-005 | Compare cookie expiration settings between Remember me configurations. | REQ-AUTH-004; REQ-AUTH-005 | FIND-AUTH-001 | P2 | UI | ENHANCE_EXISTING |

### 5.2 Authentication — Registration

| Scenario ID | Scenario | Requirement | Finding / Bug | Priority | Layer | Strategy |
|---|---|---|---|---|---|---|
| SCN-AUTH-006 | Reject registration using an existing username. | REQ-AUTH-007 | FIND-AUTH-002; BUG-001 | P1 | UI; REST API; Database | NEW_TEST |
| SCN-AUTH-007 | Reject registration using a whitespace-only username. | REQ-AUTH-010 | FIND-AUTH-003; BUG-002 | P1 | UI; REST API; Database | NEW_TEST |
| SCN-AUTH-008 | Accept valid first and last names containing spaces. | REQ-AUTH-009 | N/A | P3 | UI | ENHANCE_EXISTING |
| SCN-AUTH-009 | Validate password lengths of 3, 4, and 5 characters. | REQ-AUTH-011 | N/A | P2 | UI; REST API | ENHANCE_EXISTING |
| SCN-AUTH-010 | Reject registration using a whitespace-only password. | REQ-AUTH-013 | FIND-AUTH-004; BUG-003 | P1 | UI; REST API; Database | NEW_TEST |
| SCN-AUTH-011 | Verify authentication behavior when duplicate usernames already exist. | REQ-AUTH-007 | FIND-AUTH-002; BUG-001 | P1 | REST API; Database | DEFERRED |
| SCN-AUTH-012 | Verify logout invalidates access across browser tabs sharing a session. | REQ-AUTH-014 | N/A | P2 | UI; REST API | NEW_TEST |

### 5.3 Bank Accounts

| Scenario ID | Scenario | Requirement | Finding / Bug | Priority | Layer | Strategy |
|---|---|---|---|---|---|---|
| SCN-BA-001 | Verify modification timestamp integrity after soft deletion. | REQ-BA-001 | FIND-BA-011; BUG-008 | P1 | REST API; GraphQL API; Database | NEW_TEST |
| SCN-BA-002 | Reject whitespace-only bank names. | REQ-BA-006 | FIND-BA-003; BUG-005 | P1 | UI; REST API; GraphQL API; Database | NEW_TEST |
| SCN-BA-003 | Reject non-numeric routing numbers. | REQ-BA-007 | FIND-BA-001; BUG-004 | P1 | UI; REST API; GraphQL API | NEW_TEST |
| SCN-BA-004 | Reject non-numeric account numbers. | REQ-BA-008 | FIND-BA-004; BUG-006 | P1 | UI; REST API; GraphQL API | NEW_TEST |
| SCN-BA-005 | Reject duplicate active account numbers belonging to the same user. | REQ-BA-016 | FIND-BA-002; BUG-009 | P1 | UI; REST API; GraphQL API; Database | NEW_TEST |
| SCN-BA-006 | Preserve leading zeros in banking identifiers. | REQ-BA-009 | FIND-BA-007 | P2 | REST API; GraphQL API; Database | NEW_TEST |
| SCN-BA-007 | Validate ownership of every account returned by REST. | REQ-BA-002 | FIND-BA-006 | P0 | REST API | ENHANCE_EXISTING |
| SCN-BA-008 | Validate ownership of every account returned by GraphQL. | REQ-BA-002 | FIND-BA-006 | P0 | GraphQL API | ENHANCE_EXISTING |
| SCN-BA-009 | Prevent unauthorized cross-user account retrieval through REST. | REQ-BA-015 | FIND-BA-005; BUG-007 | P0 | REST API | NEW_TEST |
| SCN-BA-010 | Prevent unauthorized cross-user account deletion through REST. | REQ-BA-015 | FIND-BA-005; FIND-BA-009 | P0 | REST API; Database | NEW_TEST |
| SCN-BA-011 | Prevent unauthorized cross-user account deletion through GraphQL. | REQ-BA-015 | FIND-BA-005; FIND-BA-009 | P0 | GraphQL API; Database | NEW_TEST |
| SCN-BA-012 | Reject unauthenticated bank account API requests. | REQ-BA-015 | FIND-BA-009 | P0 | REST API; GraphQL API | NEW_TEST |
| SCN-BA-013 | Enforce consistent input validation across REST and GraphQL. | REQ-BA-004; REQ-BA-005; REQ-BA-006; REQ-BA-007; REQ-BA-008; REQ-BA-016; REQ-BA-017 | FIND-BA-001; FIND-BA-002; FIND-BA-003; FIND-BA-004; FIND-BA-009 | P1 | REST API; GraphQL API | NEW_TEST |
| SCN-BA-014 | Verify submitted, returned, and persisted account details. | REQ-BA-003; REQ-BA-009; REQ-BA-010 | FIND-BA-007 | P2 | REST API; GraphQL API; Database | ENHANCE_EXISTING |
| SCN-BA-015 | Verify REST deletion response and persisted soft-delete state. | REQ-BA-011 | FIND-BA-008 | P2 | REST API; Database | ENHANCE_EXISTING |
| SCN-BA-016 | Verify GraphQL deletion result, absence of errors, and persisted soft-delete state. | REQ-BA-011 | FIND-BA-008 | P2 | GraphQL API; Database | ENHANCE_EXISTING |
| SCN-BA-017 | Verify account creation remains available after deleting the last active account. | REQ-BA-013 | N/A | P2 | UI | NEW_TEST |
| SCN-BA-018 | Verify abandoned account creation does not persist unsaved data. | REQ-BA-014 | N/A | P3 | UI; Database | NEW_TEST |
| SCN-BA-019 | Verify deleted account state persists after page reload. | REQ-BA-011; REQ-BA-012 | N/A | P2 | UI | ENHANCE_EXISTING |

## 6. Consolidated Prioritization Results

### 6.1 Distribution by Priority

| Priority | Authentication — Login | Authentication — Registration | Bank Accounts | Total |
|---|---:|---:|---:|---:|
| P0 — Critical | 0 | 0 | 6 | 6 |
| P1 — High | 1 | 4 | 6 | 11 |
| P2 — Medium | 4 | 2 | 6 | 12 |
| P3 — Low | 0 | 1 | 1 | 2 |
| Total | 5 | 7 | 19 | 31 |

### 6.2 Distribution by Automation Strategy

| Strategy | Authentication — Login | Authentication — Registration | Bank Accounts | Total |
|---|---:|---:|---:|---:|
| NEW_TEST | 0 | 4 | 13 | 17 |
| ENHANCE_EXISTING | 5 | 2 | 6 | 13 |
| ALREADY_COVERED | 0 | 0 | 0 | 0 |
| MANUAL_ONLY | 0 | 0 | 0 | 0 |
| DEFERRED | 0 | 1 | 0 | 1 |
| Total | 5 | 7 | 19 | 31 |

The scenario count does not represent the number of
individual automated test cases to be implemented.

Multiple scenarios may share a parameterized test,
a common fixture, or a single automated specification.

### 6.3 Scenario Traceability Validation

An automated validation script was executed to verify
the correspondence between the candidate scenarios
documented in the exploratory session reports and the
regression scenario prioritization matrix.

| Validation Metric | Result |
|---|---:|
| Expected scenarios | 31 |
| Matrix rows | 31 |
| Unique scenarios | 31 |
| Missing scenarios | 0 |
| Unexpected scenarios | 0 |
| Duplicate scenarios | 0 |
| Scenario traceability | 100% |
| Validation status | PASSED |

The automated validation also confirmed that the priority
and automation strategy distributions were consistent
with the consolidated prioritization results.

This validation confirms structural scenario traceability.
It does not independently establish the semantic correctness
of requirement mappings, assigned priorities, or proposed
automation strategies.

## 7. Scenario Consolidation Opportunities

| Group | Related Scenarios | Consolidation Approach |
|---|---|---|
| GRP-001 | SCN-AUTH-003; SCN-AUTH-004; SCN-AUTH-005 | Compare Remember me configurations using shared cookie assertions. |
| GRP-002 | SCN-AUTH-006; SCN-AUTH-007; SCN-AUTH-010 | Reuse registration setup, invalid input generation, and persistence assertions. |
| GRP-003 | SCN-BA-002; SCN-BA-003; SCN-BA-004; SCN-BA-013 | Parameterize invalid bank account inputs across supported interfaces. |
| GRP-004 | SCN-BA-007; SCN-BA-008 | Reuse account ownership assertions across REST and GraphQL. |
| GRP-005 | SCN-BA-009; SCN-BA-010; SCN-BA-011; SCN-BA-012 | Reuse authentication and cross-user test data setup. |
| GRP-006 | SCN-BA-006; SCN-BA-014 | Reuse submitted, returned, and persisted value assertions. |
| GRP-007 | SCN-BA-001; SCN-BA-015; SCN-BA-016 | Reuse soft-delete state and timestamp assertions. |
| GRP-008 | SCN-BA-017; SCN-BA-019 | Reuse bank account deletion and page reload workflows. |

Scenario consolidation shall preserve individual
requirement and defect traceability.

## 8. Confirmed Defect Traceability

| Bug ID | Finding | Regression Scenario | Priority |
|---|---|---|---|
| BUG-001 | FIND-AUTH-002 | SCN-AUTH-006; SCN-AUTH-011 | P1 |
| BUG-002 | FIND-AUTH-003 | SCN-AUTH-007 | P1 |
| BUG-003 | FIND-AUTH-004 | SCN-AUTH-010 | P1 |
| BUG-004 | FIND-BA-001 | SCN-BA-003; SCN-BA-013 | P1 |
| BUG-005 | FIND-BA-003 | SCN-BA-002; SCN-BA-013 | P1 |
| BUG-006 | FIND-BA-004 | SCN-BA-004; SCN-BA-013 | P1 |
| BUG-007 | FIND-BA-005 | SCN-BA-009 | P0 |
| BUG-008 | FIND-BA-011 | SCN-BA-001 | P1 |
| BUG-009 | FIND-BA-002 | SCN-BA-005; SCN-BA-013 | P1 |

All nine confirmed defects have at least one associated
candidate regression scenario.

The REST and GraphQL cross-user deletion scenarios are
related authorization investigations. They are not
classified as additional confirmed defects at this stage.

## 9. Coverage Gap Traceability

| Finding | Coverage Gap | Regression Scenarios |
|---|---|---|
| FIND-AUTH-001 | Incomplete Remember me cookie verification | SCN-AUTH-003; SCN-AUTH-004; SCN-AUTH-005 |
| FIND-BA-006 | Incomplete ownership assertions in account listing tests | SCN-BA-007; SCN-BA-008 |
| FIND-BA-007 | Incomplete account creation data assertions | SCN-BA-006; SCN-BA-014 |
| FIND-BA-008 | Incomplete account deletion assertions | SCN-BA-015; SCN-BA-016 |
| FIND-BA-009 | Missing negative validation and authorization scenarios | SCN-BA-002; SCN-BA-003; SCN-BA-004; SCN-BA-009; SCN-BA-010; SCN-BA-011; SCN-BA-012; SCN-BA-013 |

## 10. Improvement Backlog

| Finding | Improvement | Priority | Proposed Action |
|---|---|---|---|
| FIND-BA-010 | Incorrect REST deletion test context description | P3 | Correct the test context when enhancing the existing deletion specification. |
| FIND-BA-012 | Missing explicit cancellation action | P3 | Retain as a usability improvement proposal. |

Improvement activities are tracked separately from the
31 candidate regression scenarios.

The absence of an explicit cancellation action does not
prevent automation of the existing form abandonment behavior.

## 11. Recommended Implementation Roadmap

### Wave 1 — Security and Authorization

Priority: P0

| Order | Scenario | Objective |
|---:|---|---|
| 1 | SCN-BA-009 | Reproduce and detect unauthorized REST account retrieval. |
| 2 | SCN-BA-010 | Verify REST deletion ownership enforcement. |
| 3 | SCN-BA-011 | Verify GraphQL deletion ownership enforcement. |
| 4 | SCN-BA-012 | Verify unauthenticated request rejection. |
| 5 | SCN-BA-007 | Strengthen REST account listing ownership assertions. |
| 6 | SCN-BA-008 | Strengthen GraphQL account listing ownership assertions. |

### Wave 2 — Functional Defects and Data Integrity

Priority: P1

| Order | Scenario | Objective |
|---:|---|---|
| 1 | SCN-AUTH-006 | Detect duplicate username registration. |
| 2 | SCN-AUTH-007 | Detect whitespace-only username acceptance. |
| 3 | SCN-AUTH-010 | Detect whitespace-only password acceptance. |
| 4 | SCN-BA-002 | Detect whitespace-only bank name acceptance. |
| 5 | SCN-BA-003 | Detect non-numeric routing number acceptance. |
| 6 | SCN-BA-004 | Detect non-numeric account number acceptance. |
| 7 | SCN-BA-005 | Detect duplicate active bank account numbers. |
| 8 | SCN-BA-001 | Detect incorrect modification timestamps. |
| 9 | SCN-BA-013 | Verify consistent API validation rules. |
| 10 | SCN-AUTH-002 | Verify explicit logout terminates persistent sessions. |

SCN-AUTH-011 remains deferred until the expected behavior
for pre-existing duplicate user records is defined.

### Wave 3 — Coverage and Regression Enhancements

Priority: P2

| Order | Scenario | Objective |
|---:|---|---|
| 1 | SCN-AUTH-001 | Strengthen invalid authentication coverage. |
| 2 | SCN-AUTH-003 | Verify session cookie behavior. |
| 3 | SCN-AUTH-004 | Verify persistent cookie lifetime. |
| 4 | SCN-AUTH-005 | Compare authentication cookie configurations. |
| 5 | SCN-AUTH-009 | Verify password length boundaries. |
| 6 | SCN-AUTH-012 | Verify shared-session logout behavior. |
| 7 | SCN-BA-006 | Verify leading zero preservation. |
| 8 | SCN-BA-014 | Strengthen account creation data assertions. |
| 9 | SCN-BA-015 | Strengthen REST deletion assertions. |
| 10 | SCN-BA-016 | Strengthen GraphQL deletion assertions. |
| 11 | SCN-BA-017 | Verify account creation after last active account deletion. |
| 12 | SCN-BA-019 | Verify deleted-state persistence. |

### Wave 4 — Complementary Regression Coverage

Priority: P3

| Order | Scenario | Objective |
|---:|---|---|
| 1 | SCN-AUTH-008 | Verify valid names containing spaces. |
| 2 | SCN-BA-018 | Verify unsaved bank account data is not persisted. |

## 12. Automation Implementation Guidelines

### 12.1 Test Independence

- Use controlled and reproducible test data.
- Avoid dependencies between individual test cases.
- Establish deterministic application state before execution.
- Use separate synthetic users for authorization scenarios.
- Verify that rejected operations do not modify persisted data.
- Avoid reliance on manually created exploratory test records.

### 12.2 Defect-Oriented Regression Testing

Regression tests associated with confirmed defects shall
assert the expected application behavior rather than the
currently observed defective behavior.

A failing test associated with a documented defect shall
be investigated and linked to the corresponding bug report.

Known defects shall not be hidden by modifying assertions
to accept incorrect application behavior.

### 12.3 Existing Coverage Preservation

Before implementing each scenario:

1. Inspect the relevant existing automated specification.
2. Identify reusable commands, fixtures, and assertions.
3. Confirm whether additional coverage is necessary.
4. Select the appropriate testing layer.
5. Avoid duplicating equivalent automated tests.
6. Preserve traceability to requirements and findings.

### 12.4 Authorization Testing

Authorization scenarios shall be executed exclusively
against the controlled local laboratory environment.

Separate test users and account records shall be used
to verify resource ownership.

Unauthorized deletion attempts shall include verification
that the targeted account remains unchanged.

For GraphQL operations, assertions shall evaluate both
the response payload and the presence of errors.

The expected rejection contract shall be defined before
finalizing assertions.

### 12.5 Data Integrity Testing

Data integrity scenarios shall verify relevant combinations
of submitted values, response values, and persisted values.

Duplicate bank account testing shall include otherwise
valid numeric identifiers to isolate the uniqueness rule.

Soft-delete verification shall include the persisted
deletion state, original creation timestamp, and updated
modification timestamp where applicable.

## 13. AI Assistance

AI assistance was used to propose scenario priorities,
automation strategies, testing layers, consolidation
opportunities, and implementation sequencing.

The proposed classifications were derived from the
exploratory session reports and previously identified
automated coverage gaps.

The tester is responsible for reviewing and approving
the prioritization matrix before implementation.

AI-generated recommendations do not constitute evidence
that automated coverage has already been implemented.

## 14. Limitations and Dependencies

- The prioritization matrix is a planning artifact.
- Automated tests have not yet been implemented.
- Existing coverage must be reassessed before modifying
  or creating individual tests.
- Some candidate requirements represent laboratory-defined
  business expectations.
- REST and GraphQL deletion authorization weaknesses
  require controlled runtime verification.
- The exact authorization rejection contract requires
  confirmation before test implementation.
- Authentication behavior for pre-existing duplicate
  usernames requires further requirement definition.
- Actual automated test counts may differ from the
  number of candidate scenarios.
- Some scenarios may be consolidated into parameterized
  tests or shared assertions.
- Multi-tab browser behavior may require an alternative
  Cypress-compatible testing approach.

## 15. Conclusion

The prioritization process organized 31 candidate
regression scenarios according to risk, expected
business behavior, existing coverage, and suitable
automation strategies.

The resulting backlog addresses all nine confirmed
defects and all five identified automated coverage gaps.

Security and authorization scenarios receive the highest
implementation priority, followed by functional defects,
data integrity risks, and complementary regression
coverage.

The matrix provides the foundation for the subsequent
test design and automation phases.