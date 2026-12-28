# Environment Setup

## 1. Project Overview

The AI-Powered Quality Engineering Lab uses Cypress Real World App (RWA) as a reference application for experiments involving software testing, test automation, artificial intelligence, and quality engineering.

The original application and test suite are preserved to establish a baseline before introducing AI-assisted testing techniques.

## 2. Reference Repository

- Original repository: https://github.com/cypress-io/cypress-realworld-app
- Laboratory repository: `ai-qa-cypress-lab`
- Working branch: `lab/01-environment-setup`
- Baseline commit: `ac056987cc64c848d4c3791475bb4fb9863db4f6`

## 3. Development Environment

| Component | Version or configuration |
|---|---|
| Operating system | macOS |
| Architecture | ARM64 (Apple Silicon) |
| Node.js | 22.20.0 |
| npm | 10.9.3 |
| NVM | 0.42.0 |
| Yarn Classic | 1.22.22 |
| Git | 2.48.1 |
| Cypress | 16.7.0 |
| Browser | Google Chrome |
| Frontend | React |
| Language | TypeScript |

## 4. Installation

Select the Node.js version required by the project:

```bash
nvm install 22.20.0
nvm use 22.20.0
```

Install Yarn Classic:

```bash
npm install -g yarn@1
```

Install project dependencies:

```bash
yarn install
```

Verify the Cypress installation:

```bash
yarn cypress version
yarn cypress verify
```

## 5. Application Startup

Start the application:

```bash
yarn dev
```

Local services:

- Frontend: http://localhost:3000
- Backend: http://localhost:3001

Keep the application running in a separate terminal during automated test execution.

## 6. Cypress Configuration

| Setting | Value |
|---|---|
| Desktop viewport | 1280 × 1000 |
| Mobile viewport script | 375 × 667 |
| Mobile viewport breakpoint | 414 px |
| Headless retries | 2 |
| Code coverage | Disabled by default |
| Visual testing integration | Percy |
| Service startup timeout | 60 seconds |

## 7. Test Execution

Interactive execution:

```bash
yarn cypress:open
```

Desktop UI tests:

```bash
yarn cypress:run --browser chrome --headless --spec "cypress/tests/ui/*.spec.ts"
```

API tests:

```bash
yarn test:api --browser chrome --headless
```

## 8. Test Data Management

The original application provides test data seeding and retrieval through the test data API.

The Cypress configuration registers the following tasks:

- `db:seed`
- `find:database`
- `filter:database`

The local `data/database.json` file may change during application usage and automated test execution. Runtime data changes must not be included in laboratory implementation commits.

## 9. Environment Validation

The environment was validated on December 28, 2026.

- Manual smoke test: 7/7 checks passed.
- Original UI test suite: 58/58 tests passed.
- Original API test suite: 51/51 tests passed.
- Combined baseline: 109/109 tests passed.

## 10. Current Limitations

- The initial baseline includes local desktop UI and API tests only.
- Mobile, component, unit, demo, and external authentication tests are excluded from the initial baseline.
- Code coverage and test stability have not yet been measured.
- No AI integration has been implemented at this stage.