# SESSION-003 — Bank Accounts Exploratory Testing

## 1. Session Information

| Attribute | Value |
|---|---|
| Session ID | SESSION-003 |
| Charter ID | CH-002 |
| Module ID | MOD-002 |
| Module | Bank Accounts |
| Tester | Daniele Carnauba |
| Date | 2026-12-30 |
| Start time | 15:20 |
| End time | 17:34 |
| Planned duration | 30 minutes |
| Actual duration | 134 minutes |
| Environment | Local development |
| Browser | Google Chrome |
| Status | Completed |
| Template provenance | AI-assisted |
| Observation provenance | Manual execution |

## 2. Session Objective

Explore bank account management workflows, focusing on input validation,
data integrity, account creation, persistence, duplicate registration,
soft deletion, and account ownership.

Identify potential defects, candidate requirements, edge cases,
and opportunities for automated regression coverage.

## 3. Preconditions

- Frontend available at http://localhost:3000.
- Backend available at http://localhost:3001.
- Local database initialized with seeded test data.
- At least two test users available.
- Browser Developer Tools available.
- Existing bank account UI specification reviewed.
- Synthetic bank account data available.
- Evidence directory created.

## 4. Exploration Log

| Observation ID | Action | Test Data | Expected Behavior | Actual Behavior | Classification | Evidence |
|---|---|---|---|---|---|---|
| OBS-BA-001 | Authenticate and navigate to the Bank Accounts page. | Existing test user. | Display the user's bank accounts and provide an option to create a new account. | The Bank Accounts page displayed an existing account marked as Deleted and a CREATE button. | PASS | [Screenshot](../evidence/SESSION-003/SESSION-003-BA-001.png) |
| OBS-BA-002 | Click CREATE on the Bank Accounts page. | Authenticated test user. | Display the bank account creation form. | The Create Bank Account page displayed Bank Name, Routing Number, Account Number, and a SAVE button. | PASS | [Screenshot](../evidence/SESSION-003/SESSION-003-BA-002.png) |
| OBS-BA-003 | Create a bank account using alphanumeric values and special characters in numeric fields. | Bank Name: Nu bank; Routing Number: 123asd@#$; Account Number: 1234213@#as. | Reject non-numeric banking identifiers and display validation feedback. | The form accepted the submitted values and redirected to the Bank Accounts page. The newly created account was displayed alongside the previously created Banco Itaú account and the existing account marked as Deleted. Both active accounts displayed a Delete button. | CONFIRMED_DEFECT | Manual observation |
| OBS-BA-004 | Register multiple bank accounts using identical field values. | Identical bank name, routing number, and account number. | Reject registration when the account number is already associated with an active bank account belonging to the same user and display appropriate validation feedback. | Multiple bank accounts with identical field values could be created successfully. Database inspection confirmed three active records with identical banking details and different IDs belonging to the same user. | CONFIRMED_DEFECT | Manual execution; OBS-BA-020; [Database inspection log](../evidence/SESSION-003/database-inspection.log) |
| OBS-BA-005 | Click SAVE without completing the registration form. | All fields empty. | Prevent submission and display required-field validation feedback. | A browser validation tooltip displayed "Preencha este campo". The Bank Name field was highlighted in red, the message "Enter a bank name" appeared, and the SAVE button became disabled. | PASS | [Screenshot](../evidence/SESSION-003/SESSION-003-BA-005.png) |
| OBS-BA-006 | Interact with each required field without providing a value. | Empty Bank Name, Routing Number, and Account Number. | Display the corresponding required-field validation message for each field. | Empty fields were highlighted in red and displayed the messages "Enter a bank name", "Enter a valid bank routing number", and "Enter a valid bank account number". | PASS | [Screenshot](../evidence/SESSION-003/SESSION-003-BA-006.png) |
| OBS-BA-007 | Reload the Bank Accounts page after creating new bank accounts. | Previously created bank accounts. | Newly created bank accounts should remain available after page reload. | All previously created bank accounts remained visible in the list after reloading the page. | PASS | Manual observation |
| OBS-BA-008 | Create a bank account using valid input values. | Bank Name: QA Test Bank; Routing Number: 123456789; Account Number: 987654321. | Allow account creation with valid input values. | The bank account was created successfully. | PASS | Manual observation |
| OBS-BA-009 | Attempt to test bank name validation using whitespace-only input. | Intended input: five whitespace characters. | Reject bank names containing only whitespace. | The bank account was created successfully. Subsequent database inspection identified the literal text "5 espaços" instead of whitespace-only input. The intended scenario was subsequently repeated in OBS-BA-021. | OBSERVATION | Manual observation; OBS-BA-020; OBS-BA-021 |
| OBS-BA-010 | Enter a bank name containing four characters. | Bank Name: Bank. | Reject bank names shorter than five characters. | The message "Must contain at least 5 characters" was displayed, and the SAVE button was disabled. | PASS | Manual observation |
| OBS-BA-011 | Create a bank account using a bank name containing exactly five characters. | Bank Name: BankX. | Accept bank names containing five characters. | The bank account was created successfully. | PASS | Manual observation |
| OBS-BA-012 | Create a bank account using a bank name containing six characters. | Bank Name: BankXY. | Accept bank names containing six characters. | The bank account was created successfully. | PASS | Manual observation |
| OBS-BA-013 | Enter a routing number containing ten digits. | Routing Number: 1234567890. | Reject routing numbers exceeding nine digits. | The message "Must contain a valid routing number" was displayed, and the SAVE button was disabled. | PASS | Manual observation |
| OBS-BA-014 | Create a bank account using a routing number containing only alphabetic characters. | Routing Number: abcdefghi; Account Number: 987654321. | Reject routing numbers containing alphabetic characters. | The bank account was created successfully. | CONFIRMED_DEFECT | Manual observation |
| OBS-BA-015 | Create a bank account using a routing number containing letters and special characters. | Routing Number: 123asd@#$; Account Number: 987654321. | Reject routing numbers containing non-numeric characters. | The bank account was created successfully. | CONFIRMED_DEFECT | Manual observation |
| OBS-BA-016 | Create a bank account using an account number containing only alphabetic characters. | Routing Number: 123456789; Account Number: abcdefghi. | Reject account numbers containing alphabetic characters. | The bank account was created successfully. | CONFIRMED_DEFECT | Manual observation |
| OBS-BA-017 | Create a bank account using an account number containing letters and special characters. | Routing Number: 123456789; Account Number: 1234213@#as. | Reject account numbers containing non-numeric characters. | The bank account was created successfully. | CONFIRMED_DEFECT | Manual observation |
| OBS-BA-018 | Create a bank account using banking identifiers containing leading zeros. | Bank Name: QA Zero Bank; Routing Number: 012345678; Account Number: 001234567. | Accept valid banking identifiers and preserve their leading zeros. | The bank account was created successfully. Subsequent database inspection confirmed that both banking identifiers were stored with their leading zeros preserved. | PASS | Manual observation; OBS-BA-020 |
| OBS-BA-019 | Inspect the frontend bank account validation schema and form submission behavior. | src/components/BankAccountForm.tsx | Identify the validation rules associated with the observed input validation behavior. | The schema validates required fields and string lengths. No explicit numeric-only validation, whitespace-only bank name validation, or duplicate account validation was identified in the inspected schema. | OBSERVATION | src/components/BankAccountForm.tsx:9-18,67-78,82-132,141-151 |
| OBS-BA-020 | Inspect persisted bank account records in the local database. | data/database.json; bankaccounts collection. | Verify the persistence of submitted banking identifiers, duplicate records, and leading zeros. | Non-numeric routing and account numbers were persisted. Three active records belonging to the same user contained identical banking details and different IDs. Leading zeros were preserved. The record associated with the whitespace test contained the literal text "5 espaços", requiring the scenario to be repeated. | OBSERVATION | [Database inspection log](../evidence/SESSION-003/database-inspection.log) |
| OBS-BA-021 | Repeat the bank name validation test using whitespace-only input and inspect the persisted record. | Bank Name: five whitespace characters; Routing Number: 123456789; Account Number: 1234567890. | Reject bank names containing only whitespace and prevent account creation. | The bank account was created successfully. Database inspection confirmed that the bank name was persisted with five whitespace characters. The record remained active with isDeleted set to false. | CONFIRMED_DEFECT | [Database inspection log](../evidence/SESSION-003/database-inspection.log) |
| OBS-BA-022 | Inspect the GraphQL schema for bank account creation. | backend/graphql/schema.graphql | Identify server-side input constraints for bank account creation. | The GraphQL mutation requires non-null string arguments but does not define length, numeric-only, whitespace-only, or uniqueness constraints. | OBSERVATION | backend/graphql/schema.graphql:5-8 |
| OBS-BA-023 | Inspect the GraphQL bank account creation resolver. | backend/graphql/resolvers/Mutation.ts | Determine whether additional input validation is performed before persistence. | The resolver forwards the authenticated user's ID and the supplied arguments directly to createBankAccountForUser without explicit input validation. | OBSERVATION | backend/graphql/resolvers/Mutation.ts:4-6 |
| OBS-BA-024 | Inspect the bank account creation and persistence functions. | backend/database.ts | Determine whether centralized validation or duplicate detection is performed before storing bank account records. | The creation function assigns the supplied values directly to a new record. The persistence function inserts the record without explicit numeric-only, whitespace-only, or duplicate account validation. | OBSERVATION | backend/database.ts:258-283 |
| OBS-BA-025 | Inspect the REST bank account creation route and its complete validation schema. | backend/bankaccount-routes.ts; backend/validators.ts | Identify differences between REST and GraphQL input validation. | The REST creation route applies isBankAccountValidator, which checks string types and trims whitespace. The complete validator does not enforce field lengths, numeric-only identifiers, non-empty values after trimming, or duplicate account prevention. These rules differ from the GraphQL creation path. | OBSERVATION | backend/bankaccount-routes.ts:41-48; backend/validators.ts:33-37 |
| OBS-BA-026 | Inspect ownership validation in GraphQL and REST bank account operations. | GraphQL resolvers; REST routes; database functions. | Verify whether bank account operations are explicitly restricted to resources owned by the authenticated user. | Account creation and listing use the authenticated user's ID. No explicit ownership verification was identified in the inspected GraphQL deletion resolver, REST retrieval-by-ID and deletion routes, or database soft-delete function. Additional investigation and controlled runtime testing are required. | POTENTIAL_DEFECT | backend/graphql/resolvers/Mutation.ts:7-10; backend/graphql/resolvers/Query.ts:4-13; backend/bankaccount-routes.ts:26-38,50-63; backend/database.ts:285-290 |
| OBS-BA-027 | Inspect the GraphQL handler configuration and user context. | backend/app.ts | Determine how the authenticated user is made available to GraphQL resolvers. | The GraphQL context exposes req.raw.user to resolvers. No explicit authentication or resource ownership check was identified in the inspected GraphQL handler configuration. | OBSERVATION | backend/app.ts:101-110 |
| OBS-BA-028 | Inspect the authentication middleware implementation. | backend/helpers.ts | Determine whether authentication also enforces resource ownership. | The ensureAuthenticated middleware checks whether the request is authenticated and returns HTTP 401 for unauthenticated requests. It does not explicitly verify ownership of the requested bank account. | OBSERVATION | backend/helpers.ts:98-113 |
| OBS-BA-029 | Inspect the generic database lookup functions and user-scoped bank account listing. | backend/database.ts | Determine whether bank account queries are restricted to the authenticated user. | The user-scoped listing function filters records by userId. The generic lookup function retrieves records using the supplied key and value without an additional ownership constraint. | OBSERVATION | backend/database.ts:111-129,840 |
| OBS-BA-030 | Review the existing REST and GraphQL bank account API tests. | cypress/tests/api/api-bankaccounts.spec.ts | Identify existing automated coverage for bank account operations. | Seven positive API tests were identified, covering account listing, retrieval, creation, and deletion. No explicit negative input validation, unauthenticated request, or cross-user authorization tests were identified in the inspected file. | OBSERVATION | cypress/tests/api/api-bankaccounts.spec.ts:16-149 |
| OBS-BA-031 | Review ownership assertions in the REST and GraphQL account listing tests. | Existing API listing tests. | Verify that all returned bank accounts belong to the authenticated user. | Both listing tests validate the owner of only the first returned record. Additional records are not checked for ownership. | COVERAGE_GAP | cypress/tests/api/api-bankaccounts.spec.ts:39-47,85-107 |
| OBS-BA-032 | Review assertions in the existing bank account creation API tests. | REST and GraphQL creation tests. | Verify that submitted banking details are correctly returned and persisted. | The tests verify successful creation and ownership but do not explicitly compare all submitted banking details with returned or persisted values. | COVERAGE_GAP | cypress/tests/api/api-bankaccounts.spec.ts:60-74,108-136 |
| OBS-BA-033 | Review assertions in the existing bank account deletion API tests. | REST and GraphQL deletion tests. | Verify successful deletion and the resulting persisted account state. | Both tests assert HTTP status 200 without explicitly verifying the persisted soft-delete state. The GraphQL deletion test also does not verify the mutation result or absence of GraphQL errors. | COVERAGE_GAP | cypress/tests/api/api-bankaccounts.spec.ts:76-83,137-147 |
| OBS-BA-034 | Review the existing API tests for negative input validation and authorization scenarios. | REST and GraphQL bank account API tests. | Identify automated tests for invalid input, unauthenticated requests, and cross-user operations. | No explicit tests covering these scenarios were identified in the inspected bank account API test file. | COVERAGE_GAP | cypress/tests/api/api-bankaccounts.spec.ts:16-149 |
| OBS-BA-035 | Inspect the description of the REST bank account deletion test context. | Existing REST deletion test. | Ensure that the test description matches the endpoint under test. | The context description references DELETE /contacts/:bankAccountId, while the actual request targets DELETE /bankAccounts/:bankAccountId. | IMPROVEMENT | cypress/tests/api/api-bankaccounts.spec.ts:76-79 |
| OBS-BA-036 | Delete an active bank account and reload the Bank Accounts page. | BankX; account ID: bF1Qi69sw. | Mark the account as deleted, retain it in the list, remove the deletion action, and preserve its state after page reload. | The account remained visible with the label (Deleted). The DELETE button was no longer displayed, and the deleted state persisted after reloading the page. | PASS | Manual execution |
| OBS-BA-037 | Inspect the persisted bank account after deletion. | BankX; account ID: bF1Qi69sw. | Retain the database record and update isDeleted to true. | The database record remained stored, and isDeleted was set to true, confirming the soft-delete behavior. | PASS | soft-delete-verification.log |
| OBS-BA-038 | Inspect account timestamps after soft deletion. | BankX; createdAt and modifiedAt fields. | Update the modifiedAt timestamp to reflect the date and time of the soft-delete operation while preserving createdAt. | The modifiedAt timestamp remained equal to createdAt after the account was deleted. Source code inspection confirmed that removeBankAccountById updates only isDeleted, preventing the modification timestamp from reflecting the deletion operation. | CONFIRMED_DEFECT | soft-delete-verification.log; backend/database.ts:285-290 |
| OBS-BA-039 | Delete the last active bank account associated with a user. | Arvilla_Hegmann; D'Amore Inc Bank. | Mark the last active account as deleted while allowing the user to create a new bank account. | The account remained visible with the label (Deleted), and the CREATE button remained available. | PASS | [Screenshot](../evidence/SESSION-003/SESSION-003-BA-039.png) |
| OBS-BA-040 | Inspect the user's bank account records after deleting the last active account. | User ID: GjWovtg2hr; account ID: I8qfnpz9q4a. | Retain the deleted record and ensure that no active bank accounts remain. | Database inspection confirmed one stored account, zero active accounts, one deleted account, and isDeleted set to true. | PASS | last-active-account-verification.log |
| OBS-BA-041 | Verify the modification timestamp after soft deletion using a second test user. | D'Amore Inc Bank; account ID: I8qfnpz9q4a. | Update modifiedAt to reflect the soft-delete operation performed on 2026-12-30. | The account was marked as deleted, but modifiedAt still contained the timestamp 2024-03-07T11:35:16.676Z, reproducing the previously identified timestamp defect. | CONFIRMED_DEFECT | last-active-account-verification.log; FIND-BA-011 |
| OBS-BA-042 | Fill in the bank account creation form and navigate back without saving. | QA Cancel Bank; routing number: 123456789; account number: 9876543210. | Discard unsaved account details and prevent account creation. | Navigation back to the Bank Accounts page was successful. The account was not displayed in the list, and the form fields were empty when the creation page was accessed again. | PASS | Manual execution |
| OBS-BA-043 | Inspect the available actions in the bank account creation form. | Bank account creation form. | Provide an explicit cancellation action to allow users to abandon account creation without saving. | No CANCEL button was available. The user had to use the browser's Back button to abandon the form. | IMPROVEMENT | Manual execution |
| OBS-BA-044 | Inspect the database after abandoning the bank account creation form. | QA Cancel Bank. | Ensure that unsaved account details are not persisted. | Database inspection returned zero matching accounts, confirming that no bank account was created. | PASS | cancel-creation-verification.log |
| OBS-BA-045 | Verify bank account listing isolation between two authenticated users, including page reload. | Heath93 (uBmeaz5pX); Arvilla_Hegmann (GjWovtg2hr). | Display only bank accounts associated with the authenticated user and preserve account isolation after page reload. | Heath93 displayed the three newly created active accounts. Arvilla_Hegmann displayed only three accounts belonging to his own user, all marked as Deleted. No active accounts belonging to Heath93 were displayed. Account isolation remained correct after page reload. | PASS | [Owner screenshot](../evidence/SESSION-003/SESSION-003-BA-045-owner.png); [Non-owner screenshot](../evidence/SESSION-003/SESSION-003-BA-045-non-owner.png); [Database setup log](../evidence/SESSION-003/authorization-test-setup.log) |
| OBS-BA-046 | Retrieve an account belonging to the authenticated user through the REST API. | User: Arvilla_Hegmann; Account ID: I8qfnpz9q4a | The API returns the requested account. | HTTP 200; the returned account belongs to the authenticated user. | PASS | [Log](../evidence/SESSION-003/rest-authorization-read-verification.log) |
| OBS-BA-047 | Retrieve a bank account without authentication. | Account ID: I8qfnpz9q4a; no authentication credentials | The API rejects the unauthenticated request. | HTTP 401; no account data returned. | PASS | [Log](../evidence/SESSION-003/rest-authorization-read-verification.log) |
| OBS-BA-048 | Retrieve a bank account belonging to another user through the REST API. | Authenticated user: Arvilla_Hegmann; Account owner: Heath93; Account ID: W7nU9i_al | The API denies access to the account belonging to another user. | HTTP 200; the API returns the account belonging to Heath93. | CONFIRMED_DEFECT | [Screenshot](../evidence/SESSION-003/SESSION-003-BA-046-rest-retrieval.png); [Log](../evidence/SESSION-003/rest-authorization-read-verification.log) |
| OBS-BA-049 | Review the remaining cross-user authorization scenarios for REST and GraphQL deletion operations. | EXP-BA-012c; EXP-BA-012d | Deletion operations enforce resource ownership validation. | Potential authorization weaknesses were identified through static analysis. Runtime verification was deferred to the automated testing phase to preserve the exploratory session scope. | OBSERVATION | OBS-BA-026; OBS-BA-027; OBS-BA-028; OBS-BA-029 |

## 5. Candidate Requirements

| Candidate ID | Description | Source | Validation Status |
|---|---|---|---|
| REQ-BA-001 | The application shall update the modifiedAt timestamp whenever a bank account record is modified, including soft-delete operations, while preserving the original createdAt timestamp. | OBS-BA-038; OBS-BA-041 | Defined — Not satisfied |
| REQ-BA-002 | The application shall display only bank accounts associated with the authenticated user. | OBS-BA-001; OBS-BA-029; OBS-BA-045 | Validated in UI; direct API verification pending |
| REQ-BA-003 | The application shall allow authenticated users to create bank accounts using valid input values. | OBS-BA-008 | Validated |
| REQ-BA-004 | Bank Name, Routing Number, and Account Number shall be required fields. | OBS-BA-005; OBS-BA-006 | Validated in UI |
| REQ-BA-005 | Bank names shall contain at least five characters. | OBS-BA-010; OBS-BA-011; OBS-BA-012 | Validated in UI |
| REQ-BA-006 | Bank names shall contain at least one non-whitespace character. | OBS-BA-021 | Not satisfied |
| REQ-BA-007 | Routing numbers shall contain exactly nine numeric digits. | OBS-BA-013; OBS-BA-014; OBS-BA-015; OBS-BA-019 | Not satisfied |
| REQ-BA-008 | Account numbers shall contain between nine and twelve numeric digits. | OBS-BA-016; OBS-BA-017; OBS-BA-019 | Not satisfied |
| REQ-BA-009 | The application shall preserve leading zeros in banking identifiers. | OBS-BA-018; OBS-BA-020 | Validated |
| REQ-BA-010 | Successfully created bank accounts shall persist after page reload. | OBS-BA-007 | Validated |
| REQ-BA-011 | Bank account deletion shall retain the original record and mark it as deleted. | OBS-BA-036; OBS-BA-037 | Validated |
| REQ-BA-012 | Deleted bank accounts shall display a deleted-state indicator and shall not expose the deletion action. | OBS-BA-036 | Validated |
| REQ-BA-013 | Users without active bank accounts shall retain access to the account creation workflow. | OBS-BA-039; OBS-BA-040 | Validated |
| REQ-BA-014 | Unsaved bank account details shall not be persisted when the user abandons the creation form. | OBS-BA-042; OBS-BA-044 | Validated |
| REQ-BA-015 | Bank account retrieval and deletion shall be restricted to authorized users. | OBS-BA-026; OBS-BA-027; OBS-BA-028; OBS-BA-029; OBS-BA-048; OBS-BA-049 | Not satisfied — REST retrieval confirmed; deletion verification pending |
| REQ-BA-016 | The application shall prevent registration of an active bank account when the same account number is already associated with another active bank account belonging to the same user. | OBS-BA-004; OBS-BA-020 | Defined — Not satisfied |
| REQ-BA-017 | REST and GraphQL bank account creation interfaces shall enforce consistent business validation rules. | OBS-BA-022; OBS-BA-023; OBS-BA-024; OBS-BA-025 | Not satisfied — Static analysis |

## 6. Candidate Test Scenarios

| Scenario ID | Description | Test Technique | Priority |
|---|---|---|---|
| SCN-BA-001 | Verify that soft deletion updates the modifiedAt timestamp while preserving the original createdAt timestamp. | Data Integrity Testing; State Transition Testing | Medium |
| SCN-BA-002 | Attempt to create a bank account using a whitespace-only bank name. | Equivalence Partitioning; Negative Testing | High |
| SCN-BA-003 | Attempt to create bank accounts using alphabetic, alphanumeric, and special characters in routing numbers. | Equivalence Partitioning; Negative Testing | High |
| SCN-BA-004 | Attempt to create bank accounts using alphabetic, alphanumeric, and special characters in account numbers. | Equivalence Partitioning; Negative Testing | High |
| SCN-BA-005 | Attempt to register multiple active bank accounts with the same account number for the same user, including variations in bank name and routing number. | Negative Testing; Data Integrity Testing | High |
| SCN-BA-006 | Verify that leading zeros are preserved in submitted, returned, and persisted banking identifiers. | Data Integrity Testing | High |
| SCN-BA-007 | Verify that all bank accounts returned by the REST listing endpoint belong to the authenticated user. | Authorization Testing | High |
| SCN-BA-008 | Verify that all bank accounts returned by the GraphQL listing query belong to the authenticated user. | Authorization Testing | High |
| SCN-BA-009 | Attempt to retrieve another user's bank account through the REST API. | Security Testing; Authorization Testing | High |
| SCN-BA-010 | Attempt to delete another user's bank account through the REST API. | Security Testing; Authorization Testing | High |
| SCN-BA-011 | Attempt to delete another user's bank account through GraphQL. | Security Testing; Authorization Testing | High |
| SCN-BA-012 | Verify that unauthenticated bank account API requests are rejected. | Security Testing; Negative Testing | High |
| SCN-BA-013 | Verify that invalid bank account inputs are rejected consistently by REST and GraphQL. | API Testing; Negative Testing | High |
| SCN-BA-014 | Verify that submitted bank account details match returned and persisted values. | API Testing; Data Integrity Testing | High |
| SCN-BA-015 | Verify the REST deletion response and the persisted soft-delete state. | API Testing; State Transition Testing | High |
| SCN-BA-016 | Verify the GraphQL deletion result, absence of GraphQL errors, and persisted soft-delete state. | API Testing; State Transition Testing | High |
| SCN-BA-017 | Delete the last active bank account and verify that account creation remains available. | State Transition Testing | Medium |
| SCN-BA-018 | Abandon the bank account creation form without saving and verify that no record is persisted. | State Transition Testing; Data Integrity Testing | Medium |
| SCN-BA-019 | Verify that deleted bank account state persists after page reload. | Persistence Testing | Medium |

## 7. Potential Edge Cases

| Edge Case ID | Description | Observed Behavior | Follow-up Required |
|---|---|---|---|
| EDGE-BA-001 | Bank name containing only whitespace. | The account was created and the whitespace-only name was persisted. | Add validation and regression coverage. |
| EDGE-BA-002 | Routing number containing only alphabetic characters. | The account was created successfully. | Add numeric-only validation and regression coverage. |
| EDGE-BA-003 | Routing number containing letters and special characters. | Invalid characters were accepted and persisted. | Add negative input validation coverage. |
| EDGE-BA-004 | Account number containing only alphabetic characters. | The account was created successfully. | Add numeric-only validation and regression coverage. |
| EDGE-BA-005 | Account number containing letters and special characters. | Invalid characters were accepted and persisted. | Add negative input validation coverage. |
| EDGE-BA-006 | Multiple active bank accounts containing the same account number for the same user. | Three active records containing identical banking details and different IDs were persisted. Defect confirmed in FIND-BA-002. | Develop regression tests for account number uniqueness. |
| EDGE-BA-007 | Banking identifiers containing leading zeros. | Leading zeros were preserved in the database. | Add data integrity regression coverage. |
| EDGE-BA-008 | Deletion of the last active bank account. | The deleted record remained visible and the CREATE button remained available. | Complete page reload verification and add regression coverage. |
| EDGE-BA-009 | Soft deletion without updating the modification timestamp. | The modifiedAt timestamp was not updated in two tested accounts. Defect confirmed in BUG-008. | Develop regression tests for modification timestamp integrity. |
| EDGE-BA-010 | Abandoning a populated creation form without saving. | Form values were discarded and no matching record was persisted. | Consider regression coverage and an explicit cancellation action. |
| EDGE-BA-011 | Retrieval or deletion of an account owned by another user. | Unauthorized REST retrieval was confirmed in BUG-007. REST and GraphQL deletion authorization weaknesses were identified through static analysis but were not verified at runtime. | Develop cross-user authorization tests for retrieval and deletion. |
| EDGE-BA-012 | Whitespace-only bank name submitted directly through REST. | Not executed; the inspected REST validator applies whitespace trimming without explicit non-empty validation. | Perform controlled API testing. |

## 8. Findings

| Finding ID | Description | Classification | Reproduction Status | Evidence | Bug Report |
|---|---|---|---|---|---|
| FIND-BA-001 | Bank account creation accepts non-numeric routing numbers, including alphabetic characters and special characters. Invalid values are persisted without numeric-only validation. | CONFIRMED_DEFECT | Reproduced manually; persisted values verified; root cause supported by source code analysis. | OBS-BA-003; OBS-BA-014; OBS-BA-015; OBS-BA-019; OBS-BA-020; OBS-BA-022; OBS-BA-023; OBS-BA-024 | [BUG-004](../findings/BUG-004-non-numeric-routing-number.md) |
| FIND-BA-002 | Bank account creation accepts duplicate account numbers for the same user. Multiple active records containing identical banking details and different IDs were persisted without uniqueness validation. | CONFIRMED_DEFECT | Reproduced manually; three duplicate records verified in the database; root cause supported by source code analysis. | OBS-BA-004; OBS-BA-019; OBS-BA-020; OBS-BA-024; OBS-BA-025 | [BUG-009](../findings/BUG-009-duplicate-bank-account-number.md) |
| FIND-BA-003 | Bank account creation accepts bank names containing only whitespace. The submitted whitespace-only value is persisted as an active bank account. | CONFIRMED_DEFECT | Reproduced manually; persisted whitespace-only value verified; root cause supported by source code analysis. | OBS-BA-019; OBS-BA-021; OBS-BA-022; OBS-BA-023; OBS-BA-024 | [BUG-005](../findings/BUG-005-whitespace-only-bank-name.md) |
| FIND-BA-004 | Bank account creation accepts non-numeric account numbers, including alphabetic characters and special characters. Invalid values are persisted without numeric-only validation. | CONFIRMED_DEFECT | Reproduced manually; persisted values verified; root cause supported by source code analysis. | OBS-BA-003; OBS-BA-016; OBS-BA-017; OBS-BA-019; OBS-BA-020; OBS-BA-022; OBS-BA-023; OBS-BA-024 | [BUG-006](../findings/BUG-006-non-numeric-account-number.md) |
| FIND-BA-005 | Missing resource ownership validation allows authenticated users to retrieve bank accounts belonging to other users through the REST API. Similar authorization weaknesses were identified through static analysis in REST and GraphQL deletion operations. | CONFIRMED_DEFECT | REST retrieval confirmed through controlled runtime testing. REST and GraphQL deletion verification deferred to the automated testing phase. | OBS-BA-026; OBS-BA-027; OBS-BA-028; OBS-BA-029; OBS-BA-046; OBS-BA-047; OBS-BA-048; OBS-BA-049 | [BUG-007](../findings/BUG-007-unauthorized-bank-account-retrieval.md) |
| FIND-BA-006 | Existing REST and GraphQL account listing tests verify ownership of only the first returned account instead of validating every returned record. | COVERAGE_GAP | Confirmed through automated test source code review. | OBS-BA-031 | N/A |
| FIND-BA-007 | Existing bank account creation API tests do not explicitly verify that all submitted banking details match the returned and persisted values. | COVERAGE_GAP | Confirmed through automated test source code review. | OBS-BA-032 | N/A |
| FIND-BA-008 | Existing bank account deletion API tests do not verify the persisted soft-delete state. The GraphQL deletion test also lacks explicit assertions for the mutation result and absence of GraphQL errors. | COVERAGE_GAP | Confirmed through automated test source code review. | OBS-BA-033 | N/A |
| FIND-BA-009 | The inspected bank account API test specification does not contain explicit negative input validation, unauthenticated request, or cross-user authorization scenarios. | COVERAGE_GAP | Confirmed through automated test source code review. | OBS-BA-030; OBS-BA-034 | N/A |
| FIND-BA-010 | The REST bank account deletion test context incorrectly references DELETE /contacts/:bankAccountId instead of DELETE /bankAccounts/:bankAccountId. | IMPROVEMENT | Confirmed through automated test source code review. | OBS-BA-035 | N/A |
| FIND-BA-011 | Bank account soft deletion does not update the modifiedAt timestamp, compromising the traceability of record modifications. | CONFIRMED_DEFECT | Reproduced with two distinct bank accounts belonging to different users; persisted timestamps verified; root cause supported by source code analysis. | OBS-BA-038; OBS-BA-041; soft-delete-verification.log; last-active-account-verification.log; backend/database.ts:285-290 | [BUG-008](../findings/BUG-008-soft-delete-modification-timestamp.md) |
| FIND-BA-012 | The bank account creation form does not provide an explicit cancellation action, requiring users to rely on browser navigation to abandon the operation. | IMPROVEMENT | Observed manually; absence of cancellation action verified. | OBS-BA-042; OBS-BA-043 | N/A |

## 9. Open Questions

| Question ID | Question | Status | Resolution |
|---|---|---|---|
| Q-BA-001 | Does the frontend enforce numeric-only routing numbers? | Resolved | No. The validation schema enforces string length but does not restrict the character set. |
| Q-BA-002 | Does the frontend enforce numeric-only account numbers? | Resolved | No. The validation schema enforces minimum and maximum string lengths without numeric-only validation. |
| Q-BA-003 | Are leading zeros preserved in banking identifiers? | Resolved | Yes. Local database inspection confirmed that leading zeros were preserved. |
| Q-BA-004 | Does the GraphQL creation path reject whitespace-only bank names? | Resolved | No. A bank account containing five whitespace characters in its name was successfully persisted. |
| Q-BA-005 | Does the application prevent duplicate bank account registration? | Resolved | No. Multiple active records containing identical banking details were persisted for the same user. |
| Q-BA-006 | Should duplicate bank account numbers be prohibited by the business rules? | Resolved | Yes. The laboratory defines that active bank accounts belonging to the same user shall have unique account numbers. The current implementation does not satisfy this requirement. See FIND-BA-002. |
| Q-BA-007 | Are REST and GraphQL bank account validation rules consistent? | Resolved | No. Source code inspection identified different validation and whitespace normalization rules. |
| Q-BA-008 | Does the REST creation endpoint persist whitespace-only bank names as empty strings? | Open | Controlled runtime testing is required. |
| Q-BA-009 | Do REST and GraphQL bank account operations enforce resource ownership validation? | Partially resolved | Missing ownership validation was confirmed in REST account retrieval through cross-user runtime testing. REST and GraphQL deletion authorization verification was deferred to the automated testing phase. |
| Q-BA-010 | Should the modifiedAt timestamp be updated when a bank account is soft-deleted? | Resolved | Yes. The laboratory defines soft deletion as a record modification that shall update modifiedAt. The current implementation does not satisfy this requirement. See FIND-BA-011. |
| Q-BA-011 | Does the bank account creation form provide an explicit cancellation action? | Resolved | No. The user must rely on browser navigation to abandon the form. See FIND-BA-012. |
| Q-BA-012 | Are unsaved bank account details persisted when the user abandons the creation form? | Resolved | No. Database inspection confirmed that no matching account was created. |
| Q-BA-013 | Does the deleted state persist after reloading the page when the last active bank account is deleted? | Resolved | Yes. Subsequent page reload verification confirmed that deleted accounts remained marked as Deleted. See OBS-BA-045. |
| Q-BA-014 | Does the bank account listing correctly isolate accounts belonging to different authenticated users? | Resolved in UI | Yes. Controlled testing with two distinct users confirmed account listing isolation, including after page reload. Direct API verification remains pending. |

## 10. Session Metrics

### 10.1 Exploration Metrics

| Metric | Count |
|---|---:|
| Total observations | 49 |
| Passed observations | 20 |
| General observations | 12 |
| Confirmed defect observations | 10 |
| Potential defect observations | 1 |
| Coverage gap observations | 4 |
| Improvement observations | 2 |

### 10.2 Finding Metrics

| Metric | Count |
|---|---:|
| Total distinct findings | 12 |
| Confirmed defects | 6 |
| Potential defects | 0 |
| Coverage gaps | 4 |
| Improvements | 2 |
| Bug reports created | 6 |

### 10.3 Test Design Metrics

| Metric | Count |
|---|---:|
| Candidate requirements | 17 |
| Candidate test scenarios | 19 |
| Potential edge cases | 12 |
| Authorization scenarios deferred to automation | 2 |

### 10.4 Evidence Metrics

| Metric | Count |
|---|---:|
| Total evidence files | 15 |
| Screenshots | 8 |
| Verification logs | 7 |

### 10.5 Metrics Interpretation

Multiple observations may support the same finding. Therefore, the
number of confirmed defect observations is greater than the number
of distinct confirmed defects.

The REST cross-user account retrieval defect was confirmed through
controlled runtime testing. REST and GraphQL cross-user deletion
scenarios were deferred to the automated testing phase and are not
counted as confirmed defects.

The duplicate bank account finding was classified as a confirmed
defect after establishing account number uniqueness among active
bank accounts belonging to the same user as a laboratory
business requirement.

The evidence count includes test preparation logs. These logs do not
independently establish the outcome of deferred scenarios.

## 11. Session Summary

The exploratory testing session investigated the Bank Accounts
module, focusing on account creation, input validation, data
persistence, deletion behavior, resource ownership, and existing
automated test coverage.

The exploration combined manual UI testing, controlled REST API
testing, database inspection, frontend and backend source code
analysis, and automated test specification review.

### 11.1 Main Results

The session produced 49 observations and identified 12 distinct
findings:

- 6 confirmed defects.
- 0 potential defects.
- 4 automated test coverage gaps.
- 2 improvement opportunities.

Six confirmed defects were documented in individual bug reports.

| Bug ID | Description | Severity |
|---|---|---|
| BUG-004 | Non-numeric routing number accepted | Medium |
| BUG-005 | Whitespace-only bank name accepted | Medium |
| BUG-006 | Non-numeric account number accepted | Medium |
| BUG-007 | Unauthorized cross-user bank account retrieval | High |
| BUG-008 | Soft deletion does not update modification timestamp | Medium |
| BUG-009 | Duplicate bank account number accepted | Medium |

### 11.2 Validated Behaviors

- Bank account creation with valid input.
- Mandatory field validation.
- Bank name minimum length validation.
- Routing number length validation.
- Preservation of leading zeros.
- Bank account persistence after page reload.
- Soft deletion and persistence of deleted records.
- Availability of account creation after deleting the last active account.
- Abandonment of account creation without persisting unsaved data.
- User-specific account listing through the UI.
- REST retrieval of an account by its owner.
- Rejection of unauthenticated REST account retrieval.

### 11.3 Main Risks Identified

| Risk | Related Finding |
|---|---|
| Persistence of invalid routing numbers | FIND-BA-001 |
| Duplication of banking records and ambiguity in account identification | FIND-BA-002 |
| Persistence of meaningless bank names | FIND-BA-003 |
| Persistence of invalid account numbers | FIND-BA-004 |
| Unauthorized access to another user's banking information | FIND-BA-005 |
| Insufficient automated test assertions and negative coverage | FIND-BA-006; FIND-BA-007; FIND-BA-008; FIND-BA-009 |
| Inaccurate record modification history | FIND-BA-011 |

### 11.4 Scope Limitations

The session did not attempt to exhaustively reproduce every
scenario covered by the existing automated test suite.

REST and GraphQL cross-user deletion authorization scenarios
were deferred to the automated testing phase.

Potential weaknesses in these operations were identified through
static analysis but were not confirmed through runtime testing.

Account number uniqueness was established as a laboratory business
requirement for active bank accounts belonging to the same user.
Uniqueness across different users and reuse of account numbers
after soft deletion were not evaluated.

Numeric-only banking field validation and modification timestamp
behavior were evaluated against candidate requirements adopted
for this laboratory.

### 11.5 Follow-up Actions

- Review and prioritize the six confirmed defects.
- Develop regression tests for bank account number uniqueness.
- Convert candidate test scenarios into automated regression tests.
- Strengthen existing API assertions.
- Expand negative input validation coverage.
- Expand object-level authorization coverage.
- Verify REST and GraphQL validation consistency.
- Verify modification timestamp behavior across deletion operations.
- Preserve traceability between requirements, findings, bug reports,
  and automated tests.

## 12. AI Assistance

### 12.1 AI Tool Information

| Attribute | Value |
|---|---|
| AI tool | ChatGPT |
| Provider | OpenAI |
| Usage approach | Human-in-the-loop |
| Primary purpose | Exploratory testing assistance and documentation |

### 12.2 AI-Assisted Activities

| Activity ID | Activity | AI Contribution | Human Validation |
|---|---|---|---|
| AI-BA-001 | Exploratory test planning | Suggested exploration scenarios and risk-based priorities. | Tester reviewed and selected the scenarios. |
| AI-BA-002 | Frontend source code analysis | Assisted in identifying validation constraints and missing checks. | Tester provided and inspected the source code. |
| AI-BA-003 | Backend source code analysis | Assisted in analyzing persistence, validation, and ownership controls. | Tester reviewed the relevant implementation. |
| AI-BA-004 | Automated test coverage review | Assisted in identifying missing assertions and negative scenarios. | Tester provided and reviewed the existing test specifications. |
| AI-BA-005 | Authorization testing | Assisted in planning controlled authorization scenarios and interpreting API responses. | Tester executed the REST retrieval scenarios using synthetic accounts. |
| AI-BA-006 | Requirement discovery | Assisted in deriving candidate requirements from observed behavior and identified risks. | Tester reviewed the proposed requirements. |
| AI-BA-007 | Bug report documentation | Assisted in structuring six bug reports and linking supporting evidence. | Tester created and maintained the report files. |

## 13. Review

| Attribute | Value |
|---|---|
| Reviewed by | Daniele Carnauba |
| Review date | 2026-12-30 |
| Review type | Self-review with AI assistance |
| Final status | Reviewed |