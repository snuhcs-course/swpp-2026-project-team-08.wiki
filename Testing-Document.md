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

AI Workflow tests use controlled fake LLM responses with the real graph, validation and retry logic. The October 23 baseline includes tool-call checks; the November 2–4 workflow changes use a prompt-supplied catalog without tool calls. Actual recommendation quality is evaluated separately.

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

By November 5, the live photo scenario, dedicated runner and API CI job had been removed in [PR #26](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/26). That PR's underlying testing-guide/coverage commits, and the additional mobile regressions in [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/28), were authored by Haechan Jung; Seoyeon merged those PRs. Their underlying changes are listed separately from Seoyeon's contributions under Scope & Exclusions.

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

The inventories below cover test changes from October 24 through November 5, 2026 (Asia/Seoul). Seoyeon Heo's entries trace her non-merge commits. Additional entries use the dated `AI-generated`, `reviewed by` and `Changed` comments in snapshot [`4dc685b`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/4dc685b), checked against the assertions. A review comment records AI-assisted review provenance; it does not establish sole authorship of every test in a shared file. Earlier Doyeon Kim comments are explicitly identified as prior provenance. Feature ownership remains as assigned above.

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
| Dietary pattern and safe foods, Nov 2 | `tests/integration/onboarding-flow.test.cjs`, `tests/integration/profile-onboarding.test.cjs`, `tests/unit/dietary-pattern-view.test.cjs`, `tests/unit/onboarding-api.test.cjs`, `tests/unit/onboarding-rules.test.cjs`, `tests/unit/safe-foods-view.test.cjs`, `tests/onboarding-provider.test.cjs` | Seven dietary choices select through their full rows; optional selection survives replacement, draft recovery, API save and profile editing without being inferred from legacy food groups. Invalid IDs or a lost server selection fail validation. Safe foods require a name but allow omitted cooking/presentation details; drafts restore and, at this commit, “none” remains mutually exclusive; only the remove control deletes a food, and legacy cooking text stays visible. The later Jaemin update removes the explicit “none” choice. | [Dietary pattern](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/b1208b4), [Safe foods](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ebe2fbe) |
| Acceptance and outcome sliders, Nov 2–3 | `tests/unit/acceptance-slider.test.cjs`, `tests/unit/after-meal-outcomes-view.test.cjs` | Acceptance dragging reaches every level, clamps beyond the track and snaps on release; optional values can be cleared, interrupted gestures recover, and accessibility adjustments stay in bounds in English/Korean. Outcome tests cover repeated selection, dragging and accessibility, ingredient confirmation gating, collapse/reselection retention, and the restored four-choice outcome scale including `unclear`. | [Acceptance slider](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/431dcb8), [Outcome cards](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/c17d891), [Four-choice scale](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/9f13823) |
| Ingredient-specific review difficulties, Nov 2–3 | `tests/unit/after-meal-difficulties.test.cjs`, `tests/unit/after-meal-api.test.cjs`, `tests/integration/after-meal-recovery.test.cjs` | Selected ingredients have separate target IDs, parent-food labels and callbacks. Deselecting excludes final tags while retaining draft answers; editing removes deleted targets and retains matching ones. Ingredient difficulty edits autosave, survive submission failure, retry and restore after saving. API round trips preserve food/ingredient separation and selected values versus free-text notes, including Korean text, colons, newlines and texture subcategories across two saves under that contract. The November 4 update instead tests reason codes without notes, as recorded below. | [Ingredient difficulty recovery](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/9a26ad6), [Selection/note regression](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/12b08a6) |
| Recommendation target selection, Nov 2–3 | `tests/integration/recommendation-targets.test.cjs`, `tests/unit/meal-suggestion-api.test.cjs`, `tests/unit/recommendation-target-sheet.test.cjs` | Offer reviewed foods rather than tracked ingredients; small eligible sets generate once, while invalid, duplicate or oversized selections are rejected. Existing/saved/dismissed cards survive refresh; failed or partial generation retries only missing cards. Changing the displayed selection reuses existing cards without duplicate generation. The target sheet opens with current selections, cancels without changes and applies confirmed choices. | [Food-only targets and retry](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/429e692), [Reselection and sheet](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/9f13823) |

**Additional cases and supporting code identified from other reviewers' comments:**

| Review comment / dates | Area / type | Checks added, updated or retained | Representative files / comment evidence |
| --- | --- | --- | --- |
| Haechan Jung, Nov 4 | Logout and account isolation — Integration | Logging out after editing or completing onboarding permits a real signup and saves only the new profile. An in-flight old draft write finishes before cleanup; cancelling logout retains the current account and edit. | [tests/integration/logout-signup.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/logout-signup.test.cjs#L1) |
| Haechan Jung, Nov 4 | Empty meal drafts — Integration | Untouched entry creates no stored draft or cache entry. Changed dates, meal type, place and later steps restore; returning to defaults clears earlier autosaves in order. Legacy empty drafts stay hidden across midnight; failed cleanup retains data and supports retry. | [tests/integration/meal-empty-draft.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/meal-empty-draft.test.cjs#L1) |
| Haechan Jung, Nov 3 | Date limits and historical dates — Unit | Start at today, reject future selection/month navigation, and stop backward navigation at January 1900. Native UTC conversion preserves historical date strings; localized month labels retain their numeric values, including December in past years. | [tests/meal-date-input.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/meal-date-input.test.cjs#L1), [tests/native-dropdown.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/native-dropdown.test.cjs#L1), [tests/unit/meal-log-calendar.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/meal-log-calendar.test.cjs#L1) |
| Haechan Jung, Nov 3–4 | Native layout and gesture regressions — Unit | Slider labels align with stops and stay inside measured widths. Recommendation swipes retain gesture ownership while vertical scrolling remains available. Android sheet screens overlap in layout so measured touch coordinates match the visible sheet. | [tests/unit/acceptance-slider.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/acceptance-slider.test.cjs#L1), [tests/unit/recommendation-card.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/recommendation-card.test.cjs#L1), [tests/unit/meal-log-sheet.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/meal-log-sheet.test.cjs#L1) |
| Haechan Jung, Nov 3–4 | Language, headers and entry states — Unit / Integration | English starts despite a stored Korean preference. Language save failure retains the displayed value and supports retry; the underlying MyPage action is tested while the final header hides its toggle. Shared Outcome headers preserve captions/errors, and empty food lists hide suggestion linking. | [tests/integration/account-session.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/account-session.test.cjs#L1), [tests/unit/my-page-language.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/my-page-language.test.cjs#L1), [tests/unit/abc-design-ui.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/abc-design-ui.test.cjs#L1) |
| Haechan Jung, Nov 4 | Review and recommendation eligibility — Unit / Integration | Eaten foods/ingredients are excluded from difficulty targets and eaten foods from recommendation generation; all-eaten reviews skip the difficulty step and omit the suggestion action. Review writes round-trip supported reason codes without free-text notes and reject retired shape values. Generation requests contain food IDs only. | [tests/unit/after-meal-difficulties.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/after-meal-difficulties.test.cjs#L1), [tests/unit/after-meal-api.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/after-meal-api.test.cjs#L1), [tests/integration/recommendation-targets.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/recommendation-targets.test.cjs#L1), [tests/unit/abc-design-ui.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/abc-design-ui.test.cjs#L1) |
| Jaemin Kim, Nov 2–3 | Onboarding/profile contract updates — Unit / Integration | Adapt rules, API mappings, draft recovery and profile editing to uppercase server option IDs and restriction lists. The dietary-pattern field is required in the request but may be null; cooking details are optional. Empty safe-food lists replace the explicit none choice, including restored forms. | [tests/unit/onboarding-api.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/onboarding-api.test.cjs#L1), [tests/unit/onboarding-rules.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/onboarding-rules.test.cjs#L1), [tests/integration/onboarding-flow.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/onboarding-flow.test.cjs#L1), [tests/onboarding-provider.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/onboarding-provider.test.cjs#L1), [tests/unit/safe-foods-view.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/safe-foods-view.test.cjs#L1) |
| Jaemin Kim, Nov 2–3 | Meal/photo and review contracts — Unit / Integration | Creation requests omit client-issued food/ingredient IDs and use uppercase enums; saving consumes the meal-detail response. Photo assertions use prepareMealWrite after the old API was removed. Nested food/ingredient outcomes and difficulty reason strings retain separate review targets through save/recovery. | [tests/unit/meal-checkin-api.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/meal-checkin-api.test.cjs#L1), [tests/integration/meal-checkin.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/meal-checkin.test.cjs#L1), [tests/meal-photos.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/meal-photos.test.cjs#L1), [tests/unit/after-meal-api.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/after-meal-api.test.cjs#L1), [tests/integration/after-meal-recovery.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/after-meal-recovery.test.cjs#L1) |
| Jaemin Kim, Nov 2 | Difficulty reason mapping — Unit | Every selectable difficulty maps to one of 77 server reason codes and back. Paths follow the server format; unsupported categories and malformed codes are rejected. | [tests/unit/difficulty-reasons.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/difficulty-reasons.test.cjs#L1) |
| Jaemin Kim, Nov 2–3 | Food recommendation and saved-list contracts — Unit / Integration | Update food-only targets, uppercase statuses/reasons and saved-list filters to the new response shape. Preserve observed lists on failed save/removal or refresh, restore optimistic removals and retry without duplicating cards; keep legacy recommendation evidence compatible with the revised profile. | [tests/unit/meal-suggestion-api.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/meal-suggestion-api.test.cjs#L1), [tests/integration/recommendation-targets.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/recommendation-targets.test.cjs#L1), [tests/integration/suggestion-saving.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/integration/suggestion-saving.test.cjs#L1), [tests/personalized-recommendation.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/personalized-recommendation.test.cjs#L1) |
| Haechan Jung, Oct 31–Nov 4 | Authoring examples — separate Unit / Integration examples | Unit examples demonstrate API responses, Hook state, Query, storage fallback, rules, UI and date boundaries. Integration examples connect real API/Query/Storage for response conversion, account-switch races and meal save/failure/retry/refetch recovery. These teaching examples are outside the default test command. | [tests/examples/unit/auth-api.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/examples/unit/auth-api.test.cjs#L1), [tests/examples/unit/storage.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/examples/unit/storage.test.cjs#L1), [tests/examples/integration/account-switch.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/examples/integration/account-switch.test.cjs#L1), [tests/examples/integration/meal-query.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/examples/integration/meal-query.test.cjs#L1), [tests/examples/integration/meal-saving.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/examples/integration/meal-saving.test.cjs#L1) |

**Earlier provenance — Doyeon Kim, October 15:** Review comments also appear in [tests/unit/auth-storage.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/auth-storage.test.cjs#L1), [tests/unit/meal-log.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/unit/meal-log.test.cjs#L1), [tests/meal-photos.test.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/meal-photos.test.cjs#L1). These shared files currently cover session storage/fallback, meal-history ordering/search/date/linked-card behavior and photo request mapping. The dates precede the update window, and later assertions also reflect other reviewers' changes.

Supporting response fixtures reviewed by Jaemin on November 2–3 align profiles, meals and food recommendations with the revised contracts: [tests/fixtures/account-profile.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/fixtures/account-profile.cjs#L1), [tests/fixtures/server-meal.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/fixtures/server-meal.cjs#L1), [tests/fixtures/server-suggestion.cjs](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/fixtures/server-suggestion.cjs#L1).

Authoring criteria: [Client testing guide, November 5 version](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/client/tests/docs/test.md).

##### Server

- **Unit scope:** DTO validation, configuration and error contracts, recommendation validation and ingredient restrictions, and offline migration SQL generation. Exercise minimum/maximum and intermediate valid inputs, supported choices, invalid values and wrong types.
- **Integration scope:** authentication, onboarding, ingredient lookup, meal writes/reviews and recommendation persistence through real API/service/database connections; recommendation graph context, validation and retries (tool-call checks belong to the October 23 baseline). Verify response contracts, ownership boundaries, stored results and preservation of existing data after rejected or failed writes.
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

**Additional cases and supporting code identified from other reviewers' comments:**

| Review comment / dates | Area / type | Checks added, updated or retained | Representative files / comment evidence |
| --- | --- | --- | --- |
| Jaemin Kim, Nov 2–3 | Profile validation and persistence — Unit / Integration | Rewrite onboarding validation for restriction lists, uppercase enums, replacement of safe foods in request order, required-but-nullable dietary pattern and optional preparation (blank becomes null). Rejected restrictions, removed fields or invalid patterns leave previous data intact. | [tests/unit/test_onboarding_validation.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/unit/test_onboarding_validation.py#L1), [tests/integration/test_onboarding.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_onboarding.py#L1), [tests/integration/test_onboarding_recovery.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_onboarding_recovery.py#L1) |
| Jaemin Kim, Nov 2 | Account model/API adaptation — Integration | Adapt email-change and account-deletion assertions to the new ORM. The shared suite checks server-issued verification codes, expiry/attempt handling and deletion of owned records. | [tests/integration/test_auth.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_auth.py#L1) |
| Jaemin Kim, Nov 2 | Meal, review and recommendation contracts — Unit / Integration | Validate server-issued IDs, uppercase enums, per-food recommendation links and nested review results/reason codes. Exercise meal → review → recommendation → TRIED/history flows, replacement/removal of food links, ownership boundaries and rejected writes that preserve saved records. | [tests/unit/test_meal_validation.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/unit/test_meal_validation.py#L1), [tests/integration/test_meals_write.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_meals_write.py#L1), [tests/integration/test_contract_api.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_contract_api.py#L1), [tests/integration/test_api_contract_edges.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_api_contract_edges.py#L1) |
| Jaemin Kim, Nov 2 | Ingredient catalog and import — Unit / Integration | Use exact normalized catalog names; filter candidates by database restriction judgments. Every active restriction needs a NEVER judgment. Repeated imports replace judgments for listed ingredients; invalid files produce no writes, and raw assets match current enums. | [tests/unit/test_suggestion_ingredients.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/unit/test_suggestion_ingredients.py#L1), [tests/integration/test_suggestion_catalog.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_catalog.py#L1) |
| Jaemin Kim, Nov 2–4 | Generated-output validation and retry — Unit / Integration | Run the real graph with ScriptedChatModel and a prompt-supplied ingredient catalog, without tool calls. Reject missing/unexpected/duplicate foods, blank required text, empty ingredients and unavailable or translated ingredient names. Invalid output supplies feedback for retry; exhaustion raises rejection instead of returning invalid suggestions. | [tests/unit/test_suggestion_validation.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/unit/test_suggestion_validation.py#L1), [tests/integration/test_suggestion_workflow.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_workflow.py#L1), [tests/helpers/fake_chat_model.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/helpers/fake_chat_model.py#L1) |
| Jaemin Kim, Nov 4 | Recommendation context and privacy — Integration | Actual API/service/SQLite tests inspect the fake model input: separate food/ingredient reasons; include safe foods with preparation and recent EATEN foods; deduplicate names using the latest form and enforce the recent-history limit. Exclude other users, unreviewed ingredient results and the target from familiar-food evidence; handle absent history. | [tests/integration/test_suggestion_context.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_context.py#L1), [tests/integration/test_suggestion_workflow.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_workflow.py#L1) |
| Jaemin Kim, Oct 31–Nov 3 | Migration expectations — Unit | Update migration-head/chain assertions for the schema refactor and dietary-pattern/optional-preparation changes; keep mock-ingredient migration checks after the catalog API was removed. | [tests/unit/test_remove_exposure_migration.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/unit/test_remove_exposure_migration.py#L1), [tests/unit/test_mock_ingredients_migration.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/unit/test_mock_ingredients_migration.py#L1) |
| Haechan Jung, Nov 2–4 | Shared API harness — supporting code and retained Integration coverage | Consolidate conftest, api_client and per-test session fixtures; share meal/review request factories and auth setup. Preserve existing API assertions during the refactor, isolate SQLite state and block accidental live LLM construction. This is harness/fixture work rather than a new set of feature assertions. | [tests/conftest.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/conftest.py#L1), [tests/fixtures/meals.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/fixtures/meals.py#L1), [tests/fixtures/reviews.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/fixtures/reviews.py#L1), [tests/helpers/auth.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/helpers/auth.py#L1) |
| Haechan Jung, Nov 2–4 | Authoring examples — separate Unit / Integration examples | Unit examples cover transaction commit/rollback, auth dependencies, password/token checks, DTO boundaries, output rules and retry routing. Integration examples exercise profile round-trip, invalid updates, injected save failure/retry, ownership/idempotency and real generation with controlled invalid outputs. These examples are excluded from default pytest collection. | [tests/examples/unit/test_database_example.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/examples/unit/test_database_example.py#L1), [tests/examples/unit/test_security_example.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/examples/unit/test_security_example.py#L1), [tests/examples/integration/test_profile_example.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/examples/integration/test_profile_example.py#L1), [tests/examples/integration/test_generation_example.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/examples/integration/test_generation_example.py#L1) |

**Earlier provenance — Doyeon Kim, October 18:** [tests/integration/test_auth.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_auth.py#L3) records a MyPage/child-profile contribution. Current account update/email-change/deletion checks in this shared file also contain later Jaemin and Haechan changes; they are not attributed wholly to the earlier review.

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

Run the separate authoring examples from `client/`:

```sh
node --test tests/examples/unit/*.test.cjs tests/examples/integration/*.test.cjs
```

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

Run the separate authoring examples from `server/`:

```sh
uv run pytest tests/examples
```

### Results

The October 24–November 5 inventories document source assertions and review comments. Tests and coverage were not rerun for this documentation update; the measurements below remain the October 23 baseline.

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

Automated workflow checks reviewed by Jaemin on November 2–4 cover catalog-constrained output validation, retry/exhaustion and the transfer of safe foods, prior EATEN foods and separate ingredient reasons into the prompt. [tests/integration/test_suggestion_workflow.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_workflow.py#L1), [tests/integration/test_suggestion_context.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_context.py#L1) run real application logic with a controlled model. These assertions establish workflow behavior; qualitative recommendation evaluation follows the reference cases below.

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

### Plan (Iteration 3)

The following five key stories group the existing detailed requirements into complete user goals for UAT. Existing `I2-US`, `I2-AC`, `I2-NFR` and `I2-UI` IDs retain their iteration of origin for traceability. The 23 detailed stories in Sections 5.2–5.8 of the [Requirement Specification](Requirement-Specification) remain implementation commitments. Detailed requirements outside the fixed UAT scope may be added, deleted or modified in later revisions.

**Freeze rule:** Finalize these five story statements and their 15 acceptance criteria in Iteration 3. They **must not be modified after Iteration 3**. Subsequent defect reports, implementation fixes and execution evidence must retain these IDs and expected conditions. Missing functionality is recorded as a failure or blocker, without removing a story or weakening its criteria.

| Key story | User goal | Supporting detailed requirements |
| --- | --- | --- |
| UAT-US-01 | Complete account and child profile setup | I2-US-01–04 |
| UAT-US-02 | Record a meal and its after-meal responses | I2-US-05–08, 10–14 |
| UAT-US-03 | Receive and save a relevant meal suggestion | I2-US-15–17 |
| UAT-US-04 | Use a saved suggestion and record an actual try | I2-US-09, 18–19 |
| UAT-US-05 | Find and revisit meal records | I2-US-20 and the inspection/continuation behavior of I2-US-21; deletion is outside this key story |

**Preparation and execution**

- The coordinator supplies a test build, test environment and disposable accounts containing fictional data. Record the build/commit, device/OS, app language, tester and execution time. Use a fresh account for setup and a separate prepared account for history so its expected results remain exact.
- Let **D0** be the test day, **D−1** the previous day, and **P** the last day of the previous month. Record the resolved dates before testing. Prepare labeled before/after photos for the history fixture; no photo analysis is required.
- For setup, use caregiver name **UAT Caregiver**, a unique test email, child nickname **Mina**, a displayed age band, **Milk / Dairy** allergy, an explicit answer to additional required restrictions, and **Rice** as a Safe Food. Record the exact remaining answers. Supply a profile/meal fact sheet and ingredient/seasoning restriction checklist for suggestion evaluation.
- For suggestions, prepare a reviewed meal containing **steamed potato — Tasted**, with a reported dry/crumbly texture difficulty, and prior **smooth pumpkin soup — Eaten**. Its recorded recipe must satisfy the test profile's restrictions. Use independent copies for normal generation, an immediate generation error and a request held without a response for at least 60 seconds. Keep one meal first saved before suggestion creation for the trial-eligibility check, and a second fresh saved suggestion for the tracked-ingredient trial run.
- The coordinator prepares controllable failures for a review save rejected before committing, a generation error and a held generation response. The tester triggers each operation through the normal app UI. If the required environment or control is unavailable, record the case as Blocked; do not infer a pass from the normal path.
- Capture actual results and screenshots/video for each `UAT-AC` ID. A story passes only when all three criteria, including each specified failure branch, pass. Record failures and blockers with reproduction steps and linked defects. For suggestions, retain the generated text and the reviewer's evidence for relevance, supported facts and every applicable restriction; reference examples guide judgment without requiring identical generated wording.

For UAT-US-05, prepare **only these five saved meals** in the history account:

| Record | Meal date / type | Food and ingredients | Review state and inspection data |
| --- | --- | --- | --- |
| H1 | D0 / Lunch | Carrot soup; Carrot, Potato | Reviewed: food Tasted; separately tracked Carrot Untouched with a texture/hardness reason. Labeled before and after photos are available. |
| H2 | D0 / Dinner | Vegetable medley; Carrot, Peas | Awaiting Review: required outcomes unanswered; before photo only. |
| H3 | D0 / Breakfast | Rice; Rice | Awaiting Review; no photo. |
| H4 | D−1 / Lunch | Carrot stew; Carrot | Awaiting Review; no photo. |
| H5 | P / Dinner | Potato soup; Potato | Reviewed; record its saved observations on the fixture sheet. |

#### UAT-US-01 — Complete account and child profile setup

**Story:** As a caregiver, I want to create an account and complete my child's profile, so that I can begin recording meals with my child's information available.

**Acceptance criteria**

- **UAT-AC-01.1 — Given** required data-use consent has not been provided, **when** I attempt to continue, **then** further onboarding is blocked and the missing consent is identified.
- **UAT-AC-01.2 — Given** I have entered profile answers, **when** I review and edit one section, **then** its summary updates without losing answers from other sections.
- **UAT-AC-01.3 — Given** I complete the required setup inputs, **when** finishing setup succeeds, **then** the profile is saved, meal logging becomes available, and reopening the profile shows the saved answers.

**Test procedure**

1. **UAT-AC-01.1:** Begin signup with the unique test account and valid account inputs. Leave required data-use consent unchecked and attempt to continue. **Pass evidence:** the next onboarding stage remains inaccessible, and the missing required consent is visibly identified. Then provide consent to continue the remaining cases.
2. **UAT-AC-01.2:** Enter the prepared child/profile answers and open the setup review. Record all summaries. Edit the nickname from Mina to **Mina UAT** and return to review. **Pass evidence:** the child summary shows Mina UAT; the allergy, restriction, Safe Food and other recorded answers remain unchanged.
3. **UAT-AC-01.3:** Complete remaining required inputs and finish setup. Open meal logging, then close/reopen the app and reopen the child profile. **Pass evidence:** setup has succeeded, meal entry is available, and Mina UAT and all other saved answers match the review sheet.

#### UAT-US-02 — Record a meal and its after-meal responses

**Story:** As a caregiver, I want to record what I served and how my child responded, so that I can keep an accurate record of the same meal.

**Acceptance criteria**

- **UAT-AC-02.1 — Given** I enter meal details and at least one valid food, **when** I save a check-in without a photo, **then** the meal is saved and becomes available for after-meal review.
- **UAT-AC-02.2 — Given** I review that meal, **when** I record food outcomes and separately track an ingredient, **then** the food and ingredient responses remain independent; continuing is blocked while any required outcome is unanswered.
- **UAT-AC-02.3 — Given** I have entered outcomes and optional difficulty reasons, **when** review saving succeeds, **then** the existing meal becomes Reviewed with those observations; if saving fails, the draft remains available for retry without creating another meal.

**Test procedure**

1. **UAT-AC-02.1:** In the setup account, note the existing meal count. Start a D0 Lunch at Home, skip the photo, and add **Rice** and **Vegetable stir-fry** with Carrot and Peas as ingredients. Save the check-in and open the saved meal. **Pass evidence:** one new meal exists with those details and no photo, and it is available for after-meal review. Record its identity/date/type for the remaining steps.
2. **UAT-AC-02.2:** Open that meal's review and leave a required food outcome unanswered; attempt to continue. Then set Rice to Eaten and Vegetable stir-fry to Eaten, separately track Carrot, and leave its required outcome unanswered before trying again. Finally set Carrot to Tasted. **Pass evidence:** both incomplete attempts are blocked; after completion, stir-fry remains Eaten while Carrot is Tasted, and changing the ingredient's response does not overwrite the food response.
3. **UAT-AC-02.3:** Add an optional supported difficulty reason to the tracked Carrot and record its selected label. Have the coordinator reject the next review save before it commits, then press Save. Check the error, retained draft and unchanged meal count. Remove the fault and retry; reopen the meal. **Pass evidence:** the failed attempt retains outcomes/reason for retry; success marks the original meal Reviewed with the same observations, and the meal count remains exactly one above the starting count.

#### UAT-US-03 — Receive and save a relevant meal suggestion

**Story:** As a caregiver, I want to receive an explained suggestion based on my child's records and required restrictions, so that I can choose a practical next step.

**Acceptance criteria**

- **UAT-AC-03.1 — Given** required safety questions are answered and a reviewed meal contains relevant observations, **when** a suggestion is displayed, **then** it identifies the target and an actionable change, explains its connection to supplied records, introduces no unsupported child-specific facts, and passes every applicable required restriction check.
- **UAT-AC-03.2 — Given** generation fails or receives no response within 60 seconds, **when** the failure is shown, **then** retry is available and the saved meal review remains accessible.
- **UAT-AC-03.3 — Given** a suggestion is displayed, **when** I save it successfully and reopen Saved Suggestions, **then** the same suggestion and explanation are available without being marked Tried solely because they were saved.

**Test procedure**

1. **UAT-AC-03.1:** Confirm the prepared profile's safety answers and reviewed potato/pumpkin-soup records. Open suggestions for the reviewed potato meal and capture the generated card, its explanation and available food details. Compare them with the supplied fact sheet and ingredient/seasoning restriction checklist. **Pass evidence:** the target is identifiable, the proposed action is specific enough to follow, its rationale cites compatible recorded observations, every child-specific assertion is supported, and every applicable restriction check passes. Record the comparison; unavailable restriction evidence leaves this criterion Blocked. Use the [exemplary evaluation scenarios](#ai-module-testing-iteration-3) as review guidance, not as a required exact answer.
2. **UAT-AC-03.2:** Use a fresh source meal for each of two runs. First trigger generation with the immediate-error control. Next hold a newly started generation request without a response and measure elapsed time from generation start; at 60 seconds check the failure state. In each run, inspect Retry and navigate back to the saved review, then restore the service and try Retry. **Pass evidence:** both error and 60-second no-response runs expose a retryable failure, and the original saved review remains accessible with its observations intact. Capture timing evidence for the timeout run.
3. **UAT-AC-03.3:** On a successful suggestion with no existing trial, record its target and complete explanation, then Save. Leave the screen, reopen Saved Suggestions and open that item. **Pass evidence:** the saved suggestion and explanation match the captured card, and Tried is absent. Retain this suggestion and record its creation time as **S** for UAT-US-04.

#### UAT-US-04 — Use a saved suggestion and record an actual try

**Story:** As a caregiver, I want to revisit a saved suggestion and link its actual use to a meal, so that I can distinguish an idea I saved from one I tried.

**Acceptance criteria**

- **UAT-AC-04.1 — Given** I have a saved suggestion, **when** I reopen it and attach it to a food in a new meal, **then** its explanation remains available and the attachment represents planned use until I separately confirm actual use.
- **UAT-AC-04.2 — Given** an eligible meal first saved after suggestion creation and one target food or tracked ingredient are selected, **when** actual-use confirmation succeeds, **then** a dated trial links that suggestion, meal, and target without changing the recorded food outcome.
- **UAT-AC-04.3 — Given** a trial has been saved, **when** I skip optional helpfulness feedback, **then** the trial remains recorded, Tried is shown, and selecting its trial-date link opens the corresponding meal.

**Test procedure**

1. **UAT-AC-04.1:** Reopen S and verify its explanation. Start a new meal, add **Potato soup** with Potato as an ingredient, attach S to that food through the saved-suggestion linking flow, and save the meal. Review it as food Tasted and separately tracked Potato Untouched; save without confirming actual use. **Pass evidence:** S's explanation remains available, the attachment is planned/pending, and neither meal saving nor review saving alone marks S Tried. Record this meal as **T** and its first-save time, which must be after S's creation.
2. **UAT-AC-04.2:** Open S's Record a Try flow. Check that T is eligible and the prepared meal first saved before S is ineligible; use first-save time rather than meal date or later edit time. Select T and exactly one target food, then confirm actual use. Observe successful trial saving before optional helpfulness opens, and continue directly to step 3 for the saved-record inspection. **Pass evidence:** the dated trial identifies S, T and the selected target, while Potato soup remains Tasted.
3. **UAT-AC-04.3:** Leave helpfulness unanswered and choose Skip for now. Reopen Saved Suggestions and S, then select the trial-date link. **Pass evidence:** the trial persists, S shows Tried despite skipped feedback, and the link opens T with food Tasted and tracked Potato Untouched unchanged. Repeat steps 1–3 with the second fresh saved suggestion, a new meal first saved after its creation, and Potato as the single tracked-ingredient trial target. Both target branches must preserve the recorded outcomes; separate pairs avoid relying on unspecified duplicate-trial rules.

#### UAT-US-05 — Find and revisit meal records

**Story:** As a caregiver, I want to browse meal records by date and search their foods or ingredients, so that I can recall earlier responses and continue unfinished records.

**Acceptance criteria**

- **UAT-AC-05.1 — Given** saved meals exist across multiple dates, **when** I select a calendar date, **then** its meals are shown; clearing the selection restores all-date scope regardless of the displayed calendar month.
- **UAT-AC-05.2 — Given** a date, search query, and review filter are applied, **when** results are loaded, **then** only meals satisfying all active conditions appear; no matching results preserves those conditions.
- **UAT-AC-05.3 — Given** I open a matching meal, **when** its details are displayed, **then** its saved food and ingredient responses, reasons, and available photos are shown, and an awaiting-review meal offers continuation of that same meal's review.

**Test procedure**

1. **UAT-AC-05.1:** Sign in to the dedicated H1–H5 history account. Clear search/review filters and select D0. Verify exactly H1, H2 and H3. Clear the selected date, then navigate the displayed calendar to the previous month without selecting another day. **Pass evidence:** clearing restores all five records, and changing the visible month leaves all-date scope intact, including records outside that month.
2. **UAT-AC-05.2:** Select D0, search **Carrot**, and enable the awaiting-review/unreviewed-only filter. **Pass evidence:** exactly H2 appears; H1 fails the review filter, H3 fails the query, and H4 fails the date. Replace the query with **Vegetable** to check the food-name match for H2, then **zz-no-match**. Verify zero results with D0, the actual query and the review filter retained; restoring Carrot returns H2.
3. **UAT-AC-05.3:** Open H2 from the matching results. Check its saved food/ingredient details, available before photo and Awaiting Review status, then choose Continue Review. Return to history, disable the review filter and open H1; compare its food Tasted, tracked Carrot Untouched, selected reason and both photos with the fixture sheet. **Pass evidence:** details match each saved record, and continuation opens H2's existing review rather than a new meal or a different record.

### Results (Iteration 4)

Execution is pending. For each `UAT-AC` ID, record Pass, Fail, Blocked or Not run, the build/device/tester/date, actual observations, evidence links and any defect/retest reference. Report a story as passed only after all of its criteria pass. No UAT pass counts or execution results are claimed by this plan.

## Alpha & Beta Testing (Iteration 5)

Shared participant/release plans, feedback and verified fixes to be added.
