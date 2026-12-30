# Test Strategy — AI-Powered Quality Engineering Lab

## 1. Document Information

| Attribute | Value |
|---|---|
| Document ID | TS-001 |
| Version | 1.0 |
| Project | AI-Powered Quality Engineering Lab |
| Application | Cypress Real World App |
| Reference test plan | TP-001 |
| Reference baseline | BASELINE-001 |
| Status | Draft |
| Creation date | 2026-12-28 |
| Artifact provenance | AI-assisted, pending human review |

## 2. Purpose

This document defines the testing approaches, techniques, tools, execution procedures, and quality criteria adopted throughout the laboratory.

The strategy establishes a reviewed reference for subsequent experiments involving artificial intelligence in software quality engineering.

The original application and automated test suite will be preserved to support controlled comparisons.

## 3. Testing Approach

The laboratory adopts a combination of:

- Requirements-based testing.
- Risk-based testing.
- Exploratory testing.
- Functional testing.
- Specification-based testing.
- Experience-based testing.
- Automated regression testing.
- Evidence-driven quality assessment.

Testing activities will prioritize critical application workflows, potential defects, and gaps in the existing test suite.

## 4. Test Levels

### 4.1 UI and End-to-End Testing

Validate application behavior through user-facing workflows.

The initial scope includes:

- Authentication and registration.
- Bank account management.
- Financial transactions.
- Transaction feeds and filters.
- Transaction details and interactions.
- Notifications.
- User settings.

Tool: Cypress with TypeScript.

### 4.2 API Testing

Validate backend behavior independently of user interface interactions.

The planned validations include:

- HTTP status codes.
- Response body structure.
- Required fields.
- Input validation.
- Authentication and authorization.
- Error handling.
- Data consistency.
- Resource state changes.

Tool: Cypress using `cy.request()`.

### 4.3 Unit and Component Testing

The original project provides unit and component testing capabilities.

These test levels are outside the initial reference scope and may be incorporated into future coverage and mutation testing experiments.

## 5. Test Design Techniques

### 5.1 Equivalence Partitioning

Divide input data into groups expected to produce equivalent behavior.

Identify representative values from valid and invalid partitions.

### 5.2 Boundary Value Analysis

Identify boundaries associated with input lengths, numerical values, dates, ranges, and other constraints.

Test values immediately below, at, and above relevant boundaries.

### 5.3 Decision Table Testing

Represent combinations of conditions and corresponding expected outcomes.

Apply this technique to workflows involving multiple business rules, permissions, and validation conditions.

### 5.4 State Transition Testing

Identify application states, triggering events, valid transitions, and invalid transitions.

Potential applications include authentication, transaction requests, and notification status changes.

### 5.5 Error Guessing

Use testing experience and application knowledge to identify potentially problematic scenarios.

Examples include repeated submissions, unexpected input formats, duplicate records, interrupted workflows, and invalid state transitions.

### 5.6 Exploratory Testing

Explore the application using defined test charters and time-boxed sessions.

Each session should record:

- Session objective.
- Application module.
- Environment and test data.
- Actions performed.
- Observed behavior.
- Expected behavior, when established.
- Potential defects.
- Coverage gaps.
- Questions and follow-up activities.

### 5.7 Behavior-Driven Development

Document relevant acceptance scenarios using the Given, When, and Then structure.

BDD scenarios will provide reference material for future AI-assisted scenario generation experiments.

## 6. Risk-Based Testing

Testing priorities will be determined by the likelihood and impact of potential failures.

The initial risk assessment will consider:

- Authentication failures.
- Unauthorized access.
- Incorrect financial transaction behavior.
- Inconsistent application data.
- Incorrect validation rules.
- Loss of user information.
- Unstable critical workflows.

Likelihood and impact will be rated using a scale from 1 to 5.

Risk score:

Risk Score = Likelihood × Impact

| Score | Priority |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–15 | High |
| 16–25 | Critical |

Risk scores must be reviewed and updated as additional evidence becomes available.

## 7. Requirements and Traceability

Functional requirements will receive unique identifiers.

Each requirement record should include:

- Requirement ID.
- Application module.
- Description.
- Source.
- Acceptance criteria.
- Priority.
- Validation status.
- Related test cases.

Requirements inferred from application behavior must be distinguished from explicitly documented requirements.

Observed behavior alone must not be treated as proof of correct behavior.

Each test case must be linked to one or more relevant requirements when applicable.

A traceability matrix will support coverage assessment and future regression selection experiments.

## 8. Test Data Strategy

The laboratory will use controlled test data and the original database seeding mechanisms.

Test data should include:

- Valid inputs.
- Invalid inputs.
- Boundary values.
- Empty and missing values.
- Duplicate values.
- Relevant combinations of conditions.

Test data must be reproducible whenever possible.

Personal information and real credentials must not be included in public datasets.

Runtime changes to `data/database.json` must not be included in implementation commits.

Future experiments will compare manually designed test data with AI-assisted synthetic test data.

## 9. Automation Strategy

### 9.1 Framework

Cypress with TypeScript will be used as the primary automation framework.

The original test suite will remain unchanged during the initial laboratory implementation.

New UI tests will be organized under:

`cypress/tests/ui/lab/`

### 9.2 Automation Guidelines

Automated tests should:

- Have descriptive test names.
- Validate clearly defined expected outcomes.
- Use stable selectors whenever possible.
- Reuse appropriate existing custom commands.
- Maintain independent and controlled test data.
- Avoid unnecessary fixed waiting times.
- Use explicit assertions.
- Avoid weakening assertions to obtain passing results.
- Produce reproducible execution evidence.

### 9.3 Test Isolation

Tests should not depend on the execution order of unrelated scenarios.

Database seeding and controlled test setup should be used when required.

Shared application state must be considered when designing parallel execution.

### 9.4 Selector Strategy

Preferred selector order:

1. Stable application-specific test attributes.
2. Appropriate semantic selectors.
3. Stable and meaningful element identifiers.
4. CSS selectors when more reliable alternatives are unavailable.

Selectors must be evaluated for stability and specificity.

### 9.5 Authentication Strategy

The original application provides multiple authentication mechanisms for automated tests.

UI authentication will be used when authentication itself is under evaluation.

API-based or application-state authentication may be used for setup in unrelated workflows, provided that the selected mechanism is appropriate for the test objective.

Authentication methods may be compared in a separate performance and reliability experiment.

## 10. Test Execution Strategy

The initial execution process will include:

1. Prepare the application environment.
2. Confirm the availability of required services.
3. Prepare or reset test data.
4. Execute the selected test scenarios.
5. Collect execution results.
6. Review failures and available evidence.
7. Record confirmed defects and unresolved issues.
8. Consolidate execution metrics.

The original baseline and laboratory-generated tests will be reported separately.

The initial desktop browser is Google Chrome.

Additional browsers, mobile viewports, and execution configurations may be evaluated in subsequent phases.

## 11. Defect Management

Potential defects must be investigated before classification as confirmed defects.

Defect reports should include:

- Defect ID.
- Title.
- Application module.
- Environment.
- Preconditions.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity.
- Priority.
- Supporting evidence.
- Reproduction status.

A failing automated test does not necessarily indicate an application defect.

Failures may also result from incorrect assertions, test data, environment issues, automation defects, or unstable execution.

## 12. Evidence Management

Execution evidence may include:

- Cypress logs.
- Screenshots.
- Structured CSV reports.
- Structured JSON reports.
- Exploratory testing notes.
- Defect reproduction evidence.

Evidence must be reviewed for sensitive information before publication or submission to external AI services.

Raw evidence and sanitized evidence should be distinguished when sanitization is required.

## 13. Quality Metrics

| Metric | Definition |
|---|---|
| Test Pass Rate | Passed tests divided by executed tests |
| Test Failure Rate | Failed tests divided by executed tests |
| Requirement Coverage | Requirements linked to at least one test case divided by identified requirements |
| Automation Coverage | Automated eligible scenarios divided by all eligible documented scenarios |
| Defect Count | Number of distinct confirmed defects |
| Execution Duration | Reported test or suite execution time |
| Flaky Test Rate | Proportion of evaluated tests exhibiting inconsistent outcomes under controlled repeated execution |

The executed test count for pass and failure rates includes passed and failed tests, excluding pending and skipped tests.

Metrics that have not been measured must be represented as unavailable rather than zero.

Requirement coverage measures traceability and does not independently establish the adequacy of test cases.

## 14. Future CI/CD Integration

A traditional CI/CD pipeline will be established before introducing AI-assisted quality gates.

The pipeline should support:

- Automated test execution.
- Result collection.
- Failure reporting.
- Quality gate enforcement.
- Evidence preservation.

Future experiments may introduce risk-based test selection, intelligent failure analysis, and AI-assisted reporting.

Critical tests must not be silently excluded by AI-generated recommendations.

## 15. AI Experiment Strategy

Future AI-assisted testing experiments will be evaluated using controlled comparisons.

Potential comparison groups include:

- Reviewed reference artifacts.
- AI-generated artifacts without execution feedback.
- AI-generated artifacts with validation and execution feedback.

Evaluation criteria may include:

- Functional correctness.
- Requirement coverage.
- Scenario relevance.
- Edge case recall.
- Duplicate scenario frequency.
- Invalid scenario frequency.
- Automation execution success.
- Defect detection effectiveness.
- Execution time.
- Token consumption.
- Inference cost.

Each experiment must document its model version, prompt configuration, input context, evaluation dataset, and relevant execution settings.

## 16. Artifact Provenance

Artifacts will be classified according to their preparation process:

| Classification | Description |
|---|---|
| Human-authored | Created independently by a human without generative AI assistance |
| AI-assisted | Created or revised with generative AI assistance and human review |
| AI-generated | Produced by a generative AI system |
| AI-generated and human-reviewed | Produced by AI and subsequently evaluated or corrected by a human |

Reference datasets used for experimental comparisons must preserve their provenance.

AI-generated suggestions must not be silently incorporated into an independent human reference dataset.

## 17. Approval and Maintenance

| Role | Status |
|---|---|
| QA Engineer | Pending review |

This strategy will be updated as the laboratory evolves and additional testing requirements, techniques, and experimental constraints are identified.