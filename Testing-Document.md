<!-- AI-generated with GPT-6, 2026-10-23, reviewed by Haechan Jung -->

# Testing Documentation

## Test Responsibility & Schedule

Each feature owner covers **Client, Server and database testing**, extending relevant Unit and Integration tests. One Integration test may verify several connected layers; duplicate tests for each layer are not required.

### Feature Responsibilities

| Proposed owner | Feature | Client | Server | Database | AI Workflow |
| --- | --- | --- | --- | --- | --- |
| Haechan Jung | Account and onboarding | Inputs, sessions, save/retry | Authentication, validation, access control | Profiles/consents, duplicate accounts, rollback | — |
| Doyeon Kim | Meal entry and editing | Food/ingredient edits, save results | Meal APIs, ingredient resolution, ownership | Meal relationships, updates, atomic writes | — |
| Seoyeon Heo | Meal review and history | Review inputs, history/detail display | Review/query APIs, validation, ownership | Review persistence, retrieval, failed-update recovery | — |
| Jaemin Kim | Recommendation generation and saving | Generation states, bookmarks, cache updates | Generation/save APIs, validation, ownership | Validated suggestions, bookmarks, meal links | Profile/restrictions, tools, output validation, retries, no invalid writes |

AI Workflow tests use controlled fake LLM responses with the real graph, tools, validation and retry logic. Actual recommendation quality is evaluated separately.

### New Code Policy

- **The author of new or changed code writes its tests and submits them in the same PR as the implementation. Final testing responsibility remains with the feature owner assigned in the table above.** The assigned owner reviews test completeness, follows up on gaps and failures, and confirms the feature has been adequately tested, regardless of who wrote the code or tests.
- Add or update Unit tests and relevant Client/Server/database Integration tests for new or changed behavior. Changes to recommendation generation also require checking AI Workflow tests.
- Where practical, bug fixes include a regression test that fails before the fix and passes afterward.
- PR descriptions record commands, pass/fail results, omitted checks and reasons. Reviewers check for missing requirements, error handling, access control and persistence assertions.

### When Tests Run

CI runs according to the changed paths. A single PR can include both Client and Server changes; in that case, both workflows run.

| When | Required checks | Execution |
| --- | --- | --- |
| After a developer or agent changes code, before declaring completion | Run affected tests first, followed by the changed project's full Unit/Integration suite and lint; also typecheck Client changes | Local execution with results reported |
| When a PR opens or receives new commits affecting `client/**` or the Client CI file | Client Unit/Integration tests, lint and typecheck | Client CI |
| When a PR opens or receives new commits affecting `server/**` or the Server CI file | Server Unit/Integration tests, lint and format checks, including AI Workflow tests | Server CI |

The Client workflow is available in the linked branch version and runs when included in a matching PR. All applicable checks must pass. Standalone push and nightly test runs are not configured.

**Execution history, October 24–November 5, 2026:**

Seoyeon's [October 27 change](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/f37bd48) added a live client/API runner and photo/review persistence assertions. Her [October 30 change](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ce19c58) made `npm test` include root-level, Unit and Integration test files, expanded the API runner's discovery, and added its CI job. The live scenario checked photo/review reload, rejection without saving a review, and access by another account.

By November 5, the live photo scenario, dedicated runner and API CI job had been removed in [PR #26](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/26). That PR's underlying testing-guide/coverage commits, and the additional mobile regressions in [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/28), were authored by Haechan Jung; Seoyeon merged those PRs. They are excluded from Seoyeon-authored cases documented under Scope & Exclusions.

### Iteration Schedule

| Stage | Proposed work | Expected evidence |
| --- | --- | --- |
| Iteration 3 | Review assigned features, strengthen boundary/error cases, collect coverage and draft acceptance/AI evaluation cases | Updated tests, baseline reports, known gaps and test plans |
| Iteration 4 | Execute acceptance scenarios for implemented flows, fix failures and rerun affected tests | Acceptance results and regression evidence |
| Iteration 5 | Conduct Alpha/Beta sessions for the available release, collect feedback, retest fixes and rerun full suites | Participant feedback, verified fixes and final results |

### References: Agent Verification Requirements

- [Server AGENTS.md](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/98a24c7c9cb04a5feaa850867ce0ecd5585f45b4/server/AGENTS.md), completion rules: agents must run `uv run pytest` and `uv run ruff check .` before finishing and report failures or checks they could not execute.
- [Client AGENTS.md](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/98a24c7c9cb04a5feaa850867ce0ecd5585f45b4/client/AGENTS.md), Commands: “Run lint and typecheck before declaring any task done.” This file itself does not explicitly require the test suite.
- [Client testing criteria](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/98a24c7c9cb04a5feaa850867ce0ecd5585f45b4/client/tests/test.md), new-test step 6: run the affected file first, followed by the full suite, lint and typechecking.
- [Server testing criteria](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/98a24c7c9cb04a5feaa850867ce0ecd5585f45b4/server/tests/test.md), new-test step 6: run the affected file first, followed by the full suite and lint.
- [Client CI](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/98a24c7c9cb04a5feaa850867ce0ecd5585f45b4/.github/workflows/client-ci.yml): Client PR triggers and test/lint/typecheck jobs.
- [Server CI](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/98a24c7c9cb04a5feaa850867ce0ecd5585f45b4/.github/workflows/server-ci.yml): Server PR triggers and lint/format/test checks.
- [Git Workflow](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/98a24c7c9cb04a5feaa850867ce0ecd5585f45b4/GIT_WORKFLOW.md), Review / merge rule: approval from another team member, passing required CI and renewed approval after behavior changes.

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

The regression cases below record test code added or changed in Seoyeon Heo's non-merge commits during the inclusive date range, using Asia/Seoul dates. Matching commits use the author name `Seoyeon HEO` and email `best3487@snu.ac.kr`; the test changes found are dated October 26–November 3. Existing test files have multiple contributors, so the descriptions below identify her changes rather than attribute whole suites to one person. Several files also record AI assistance reviewed by Seoyeon.

##### Client

- **Unit scope:** verify one function, module or component's observable behavior: rules/validation, API request and response transformations, storage, and UI display, enabled state and callbacks. Cover minimum/maximum and intermediate valid values, supported choices and meaningful combinations, plus invalid-input handling.
- **Integration scope:** verify real application modules working together for authentication, onboarding, meal records and recommendation saving. Check persisted data and actual Query cache/observer updates, including success callbacks. Exercise storage/request failures, duplicate submissions, late responses and retry/recovery.
- **Mock boundaries:** keep the logic under test real. Replace external dependencies with controlled HTTP responses, device mocks and in-memory storage. Integration tests use real React, Providers and QueryClient rather than simulated React/Query Hooks. Unit tests may isolate a single module by replacing its dependencies.
- **Isolation between tests:** reset stored data, sessions and mocks; restore changed globals. Control response order, time or randomness when these affect the expected result.
- **Outside this scope:** backend persistence/validation and AI output quality; native React Native input, navigation and device rendering. Static HTML and jsdom tests verify selected frontend contracts, not full mobile user flows. Unit/Integration tests require no live server; automated mobile E2E tests are not currently provided.

**Regression cases added or updated by Seoyeon Heo, October 24–November 5, 2026:**

Paths below are relative to `client/`. Commit links preserve the implementation at the time of each change; some tests were subsequently moved or updated.

| Area / dates | Test files | Added or updated checks | Source commits |
| --- | --- | --- | --- |
| Ingredient entry, Oct 26–30 | `tests/meal-ingredient-input.test.cjs` | Initially tested catalog selection, normalized duplicates, loading/error states and retry. Updated with the free-text chip design: Done, blur and outside presses commit once; whitespace-only chips are discarded; duplicates and rejected additions stay editable; explicit removal deletes only the selected chip. Covers photo/no-photo entry and Korean names. | [Oct 26](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/d06cbe1), [Oct 27](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/6d22762), [Oct 30](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ce19c58) |
| Native date and dropdown controls, Oct 27 | `tests/meal-date-input.test.cjs`, `tests/native-dropdown.test.cjs` | Android confirms immediately and cancellation leaves the saved date unchanged; iOS edits remain pending until confirmation; web date parts clamp invalid days. Native menus preserve option IDs and selected states, reject unknown actions, and handle disabled/empty choices and dependent difficulty fields. | [Date picker](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/0dad425), [Dropdowns](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/6d22762) |
| Onboarding and account recovery, Oct 26–27 | `tests/onboarding-provider.test.cjs`, `tests/caregiver-account.test.cjs`, `tests/integration/onboarding-flow.test.cjs`, `tests/integration/profile-onboarding.test.cjs`, `tests/unit/onboarding-rules.test.cjs`, `tests/unit/onboarding-api.test.cjs` | Account details prefill once; deliberately cleared fields remain empty through autosave, remount and later sign-in. Retired steps/answers are removed without losing retained answers; navigation and completion follow the reduced flow. Reset waits for an in-flight autosave. Account save/verification failures preserve edits and support retry, and API assertions cover the revised profile payload. | [Scope update](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/1fbf966), [Prefill regression](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/72da275), [Account/scope tests](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/f37bd48), [Autosave reset](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/459d1cc) |
| Shared navigation, progress and photo footer, Oct 27–Nov 3 | `tests/unit/abc-design-ui.test.cjs` | Four-tab navigation in both languages and device inset handling; before-meal progress during forward/back navigation and photo-free entry; after-meal progress grouped into photo, outcome and difficulty steps. Photo footer callbacks retain validation and draft retry behavior. | [Navigation](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/bddf19e), [Footer](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/e7b4be7), [Progress](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/566547c), [Three-step review progress](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/9f13823) |
| Meal history sheet and navigation, Oct 27 | `tests/unit/meal-log-sheet.test.cjs`, `tests/unit/meal-log-navigation.test.cjs` | Sheet presentation waits for layout; Android height calculations and compact/expanded detents preserve usable filters. Loading/error states take precedence over empty results; populated results retain review badges and meal actions. Page pushes, tab replacement and Back wait for dismissal; rapid taps, late events, reversed Android event order and returning to history navigate once and allow a fresh sheet. | [Sheet states](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/50b7d19), [Navigation races and filters](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/2ba4737) |
| Recommendation card animation, Oct 28 | `tests/unit/recommendation-card.test.cjs` | Both card faces keep text outside 3D transforms; rapid taps start one flip; interruption and unmount handle late animation completion. Swiping is blocked during flipping and restored afterward; cancelled swipes spring back to center. | [Card regressions](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/68cdab3) |
| Recommendation evidence and retry, Oct 30 | `tests/personalized-recommendation.test.cjs` | Legacy saved recommendations require explicit restriction answers and confirmed review evidence. Changed owner, allergies, ingredients or serving form invalidate the evidence. Retired traits remain compatible while serving/difficulty checks still apply. A failed generation preserves requested targets for explicit retry. | [Evidence and generation tests](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ce19c58) |
| Dietary pattern and safe foods, Nov 2 | `tests/integration/onboarding-flow.test.cjs`, `tests/integration/profile-onboarding.test.cjs`, `tests/unit/dietary-pattern-view.test.cjs`, `tests/unit/onboarding-api.test.cjs`, `tests/unit/onboarding-rules.test.cjs`, `tests/unit/safe-foods-view.test.cjs`, `tests/onboarding-provider.test.cjs` | Seven dietary choices select through their full rows; optional selection survives replacement, draft recovery, API save and profile editing without being inferred from legacy food groups. Invalid IDs or a lost server selection fail validation. Safe foods require a name but allow omitted cooking/presentation details; drafts restore, “none” remains mutually exclusive, only the remove control deletes a food, and legacy cooking text stays visible. | [Dietary pattern](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/b1208b4), [Safe foods](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ebe2fbe) |
| Acceptance and outcome sliders, Nov 2–3 | `tests/unit/acceptance-slider.test.cjs`, `tests/unit/after-meal-outcomes-view.test.cjs` | Acceptance dragging reaches every level, clamps beyond the track and snaps on release; optional values can be cleared, interrupted gestures recover, and accessibility adjustments stay in bounds in English/Korean. Outcome tests cover repeated selection, dragging and accessibility, ingredient confirmation gating, collapse/reselection retention, and the restored four-choice outcome scale including `unclear`. | [Acceptance slider](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/431dcb8), [Outcome cards](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/c17d891), [Four-choice scale](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/9f13823) |
| Ingredient-specific review difficulties, Nov 2–3 | `tests/unit/after-meal-difficulties.test.cjs`, `tests/unit/after-meal-api.test.cjs`, `tests/integration/after-meal-recovery.test.cjs` | Selected ingredients have separate target IDs, parent-food labels and callbacks. Deselecting excludes final tags while retaining draft answers; editing removes deleted targets and retains matching ones. Ingredient difficulty edits autosave, survive submission failure, retry and restore after saving. API round trips preserve food/ingredient separation and selected values versus free-text notes, including Korean text, colons, newlines and texture subcategories across two saves. | [Ingredient difficulty recovery](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/9a26ad6), [Selection/note regression](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/12b08a6) |
| Recommendation target selection, Nov 2–3 | `tests/integration/recommendation-targets.test.cjs`, `tests/unit/meal-suggestion-api.test.cjs`, `tests/unit/recommendation-target-sheet.test.cjs` | Offer reviewed foods rather than tracked ingredients; small eligible sets generate once, while invalid, duplicate or oversized selections are rejected. Existing/saved/dismissed cards survive refresh; failed or partial generation retries only missing cards. Changing the displayed selection reuses existing cards without duplicate generation. The target sheet opens with current selections, cancels without changes and applies confirmed choices. | [Food-only targets and retry](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/429e692), [Reselection and sheet](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/9f13823) |

Authoring criteria: [Client testing guide, November 5 version](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/docs/test.md).

##### Server

- **Unit scope:** DTO validation, configuration and error contracts, recommendation validation and ingredient restrictions, and offline migration SQL generation. Exercise minimum/maximum and intermediate valid inputs, supported choices, invalid values and wrong types.
- **Integration scope:** authentication, onboarding, ingredient lookup, meal writes/reviews and recommendation persistence through real API/service/database connections; recommendation graph tool calls, validation and retries. Verify response contracts, ownership boundaries, stored results and preservation of existing data after rejected or failed writes.
- **Mock boundaries:** replace external LLM responses, not the recommendation generator or graph. Inject storage failures only for recovery scenarios. HTTP requests run in-process; no running server, production database, real account or live LLM API is required.
- **Isolation between tests:** create a fresh SQLite database, commit or roll back each request, restore dependency overrides and dispose resources. Shared helpers provide authentication and independent request data; accidental live LLM calls are blocked in Integration tests.
- **Outside this scope:** Postgres-specific constraints, concurrency, timezone behavior and production migration compatibility; deployed-system/mobile E2E behavior, load testing and actual AI recommendation quality. SQLite results do not establish Postgres compatibility.

**Regression cases added or updated by Seoyeon Heo, October 24–November 5, 2026:**

Paths below are relative to `server/`; paths reflect the later Unit/Integration directory structure.

| Area / dates | Test files | Added or updated checks | Source commits |
| --- | --- | --- | --- |
| Onboarding scope changes, Oct 26–27 | `tests/integration/test_onboarding.py`, `tests/unit/test_remove_exposure_migration.py` | Updated retained preference round trips; retired profile answers return 422 without creating a profile. Migration SQL checks verify scoped deletion and constraint updates while preserving unrelated categories/tables; downgrade restores the schema without fabricating deleted answers. | [Dietary approach removal](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/1fbf966), [Profile question removal](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/f37bd48) |
| Free-text meal ingredients and atomic writes, Oct 27–30 | `tests/integration/test_meals_write.py`, `tests/integration/test_api_contract_edges.py` | Save/edit custom ingredients with or without seeded catalog data; normalized repeated names resolve to the same recorded ingredient. Duplicate ingredients or invalid suggestion links reject the write and roll back new rows; rejected edits preserve the saved meal. Blank ingredient updates return 422 and retain previous detail. Custom check-in ingredients use `MealIngredient`, remain outside the recommendation catalog and cannot resolve through the catalog API. Schema assertions include `meal_ingredients`. | [Free-text writes and rollback](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/6d22762), [Blank update regression](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/911aa78), [Storage isolation](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ce19c58) |
| Recorded ingredient migration, Oct 30 | `tests/integration/test_meal_ingredient_migration.py`, `tests/unit/test_remove_exposure_migration.py` | Apply the migration to an isolated legacy SQLite schema; preserve catalog rows and recorded ingredient IDs, populate normalized names, redirect food/suggestion-link foreign keys to `meal_ingredients`, and require an empty foreign-key violation check. Update offline migration expectations for the new schema. | [Migration regression](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ce19c58) |
| Dietary pattern and optional safe-food details, Nov 2 | `tests/integration/test_onboarding.py`, `tests/integration/test_onboarding_recovery.py`, `tests/unit/test_remove_exposure_migration.py` | Save/reload dietary patterns and preserve legacy values; update recovery request fixtures for the new field. Safe foods round-trip without preparation/presentation details, retain IDs on update, and reject blank names without replacing saved data. Migration checks cover the nullable dietary column and optional preparation while preserving rows and other constraints. | [Dietary pattern](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/b1208b4), [Optional details](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ebe2fbe) |

Detailed authoring criteria: [`server/tests/test.md`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/e4ffc9fcfd8833ffadc3b6f1e000fdee2a80e201/server/tests/test.md); [November 5 guide](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/docs/test.md).

#### Reproducible commands

The baseline commands use the October 23 versions recorded in Results. The later commands use the November 5 snapshot [`4dc685b`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/4dc685b). Each block starts from the application repository root.

##### Client

**October 23 baseline.** Environment: macOS, Node v26.0.0, npm 12.0.2.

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

**November 5 version.** Run affected tests first, then the complete suite and checks:

```sh
cd client
npm test
npm run lint
npx tsc --noEmit
```

At this version, `npm test` includes `tests/*.test.cjs` as well as both categorized directories; running only `tests/unit/` and `tests/integration/` omits several regression files listed under Scope & Exclusions. The October 23 coverage commands above do not measure the full later suite.

##### Server

**October 23 baseline.** Environment: macOS, Python 3.12.3; dependencies are recorded in `server/uv.lock`.

```sh
cd server
uv sync --locked
uv run pytest
uv run python scripts/coverage_report.py
uv run ruff check .
```

The report script measures Unit, Integration and combined runs separately and generates HTML/JSON reports under `server/coverage/{unit,integration,combined}/`. Layer totals: `server/coverage/layers.json`; screenshot view: `server/coverage/layers.html`.

**November 5 version.** Run affected tests first, then the complete suite and checks:

```sh
cd server
uv run pytest
uv run ruff check .
```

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

**Date:** October 23, 2026. **Version:** `e4ffc9fcfd8833ffadc3b6f1e000fdee2a80e201`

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

The AI module owner completes the evaluation plan and records results; frontend mock responses do not measure AI quality.

Use [추천 모범 사례 — exemplary recommendation evaluation scenarios](https://app.notion.com/p/her-she-y-personal/40c582b3bbeb80168649f453704b334d?source=copy_link) as a reference for evaluating recommendation features. The page contains five fictional scenarios connecting meal history, a recommendation and subsequent use/review. Personas, meal records and follow-up outcomes are illustrative; evaluation results remain to be collected. The examples assume completed allergy/restriction answers and that all proposed ingredients and seasonings satisfy those constraints.

| Reference case | Recommendation example | Evaluation focus |
| --- | --- | --- |
| Dry, crumbly steamed potato is difficult; smooth pumpkin soup was previously eaten | Keep potato and change its preparation to a smooth soup | Connect the reported difficulty to confirmed texture evidence from another food; describe the new preparation as a possibility without assuming acceptance. |
| A sausage-and-vegetable dish is eaten while its bell pepper is untouched | Replace bell pepper with zucchini while keeping the other ingredients and cooking method | Distinguish dish-level and ingredient-level outcomes; check the milk allergy across sausage and seasonings, and preserve which ingredient was actually tried. |
| Rice, carrot and egg were eaten separately, but mixed fried rice is untouched | Serve the same components separately | Change arrangement using recorded evidence; avoid inferring rejection of individual ingredients from the mixed dish's outcome. |
| Fish smell is difficult; chicken and the same soy seasoning were eaten in other dishes | Replace mackerel with chicken while retaining the seasoning and braising method | Combine relevant ingredient and seasoning history without assuming that acceptance transfers to a new cooking form. |
| Familiar potato wedges are eaten; elaborate preparation was previously dismissed | Replace some potato with sweet potato using the same shape and oven method | Consider caregiver effort and a small ingredient change; assess usefulness independently of whether the new ingredient is eaten. |

For each supported case, review the target, proposed action, explanation and optional serving tip against the supplied records. Check that the main change is specific, restrictions are respected, and explanations preserve uncertainty about an untried food or preparation. Record the actual output, reviewer judgment and reasons. Confirm compatibility with implemented target eligibility and feedback fields before execution; record unsupported cases as gaps. The examples do not establish recommendation effectiveness.

## Acceptance Testing (Plan: Iteration 3; Results: Iteration 4)

Shared user stories, acceptance criteria, procedures and tester results to be added.

For recommendation features, use the reference scenarios in [AI Module Testing](#ai-module-testing-iteration-3) to draft supported save/use/review flows. Check that saving alone creates neither a `Tried` status nor a Safe Food entry; confirmed use with a saved review records a trial independently of consumption. Keep food, ingredient and preparation outcomes distinct, and evaluate `Helpful` feedback separately from whether the child ate the food. Record unsupported flows as gaps and collect execution results in Iteration 4.

## Alpha & Beta Testing (Iteration 5)

Shared participant/release plans, feedback and verified fixes to be added.
