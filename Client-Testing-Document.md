> The updated Client and Server testing document is available in [Testing Document](Testing-Document).

<!-- AI-generated with GPT-6, 2026-10-23, reviewed by Haechan Jung -->

# Client Testing Document

Unit and Integration testing for the Expo / React Native client. Shared test responsibility and execution schedule will be documented with the server testing plan.

## Plan

### Frameworks

- **Test runner and assertions:** Node.js `node:test` and `node:assert/strict`.
- **React integration:** real React/React DOM and TanStack Query in jsdom.
- **Mocks:** `t.mock.method`, shared module mocks and in-memory native storage.
- **Coverage:** c8 12.0.0 with inline TypeScript source maps.

### Coverage goals

The line-coverage targets below apply to subsequent evaluations. They were set after the initial measurement, so the current results are reported as a baseline. Branch coverage is also reported to identify missing decisions.

Measure all 199 runtime TS/TSX source files, including unimported files at 0%. Exclude dependencies, tests and files that contain only type definitions with no executable code (`.d.ts` and the 13 modules listed in `.c8rc.json`). Revisit exclusions if those modules gain executable code.

| Layer | Line coverage target | Priority |
| --- | --- | --- |
| Rules and utilities | 95% | Input validation, boundaries and decision branches |
| Data: API, DTO, network, storage and Query | 80% | Request/response contracts and failure handling |
| Feature Hooks and Providers | 80% | State transitions, cache updates and recovery |
| UI components, screens and routes | 70% | Observable display, callbacks and screen behavior |

Evaluate combined Unit/Integration coverage against each threshold.

### Scope & Exclusions

- **Unit scope:** verify one function, module or component's observable behavior: rules/validation, API request and response transformations, storage, and UI display, enabled state and callbacks. Cover minimum/maximum and intermediate valid values, supported choices and meaningful combinations, plus invalid-input handling.
- **Integration scope:** verify real application modules working together for authentication, onboarding, meal records and recommendation saving. Check persisted data and actual Query cache/observer updates, including success callbacks. Exercise storage/request failures, duplicate submissions, late responses and retry/recovery.
- **Mock boundaries:** keep the logic under test real. Replace external dependencies with controlled HTTP responses, device mocks and in-memory storage. Integration tests use real React, Providers and QueryClient rather than simulated React/Query Hooks. Unit tests may isolate a single module by replacing its dependencies.
- **Isolation between tests:** reset stored data, sessions and mocks; restore changed globals. Control response order, time or randomness when these affect the expected result.
- **Outside this scope:** backend persistence/validation and AI output quality; native React Native input, navigation and device rendering. Static HTML and jsdom tests verify selected frontend contracts, not full mobile user flows. Unit/Integration tests require no live server; automated mobile E2E tests are not currently provided.

### Reproducible commands

Environment: macOS, Node v26.0.0, npm 12.0.2. From the repository root:

```sh
cd client
npm ci --ignore-scripts
npm test
./node_modules/.bin/c8 --reports-dir coverage/unit --temp-directory coverage/unit/tmp node --test tests/unit/*.test.cjs
./node_modules/.bin/c8 --reports-dir coverage/integration --temp-directory coverage/integration/tmp node --test tests/integration/*.test.cjs
./node_modules/.bin/c8 --reports-dir coverage/combined --temp-directory coverage/combined/tmp node --test tests/unit/*.test.cjs tests/integration/*.test.cjs
node scripts/coverage-layers.cjs
```

HTML/JSON reports: `client/coverage/{unit,integration,combined}/`; layer totals: `client/coverage/layers.json`.

## Results

**Commands used** (working directory: `client/`; coverage reports use `.c8rc.json`):

```sh
./node_modules/.bin/c8 --reports-dir coverage/unit --temp-directory coverage/unit/tmp node --test tests/unit/*.test.cjs
./node_modules/.bin/c8 --reports-dir coverage/integration --temp-directory coverage/integration/tmp node --test tests/integration/*.test.cjs
./node_modules/.bin/c8 --reports-dir coverage/combined --temp-directory coverage/combined/tmp node --test tests/unit/*.test.cjs tests/integration/*.test.cjs
node scripts/coverage-layers.cjs
```

The combined run was repeated for the coverage report; all 193 tests passed and the coverage values below were unchanged.

**Date:** October 23, 2026. **Version:** `1ecbe6288f8e970883c53975882fe72a6ef704dc`

| Run | Passed / total | Failed / skipped | Lines | Branches | Functions |
| --- | ---: | --- | ---: | ---: | ---: |
| Unit | 156 / 156 | 0 / 0 | 37.66% | 70.85% | 46.63% |
| Integration | 37 / 37 | 0 / 0 | 24.69% | 68.39% | 35.53% |
| Combined | 193 / 193 | 0 / 0 | 45.99% | 77.13% | 50.73% |


| Layer | Combined lines | Combined branches | Line target |
| --- | ---: | ---: | --- |
| Rules, utilities and other runtime modules | 96.66% | 90.85% |95% |
| Data: API, DTO, network, storage and Query | 79.75% | 85.30% | 80% |
| Feature Hooks and Providers | 44.26% | 77.17% | 80% |
| UI components, screens and routes | 25.09% | 42.34% | 70% |

![Unit, Integration and combined coverage by architectural layer](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/client-testing-coverage-by-layer.png)
- **Main gap:** UI/routes contain 9,602 of 16,614 measured lines (58%) but only 25.09% are covered. Hooks/Providers also have substantial gaps. Prioritize untested screen behavior and feature flows; passing tests do not establish complete feature coverage.



Test authoring criteria: [client/tests/test.md](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/1ecbe6288f8e970883c53975882fe72a6ef704dc/client/tests/test.md).
