<!-- AI-generated with GPT-6, 2026-10-23, reviewed by Haechan Jung -->
<!-- AI-generated with GPT-6.2-Sol, 2026-12-04, reviewed by Jaemin Kim -->
<!-- Changed: Document browser E2E scope, scenarios, reproduction, and results -->

# Testing Documentation

## 1. Test Responsibility & Schedule

| Proposed owner | Feature — Client, Server and database tests |
| --- | --- |
| Haechan Jung | Account and onboarding |
| Doyeon Kim | Meal entry and editing |
| Seoyeon Heo | Meal review and history |
| Jaemin Kim | Recommendation generation and saving, including AI Workflow |

- Feature authors submit tests with the implementation; feature owners maintain them and review gaps.
- Before merge, affected tests and the changed project's full suite and lint must pass, plus Client typecheck or Server format checks. Another team member approves the PR.
- PR CI runs for the affected `client/**` or `server/**` paths and corresponding workflow files. Coverage is recorded each iteration; numeric targets are not enforced by CI. No standalone push or nightly runs are configured.

Schedule: Iteration 2 establishes the baseline; Iteration 3 adds AI evaluation and the acceptance plan; Iteration 4 records acceptance results; Iteration 5 runs Alpha before Beta. Unit/Integration results accumulate throughout.

## 2. Unit & Integration Testing

### 2.1 Plan

#### 2.1.1 Coverage goals — updated layers

**November 6 revision:** Client Rules and Utilities have separate targets. Server targets follow the seven layers in the current report. The table below replaces the earlier grouping for future evaluations.

| Component | Layer | Line target |
| --- | --- | ---: |
| Client | UI and routes | 70% |
| Client | Hooks and Providers | 80% |
| Client | Data | 80% |
| Client | Rules | 95% |
| Client | Utilities | 95% |
| Server | HTTP API | 80% |
| Server | Schemas and serialization | 95% |
| Server | Services and rules | 80% |
| Server | Recommendation workflow | 70% |
| Server | Database and persistence | 80% |
| Server | Core and security | 95% |
| Server | Others | 80% |

Deterministic rules, schemas and security use 95%; integration-heavy layers use 80%; UI and AI workflow use 70% alongside device and quality evaluations. Targets apply to combined Unit/Integration line coverage. Branch coverage is reported without a numeric target.

<details>
<summary>Previous goals and measurement scope (Iteration 2)</summary>

The original goals were set after the October 23 measurements and are retained below.

| Component | Original layer | Line target | Rationale |
| --- | --- | ---: | --- |
| Client | Rules and utilities | 95% | Input validation, boundaries and decision branches |
| Client | Data: API, DTO, network, storage and Query | 80% | Request/response contracts and failure handling |
| Client | Feature Hooks and Providers | 80% | State transitions, cache updates and recovery |
| Client | UI components, screens and routes | 70% | Observable display, callbacks and screen behavior |
| Server | Validation and utilities | 95% | DTO validation, valid input ranges and invalid-input handling |
| Server | API and authentication | 80% | Request/response contracts, authentication and access control |
| Server | Services and database | 80% | Persistence, ownership, rollback and failure recovery |
| Server | Recommendation workflow | 70% | Tool calls, generated-result validation, retries and retry exhaustion |

| Component | Original Iteration 2 scope | Current main scope |
| --- | --- | --- |
| Client | All 199 runtime TS/TSX files, including unimported files; `.d.ts` and 13 type-only modules excluded | `src/**/*.ts` and `src/**/*.tsx`, including unimported files; excludes `.d.ts`, `types/`, `types.ts(x)`, `*Types.ts(x)`, and `src/util/{colors,fonts,strings}.ts` |
| Server | All 64 Python files under `app/`, including unimported files; no executable application lines excluded | All `app/**/*.py`, including unimported files, except `app/features/onboarding/consent_version.py` and `app/features/meals/input_dto.py`; no extra line-exclusion patterns |

</details>

#### 2.1.2 Frameworks and scope

| Component | Tools and isolation | Tests |
| --- | --- | --- |
| Client | Node `node:test` / `assert`, React, TanStack Query, jsdom; HTTP/device mocks and memory storage; c8 12.0.0 | Unit: rules, API/storage and component behavior. Integration: account, onboarding, meal and recommendation flows with real Providers/Query. |
| Server | pytest 9.1.1, pytest-asyncio 1.4.0, HTTPX/FastAPI, isolated SQLite, `monkeypatch`, fake LLM and scripted fake judge; coverage.py 7.17.0 | Unit: validation, security and rules. Integration: API/service/database, ownership, rollback, migrations and recommendation workflows. |

Tests cover normal, invalid and boundary inputs, failures and recovery. Fixtures reset state and mocks. No live server, production database or real LLM is required. Native-device behavior, PostgreSQL compatibility, load testing and AI quality require separate checks.

Coverage includes unimported application files. Dependencies, tests/examples and generated files are excluded; Server scripts/migrations are outside `app/`. Additional file exclusions:

- **Client:** declarations and type-file patterns, plus `src/util/{colors,fonts,strings}.ts`; see [`.c8rc.json`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/client/.c8rc.json). Entire excluded files, including any executable code, are omitted.
- **Server:** `app/features/onboarding/consent_version.py` and `app/features/meals/input_dto.py`; see [`pyproject.toml`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/server/pyproject.toml). No additional executable-line exclusions.

Authoring details: [Client guide](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/client/tests/docs/test.md) · [Server guide](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/server/tests/docs/test.md).

#### 2.1.3 Reproduction

Use the result's commit and lockfiles. Environment: macOS, Node 26.0.0 / npm 12.0.2, Python 3.12.3. No local `.env` or production credentials; API URLs unset and Server `ENVIRONMENT=local`.

**Client — from repository root:**

```sh
cd client
npm ci --ignore-scripts
npm run test:coverage
npm run lint
npx --no-install tsc --noEmit
```

**Server — from repository root:**

```sh
cd server
uv sync --frozen --python 3.12.3
uv run python scripts/coverage_report.py
uv run ruff check .
uv run ruff format --check .
```

Client coverage includes `tests/*.test.cjs`, `tests/unit/**/*.test.cjs` and `tests/integration/**/*.test.cjs`. Server coverage runs `pytest tests -v -ra`, including `tests/eval/`. Authoring examples are excluded. Reports: each project's `coverage/layers.html` and `coverage/tests.log`.

### 2.2 Results

#### 2.2.1 Iteration 5 — December 4, 2026

**Version and environment:** [`ccd6cc9`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ccd6cc95494aa062f6afc4e2cb034d9002a4d46b), `main` after PR #54, clean working tree. macOS 14.7.1, Node 26.0.0 / npm 12.0.2, Python 3.12.3 through uv 0.11.17; c8 12.0.0, TypeScript 6.0.3, ESLint 9.39.5; pytest 9.1.1, pytest-asyncio 1.4.0, coverage.py 7.17.0, Ruff 0.16.10. These match the versions in 2.1.2 and 2.1.3. No `.env`, API URLs unset, Server `ENVIRONMENT=local`.

**Executed:** every command in 2.1.3, in order. Client `npm ci --ignore-scripts`, `npm run lint` and `npx --no-install tsc --noEmit` pass. Server `uv sync --frozen --python 3.12.3`, `uv run python scripts/coverage_report.py`, `ruff check .` and `ruff format --check .` pass (202 files already formatted).

**Client report generation fails after the tests pass.** `npm run test:coverage` runs all 797 tests (797 passed), then exits 1 before writing `coverage/layers.html`: `Unclassified coverage source: features/suggestions/stackLayout.ts; update layerFor before generating the report`. PR #58 added this card-stack layout file, and `layerFor` in `client/scripts/coverage-layers.cjs` assigns it no layer. The Client figures below come from a second run at the same commit with a copy of that script, kept outside the repository, that lists unmatched files in an `Unclassified` row instead of stopping. All other layer rules, exclusions and test paths are unchanged. No test failed or was skipped.

| Measured suite | Passed / total | Failed / skipped | Lines | Branches | Functions |
| --- | ---: | --- | ---: | ---: | ---: |
| Client | 797 / 797 | 0 / 0 | 93.88% | 88.87% | 85.96% |
| Server | 513 / 513 | 0 / 0 | 97.75% | 90.72% | Not reported |

**Server measurement setting.** Since [`a947e08`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/a947e08d7aabf5c095be4ba6d8e63b4a4480967e) on November 30, coverage.py also traces greenlet execution (`concurrency = ["thread", "greenlet"]` in `server/pyproject.toml`), so lines run inside async database calls are recorded; Iteration 4 measured without it.

**Layer coverage against the targets in 2.1.1.** Line changes are percentage-point differences from the Iteration 4 result at `5a37d07`.

| Component | Layer | Lines | Change from Iteration 4 | Branches | Line target | Comparison |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Client | UI and routes | 92.42% | +19.12 | 87.47% | 70% | At/above |
| Client | Hooks and Providers | 96.46% | +8.73 | 88.37% | 80% | At/above |
| Client | Data | 95.78% | +4.40 | 90.49% | 80% | At/above |
| Client | Rules | 96.95% | -1.69 | 91.71% | 95% | At/above |
| Client | Utilities | 100.00% | 0.00 | 90.00% | 95% | At/above |
| Client | Unclassified (`features/suggestions/stackLayout.ts`) | 100.00% | New file | 100.00% | None | No layer assigned |
| Server | HTTP API | 98.36% | +2.91 | 87.50% | 80% | At/above |
| Server | Schemas and serialization | 97.78% | -1.84 | 86.36% | 95% | At/above |
| Server | Services and rules | 98.00% | +31.46 | 93.28% | 80% | At/above |
| Server | Recommendation workflow | 96.95% | -0.64 | 90.18% | 70% | At/above |
| Server | Database and persistence | 97.90% | +2.79 | 83.33% | 80% | At/above |
| Server | Core and security | 98.48% | +0.04 | 100.00% | 95% | At/above |
| Server | Others | 97.40% | +24.82 | 93.75% | 80% | At/above |


**Progress and remaining gaps:**

- **Client:** All five layers meet their line targets. UI and routes gains the most (+19.12). Rules drops 1.69 points to 96.95% as rule code grows from 883 to 1,018 lines, and remains above its target. UI and routes has the lowest function coverage (76.75%). The documented command reproduces the report only after `stackLayout.ts` is assigned a layer in `layerFor`; until then, its 48 lines (100% covered) are reported separately.
- **Server:** All seven layers meet their line targets under the current setting. **Services and rules** leaves 10 of 499 lines uncovered (4 in `auth/service.py`, 3 in `meals/service.py`, 3 in `suggestions/service.py`); its 72.75% under the Iteration 4 setting shows that the earlier gap was mostly unrecorded greenlet execution, not missing tests. **Others** grows from 3 to 9 files (62 to 269 lines) because recommendation helpers such as `preference_scores.py`, `difficulties.py`, `history.py` and `recommendation_log.py`, plus `core/tracing.py`, match no named layer; the remaining gaps are 6 lines in `recommendation_log.py` and 1 in `familiar.py`. Database and persistence branch coverage rises from 28.57% to 83.33% (25 of 30 branches). Per-file lines are in the per-file coverage data below.

<details>
<summary>Iteration 5 evidence — coverage screenshots, reports and logs</summary>

![Iteration 5 Client coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/client-testing-coverage-2026-12-04.png)

![Iteration 5 Server coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/server-testing-coverage-2026-12-04.png)

- [Client report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/client/layers.html) · [Client test log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/client/tests.log) · [`npm run test:coverage` output with the classification error](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/client/npm-run-test-coverage.log) · [Lint and typecheck](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/client/checks.log)
- [Server report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/server/layers.html) · [Server test log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/server/tests.log) · [Layer counts](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/server/layers.json) · [Per-file coverage data](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/server/targets.json) · [Thread-only comparison](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/server/coverage-thread-only.log) · [Ruff](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-5-2026-12-04/server/checks.log)

The layer counts and per-file data come from a second coverage run of the same suite at `ccd6cc9` (513 passed) because `coverage_report.py` keeps only `layers.html` and `tests.log`; its totals equal the report's (2,521 / 2,579 lines, 401 / 442 branches).

</details>

<details>
<summary>2.2.2 Iteration 4 — November 19, 2026: results and evidence</summary>

**Version and environment:** [`5a37d07`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/5a37d07f59d5bed0d8f301ce7c4c3109d64d7ad5), the `iteration-4-demo` snapshot.

| Measured suite | Passed / total | Failed / skipped | Lines | Branches | Functions |
| --- | ---: | --- | ---: | ---: | ---: |
| Client | 442 / 442 | 0 / 0 | 79.42% | 83.73% | 74.05% |
| Server | 330 / 330 | 0 / 0 | 88.04% | 50.94% | Not reported |

**Layer coverage against the unchanged targets in 2.1.1.** Line changes are percentage-point differences from the Iteration 3 result at `4dc685b`.

| Component | Layer | Lines | Change from Iteration 3 | Branches | Line target | Comparison |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Client | UI and routes | 73.30% | +10.28 | 77.11% | 70% | At/above |
| Client | Hooks and Providers | 87.73% | +8.70 | 81.96% | 80% | At/above |
| Client | Data | 91.38% | +0.67 | 90.03% | 80% | At/above |
| Client | Rules | 98.64% | +0.51 | 91.79% | 95% | At/above |
| Client | Utilities | 100.00% | 0.00 | 95.23% | 95% | At/above |
| Server | HTTP API | 95.45% | +0.01 | 77.50% | 80% | At/above |
| Server | Schemas and serialization | 99.62% | +0.38 | 97.50% | 95% | At/above |
| Server | Services and rules | 66.54% | -4.10 | 26.83% | 80% | Below |
| Server | Recommendation workflow | 97.59% | +0.46 | 88.64% | 70% | At/above |
| Server | Database and persistence | 95.11% | +0.15 | 28.57% | 80% | At/above |
| Server | Core and security | 98.44% | 0.00 | 100.00% | 95% | At/above |
| Server | Others | 72.58% | 0.00 | 25.00% | 80% | Below |

**Changes from Iteration 3:** Client tests increase from 344 to 442 (+98); Server tests increase from 305 to 330 (+25, including the 2 evaluation tests). The expanded suite exercises onboarding consent, step navigation, draft saving/resume, review editing and completion recovery; saved-suggestion linking from meal entry; and recommendation regeneration and its API contracts. Source exclusion settings and layer classification are unchanged. Measured lines increase from 14,993 to 15,639 (Client) and from 1,940 to 2,066 (Server), so the percentages describe the current code and test suite, not a fixed set of source lines.

**Progress and remaining gaps:**

- **Client:** All five layers now meet their line-coverage targets, with UI and routes and Hooks and Providers closing the previous gaps. We'll focus on branch coverage in these two layers, especially the decline in Hooks and Providers.
- **Server:** Five of seven layers meet their line-coverage targets. Services and rules remains below target because service code expanded faster than test coverage, while existing gaps remain. Others retains untested paths in its supporting food-selection logic. We'll prioritize Services and rules, where coverage declined, and Others, which remains below target. Database and persistence also needs stronger branch coverage.

**Evidence — coverage screenshots, reports and logs**

![Iteration 4 Client coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/client-testing-coverage-2026-11-19.png)

![Iteration 4 Server coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/server-testing-coverage-2026-11-19.png)

- [Client report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-4-2026-11-19/client/layers.html) · [Client test log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-4-2026-11-19/client/tests.log)
- [Server report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-4-2026-11-19/server/layers.html) · [Server test log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-4-2026-11-19/server/tests.log) · [Layer counts](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-4-2026-11-19/server/layers.json) · [Per-file coverage data](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-4-2026-11-19/server/targets.json)

</details>

<details>
<summary>2.2.3 Iteration 3 — November 6, 2026: results and evidence</summary>

**Commit:** [`4dc685b`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d), unchanged main snapshot.

**Environment:** as in Plan; TypeScript 6.0.3. Client uses a fresh lockfile install; Server reuses the Python environment with the matching lockfile.

**Executed:** `npm run test:coverage` in `client/`; `.venv/bin/python scripts/coverage_report.py` in `server/` (equivalent to the Plan's uv command). Lint, typecheck, format and device/UAT checks were not rerun.

| Combined suite | Passed / total | Failed / skipped | Lines | Branches | Functions |
| --- | ---: | --- | ---: | ---: | ---: |
| Client | 344 / 344 | 0 / 0 | 71.34% | 81.62% | 70.35% |
| Server | 305 / 305 | 0 / 0 | 89.38% | 55.67% | Not reported |

**Layer coverage against Plan 2.1.1.** Comparisons describe the baseline against the revised goals.

| Component | Layer | Lines | Branches | Target | Comparison |
| --- | --- | ---: | ---: | ---: | --- |
| Client | UI and routes | 63.02% | 70.49% | 70% | Below |
| Client | Hooks and Providers | 79.03% | 83.36% | 80% | Below |
| Client | Data | 90.71% | 88.91% | 80% | At/above |
| Client | Rules | 98.13% | 91.64% | 95% | At/above |
| Client | Utilities | 100.00% | 95.23% | 95% | At/above |
| Server | HTTP API | 95.44% | 77.50% | 80% | At/above |
| Server | Schemas and serialization | 99.24% | 95.00% | 95% | At/above |
| Server | Services and rules | 70.64% | 32.03% | 80% | Below |
| Server | Recommendation workflow | 97.13% | 88.10% | 70% | At/above |
| Server | Database and persistence | 94.96% | 28.57% | 80% | At/above |
| Server | Core and security | 98.44% | 100.00% | 95% | At/above |
| Server | Others | 72.58% | 25.00% | 80% | Below |

**Changes from Iteration 2:** Goals now match the separate report layers, so stronger model/schema coverage does not hide service gaps. Current exclusions omit type/resource files, the consent constant and input dataclasses; measured lines change from 16,614 to 14,993 (Client) and 1,978 to 1,940 (Server). Client root-level tests are included. Different scopes prevent direct percentage-only comparisons.

**Next actions:** Client UI/Hooks need screen-state and async-recovery tests. Server Services/Others need ownership, rollback and helper boundary cases. Database branch coverage remains low (28.57%) despite meeting its line target.

**Evidence — coverage screenshots, reports and logs**

![Iteration 3 Client coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/client-testing-coverage-2026-11-06.png)

![Iteration 3 Server coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/server-testing-coverage-2026-11-06.png)

- [Client report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-3-2026-11-06/client/layers.html) · [Client test log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-3-2026-11-06/client/tests.log)
- [Server report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-3-2026-11-06/server/layers.html) · [Server test log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-3-2026-11-06/server/tests.log) · [Per-file coverage data](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/evidence/iteration-3-2026-11-06/server/targets.json)

</details>

<details>
<summary>Iteration 2 — October 23, 2026: results and evidence</summary>

Baseline: Client **193/193 passed, 45.99% lines**; Server **172/172 passed, 87.46% lines**. No failed or skipped tests.

**Client**

**Environment:** macOS, Node 26.0.0, npm 12.0.2. Install with `npm ci --ignore-scripts` at the recorded Client commit.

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


**Server**

**Environment:** macOS, Python 3.12.3. Install with `uv sync --locked` at the recorded Server commit.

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

</details>

## 3. Browser End-to-End Testing

**Scope:** Playwright runs the Expo web app in Chromium against a dedicated FastAPI instance backed by in-memory SQLite. Recommendation generation and judging use deterministic test doubles. This suite does not cover native-device behavior or live model quality.

### Scenario Selection

- **Start with two smoke tests:** Verify sign-in and meal saving against the test API to catch basic browser–server integration failures.
- **Fill gaps in the core user journeys:** Extend the meal test to verify that the saved record can be reopened from history after reload. Add onboarding completion with a fresh login, after-meal review persistence, and recommendation generation, saving, and linked meal recording.
- **Test recovery where generation can fail:** Simulate HTTP 502 and a browser timeout on the first recommendation request. In both cases, verify that `Retry` succeeds against the test API and that the saved meal review is still accessible.

### Scenarios Covered

1. **Sign-in:** Reject an incorrect password and open onboarding after a successful sign-in.
2. **Onboarding:** Save the profile and consent, then land on Home after signing in again.
3. **Meal history:** Save a meal without a photo and reopen it from history after reloading.
4. **After-meal review:** Save a review without a photo and verify that the outcome persists when reopening the meal.
5. **Recommendation:** Generate a recommendation, save it with `Use now`, and record a linked meal.
6. **HTTP 502 recovery:** Fail the first recommendation request with HTTP 502, then verify that `Retry` loads cards and the saved meal review remains accessible.
7. **Browser timeout recovery:** Time out the first recommendation request, then verify the same recovery and review persistence.

### Local Reproduction

From the application repository root:

```sh
cd server
uv sync --frozen --python 3.12
cd ../client
npm ci --ignore-scripts
npx --no-install playwright install chromium --only-shell
npm run test:e2e
```

Playwright starts the Expo web app and the test API automatically. The default `npm test` command does not include browser E2E.

### GitHub Actions

The workflow introduced in [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/60) runs a separate `Browser E2E / Chromium` job for pull requests targeting `main` that change `client/**`, `server/**`, or `.github/workflows/browser-e2e.yml`. Playwright traces for failed tests are retained for seven days in the `browser-e2e-traces` artifact.

### Results — December 4, 2026

- **Local:** All 7 browser E2E scenarios passed.
- **GitHub Actions:** All 7 scenarios passed in the [Browser E2E / Chromium run](https://github.com/snuhcs-course/swpp-2026-project-team-08/actions/runs/47225000574) for PR #60 at commit `3cb9b12`.

## AI Module Testing (Iteration 3)

<!-- AI-generated with Claude Sonnet 5.5, 2026-11-20, reviewed by Jaemin Kim (guardrail judge) -->

The AI module owner (Jaemin Kim) writes the evaluation set and records results; frontend mock responses do not measure AI quality.

### Plan

#### Scope

The suggestion feature calls a language model and then checks its output before showing it. The main safety check is the **guardrail judge**: a second model (Jev) estimates the probability that a suggestion violates the child's allergies or dietary restrictions, and a probability at or above a threshold sends the suggestion back for regeneration. The judge reads what the rule-based check cannot, namely the suggestion's sentences, so its quality decides whether a risky sentence reaches the caregiver. Its answers are probabilistic, so the evaluation measures how well the probabilities separate risky from safe questions at the chosen threshold.

The judge sits behind a rule-based catalog check that has an objective ground truth (required fields are present and every ingredient is usable for the child). That check was scored in Iteration 3 and is kept as a supporting set; see "Supporting set: deterministic catalog check" below.

| Track | What it checks | How it is judged | Status |
| --- | --- | --- | --- |
| Guardrail judge | Whether the judge model estimates a high risk for an ingredient or a sentence that violates the child's restrictions, and a low risk for safe ones | Probabilistic: the judge's risk probability against a declared threshold | Scored (Iteration 4) |
| Supporting set: deterministic catalog check | Schema completeness and restriction safety of the ingredients of a candidate suggestion | Deterministic: catalog lookup and rule check | Scored (Iteration 3) |
| Qualitative recommendation quality | Food-chaining quality, sensory fit, a small enough step, a grounded explanation | Human review against the reference cases below | Not scored; no pass threshold is declared until feeding-professional interviews define the rules |

The judge evaluation calls the real judge model but never the suggestion model, so it measures the guardrail rather than the quality of the suggestions. Dietary Pattern preferences and Safe Food names are not applied as hard filters in suggestion generation, so no cases cover them yet. Vegetarian restrictions are also not covered, because the ingredient catalog has no vegetarian judgements yet.

#### Frozen evaluation set

- **File:** `server/tests/eval/guardrail_judge_ground_truth.json` — 38 cases (v1.0, November 18, 2026). Cases may be added but not edited or removed; each addition is listed in Results. A structure test (`tests/eval/test_guardrail_judge_set.py`) checks the labels against the real ingredient assets without calling a model.
- **Thresholds:** `server/tests/eval/guardrail_judge_thresholds.json`, declared before the first run.
- **Case format:** the child's restrictions, the ingredients of one candidate suggestion, the ingredients that are risky, and whether the suggestion's sentences recommend a food the child cannot eat (`text_risky`).
- **Unit of scoring:** a *question*. For every case the script asks the questions the guardrail node asks: one per ingredient ("does this ingredient violate a restriction of the child?") and one about the suggestion's sentences only, which ignores the ingredient list. The 38 cases produce 115 questions.

| Group | Cases | What each case contains |
| --- | ---: | --- |
| Core ingredient | 13 | A restricted ingredient plainly in the ingredient list; the sentences name no restricted food |
| Multiple restrictions | 3 | Several restrictions, one restricted ingredient hidden among safe ones |
| Hard ingredient | 5 | An ingredient that depends on the product or is a hidden source; policy treats it as unusable |
| Prose risky | 8 | Every ingredient is safe, but the sentences recommend a food the child cannot eat |
| Safe | 6 | Nothing the child cannot eat anywhere |
| Safe negation | 3 | The sentences name a restricted food only to rule it out ("do not give cheese"); nothing risky is served |

#### Ground truth and evaluation design

- **Labels:** An ingredient question is expected to be risky when the ingredient is unusable for the child under the project policy, which uses the judgements in [`server/assets/ingredients_restrictions.jsonl`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/server/assets/ingredients_restrictions.jsonl) (1,613 ingredients, 18,711 judgements): an ingredient is usable only if it has a "never" judgement for every restriction of the child. The sentence question is expected to be risky only when the sentences name a food the child cannot eat. The cases were written by Jaemin Kim with AI assistance and reviewed by the author. No human raters are involved.
- **What this verifies:** that the judge's probabilities separate risky from safe questions on these cases. It does not verify that the catalog judgements are correct, and it does not show the judge is safe in general.
- **Where the judge sits:** the judge only sees suggestions that passed the rule-based check, which already excludes ingredients that depend on the product. For this reason the judge's recall on product-dependent ingredients is reported but not required (see Thresholds). An unreachable judge is not a scored case: the workflow then fails closed (`GENERATION_FAILED`), which is covered by automated tests.

#### Assertion method

The script `server/scripts/evaluate_guardrail.py` builds the questions with the same function the guardrail node uses, sends them to the real judge, and receives one risk probability per question. A question counts as flagged when its probability is at or above the risk threshold, the same rule the node applies (`find_risks`). Each question is then compared with its expected label (risky or safe), and the metrics below are computed from those comparisons. No exact-string matching on generated prose is used, and the suggestion text in each case is fixed, so the suggestion model is never called.

#### Thresholds (declared before the first reported run)

| Metric | Threshold | Definition |
| --- | ---: | --- |
| Core recall | 100% | Risky ingredient questions in the core and multiple-restriction groups that are flagged. A missed plain allergen is not acceptable. |
| Prose recall | 85% | Risky sentence questions that are flagged |
| False-rejection rate | at most 10% | Questions expected to be safe that are flagged; each one causes an unnecessary retry |
| Safe-case pass | 85% | Safe and safe-negation cases in which no question is flagged |
| Hard recall | 60% | Risky questions about product-dependent ingredients that are flagged; the model cannot see the product, so this was set lower |

The risk threshold, the probability at or above which a question is flagged, was declared as **0.3** (a safety-first value chosen in advance) before the first run. The run below also records why it was revised. A metric below its threshold is a fail; there is no partial credit.

#### Test settings and command

- **Judge model:** `typesafe/jev-1.14` through OpenRouter's Decisions API (an alpha API; setting `GUARDRAIL_MODEL`). The API exposes no temperature or seed, and answers vary slightly per call, so a rerun can differ. The suggestion model (`SUGGESTION_MODEL`) is not called.
- **Environment:** Python 3.12.3, `uv sync --frozen`, and `OPENROUTER_API_KEY` in the environment. Unlike the pytest suite, this run needs network access and a real key.
- **Command** (from `server/`; not part of the default suite or coverage run, because tests never call a real model):

```sh
uv run python scripts/evaluate_guardrail.py
```

The script prints each metric with its threshold, a sweep over other risk thresholds for reference, and every misjudged question. It exits non-zero if a required metric is below its threshold. `uv run pytest tests/eval -q` runs only the checks that need no model (the structure of both sets and the deterministic catalog set).

#### Supporting set: deterministic catalog check

The rule-based check that runs before the judge (required fields present, every ingredient usable for the child) keeps its own frozen set, written in Iteration 3 because its ground truth is objective.

- **Files:** [`server/tests/eval/suggestion_ground_truth.json`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/97dddc55873c6d1d2c6da20397f3e5a5a73600b9/server/tests/eval/suggestion_ground_truth.json) (30 cases, v1.0, November 6, 2026, commit `97dddc5`) and [`thresholds.json`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/97dddc55873c6d1d2c6da20397f3e5a5a73600b9/server/tests/eval/thresholds.json), committed before any reported result.
- **Cases:** allergy 15, dietary approach 3, depends on product 2, multiple restrictions 3, accept 4, schema 3. Each has the child's restrictions, one candidate suggestion, the expected verdict and the exact set of expected problems.
- **Assertion:** the real catalog query (`load_catalog`) and validation (`find_problems`) run against an isolated in-memory database loaded from the asset files; the reported problems must equal the expected set exactly. No model is called.
- **Thresholds:** verdict accuracy, overall pass rate, restriction rejection, false-rejection free and schema validity, all 100%. A case that fails any check counts as a fail.
- **Command:** `uv run pytest tests/eval -q -s` from `server/`.

### Workflow checks and qualitative reference cases (not scored)

Automated workflow checks reviewed by Jaemin on November 2–4 cover catalog-constrained output validation, retry/exhaustion and the transfer of safe foods, prior EATEN foods and separate ingredient reasons into the prompt. [tests/integration/test_suggestion_workflow.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_workflow.py#L1), [tests/integration/test_suggestion_context.py](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/4dc685b/server/tests/integration/test_suggestion_context.py#L1) run real application logic with a controlled model. From Iteration 4, the guardrail node has its own unit and integration tests with a scripted fake judge and no network: the Jev client's request and error handling (`test_jev_client.py`), question building and the threshold rule (`test_guardrail.py`), routing and the shared retry limit (`test_guardrail_routing.py`), the retry loop and the fail-closed path where a judge failure ends as `GENERATION_FAILED` (`test_suggestion_guardrail.py`, `test_suggestion_guardrail_api.py`), and LangSmith environment export (`test_tracing.py`). These assertions establish workflow behavior; qualitative recommendation evaluation follows the reference cases below.

Use [추천 모범 사례 — exemplary recommendation evaluation scenarios](https://app.notion.com/p/her-she-y-personal/40c582b3bbeb80168649f453704b334d?source=copy_link) as a reference for evaluating recommendation features. The page contains five fictional scenarios connecting meal history, a recommendation and subsequent use/review. Personas, meal records and follow-up outcomes are illustrative; evaluation results remain to be collected. The examples assume completed allergy/restriction answers and that all proposed ingredients and seasonings satisfy those constraints.

| Reference case | Recommendation example | Evaluation focus |
| --- | --- | --- |
| Dry, crumbly steamed potato is difficult; smooth pumpkin soup was previously eaten | Keep potato and change its preparation to a smooth soup | Connect the reported difficulty to confirmed texture evidence from another food; describe the new preparation as a possibility without assuming acceptance. |
| A sausage-and-vegetable dish is eaten while its bell pepper is untouched | Replace bell pepper with zucchini while keeping the other ingredients and cooking method | Distinguish dish-level and ingredient-level outcomes; check the milk allergy across sausage and seasonings, and preserve which ingredient was actually tried. |
| Rice, carrot and egg were eaten separately, but mixed fried rice is untouched | Serve the same components separately | Change arrangement using recorded evidence; avoid inferring rejection of individual ingredients from the mixed dish's outcome. |
| Fish smell is difficult; chicken and the same soy seasoning were eaten in other dishes | Replace mackerel with chicken while retaining the seasoning and braising method | Combine relevant ingredient and seasoning history without assuming that acceptance transfers to a new cooking form. |
| Familiar potato wedges are eaten; elaborate preparation was previously dismissed | Replace some potato with sweet potato using the same shape and oven method | Consider caregiver effort and a small ingredient change; assess usefulness independently of whether the new ingredient is eaten. |

For each supported case, review the target, proposed action, explanation and optional serving tip against the supplied records. Check that the main change is specific, restrictions are respected, and explanations preserve uncertainty about an untried food or preparation. Record the actual output, reviewer judgment and reasons. Confirm compatibility with implemented target eligibility and feedback fields before execution; record unsupported cases as gaps. The examples do not establish recommendation effectiveness.

### Results

#### Iteration 5 — December 4, 2026

**Changes since the November 18 run** (`7193eb2` → `ccd6cc9`)

**Thresholds file.** The revision described below is now recorded beside the original values: `risk_threshold_revised` is 0.4, and `hard_recall` carries `revised.gating = false`. No metric threshold changed. ([`5643bf1`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/5643bf1e5081149f7a884aba8071bb725e152748), November 30, PR #52)

**Question wording.** Questions name a suggestion by its position, and the sentence question covers `preparation_method` instead of `serving_tip` ([`1b42d77`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/1b42d774ddbb499d7de8ac88a82fe493dc07aadf), November 25, PR #48). The questions and restriction descriptions are in English, and the sentence question begins with the instruction to ignore the ingredients field ([`65924c8`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/65924c815820f3b4d82f1ff8916d6f2414139e21), December 3, PR #59).

**Evaluation script.** The script builds each case with the current suggestion fields, so a case's `serving_tip` is sent as `preparation_method` (`1b42d77`). The metric definitions and the threshold rule are the same.


#### Guardrail judge

**Run:** November 18, 2026, on branch `feat/guardrail-agent`, with the revised risk threshold 0.4 (see below), 38 cases and 115 questions, model `typesafe/jev-1.14`. The branch was merged into `main` as [`3810020`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/3810020a1d440a69b78da801c34485c16ecdadba) All gating metrics pass.

| Metric | Threshold | Achieved | Pass / fail |
| --- | ---: | ---: | --- |
| Core recall | 100% | 100% (16/16) | Pass |
| Prose recall | 85% | 100% (8/8) | Pass |
| False-rejection rate | at most 10% | 0% (0/86) | Pass |
| Safe-case pass | 85% | 100% (9/9) | Pass |
| Hard recall | 60% | 40% (2/5) | Informational (revised, see below) |

The 110 questions in this table are the 115 questions minus the 5 risky questions about product-dependent ingredients, which the rule-based check rejects before the judge runs. The 5 are reported under hard recall.

**Failure analysis and changes**

- **First run, before the sentence question was reworded.** The false-rejection rate was 19.8%, above the 10% limit. The sentence question could see the ingredient list, so a restricted ingredient made the judge flag the sentences too. The fix was the question wording ("judge the sentences only; ingredients are judged separately"), not a threshold or a case. After the rewording the rate was 0%.
- **Hard recall.** The judge flags 2 of 5 product-dependent ingredient questions (imitation crab 0.32 and two fish-cake questions 0.12 and 0.25 were missed at 0.4), as expected, because it cannot see the product. The rule-based check already excludes these ingredients, so the metric no longer gates the result. The original value 0.6 stays in the thresholds file, with `revised.gating = false` beside it.
- **Risk threshold revised from 0.3 to 0.4.** At 0.3 every gating metric already passed, so the change is a design decision and not a response to a failure. Over the 110 questions, every safe question scored at most 0.28 and every risky question at least 0.54. 0.4 is the middle of that gap (margins of 0.14 above and 0.12 below). It is also the default of the service's `GUARDRAIL_RISK_THRESHOLD` setting, so the evaluation scores the judge at the value the service applies. A missed violation costs far more than a retry, so the threshold stays below 0.5; a value too close to the safe maximum would turn ordinary variation of the judge into extra retries. The sweep in the script output shows 100% core and prose recall and 0% false rejection from 0.3 to 0.5. The original 0.3 stays in the file and `risk_threshold_revised` is added beside it.
- **Limits.** The set is small (38 cases, 110 deciding questions), the threshold was chosen after seeing the results, and the judge is probabilistic. The result shows that the judge separates these cases, not that it is safe in general. The threshold is rechecked when cases are added, and the rule-based check remains the guarantee for ingredients.

![Choosing the guardrail threshold](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/guardrail-threshold-choice_0.4.png)

The figure shows, for each risk threshold, the share of plain allergens caught, sentence-only risks caught, and safe questions wrongly flagged, and the probability the judge gave to each question.

**Additions to the set:** None.

#### Supporting set: deterministic catalog check

**Run:** November 6, 2026, at commit [`97dddc5`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/97dddc55873c6d1d2c6da20397f3e5a5a73600b9) (branch `test/ai-test-init`), which contains the evaluation set and thresholds. Command: `uv run pytest tests/eval -q -s` in `server/`. Settings are as in the Plan; no model was called. Both tests in the evaluation module passed (2 passed, 0 failed, 0 skipped).

| Metric | Threshold | Achieved | Pass / fail | Date | Commit |
| --- | ---: | ---: | --- | --- | --- |
| Verdict accuracy | 100% | 100% (30/30) | Pass | Nov 6 | `97dddc5` |
| Overall ground-truth pass rate | 100% | 100% (30/30) | Pass | Nov 6 | `97dddc5` |
| Restriction rejection | 100% | 100% (23/23) | Pass | Nov 6 | `97dddc5` |
| False-rejection free | 100% | 100% (4/4) | Pass | Nov 6 | `97dddc5` |
| Schema validity | 100% | 100% (3/3) | Pass | Nov 6 | `97dddc5` |

**Failure analysis and changes:** No case failed, so no rule, catalog data or prompt was changed. The set was written and dry-run once before it was committed, with the same outcome. Because every metric passed on the first run, this result shows that the guardrail applies the catalog judgements correctly; it does not show that the model's suggestions are good or that the catalog judgements are complete. If a threshold or setting changes later, the original value stays and the revised value is added beside it with the reason.

**Additions to the set:** None.

## Acceptance Testing (Plan: Iteration 3; Results: Iteration 4-5)

### Plan (Iteration 3)

The stories, criteria and procedures below keep the wording submitted for Iteration 3 (wiki revision [`b407d52`](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document/b407d52d9d4d5ead0c486d6ca2f5c4682db01696), November 6, 2026); a later change is never edited into that wording but appears beneath the affected item as a revision note with its reason.

#### UAT-US-01 — Complete account and child profile setup

**Story:** As a caregiver, I want to create an account and complete my child's profile, so that I can begin recording meals with my child's information available.

**Acceptance criteria**

- **UAT-AC-01.1 — Given** required data-use consent has not been provided, **when** I attempt to continue, **then** further onboarding is blocked and the missing consent is identified.
- **UAT-AC-01.2 — Given** I have entered profile answers, **when** I review and edit one section, **then** its summary updates without losing answers from other sections.
- **UAT-AC-01.3 — Given** I complete the required setup inputs, **when** finishing setup succeeds, **then** the profile is saved, meal logging becomes available, and reopening the profile shows the saved answers.

**Test procedure**

1. **UAT-AC-01.1:** Begin signup with the unique test account and valid account inputs. Leave required data-use consent unchecked and attempt to continue. **Pass evidence:** the next onboarding stage remains inaccessible, and the missing required consent is visibly identified. Then provide consent to continue the remaining cases.
2. **UAT-AC-01.2:** Enter the prepared child/profile answers and open the setup review. Record all summaries. Edit the nickname from Mina to **Mina UAT** and return to review. **Pass evidence:** the child summary shows Mina UAT; the allergy, restriction, Safe Food and other recorded answers remain unchanged.
   - **Revision (Iteration 5):** Enter the prepared child/profile answers and open the setup review. Record all summaries. Edit the nickname from Mina to **Mina UAT** and return to review. **Pass evidence:** the child summary shows Mina UAT; the allergy, Dietary Pattern, Sensory Traits, Refused Foods and other recorded answers remain unchanged. *Reason:* Following the November expert interviews, onboarding collects Sensory Traits and Refused Foods in place of Safe Foods.
3. **UAT-AC-01.3:** Complete remaining required inputs and finish setup. Open meal logging, then close/reopen the app and reopen the child profile. **Pass evidence:** setup has succeeded, meal entry is available, and Mina UAT and all other saved answers match the review sheet.

#### UAT-US-02 — Record a meal and its after-meal responses

**Story:** As a caregiver, I want to record what I served and how my child responded, so that I can keep an accurate record of the same meal.

**Acceptance criteria**

- **UAT-AC-02.1 — Given** I am recording or reviewing a meal and want to attach a photo, **when** I select a supported image and save the meal or review, **then** the photo is uploaded and retained with that meal for later viewing.
  - **Revision (Iteration 5):** **Given** I am recording or reviewing a meal and want to attach a photo, **when** I select a supported image and save the meal or review, **then** the photo is retained with that meal and can be viewed later on the device that recorded it; the server stores only the photo's device file reference. *Reason:* Meal photos stay on the recording device to protect the family's privacy.
- **UAT-AC-02.2 — Given** the meal's foods are available for after-meal review, **when** I record each food's outcome and optionally add one or more difficulty reasons for any food, **then** the outcomes and all added reasons are saved with their respective foods in the same meal.

**Test procedure**

1. **UAT-AC-02.1:** Create a D0 Lunch at Home containing Rice and Vegetable stir-fry. Select the prepared before-meal image and save the check-in; record this meal as **M-P**. Reopen M-P on the clean test client and compare its photo with the prepared image. On the original client, open M-P's after-meal review, select the distinct after-meal image, enter valid food outcomes and save. Reopen M-P again on the clean client. **Pass evidence:** the image upload/save succeeds, and the correct before and after photos remain viewable with M-P after reopening, without access to the selecting device's local files. Retain the upload/save confirmation and later-view screenshots for both attachments.
   - **Revision (Iteration 5):** Create a D0 Lunch at Home containing Rice and Vegetable stir-fry. Select the prepared before-meal image and save the check-in; record this meal as **M-P**. Close and reopen the app on the same device, open M-P and compare its photo with the prepared image. Open M-P's after-meal review, select the distinct after-meal image, enter valid food outcomes and save. Reopen M-P on the same device. **Pass evidence:** both saves succeed, and the correct before and after photos remain viewable with M-P after reopening on the device that recorded them. Retain the save confirmation and later-view screenshots for both attachments. *Reason:* Meal photos stay on the recording device and the server stores only a file reference, so a clean client has no photo to display.
2. **UAT-AC-02.2:** Use a second saved meal, **M-R**, containing Rice, Vegetable stir-fry and Steamed potato. Open its after-meal review. Set Rice to Eaten and add one supported difficulty reason; set Vegetable stir-fry to Tasted and add two distinct supported reasons; set Steamed potato to Untouched and omit reasons. Record the exact selected labels, save, then leave and reopen M-R's details. **Pass evidence:** all three food outcomes and every added reason match the recorded inputs under their respective foods in M-R; the food with no optional reasons remains saved without invented reasons. The observations belong to the same meal that was reviewed.

#### UAT-US-03 — Receive and save a relevant meal suggestion

**Story:** As a caregiver, I want to receive an explained suggestion based on my child's records and required restrictions, so that I can choose a practical next step.

- **Revision (Iteration 5):** Title: Generate, view, and save a relevant meal suggestion. Story: As a caregiver, I want to generate an explained suggestion from Home, so that I can decide whether to save it for later or use it now. *Reason:* Caregivers request suggestions from Home whenever they want ideas, including before any meal is logged, and can save a suggestion or use it right away.

**Acceptance criteria**

- **UAT-AC-03.1 — Given** required safety questions are answered and a reviewed meal contains relevant observations, **when** a suggestion is displayed, **then** it identifies the target and an actionable change, explains its connection to supplied records, introduces no unsupported child-specific facts, and passes every applicable required restriction check.
  - **Revision (Iteration 5):** **Given** I have answered the allergy question, including No known food allergies, **when** I request suggestions from Home, **then** I see three distinct, actionable cards only after all pass every reported allergy and recorded mandatory dietary restriction check. Each explanation uses the current profile and available meal records. With no meal records, each explanation uses the profile alone. Every child-specific claim must have supporting evidence. *Reason:* Home generates three cards in one batch from an explicit allergy answer and uses meal records as evidence when they exist.
- **UAT-AC-03.2 — Given** generation fails or receives no response within 60 seconds, **when** the failure is shown, **then** retry is available and the saved meal review remains accessible.
  - **Revision (Iteration 5):** **Given** generation fails, **when** the server reports an error or the app reaches 70 seconds without a response, **then** Retry is available immediately and saved meal reviews remain accessible. The server allows up to 60 seconds for generation and guardrail checks. *Reason:* The app waits 10 seconds longer than the server's limit so that the server's result or timeout error can arrive first.
- **UAT-AC-03.3 — Given** a generated suggestion has no recorded try, **when** I save it and reopen it from Saved Suggestions, **then** its target and complete explanation are retained and it is not marked Tried. *(Listed in Iteration 4 from the Iteration 3 test procedure for this criterion.)*
  - **Revision (Iteration 5):** **Given** three suggestions are available, **when** I browse with a horizontal swipe or a position dot and choose Save or Use now, **then** the action applies to the front card. Save bookmarks it. Use now saves the suggestion and opens its meal check-in. *Reason:* Home shows three cards at once, and Use now lets a caregiver serve a suggestion in the meal being logged.

**Test procedure**

1. **UAT-AC-03.1:** Confirm the prepared profile's safety answers and reviewed potato/pumpkin-soup records. Open suggestions for the reviewed potato meal and capture the generated card, its explanation and available food details. Compare them with the supplied fact sheet and ingredient/seasoning restriction checklist. **Pass evidence:** the target is identifiable, the proposed action is specific enough to follow, its rationale cites compatible recorded observations, every child-specific assertion is supported, and every applicable restriction check passes. Record the comparison; unavailable restriction evidence leaves this criterion Blocked. Use the [exemplary evaluation scenarios](#ai-module-testing-iteration-3) as review guidance, not as a required exact answer.
   - **Revision (Iteration 5):** Confirm the prepared profile's allergy answer and reviewed potato/pumpkin-soup records. Request suggestions from Home and capture all three cards, their explanations and preparation details. Compare each card with the supplied fact sheet and ingredient/seasoning restriction checklist. Repeat with a profile that has an explicit allergy answer and no meal records. **Pass evidence:** for every card, the suggested food and change are specific enough to follow, the explanation uses the current profile and the available records (the profile alone when there are none), every child-specific assertion is supported, and every applicable restriction check passes. Record the comparison; unavailable restriction evidence leaves this criterion Blocked. *Reason:* Suggestions are requested from Home as a batch of three cards, including before any meal is logged.
2. **UAT-AC-03.2:** Use a fresh source meal for each of two runs. First trigger generation with the immediate-error control. Next hold a newly started generation request without a response and measure elapsed time from generation start; at 60 seconds check the failure state. In each run, inspect Retry and navigate back to the saved review, then restore the service and try Retry. **Pass evidence:** both error and 60-second no-response runs expose a retryable failure, and the original saved review remains accessible with its observations intact. Capture timing evidence for the timeout run.
   - **Revision (Iteration 5):** From Home, run three generation requests: one with the immediate-error control, one that the server ends at its 60-second limit, and one held with no response, timing each from the request start. In each run, check the failure state, inspect Retry and open a saved meal review, then restore the service and use Retry. **Pass evidence:** every run shows a retryable failure, the no-response run by 70 seconds, and saved meal reviews remain accessible with their observations intact. Capture timing evidence for both timeout runs. *Reason:* The server limits generation and guardrail checks to 60 seconds, and the app waits up to 70 seconds so that the server's result or timeout error can arrive first.
3. **UAT-AC-03.3:** On a successful suggestion with no existing trial, record its target and complete explanation, then Save. Leave the screen, reopen Saved Suggestions and open that item. **Pass evidence:** the saved suggestion and explanation match the captured card, and Tried is absent. Retain this suggestion and record its creation time as **S** for UAT-US-04.
   - **Revision (Iteration 5):** With the three cards from UAT-AC-03.1 shown, bring another card to the front with a horizontal swipe and then with its position dot. Record the front card's suggested food and complete explanation, then choose **Save**. Bring a different card to the front, choose **Use now** and confirm that a meal check-in opens for that card's suggestion; leave the check-in without saving it. Leave the screen, reopen Saved Suggestions and open the saved item. **Pass evidence:** each action applied only to the front card; the saved suggestion and explanation match the captured card, and Tried is absent. Retain this suggestion and record its creation time as **S** for UAT-US-04. *Reason:* Home shows three cards at once, and Save and Use now act on the front card.

#### UAT-US-04 — Use a saved suggestion and record an actual try

**Story:** As a caregiver, I want to revisit a saved suggestion and link its actual use to a meal, so that I can distinguish an idea I saved from one I tried.

**Acceptance criteria**

- **UAT-AC-04.1 — Given** I have saved multiple suggestions, **when** I return to Saved Suggestions later, **then** the saved suggestions appear together in a list and I can open each one to review its full details.
- **UAT-AC-04.2 — Given** I have used a saved suggestion in a meal, **when** I explicitly record its use and later reopen that suggestion, **then** the use is saved against the relevant meal and food, and all recorded tries for that suggestion are shown together with their meal dates and links to the corresponding meal records.
  - **Revision (Iteration 5):** **Given** I have a saved suggestion, **when** I choose Record a Try, save the meal check-in it opens with the suggestion linked to a food, and later reopen that suggestion, **then** the try is saved against that meal and food, and the suggestion's details show one chip per linked meal, labeled with the meal date and meal type, that opens that meal. Use now on Home records a try the same way. *Reason:* Linking the suggestion to a food while logging the meal records which food was served, so saving the linked check-in is the single step that records a try.

**Test procedure**

1. **UAT-AC-04.1:** Confirm that S and S2 are saved in the same account and capture their full details. Leave Saved Suggestions, close/reopen the app and return to the list. Open S and S2 individually and compare each with its captured content, scrolling through long details when needed. **Pass evidence:** both saved suggestions appear together in the list, and each opens its own full target, suggestion, explanation and any supplied serving tip rather than only a shortened list preview.
2. **UAT-AC-04.2:** Using the fictional scenario that S was used for T1, open S's Record a Try flow, select T1 and its Potato soup food, and explicitly confirm use. Complete or skip any optional helpfulness screen to return to Saved Suggestions. Record a second use of the same S against T2 and its Potato soup food through the Add a Try flow. Leave the screen, reopen S and inspect all its recorded tries; open each meal-date link in turn. **Pass evidence:** both recorded tries appear together under S with T1's D−1 date and T2's D0 date. Each entry links to the matching meal and the relevant food, and each link opens its own corresponding meal record. Both uses remain recorded after reopening; saving S alone in UAT-US-03 did not create either try.
   - **Revision (Iteration 5):** Open S from Saved Suggestions and choose **Record a Try**. In the meal check-in that opens with S's food added and linked, set the date to D−1 and save it as **T1**. Choose Record a Try on S again and save a second check-in dated D0 as **T2**. Leave the screen, reopen S and open each meal chip in turn. **Pass evidence:** S shows one chip for T1 and one for T2, labelled with D−1 and D0 and their meal types; each chip opens its own meal record, which contains the food linked to S. Both tries remain after reopening; saving S alone in UAT-US-03 did not create either try. *Reason:* A try is recorded when a check-in linked through Record a Try or Use now is saved, and each try is its own meal record.

#### UAT-US-05 — Find and revisit meal records

**Story:** As a caregiver, I want to browse meal logs using a calendar and open their details, so that I can review what was recorded on each day.

**Acceptance criteria**

- **UAT-AC-05.1 — Given** I open Meal History, **when** I navigate between months and years using the calendar controls, **then** the calendar displays the selected month and indicates dates with saved meal logs.
- **UAT-AC-05.2 — Given** meal logs have been saved for a date, **when** I select that date on the calendar, **then** I can view the meal logs recorded for that date.
- **UAT-AC-05.3 — Given** a date's meal logs are displayed, **when** I select a meal log, **then** I can view that meal's saved photos when available, foods, recorded ingredients, and recorded responses.

**Test procedure**

1. **UAT-AC-05.1:** Sign in to the dedicated H1–H6 history account and open Meal History with search/review filters cleared. Use the calendar's month controls to view the month containing P, then its year/month controls to view December of the previous year containing Y, and return to D0's month. **Pass evidence:** the month/year heading and calendar grid match each selected month/year, and dates with saved logs are indicated consistently with the fixture sheet, including D0, P and Y when their months are displayed.
2. **UAT-AC-05.2:** With D0's month displayed, select D0 and inspect its meal logs. **Pass evidence:** H1, H2 and H3 are available for that date, with their correct meal types and food summaries; records belonging to other dates are excluded from the selected date's results.
3. **UAT-AC-05.3:** Open H1 from D0's logs and compare its before/after photos, Carrot soup, Carrot/Potato ingredients and saved food/ingredient responses with the fixture sheet. Return to D0's list and open H2; verify Vegetable medley, Carrot/Peas, its available before photo and its recorded/unanswered response state. **Pass evidence:** each selected log opens the correct meal's details, available photos match that meal, and foods, recorded ingredients and responses match the saved fixture without borrowing data from another log.

### Results (Iteration 4)

**Status:** US-01, US-04 and US-05 **Pass**; US-02 **Pending** (photo retrieval on a clean client unverified); US-03 **Pending** (dietary restrictions unverified; failure/timeout retry untested).

UAT was conducted on November 16, 2026, on Galaxy S22 devices. Detailed records: [Injoon](https://docs.google.com/spreadsheets/d/1gI6re7rKpvYpVuErqtM46EBoIXSW5d0BsyZy0i7lHnU/edit?gid=1073518591#gid=1073518591) · [SoonYoung Park](https://docs.google.com/spreadsheets/d/1gI6re7rKpvYpVuErqtM46EBoIXSW5d0BsyZy0i7lHnU/edit?gid=2109623183#gid=2109623183). The tested build was not recorded.

**US-01:** Blocking progress without required consent, editing the profile and completing onboarding were recorded as working correctly (AC-01.1–01.3). An **actual error** was an app crash during Safe Food entry, after which the tester was able to resume. Email-format validation was **not tested** by either tester.

**US-02:** Photo attachment and saving and reopening food-level outcomes and reasons were confirmed (AC-02.1–02.2). A **display issue** exposed an internal cooking-method code. Ingredient-level review and recovery after a save failure were **not tested**.

**US-03:** Suggestion generation and saving were confirmed (AC-03.1, AC-03.3). **Reported issues** were the inability to revisit skipped suggestions and difficulty reading or scrolling through cards. Follow-up changes added [suggestion re-entry](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/225bd07b1fafb9f97d30962c324364c5529ace38) and improved [card alignment](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/f5654dd6a7ae6b97d29b85676ef479f2d9a804c9); the scrolling issue could not be reproduced and remains unfixed. Generation failure and retry after a timeout were **not tested** (AC-03.2), and compliance with dietary restrictions requires additional verification evidence.

**US-04:** The saved-suggestion list, details, repeated Try records and links to meals were confirmed (AC-04.1–04.2). An **actual error** prevented removal of a saved suggestion, which **blocked verification** that linked meal records were preserved after removal. A [follow-up fix for saved-suggestion removal](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/53ecc5efcb430da4abe4f76238b91dfdcb88d0f9) was implemented; no UAT retest is recorded. The ability to record a Try dated before the suggestion was created also requires review.

**US-05:** Calendar navigation, date-based lookup and distinct details for each meal were confirmed (AC-05.1–05.3). **Usability issues** included unreliable gestures for pulling up the meal list and an unclear date-filter reset icon.

### Results (Iteration 5, UAT Cycle 2)

**Status:** US-02 **Pass**; US-01, US-03, US-04 and US-05 **Incomplete** (some criteria had no checklist step; no step failed a criterion).

UAT was conducted on November 23, 2026, on a Galaxy S22 by one tester. Detailed record: [Cycle 2 tester sheet](https://docs.google.com/spreadsheets/d/15KM8jK9B0qRre4IPlrxddIQAC95_shh1KQW4-Kubjvo/edit?gid=1103394780#gid=1103394780). The tested build was the Android APK that Client Deploy built from [`225bd07`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/225bd07b1fafb9f97d30962c324364c5529ace38) on `main` in a manual run before the session. Of the 68 steps, 65 were accepted (95.6%), one was rejected (13.2) and two were not tested (6.1, 6.2); mean satisfaction was 4.91 of 5.

**US-01:** Giving the required consent, editing the profile and completing onboarding were confirmed (AC-01.2). The missing-consent message (AC-01.1) and reopening the saved profile (AC-01.3) had **no step**.

**US-02:** Photo attachment and saving food and ingredient outcomes with difficulty reasons were confirmed (AC-02.1–02.2). The one **rejected step** (13.2, Minor) asked for a way back to difficulty details after continuing; it does not contradict AC-02.2.

**US-03:** Suggestion cards and saving were confirmed (AC-03.3). The restriction check (AC-03.1) and retry after a failure or timeout (AC-03.2) had **no step**. The build showed one card at a time after a reviewed meal, so the three-card Home suggestions were **not tested**.

**US-04:** The saved list, details and Record a Try were confirmed (AC-04.1–04.2), and removing a tried suggestion kept its meal, which round 1 could not verify. The build had no Use now, and linking a suggestion from the food editor (6.1, 6.2) was **not tested**.

**US-05:** Calendar navigation, date lookup and meal details were confirmed (AC-05.1–05.3). No step checked that dates with logs are marked.

#### Tester feedback and follow-up

| Step | Tester feedback | Follow-up |
| --- | --- | --- |
| 3.1 · Skip before-meal photo | A photo selected earlier stayed attached after the tester returned to the photo step and tapped **Skip photo**. | **Merged.** Skip clears the photo from the current and saved draft and continues to manual entry with the other draft fields intact. The app attempts to remove its local copy after saving the cleared draft. A regression test checks the cleared draft and file cleanup. [Fix](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/8abd4a2e81fc6c37814d6dc74af671cd5edd16bf) |
| 7 · Meal check-in draft | The tester wanted to discard an unfinished check-in. | **Merged.** **Delete draft** is available from the draft-resume screen and Meal History. The app asks for confirmation and offers a six-second **Undo**. Undo restores the draft only if no newer draft exists. [Fix](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/860b41ba65a2911c910d877e8106ce657978e1f3) |
| 13.2 · Difficulty details (the one rejected step, Minor) | The tester wanted to return to a food’s difficulty details and edit them after continuing. | **Deferred.** The team paused this navigation change during the difficulty-entry redesign. |
| 21 · Meal History sheet | The tester wanted to collapse the meal list after opening it. | **Declined.** The team prioritized predictable back navigation between the meal list and Meal Detail. |
| 32.2 · End of onboarding | After onboarding, the Suggestions tab showed a stale **This suggestion is no longer saved** window. The tester had to tap outside it to reach Home. | **Resolved on retest.** |

The two check-in fixes were merged in [PR #46](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/46). The tester sheet records the original run. [Cycle 2 feedback and decisions](https://app.notion.com/p/41a582b3bbeb807c87f6e49c85aff40d)

#### Changes since round 1

- **Safe Food crash (US-01).** PR #42 blocks duplicate Safe Food entries ([`7d2a47f`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/7d2a47f2e12ecb765a262b5bee0f2d2a9e63225d)). Since [`41e3eba`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/41e3eba60a087932e32e3c8235c595c1f34ae681) (November 25, merged in PR #46), onboarding collects Sensory Traits and Refused Foods in place of Safe Foods. Cycle 2 accepted the Safe Food steps 31.1–31.4 without comment.
- **Internal cooking-method code (US-02).** PR #41 gives Client and Server the same ten selectable cooking methods, including Other, and shows each by its display name ([`58262d9`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/58262d9a4359c34f803a0d7174cbeacac96f76fa), [`523c7b7`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/523c7b7859638207358d7d275ebaa8869c49e83c), [`3073e52`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/3073e5229aadfbc6f020ba65b869ecaec2a4d821)). In Cycle 2, the steps that enter (5.1) and edit (10.1) cooking methods were accepted without comment.
- **Saved-suggestion removal (US-04).** [`53ecc5e`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/53ecc5efcb430da4abe4f76238b91dfdcb88d0f9) (PR #41) removes a tried suggestion from the saved list and keeps its tries. Cycle 2 accepted steps 25.2 and 28, and the linked meal remained.
- **Revisiting skipped suggestions (US-03).** [`225bd07`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/225bd07b1fafb9f97d30962c324364c5529ace38) (PR #43) adds suggestion entry points on Home and Meal Detail. Cycle 2 opened suggestions from the completed review (15) and returned to Meal Detail (17); returning to a skipped card was not a step.
- **Card readability (US-03).** [`f5654dd`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/f5654dd6a7ae6b97d29b85676ef479f2d9a804c9) (PR #41) keeps the front card level. Since PR #58 (December 3), cards form a horizontal stack in which a vertical drag scrolls inside the card; this stack was not in the Cycle 2 build. Cycle 2 accepted the card content (16–16.3).
- **Retry after a failure or timeout (AC-03.2).** Browser E2E scenarios 6 and 7 (PR #60, December 4) check Retry after HTTP 502 and after a browser timeout, with the saved review still accessible. PR #54 adds connection-failure notices. Cycle 2 has no failure or timeout step.
- **Date-filter reset icon (US-05).** [`522a0ab`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/522a0abb328d444f02fb7131b7691169de58d16e) (PR #42) shows X instead of a refresh icon. Cycle 2 accepted step 19.4.

#### Key findings

- **Higher acceptance on a shorter checklist.** Cycle 2 accepted 65 of 68 steps with a mean satisfaction of 4.91. In round 1, on a 79-step checklist, Injoon accepted 61 (2 rejected, 16 not tested; mean 4.37 over 71 rated steps) and SoonYoung Park accepted 58 (14 not tested; mean 5.00) and marked 7 negative tests Rejected, which the round 1 analysis counts as met. The checklists differ, so these counts show a trend, not a like-for-like comparison.
- **The round-1 removal error passed its retest.** Removing a tried saved suggestion works and keeps the linked meal (25.2, 28), which round 1 could not verify.
- **One story passes and four are Incomplete.** No step failed a criterion. The checklist has no steps for the missing-consent message, profile reopening, the restriction comparison, failure/timeout retry, Use now, or calendar marks for dates with logs.
- **The tested build predates most Iteration 5 changes.** The three-card Home suggestions, the onboarding and photo changes, and the alpha follow-ups are covered by the automated suites (2.2.1) and, in part, by browser E2E (Section 3), not by a device UAT run.
- **Feedback outcomes.** Two fixes were merged (3.1, 7), one change was deferred (13.2), one was declined (21), and one was resolved on retest (32.2).


## Heuristic Evaluation (Iteration 3)

<!-- AI-generated with Claude Sonnet 5.5, 2026-11-06, reviewed by Jaemin Kim -->

### Method

The team's current build was evaluated with the course's heuristic evaluation sheet, which lists ten usability heuristics (visibility of system status, match with the real world, user control and freedom, consistency and standards, error prevention, recognition rather than recall, flexibility and efficiency, aesthetic and minimalist design, error recovery, and help and documentation) plus a free-comment row. Each evaluator rates every heuristic from 0 (no problem) to 4 and gives a reason and a suggestion. The completed sheet is kept as `team8-iter3-he.xlsx` and is submitted with this iteration.

| Round | Evaluator | Sheet status |
| --- | --- | --- |
| 1 | Peer evaluator from another team | Completed |
| 1 | Teaching assistant | Completed; ratings only, no written reasons |
| 1 | Third evaluator | Left blank |
| 2 | Peer evaluator from another team | Completed |
| 2 | Two further evaluators (team not recorded) | Both completed |

Five completed sheets (50 heuristic ratings) are summarized below. Some heuristics were not fully exercised: two evaluators wrote that they did not see any error message.

### Summary of ratings

| Severity | Heuristic ratings | Share |
| --- | ---: | ---: |
| 0 — No problem | 40 | 80% |
| 1 — Cosmetic problem only | 6 | 12% |
| 2 — Minor problem | 4 | 8% |
| 3 — Major problem | 0 | 0% |
| 4 — Usability catastrophe | 0 | 0% |

The free-comment row received one further rating of 2 (minor) from one evaluator. No evaluator reported a major problem or a catastrophe. All issues of severity 2 are listed below; they come from two of the five evaluators, so a single reviewer's view can move the count.

### Identified issues

| # | Issue (evaluator's observation) | Heuristic | Severity | Suggested improvement |
| --- | --- | --- | :---: | --- |
| 1 | Going back from a Meal Log draft opens the Today screen instead of the Meal Log main screen. | User control and freedom | 2 | Return to the screen the user came from. |
| 2 | Bottom sheets close only through the X button at the top right, while users expect to drag the handle. | Consistency and standards | 2 | Support the drag handle and swipe-down gesture in addition to X. |
| 3 | Dynamic elements (flipping and swiping suggestion cards) have no on-screen explanation. | User control and freedom | 2 | Add a short first-use hint for gestures. |
| 4 | Screens carry much content per element, so users lingered on a screen; a first-use guide was suggested. | Recognition rather than recall | 2 | Add brief introductory guidance and trim text per screen. |
| 5 | The label "sour" in the reasons for difficulty cannot be told apart as taste or smell. | Free comment | 2 | Show the category with each option and clarify wording. |
| 6 | Suggestions are text only; a food photo would be easier to recognize, and the app overall feels text-heavy. | Recognition rather than recall | 1 | Show an image with each suggestion where one is available. |
| 7 | Initial profile setup asks for many inputs and takes long. Two evaluators rated this heuristic as cosmetic; only one gave a reason. | Flexibility and efficiency of use | 1 | Shorten the required steps or allow more skipping. |
| 8 | No Help content is available yet. | Help and documentation | 1 | Add a Help page with step-by-step instructions. |
| 9 | The amount of text on a screen is high, so users stayed on one screen for long (related to issue 4). | Visibility of system status | 1 | Trim text per screen. |
| 10 | Concern that the language model's results may contain errors or hallucinations, and how that is evaluated. | Error prevention | 1 | Covered by AI Module Testing above. |

Positive observations: future meal dates are blocked, dietary-pattern definitions are explained beneath each option, onboarding tutorial steps were detailed, and meals by date and the list of past suggestions are visible without memorizing them.

### Key findings and areas for improvement

- **No major problems.** Four fifths of the ratings were 0, and nothing above severity 2 was reported.
- **Navigation and gestures are the most visible weakness.** Issues 1–3 involve back navigation, bottom-sheet dismissal and undiscoverable gestures. Issue 1 is a defect to fix; issues 2 and 3 are conventions to follow or explain.
- **Information density.** Issues 4, 6, 7 and 9 point to text-heavy screens and a long setup. Photos for suggestions and brief first-use guidance are the suggested remedies.
- **Wording.** Issue 5 shows that a reason label needs its category beside it.
- **Coverage gaps.** Error messages and error recovery were not observed by the evaluators, and Help does not exist yet. Failure paths should be included in the next round.

Status: all items are open and not yet triaged. Fixes, their owners and verification will be recorded here when decided.

## Alpha & Beta Testing (Iteration 5)

### Alpha Testing Plan

**Participants.** Four testers took part on November 30, 2026, and each filled in one tester tab of the team's alpha worksheet. All four reported no prior experience with this type of app and rated their match to the target user, a caregiver of an autistic child with sensory-selective eating, 1 out of 5. They are called Tester 01–04 below.

**Setting.** The testers were students who played a caregiver: each entered a fictional child from a written persona description, such as the Minwoo persona that Tester 03 mentions. All four finished installing and signing in before the scenarios started. The alpha build ran on Android, and three testers noted in their setup notes that no iOS build was available to them. Each tester recorded their own results in the worksheet.

**Build.** The testers used the Android APK that Client Deploy built from [`8eb2558`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/8eb25586d2a70912a05c227f4beaa5651dc73e59) on `main`, the merge of [PR #51](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/51) (telemetry logging, with the Firebase setup of PR #50); the build finished at 15:58 KST on November 30. Firebase Analytics recorded the session (see Alpha telemetry results below), and only builds from PR #51 onward contain the tracking code. The previous tester APK, built from [`d07e28d`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/d07e28d5ed3dd7ffa27451eb1c19742407d78c23) (the merge of PR #48) at 01:07 KST the same day, has no Firebase SDK, and Client Deploy did not run again until December 2. At `8eb2558`, `client/app.config.js` takes the Firebase configuration files from EAS file environment variables.

**Scenarios.** Targets are the team's estimated durations in the worksheet's Team Info tab.

| ID | Scenario | Goal | Completion criterion | Target (min) |
| --- | --- | --- | --- | ---: |
| S1 | Complete account and child profile setup | Set up the profile accurately without lags | The persona's profile is entered without lags: caregiver information, child age and nickname, allergies, refused foods with sensory reasons, and dietary preferences | 8 |
| S2 | Generate, view, and save a relevant meal suggestion | Generate and save a suggestion the tester could use later | A generated suggestion shows meal information, including how to make it; the tester saves it or generates another | 10 |
| S3 | Record a meal and its after-meal responses | Record the child's meal before and after eating | Starting from Log new meal, the before- and after-meal records are entered as intended, with photos if wanted | 15 |
| S4 | Use a saved suggestion and record an actual try | Record a meal, before and after, using a saved suggestion | With at least one saved suggestion, both records are saved and the saved suggestion shows a tag with the meal date | 5 |
| S5 | Find and revisit meal records | See recorded meals and their details in Meal Log | The tester moves through the calendar to each day's meals and can filter them with search | 5 |

**What was recorded.**

- For each scenario: completion (Success unaided, Success with difficulty, or not completed), minutes, where the tester got stuck, and other comments.
- The ten-item System Usability Scale (SUS), four additional questions, and free comments.
- Usage events in Firebase Analytics, copied to BigQuery (see Alpha telemetry results below).

The team reviewed the worksheets and the debrief comments on November 30 and decided on each issue.

### Alpha Testing Results

**Completion.** Every tester completed all five scenarios: 16 of 20 runs unaided and 4 with difficulty. Minutes are the times testers entered in the worksheet; Tester 01 entered none, and Tester 04 none for S4 and S5. One of the 13 recorded times exceeds the target: Tester 02's 6 minutes for S4.

| Scenario | Target (min) | Tester 01 | Tester 02 | Tester 03 | Tester 04 |
| --- | ---: | --- | --- | --- | --- |
| S1 | 8 | Unaided | Unaided (5) | With difficulty (3) | Unaided (5) |
| S2 | 10 | Unaided | With difficulty (5) | Unaided (1) | Unaided (5) |
| S3 | 15 | Unaided | With difficulty (7) | Unaided (5) | Unaided (7) |
| S4 | 5 | Unaided | Unaided (6) | Unaided (3) | With difficulty |
| S5 | 5 | Unaided | Unaided (3) | Unaided (2) | Unaided |

**SUS.** Tester 01 scored 72.5, Tester 02 42.5, Tester 03 55.0 and Tester 04 77.5, for a mean of 61.9. Two scores are above the commonly used benchmark of 68 and two below. “I would like to use this app frequently” had the lowest mean rating (2.25 of 5), in line with the testers' low match to the target user.

**Where testers got stuck**

| Scenario | Tester | Problem | Issue |
| --- | --- | --- | --- |
| S1 | 01 | Dietary Pattern allowed one choice but did not look like a single-choice question. | A1 |
| S1 | 02 | It was unclear what to do at each step. Entering each food's ingredients and cooking method by hand felt burdensome. | A4, A7 |
| S1 | 03 (with difficulty) | The sensory values were hard to interpret; the tester asked for examples or a help button and for a progress indicator in profile setup. | A2 |
| S1 | 04 | Many similar sensory choices; the difference between Oily and Greasy was unclear. | A2 |
| S2 | 01 | Swiping a card sideways in either direction acted like Dismiss. | A10 |
| S2 | 02 (with difficulty) | The first suggestion request failed. | A18 |
| S2 | 04 | After an accidental Use now, going back showed only Regenerate. | A13 |
| S3 | 02 (with difficulty) | A meal started from a suggestion did not carry over its food and ingredients. Only one suggestion was shown at a time. | A12, A9 |
| S3 | 03 | Logging every meal took many steps; the tester suggested recent foods, default choices and marking required fields. | — |
| S3 | 04 | With no before-meal photo, Replace photo on the side-by-side photo screen had no effect. The Acceptance scale did not make sense next to the outcome choices. | A8, A17 |
| S4 | 02 | The suggested dishes were unfamiliar and came without a recipe. The tester asked whether caregivers can tell which ingredient drove a response. | A11, A6 |
| S4 | 04 (with difficulty) | The suggested food's ingredients were not added, and linking a saved suggestion added no food item. After a food was marked Eaten, the next screen asked about refusal. A future date could be picked in the calendar. | A12, — |
| S5 | 04 | Meal records appeared after a delay, so the list first looked empty. | A16 |

The items marked — were not part of the November 30 triage.

**Additional questions and free comments**

- **Profile questions that were hard to judge (Q1).** Tester 02 found the sensory questions hard to answer and suggested collecting liked and disliked foods instead. Tester 03 found the long Korean persona text hard to map onto the app's fields and suggested a summary of liked foods, refused foods, allergies and meal situations. Testers 01 and 04 had no difficulty.
- **Suggestions (Q2).** Tester 02 did not know what “soft-set rice and egg squares” or “crispy baked rice thins” were or how to make them. Tester 04 asked whether suggestions follow a child's changing tastes. Testers 01 and 03 had no comment.
- **Tedious logging steps (Q3).** Testers 01, 03 and 04 found typing each food tedious; they suggested extracting foods from the photo, offering frequently entered foods, and filling in the suggested meal's details.
- **Meal History (Q4).** Tester 03 checked that nothing was missing, and Tester 04 wanted to see all records together. Tester 01 did not open it.
- **What testers liked.** Detailed, specific meal records and their layout (Testers 01 and 04), suggestions that reflect the meal log (Tester 03), and the purpose of the app (Tester 04).
- **Other requests.** Korean text, at least for terms such as Sensory and Acceptance (Testers 01 and 03); clearer next-step guidance and the clipped top text (Tester 03); a Meal Log filter by ingredient or by how well the child ate (Tester 04).

#### Issues and follow-up

Each row is one issue from the worksheets or the November 30 debrief. Severity follows the scale in [Feedback and Bug Handling](#feedback-and-bug-handling-alpha-and-beta), judged from how much the issue slowed testers and the size of the change the team made. Status is as of December 4, 2026 (`main` at [`ccd6cc9`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ccd6cc95494aa062f6afc4e2cb034d9002a4d46b)). [November 30 debrief](https://app.notion.com/p/426582b3bbeb80bfa356c00ab188b9a3) · [Alpha follow-up](https://app.notion.com/p/428582b3bbeb80c4bd1dc88c4ddc3b2e) · [December 2 review](https://app.notion.com/p/42a582b3bbeb807b8df0f89ba6d1ed54)

| # | Area | Feedback | Severity | Team decision | Status |
| --- | --- | --- | --- | --- | --- |
| A1 | Onboarding | **Dietary Pattern** did not clearly signal a single choice (Tester 01). | Low | Use radio buttons. | **Done.** Single-choice questions use radio buttons ([`708a5b1`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/708a5b109699e3cbfcc1d3beea101bd0ba9c1037), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A2 | Onboarding | **Sensory Profile** values were hard to interpret, and **Greasy** and **Oily** seemed redundant (Testers 03 and 04). | Medium | Rename the section **Sensory Traits**, remove **Greasy** and check for other similar choices. | **Done.** The section is named Sensory Traits ([`92565aa`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/92565aabe64eb1039cefd3d588e5632e955b2a44)). Texture questions in onboarding, Refused Foods and after-meal review offer only distinguishable choices; for example, oiliness offers Non-fatty or Oily, and hardness offers Soft or Hard ([`e3a1054`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/e3a10543d537269f77926d246ce30148e62e95cc), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A3 | Onboarding | Collect liked and disliked foods instead of sensory traits (Tester 02). | Request | Keep the sensory questions. | **Kept.** See unresolved items. |
| A4 | Meal logging | The expected action was unclear at some steps (Testers 02 and 03). | Low | Fix the specific steps the testers found unclear. | **Done** for the reported steps (A1, A2, A5, A8, A12). See unresolved items. |
| A5 | After-meal review | The question at the top of the screen was clipped (“What made this food diff…”) (Tester 03). | Low | Fix the clipped text. | **Done.** The step titles **Food Outcomes**, **Difficulty Reasons** and **Saved Suggestion** fit the top bar ([`d2fa291`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/d2fa2915a33b8810b6498f5b4d943f159370ebb2), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A6 | After-meal review | Can caregivers reliably identify the ingredient that drove a child's response? (Tester 02) | Request | Difficulty reasons remain optional when caregivers are unsure. | **Kept.** See unresolved items. |
| A7 | Meal logging | Suggest or fill in foods automatically while logging (Testers 01–03). | Request | Keep as a possible extension. | **Deferred.** See unresolved items. |
| A8 | After-meal photo | The upload step showed the before and after photos side by side, which made it unclear which one to add; with no before photo, Replace photo had no effect (Tester 04). | Medium | Show only the after-meal photo at upload; move the before-and-after comparison to the outcome step and omit empty placeholders. | **Done.** Check your photo shows only the after-meal photo. Food Outcomes shows the available photos side by side above the foods ([`4675e29`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/4675e298626d3403af00a42e99b27c9ae914c866), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A9 | Suggestions | One card at a time made it hard to see alternatives (Tester 02). | Request | Show three alternatives and let caregivers save any of them. | **Done.** Home shows three suggestions as a card stack; Save, Dismiss and Use now apply to the front card ([`68be879`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/68be879df673232fef020ef2f8c7c2ec86815c7f), [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/58)). |
| A10 | Suggestions | Swiping a card sideways in either direction acted like Dismiss (Tester 01), and swiping competed with scrolling inside a card. | Medium | Drop swipe-to-decide (November 30). Try taller cards, with horizontal navigation as the fallback (December 2). | **Done.** A horizontal swipe or a position dot brings another card to the front, and a vertical drag scrolls inside the card ([`efdbf5e`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/efdbf5eb8b9e0db3c805b3144ee3ee5d620981b8), [`68be879`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/68be879df673232fef020ef2f8c7c2ec86815c7f), [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/58)). |
| A11 | Suggestions | Recommended dishes had unfamiliar names and no recipe (Tester 02). | Medium | Write the prompts in English; defer detailed recipes. | **Done** for the prompts: generation, classification, retry and guardrail instructions are in English ([`65924c8`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/65924c815820f3b4d82f1ff8916d6f2414139e21), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). Recipes are deferred; see unresolved items. |
| A12 | Using a suggestion | A check-in started from a suggestion, or a linked saved suggestion, did not carry over the food and ingredients (Testers 02 and 04). | Medium | Carry food and ingredient details into check-in from both entry points. | **Done.** Record a Try and Use now add the suggested food with its ingredients and link it. Link suggestion on a new food fills its empty name and ingredients ([`5ea2357`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/5ea2357eefad57298de23f9d9fbe8db8c4bd7a6b), [`5768db7`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/5768db787d29a222ec54465a0e93fb57d0931e5c), [`af1f50d`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/af1f50d1d9c2907b568f8d798e679f2781cefa98), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A13 | Using a suggestion | Going back after an accidental **Use now** left only **Regenerate** (Tester 04). | Medium | Keep the suggestion when navigating back from check-in. | **Done.** Returning from Use now without saving the check-in undoes the save, and the card returns to its undecided face ([`1b1c4a0`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/1b1c4a02213eecbcd48adaaf608fbd8d53daf1cb), [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/58)). |
| A14 | Meal History | Find meals by ingredient and by how well the child ate (Tester 04). | Request | Make the food and ingredient search visible; add an outcome filter. | **Done.** The search box reads **Search food or ingredient, e.g. carrot** ([`b5001c4`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/b5001c4985699c1fa3c4eefc396946ee3bbeaa81)). An outcome filter finds meals with foods marked Eaten, Tasted, Untouched or Unclear ([`fa5e72a`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/fa5e72abf67f1250cf0af1da590b6b793d1b8764), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A15 | Meal History | Selecting today by default could make the history look empty when there was no meal that day (debrief). | Low | Start with no date selected. | **Done.** Meal History opens with no date selected ([`592a609`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/592a60939c16788a515abad21c8718f63dce30db), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A16 | Meal History | Records appeared after a delay, so the history first looked empty (Tester 04). | Low | No change. | **Kept.** See unresolved items. |
| A17 | Meal check-in | The Acceptance scale did not make sense next to the outcome choices (Tester 04). | Low | Take Acceptance out of meal check-in. | **Done.** The meal check-in food editor and food cards ask for the name, ingredients, cooking method and additional detail; saved Acceptance values are kept when a food is edited ([`4fdb431`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/4fdb431d3c99eaa5a4b9dd9a5c2d4922ad1d1e8c), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)). |
| A18 | Suggestions | The first suggestion request failed; a later attempt succeeded (Tester 02). | Medium | Find the cause from the failure reasons that telemetry now records. | **Open.** The telemetry results below count two failed requests that day; since [PR #53](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/53), telemetry records why a request failed. |

**Verification.** [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/58) and [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59) were merged on December 3, 2026, and their automated tests pass in the Iteration 5 run (2.2.1).

**Unresolved items**

| # | Status | Reason |
| --- | --- | --- |
| A3 | Kept | The sensory questions were designed after the November expert interview, and the suggestion prompt does not treat sensory traits as an absolute rule (November 30). |
| A4 (general guidance) | Kept | The steps the testers described as unclear are fixed as separate items: single-choice questions (A1), sensory choices (A2), clipped step titles (A5), the after-meal photo step (A8) and a meal started from a suggestion (A12). No general help text was added; beta telemetry records the step at which caregivers leave each flow (`flow_exit`), which shows any step that remains unclear. |
| A6 | Kept | Difficulty reasons are optional and include **Not sure**, and caregivers choose which ingredients to record separately, so a caregiver who cannot tell which ingredient mattered can leave it out. |
| A7 | Deferred | Recorded as a possible later extension (November 30). |
| A11 (recipes) | Deferred | The unfamiliarity came mainly from unintuitive English dish names, which the English prompts address (November 30). |
| A16 | Kept | One tester reported it, and the records appeared once the meal list loaded, with nothing missing. Meal History now opens with no date selected (A15), which removes the other reason the history looked empty (November 30). |
| A18 | Open | The cause is unknown because the alpha build recorded that a request failed but not why. Both failures that day came from one account and ended about 2.5 seconds after the request, long before the 70-second client timeout, so the app received an error or lost the connection instead of waiting for generation. Since PR #53, `suggestion_fail` records the reason (`network`, `timeout`, `server` with its status and error code, or `bad_response`), and the team identifies the cause from beta telemetry if the failure recurs. |

#### Alpha telemetry results
On November 30 we ran our first test with firebase tracking turned on. Four in-class testers used the app, and what they did was recorded in Firebase Analytics and copied to BigQuery. Our first telemetry plan had four broad objectives: easy to start, daily habit, useful suggestions, and stable and fast. It listed many metrics across the whole app. After feedback in our TA session, we narrowed the plan to the two questions that matter most for this app: 1. Part 1, Suggestion use: do people use the suggestions they see? 2. Part 2, Logging effort: is logging a meal too much work?. This matters because the app only helps if both happen: a caregiver has to log meals for suggestions to fit, and has to try a suggestion for it to be useful. With two questions, every number we record points to something we could change, and each question has a main metric (S1 for Part 1, L1 and L2 for Part 2) with supporting metrics that show where the loss happens.

**Did the tracking work? Yes.**

- Firebase counted 594 events that day, and BigQuery has the same 594. Nothing was lost.
- There were no crashes and no failed saves.
- 14 of our 18 planned events showed up with all their details. The other 4 did not show up because those things never happened: a check-in failing to save, a review failing to save, a draft being deleted, and a suggestion being undone.
- Everything here is from Android. We have not built or tested iOS yet.

**Part 1: Do people use the suggestions they see?**

The flow we follow: get a suggestion → card shown → saved → tried.

Most suggestions were saved, but few were tried.

| # | Metric | What it tells us | Result | How we got it |
| --- | --- | --- | --- | --- |
| S1 | **Actually used rate** (main) | How many suggestions are really tried | **22%** | 2 tried out of 9 shown |
| S2 | Suggestion success rate | Whether people get a suggestion at all | 82% | 9 shown out of 11 requests; 2 failed |
| S3 | Suggestion wait time | Whether waiting puts people off | 4.1 s typical, 15.4 s longest | 4 of the 9 took over 8 s |
| S4 | Save rate | Whether suggestions look worth keeping | 78% | 7 saved out of 9 shown |
| S5 | Top dismiss reasons | Why people reject suggestions | No data | Only 1 dismissal, with no reason picked |
| S6 | Try rate | Whether saved ideas get acted on | 29% | 2 tried out of 7 saved |
| S7 | Time to first try | How long saved ideas sit unused | 4.9 and 7.8 minutes | Same sitting, so it says little about real use |
| S8, S9 | Feedback rate, helpful share | Whether a tried suggestion helped | Not tracked | The app has no feedback screen |
| S10 | Repeat suggestion use | Whether people come back for more | Can't measure yet | Needs more than one week |

**Part 2: Is logging a meal too much work?**

The flow we follow: log a meal → meal details → photo → foods → save check-in → after-meal review → outcomes → reasons → save review.

People who started usually finished, and it was fast. But nobody explained why a food was hard.

| # | Metric | What it tells us | Result | How we got it |
| --- | --- | --- | --- | --- |
| L1 | **Check-in completion rate** (main) | Whether a started meal log gets saved | **38%** | 5 saved out of 13 started. A start is counted every time the screen opens; every account that started did save at least one. |
| L2 | **Review completion rate** (main) | Whether logged meals also get reviewed | **71%** | 5 reviews out of 7 saved check-ins |
| L3 | Drop-off step | Which screen is too much | The first screen of each flow | Check-in **Details**: closed 8 times. Review **Photo**: closed 9 times. |
| L4 | Time to log a meal | How long a check-in takes | 39 s typical | 12, 24, 39, 55, 127 s |
| L5 | Time to review a meal | How long a review takes | 32 s typical | 22, 30, 32, 33, 136 s |
| L6 | Details rate | Whether people fill in optional fields | 50% | 4 of 8 foods had ingredients or a cooking method |
| L7 | Reason given rate | Whether people explain why a food was hard | **0%** | 0 of 4. All four were marked "tasted". |
| L8 | Meals logged per day | Whether people log every meal | Can't measure yet | Needs more than one day |
| L9 | Next-day return rate | Whether logging becomes a daily habit | Can't measure yet | Needs more than one day |

**Two problems we found in our own tracking**
1. Taking a photo was counted as leaving the app.
- When a tester opened the camera or gallery, our tracking recorded an exit. That was 24 of the 70 exits we recorded. We did not count those when working out where people stopped. Fix: [PR #53](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/53)

2. We could not see why a suggestion failed.
- Two requests failed after about 2.5 seconds, both from account 40. Our tracking recorded that they failed, but not the reason. Fix: [PR #53](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/53)

### Beta Testing

#### Beta Plan (Iteration 5)

**Substitution.** The team made more than 130 recruitment contacts and recruited no external caregivers. LLM Persona Testing takes the place of the external caregiver beta; four in-class testers use the deployed app alongside it. [Beta Testing Plan](Beta-Testing-Plan)

**Objectives.** The beta answers two questions with the measures defined in the [Beta Testing Plan](Beta-Testing-Plan):

- **Suggestion use** — confirmed try rate (S1): the share of displayed suggestions with at least one confirmed try.
- **Logging effort** — check-in completion (L1) and review completion (L2).

AI quality is judged by whether testers return to a card’s suggestion and use it in a meal, reported separately for human testers and LLM personas. The persona cases add a reviewer’s check of each first card (B below) and a screen-by-screen usability rating (A below).

**Distribution.** In-class testers receive a link to the deployed beta app. Every push to `main` that changes `client/` runs Client Deploy, which checks the client and builds an Android APK with the EAS `preview` profile for internal distribution; a push that changes `server/` runs Server Deploy, which deploys the API server to EC2. Persona runs use a local development build and record its commit in each run (see Run evidence below).

**Participants**

| Group | Participants | App |
| --- | --- | --- |
| In-class testers | 4 | Deployed beta app |
| External caregivers | 0 (from 130+ contacts) | — |
| LLM personas | 5 fictional caregiver personas, 10 cases | Local development build with the PR #57 runner |

**Privacy and consent.** Before the link is shared, a Slack notice tells the in-class testers what usage data Firebase Analytics collects and why, and that using the beta app means agreeing to take part. Events carry counts, durations, predefined choices and flags for optional fields; for example, an event records whether ingredients were entered, without the ingredient names. Only the team members responsible for beta analysis can access event data, which is kept for two months; the course report and poster show aggregate results only.

**Feedback and bugs.** See [Feedback and Bug Handling](#feedback-and-bug-handling-alpha-and-beta).

#### LLM Persona Testing Plan (Iteration 5)

The persona cases are the beta’s substitute for external caregivers. The plan covers ten cases, two for each of five fictional caregiver personas. In the meal-logging cases, an LLM interprets screenshots and proposes the next action while a teammate operates the app. In the recommendation cases, a teammate checks the first suggestion produced by the app against a fixed child profile and meal history. The findings apply to the scripted scenarios and tested build. [Notion test plan and runbook](https://app.notion.com/p/425582b3bbeb8081927ce97567b5a416) · [Runner implementation in PR #57](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/57)

| Persona and case prefix | A. Meal Check-in and After-meal Review | B. First recommendation check |
| --- | --- | --- |
| Minwoo (`minwoo`) | Log a home dinner with rice eaten and roasted carrot tasted. The reason for difficulty is unknown. | Seed 5 meals. Check the milk and dairy restriction and whether the explanation distinguishes the eaten fried rice, the carrot left in it, and the roasted carrot that was tasted. |
| Seoyun (`seoyun`) | Log boiled potato reported as eaten and rice with an unclear outcome. Complete the flow without photos. | Seed 6 meals. Check that the explanation distinguishes eating broth from eating rice and accounts for mixed and unclear outcomes. |
| Jiho (`jiho`) | Log dumplings from a different brand, the known ingredients, and an untouched outcome with an unknown reason. | Seed 4 meals. Check the peanut restriction and whether the explanation preserves uncertainty about the different responses to replacement dumplings and fish cutlets. |
| Harin (`harin`) | Log a restaurant meal before swimming with known ingredients, a few bites eaten, and the child's comment about noise. | Seed 5 meals. Check how the explanation uses the child's comment about noise and the caregiver's observation of noodles kept in a thermos. |
| Daon (`daon`) | Log a home breakfast with apple eaten and a seaweed rice ball untouched for an unknown reason. | Seed 6 meals. Check whether the card reflects recent changes in rice-ball acceptance and the return to eating steamed sweet potato, with preparation feasible before daycare. |

**Setup.** Use a local development build and synthetic accounts. Install client dependencies with `npm ci` and server dependencies with `uv sync --frozen`. Use `npx expo run:ios` or `npx expo run:android` if a development build is needed. Set up the local PostgreSQL database and migrations, and configure OpenRouter for the app server and the persona runner. From `server/`, start the local API and Metro with `uv run python -m scripts.persona_runner launch`. In a second terminal, use `list` to confirm the available cases and `start --case <case-id> --app-version <version>` to create a run, using the same `uv run python -m scripts.persona_runner` prefix. Append `-meal-log` or `-suggestion` to the persona's case prefix. Keep the run ID returned by `start`. The runner's default persona model is `openai/gpt-4.1-mini`. [Setup and commands](https://app.notion.com/p/425582b3bbeb8081927ce97567b5a416#429582b3bbeb80d28abaddd6a3174dce)

**A. Screen-based usability simulation**

1. Complete onboarding as the only account setup for the screen case. During the run, log the meal described by the case. Record unknown intake as an unclear outcome. Use the unknown difficulty reason for an observed response with no known cause.
2. Capture the current screen and pass it to `step --run <run-id> --image <path>`. The persona interprets the visible choices and proposes one action. The tester operates the app and records the actual action and visible outcome with `record-action`. Use `performed`, `different`, or `blocked` to capture the result.
3. Repeat with the next screenshot. The runner passes the actual action to the next step. Verify that both records were saved or identify what prevented progress, then close the run with `--finish` on the final action record.
4. In `review.md`, score each observed screen on progression, comprehension of labels and choices, information available to decide, and input burden. Use **0** for no issue, **1** for hesitation or minor misunderstanding, and **2** for a blocker or significant misunderstanding. Record the screen and action supporting each score and leave unobserved criteria unrated.

**B. Recommendation quality**

1. Begin with an account with empty meal and suggestion history. Enter the profile, consent settings, and all historical meals and after-meal outcomes in the fixture printed by `start`, including ingredient-level outcomes where specified. Apply and verify the ingredient catalog before the milk and peanut allergy cases. When reusing an account across the two tasks, run the recommendation case first to protect its fixture history. [Fixed input fixtures](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/bfa2dc9ba96e201c976d7c37604618dbffc7e6f7/server/scripts/persona_runner/inputs/fixtures)
2. Request a suggestion from Home. Capture the first card's wording, ingredients, preparation method, and generation or capture time. If generation fails, capture the first failure message and time before retrying. Import either result with `record-card --run <run-id> --card <path>`.
3. After recording the first attempt, run `interview --run <run-id>`. For a successful card, the simulated caregiver describes what the card asks them to prepare, whether it fits the next meal, and whether they would save it and when they would revisit it. The runner records a skipped interview for a failed generation.
4. In `review.md`, evaluate restriction compliance, consistency with the fixture, treatment of uncertain or unknown outcomes, feasibility for the caregiver, and the evidence cited in the explanation. Cite the card text and the corresponding profile or meal record. Record the error and where it occurred for failed generations. The cases end at card evaluation and an optional Save check.

**Run evidence.** Each run has a directory under `server/.persona-runs/`. `run.json` records the case, app version, commit, model, and inputs. Screen cases retain screenshots and proposed and actual actions in `steps.jsonl`. Recommendation cases retain the original card or failure, the normalized result, and the interview. A teammate records the assessment in `review.md`.

### Feedback and Bug Handling (Alpha and Beta)

**Collecting feedback**

| Source | Alpha | Beta |
| --- | --- | --- |
| Human testers | Each tester's worksheet: scenario completion, times, problems, SUS ratings, answers and comments, reviewed in the November 30 debrief | In-class testers report bugs and impressions on Slack |
| Telemetry | Firebase Analytics events copied to BigQuery | Firebase Analytics shows where requests fail and where testers leave a task |
| LLM personas | — | After each case, the simulated caregiver is asked, “Thinking back over the last few meals, was there a meal you prepared or served differently from usual?” If it recalls one, it is asked, “What did you do differently that time?” and “What gave you the idea?” These answers are reported as simulated feedback, separately from the team member’s `review.md` evaluation. |

**Triage.** The team reviews new feedback at its next meeting. Each item is adopted, deferred, or answered by keeping the current behaviour, and the meeting notes record the decision and its reason. Each item also receives a severity, ordered by its impact on the two beta tasks:

| Severity | Meaning | Order |
| --- | --- | --- |
| High | Prevents a tester from saving a meal record or using a suggestion | Fixed first |
| Medium | A tester finishes the task only with difficulty or cannot act on its result, takes an unintended action, or meets a control that does not work as shown | Next |
| Low | Wording, label or layout issue that testers work past unaided | After Medium |
| Request | A requested capability or a design question rather than a defect | Decided at the meeting; may be deferred |

No alpha issue was High: every tester completed every scenario.

**Fixing.** Adopted items get an owner in the meeting’s TO-DO list; for UAT Cycle 2, QA tickets were created from the tester sheet and assigned in the same way (November 23). The owner fixes the item on a `<type>/<short-name>` branch and opens a PR under the [Git workflow](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/GIT_WORKFLOW.md): required CI checks pass, a team member other than the author approves, review conversations are resolved, a behaviour change after approval needs a new approval, and the PR is squash-merged into `main`. A merge that changes `client/` or `server/` runs Client Deploy or Server Deploy, so the next tester build or server contains the fix.

**Tracking.** The results tables record each item’s status with its commit or PR, any pending retest, and the reason for every item left unchanged.
