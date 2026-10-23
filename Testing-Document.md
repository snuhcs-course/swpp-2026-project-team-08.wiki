<!-- AI-generated with GPT-6, 2026-10-23, reviewed by Haechan Jung -->

# Testing Documentation

Client and server testing plan and results. Responsibilities and schedule below are a working draft.

## Test Responsibility & Schedule

**Working draft:** assignments and timing are provisional and can be adjusted as implementation and team availability change.

### Task Responsibility

Each owner prepares or extends the tests for the assigned feature, records failures and reruns the affected tests after fixes. Feature ownership includes relevant Client Unit/Integration tests and Server API/persistence checks.

| Proposed owner | Test scope | Main checks |
| --- | --- | --- |
| Haechan Jung | Account and onboarding | Sign-up/login, session handling, profile/consent validation, autosave and failed-save recovery |
| Doyeon Kim | Meal entry and editing | Food/ingredient input, meal creation and correction, invalid input, ownership and preservation of existing records after failed writes |
| Seoyeon Heo | Meal review and history | Review outcomes, ingredient-level results, record/detail display, rejected review updates and consistency after saving |
| Jaemin Kim | Recommendations and saving | Dietary restrictions, generated-result validation, graph retries, generation failure, bookmarking and links to later meals |

For acceptance testing, owners turn the same feature scope into short user scenarios and exchange them with another team member for review. The team shares full-suite runs, coverage collection and the final testing document; each owner addresses gaps in their own scope. AI quality evaluation is coordinated by Jaemin Kim as a provisional assignment, separately from fake-model workflow tests.

### Schedule

| Stage | Planned work | Expected record |
| --- | --- | --- |
| Iteration 3 — first pass | Review existing tests by owner, add missing boundary/error cases, draft feature acceptance scenarios and AI evaluation cases | Updated Unit/Integration tests, coverage baseline and acceptance/AI test plans |
| Iteration 3 — before submission | Run both suites and review the largest Layer gaps; exchange feature scenarios for peer review | Test results, known gaps and corrected scenarios |
| Iteration 4 | Execute acceptance scenarios on implemented Client/Server flows, fix reported failures and repeat affected tests | Acceptance results and regression-test evidence |
| Iteration 5 | Run Alpha/Beta sessions for the available release, collect feedback and retest fixes; repeat the full automated suite | Participant feedback, verified fixes and final testing results |

Before each submission or release, the team reruns the automated suites and updates results for the tested commit. Unimplemented features remain pending in the corresponding acceptance or AI plan.

## Unit & Integration Testing

### Plan

#### Frameworks

##### Client

- **Test runner and assertions:** Node.js `node:test` and `node:assert/strict`.
- **React integration:** real React/React DOM and TanStack Query in jsdom.
- **Mocks:** `t.mock.method`, shared module mocks and in-memory native storage.
- **Coverage:** c8 12.0.0 with inline TypeScript source maps.

##### Server

- **Test runner and assertions:** pytest 9.1.1 and Python assertions; pytest-asyncio 1.4.0 for async tests.
- **API integration:** real FastAPI and SQLAlchemy services through HTTPX `ASGITransport`, with in-memory SQLite.
- **Mocks:** pytest `monkeypatch` and `ScriptedChatModel` for external LLM responses.
- **Coverage:** coverage.py 7.17.0 with line and branch measurement.

#### Coverage goals

##### Client

The line-coverage targets below apply to subsequent evaluations. They were set after the initial measurement, so the current results are reported as a baseline. Branch coverage is also reported to identify missing decisions.

Measure all 199 runtime TS/TSX source files, including unimported files at 0%. Exclude dependencies, tests and files that contain only type definitions with no executable code (`.d.ts` and the 13 modules listed in `.c8rc.json`). Revisit exclusions if those modules gain executable code.

| Layer | Line coverage target | Priority |
| --- | --- | --- |
| Rules and utilities | 95% | Input validation, boundaries and decision branches |
| Data: API, DTO, network, storage and Query | 80% | Request/response contracts and failure handling |
| Feature Hooks and Providers | 80% | State transitions, cache updates and recovery |
| UI components, screens and routes | 70% | Observable display, callbacks and screen behavior |

Evaluate combined Unit/Integration coverage against each threshold.

##### Server

The line-coverage targets below apply to subsequent evaluations. The current results form the initial baseline; branch coverage is also reported to identify missing decisions.

Measure all 64 Python source files under `server/app/`, including unimported modules. Exclude dependencies, tests, scripts, migrations and generated reports. No executable application lines are excluded; migration behavior is tested separately.

| Layer | Line coverage target | Priority |
| --- | --- | --- |
| Validation and utilities | 95% | DTO validation, valid input ranges and invalid-input handling |
| API and authentication | 80% | Request/response contracts, authentication and access control |
| Services and database | 80% | Persistence, ownership, rollback and failure recovery |
| Recommendation workflow | 70% | Tool calls, generated-result validation, retries and retry exhaustion |

Evaluate combined Unit/Integration coverage against each Layer target. Each file belongs to one Layer: services/queries/models/database first, then generator/workflow, then routers/API/authentication, with remaining files under validation/utilities. DTOs defined inside a router count under API. Detailed mappings are recorded in `scripts/coverage_report.py`.

#### Scope & Exclusions

##### Client

- **Unit scope:** verify one function, module or component's observable behavior: rules/validation, API request and response transformations, storage, and UI display, enabled state and callbacks. Cover minimum/maximum and intermediate valid values, supported choices and meaningful combinations, plus invalid-input handling.
- **Integration scope:** verify real application modules working together for authentication, onboarding, meal records and recommendation saving. Check persisted data and actual Query cache/observer updates, including success callbacks. Exercise storage/request failures, duplicate submissions, late responses and retry/recovery.
- **Mock boundaries:** keep the logic under test real. Replace external dependencies with controlled HTTP responses, device mocks and in-memory storage. Integration tests use real React, Providers and QueryClient rather than simulated React/Query Hooks. Unit tests may isolate a single module by replacing its dependencies.
- **Isolation between tests:** reset stored data, sessions and mocks; restore changed globals. Control response order, time or randomness when these affect the expected result.
- **Outside this scope:** backend persistence/validation and AI output quality; native React Native input, navigation and device rendering. Static HTML and jsdom tests verify selected frontend contracts, not full mobile user flows. Unit/Integration tests require no live server; automated mobile E2E tests are not currently provided.

##### Server

- **Unit scope:** DTO validation, configuration and error contracts, recommendation validation and ingredient restrictions, and offline migration SQL generation. Exercise minimum/maximum and intermediate valid inputs, supported choices, invalid values and wrong types.
- **Integration scope:** authentication, onboarding, ingredient lookup, meal writes/reviews and recommendation persistence through real API/service/database connections; recommendation graph tool calls, validation and retries. Verify response contracts, ownership boundaries, stored results and preservation of existing data after rejected or failed writes.
- **Mock boundaries:** replace external LLM responses, not the recommendation generator or graph. Inject storage failures only for recovery scenarios. HTTP requests run in-process; no running server, production database, real account or live LLM API is required.
- **Isolation between tests:** create a fresh SQLite database, commit or roll back each request, restore dependency overrides and dispose resources. Shared helpers provide authentication and independent request data; accidental live LLM calls are blocked in Integration tests.
- **Outside this scope:** Postgres-specific constraints, concurrency, timezone behavior and production migration compatibility; deployed-system/mobile E2E behavior, load testing and actual AI recommendation quality. SQLite results do not establish Postgres compatibility.

Detailed authoring criteria: [`server/tests/test.md`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/e4ffc9fcfd8833ffadc3b6f1e000fdee2a80e201/server/tests/test.md).

#### Reproducible commands

##### Client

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

##### Server

Environment: macOS, Python 3.12.3; dependencies are recorded in `server/uv.lock`. From the repository root:

```sh
cd server
uv sync --locked
uv run pytest
uv run python scripts/coverage_report.py
uv run ruff check .
```

The report script measures Unit, Integration and combined runs separately and generates HTML/JSON reports under `server/coverage/{unit,integration,combined}/`. Layer totals: `server/coverage/layers.json`; screenshot view: `server/coverage/layers.html`.

### Results

#### Client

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

![Client coverage by layer: Unit, Integration and combined](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/client-testing-coverage-by-layer.png)
- **Main gap:** UI/routes contain 9,602 of 16,614 measured lines (58%) but only 25.09% are covered. Hooks/Providers also have substantial gaps. Prioritize untested screen behavior and feature flows; passing tests do not establish complete feature coverage.


#### Server

**Commands used** (working directory: `server/`; coverage settings use `pyproject.toml`):

```sh
uv run python scripts/coverage_report.py
uv run pytest -q
uv run ruff check .
```

The report script runs Unit, Integration and combined tests independently and produces file-level and Layer reports. All 172 tests also passed without coverage, and Ruff passed.

**Date:** October 23, 2026. **Version:** `e4ffc9fcfd8833ffadc3b6f1e000fdee2a80e201` (includes the coverage configuration and report script).

| Run | Passed / total | Failed / skipped | Lines | Branches |
| --- | ---: | --- | ---: | ---: |
| Unit | 102 / 102 | 0 / 0 | 46.61% | 23.42% |
| Integration | 70 / 70 | 0 / 0 | 86.75% | 44.94% |
| Combined | 172 / 172 | 0 / 0 | 87.46% | 48.73% |

| Layer | Combined lines | Combined branches | Line target |
| --- | ---: | ---: | --- |
| Validation and utilities | 97.14% | 84.04% | 95% |
| API and authentication | 95.44% | 78.57% | 80% |
| Services and database | 74.50% | 17.50% | 80% |
| Recommendation workflow | 95.54% | 70.00% | 70% |

Combined coverage covers 1,730 / 1,978 executable lines and 154 / 316 branch exits. Layer percentages use summed counts. Detailed Unit/Integration Layer results are available in `server/coverage/layers.html` and `server/coverage/layers.json`; function coverage is not reported.

![Server coverage by layer: Unit, Integration and combined](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/server-testing-coverage-by-layer.png)
- **Main gap:** Services and database has the lowest line and branch coverage. Remaining gaps concentrate in meal, recommendation, onboarding and authentication services. Prioritize service decisions and failure paths; SQLite tests do not establish Postgres compatibility, and the overridden production DB session path remains untested.


## AI Module Testing (Iteration 3)

Plan and results to be completed by the AI module owner; frontend mock responses do not measure AI quality.

## Acceptance Testing (Plan: Iteration 3; Results: Iteration 4)

Shared user stories, acceptance criteria, procedures and tester results to be added.

## Alpha & Beta Testing (Iteration 5)

Shared participant/release plans, feedback and verified fixes to be added.
