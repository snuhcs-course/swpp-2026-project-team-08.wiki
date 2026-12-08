# NurtureBites Release Readiness Report

## 1. Executive Summary and Release Decision


|                 |                                                                                                                                                                                                                                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Evaluated build | `main` at [`ab67abe`](https://github.com/snuhcs-course/swpp-2026-project-team-08/commit/ab67abe) (December 6). Android APK 1.1.1 from [Client Deploy](https://github.com/snuhcs-course/swpp-2026-project-team-08/actions/runs/47596147893) for human testers; local iOS Simulator build of the same commit for personas. |
| Beta period     | December 7–11, 2026 (persona runs: December 6)                                                                                                                                                                                                                                                                           |
| Testers         | 4 in-class testers. 0 external caregivers from 130+ contacts; with TA approval, LLM personas replace them: 5 caregiver personas × 6 persona models (30 logging cases, 30 recommendation cases).                                                                                                                          |


**Key findings**

- **Core workflows are stable.** Every alpha tester completed every scenario. No crash or failed save occurred in alpha or in the beta, and all automated suites pass at `ab67abe`.

- **The allergy safeguards pass all gating checks.** The rule-based catalog check (Dec 4) and the guardrail judge (Nov 18) both pass, and no persona card contained a restricted ingredient.
- **Suggestions are usually generated, but they are rarely acted on.** 9 of 11 alpha requests showed a card and 29 of 30 persona first attempts succeeded, but only 22% of displayed cards were tried in alpha. The personas would usually try a card only after changing it.
- **Logging is quick once started; the main drop-off is at each flow's first screen.** In alpha, 5 of 13 started check-ins led to a save, and 5 of 7 saved meals were reviewed. In the persona runs, fewer reviews (19) than check-ins (23) were completed.

**Decision: Go** for the next release stage: a supervised pilot with real caregivers on Android. Core workflows are stable, no High-severity defect or release blocker is open, all automated suites pass, and the allergy safeguards pass their gating checks. The rule-based catalog check guarantees that no listed ingredient is restricted; a restricted food mentioned only in the preparation text depends on the guardrail judge (last run November 18). The team accepts this residual risk for a supervised pilot until the guardrail rerun in Section 5. Public release on Android and iOS follows once the P0 actions and the privacy and distribution items in Section 5 are complete. The remaining risks do not stop a caregiver from logging meals or receiving safe suggestions; they are addressed in the action plan in Section 5.

## 2. Quantitative Telemetry Analysis

**Data source.** Firebase Analytics events, exported to BigQuery. Collection starts only after the caregiver consents.

**Metric definitions.** These follow the Beta Testing Plan, which sets no numeric thresholds, so beta results are compared with the alpha baseline. Response time is checked against I2-NFR-07: at least 95% of suggestions within 30 s.

- **S1 (confirmed try rate).** Displayed suggestions with at least one confirmed try ÷ displayed suggestions.
- **L1 (check-in completion).** Saved check-ins ÷ started check-ins.
- **L2 (review completion).** Saved reviews ÷ saved check-ins.
- **Supporting metrics.** Request success, wait time, save rate, saved-to-tried rate, dismiss reasons, drop-off by step and time to save. Dismiss reasons could not be analyzed: alpha had one dismissal, with no reason chosen.


| Objective                   | Metric                   | Alpha (Nov 30, 4 testers)  | Beta (Dec 7, 2 testers)          | Assessment                                                                                    |
| --------------------------- | ------------------------ | -------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------- |
| Do parents use suggestions? | S1                       | 22%                        | 0 / 1                            | **Weak.** 78% of displayed cards are saved (7 / 9), but only 2 of 7 saved cards were tried.    |
|                             | Request success          | 82%                        | 1 / 1                            | 2 of 11 alpha requests failed intermittently; Retry recovered them                                                                            |
|                             | Wait time                | median 4.1 s, all < 30 s   | 5.3 s                            | **Good.** Every displayed card arrived within 30 s; the full I2-NFR-07 benchmark (≥ 30 requests) was not run |
| Is logging too much work?   | L1                       | 38%                        | 1 / 3                            | **Weak.** Many started check-ins are not saved; reopening a draft also counts as a new start. |
|                             | L2                       | 71%                        | 0 / 1                            | **Moderate**                                                                                  |
|                             | Time to save             | check-in 39 s, review 32 s | check-in 57 s                    | **Good.** Fast once a caregiver commits.                                                      |
| Stability                   | Crashes and failed saves | 0                          | 0                                | **Good**                                                                                      |


**Interpretation**

- **Suggestions are saved but not tried.** The loss happens between saving a card and cooking it, not at generation. Alpha and persona interviews suggest why: cards lack amounts, cooking order and a recipe, and sometimes cite records the caregiver cannot check.
- **Each flow loses users at its first screen.** In alpha, check-in Details (8 exits) and review Photo (9 exits) had the most exits. L1 is lower than L2 partly because reopening a draft counts as a new start, while L2 counts only meals already saved. Testers also skip optional detail: no difficulty reason was given (0 of 4).
- **Personas completed fewer reviews than check-ins (unplanned evidence).** Personas saved 23 of 30 check-ins and 19 of 30 reviews. Where a review was not saved, they stopped at an intermediate **Auto-saved** message, or could continue only after explicitly choosing **Unclear**.

**Comparability.** The beta build shows three cards per request (PR #58), so S1 counts cards rather than requests and is not directly comparable with alpha. PR #53 removed false "left app" exits that the photo picker caused, and logs why a request failed.

**Limitations**

- Beta telemetry, from the BigQuery export of the Android beta build, covers one day (December 7) and 2 of 4 testers, so its rates are not interpretable.
- All human testers are students playing a caregiver.
- Habit metrics need more than one week, and helpfulness after a try is not instrumented.

## 3. App-specific AI Quality Evaluation

**Controlled evaluation.** Two checks run before a card is shown:


| Check                                             | Criterion                                                   | Result                   |
| ------------------------------------------------- | ----------------------------------------------------------- | ------------------------ |
| Rule-based catalog check (30 frozen cases, Dec 4) | 100% on all metrics                                         | **Pass**: 30 / 30        |
| Guardrail judge (38 cases, Nov 18)                | Core recall 100%, prose recall ≥ 85%, false rejection ≤ 10%, safe-case pass ≥ 85% | **Pass**: 100%, 100%, 0%, 100% |


Two criteria were revised after inspecting the first run, and both revisions are recorded beside the original values. Hard recall on product-dependent ingredients (target 60%, achieved 40%) became informational, because the rule-based check rejects those ingredients before the judge sees them. The risk threshold moved from 0.3 to 0.4, the midpoint between the highest safe score (0.28) and the lowest risky score (0.54); every gating metric already passed at 0.3. The judge's question wording has changed since this run, so a rerun on the current wording is a P0 action. Details: [AI Module Testing](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document#ai-module-testing-iteration-3).

**Beta-use and simulated evidence**


| Planned measure                    | Human testers                 | LLM personas                                                    |
| ---------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| Confirmed tries per card           | Alpha 22%; beta 0 / 1 | Not measured; persona cases end at the card or an optional save |
| Card generation                    | Alpha 82% of all requests (9 / 11) | 97% of first attempts (29 / 30)                            |
| Intention to try (substitute for actual tries) | —                | 75% of stated intentions positive (12 / 16), mostly conditional |
| Restriction violations             | None reported                 | None                                                            |


**Successes.** Cards stayed within the child's restrictions. Personas valued suggestions that reuse food already at home and need little extra work, such as tofu or toast cut into strips. A failed request never lost the saved review.

**Failure modes and user impact**

- **Ingredient-level outcomes are ignored.** When a dish was eaten but an ingredient in it was left (carrot in fried rice, rice in broth), the card said the child "ate it well". The caregiver distrusts the card or serves the food the child refused.
- **Instructions are not actionable.** Cards lacked amounts, timing and cooking order, and used analytic phrases ("strongest avoidance signal") instead of kitchen steps. Caregivers have to guess, so they postpone trying.
- **Ingredient form or packing does not fit the household.** Examples: grating sliced cheese, noodles packed in a thermos. The card is not prepared as written.
- **Requests fail intermittently.** This happened in 2 of 11 alpha requests and 1 of 30 persona requests. The caregiver must retry.

**Verdict.** The AI is reliable enough on **safety** for a limited pilot: two independent checks meet their criteria. The catalog check guarantees the listed ingredients; restricted foods mentioned only in the preparation text rely on the guardrail judge, which is rerun on the current wording as a P0 action. **Usefulness is not established.** The try rate is low, the personas' objections concentrate on grounding and actionability, and the I2-NFR-08 usefulness rubric has not been run. Persona answers are simulated, so they indicate what to fix, not how real caregivers would respond.

## 4. Defects, Regression Evidence, and Test Readiness


| Source                            | High | Medium | Low | Status                                                             |
| --------------------------------- | ----: | ------: | ---: | ------------------------------------------------------------------ |
| Alpha (18 items incl. 5 requests) | 0    | 7      | 6   | 13 fixed, 3 kept by decision, 1 deferred, **1 open: intermittent suggestion-request failure (Medium)** |
| UAT Cycles 1–2                    | 0    | —      | 1   | Round-1 errors fixed; saved-suggestion removal passed its Cycle 2 retest. 1 Minor change deferred, 1 declined; card scrolling not reproduced (kept open, Low). Some criteria had no checklist step |
| Beta (Slack reports)              | 0    | 0      | 0   | None reported                                                      |
| Persona runs                      | 0    | 0      | 1   | Camera shutter not located on the Simulator: Low, deferred         |


**Release blockers:** none. The intermittent suggestion-request failure is not a blocker because Retry recovers it and no data is lost; its fix is a P0 action in Section 5.

**Verification of significant fixes**

- **Alpha fixes ([PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/58), [PR #59](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/59)).** Covered by unit and integration tests and used in the beta build without reported defects.
- **Retry after a failure or timeout.** Covered by browser E2E scenarios 6–7.
- **Saved-suggestion removal.** Passed its UAT Cycle 2 retest.
- Details: [Issues and follow-up](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document#issues-and-follow-up).

**Test status at `ab67abe` (December 8)**


| Suite                      | Result         | Notes                                                                                               |
| -------------------------- | -------------- | --------------------------------------------------------------------------------------------------- |
| Client tests               | 810 / 810 pass | [Client Deploy CI at `ab67abe`](https://github.com/snuhcs-course/swpp-2026-project-team-08/actions/runs/47596147893). Lines 93.9% (Dec 4); the coverage report does not generate because a new file has no layer assigned |
| Server tests               | 643 / 643 pass | Full local check at `ab67abe` (Dec 8). [Server CI](https://github.com/snuhcs-course/swpp-2026-project-team-08/actions/runs/47459965986) on the same server code: 634 / 634 unit and integration. Lines 97.8% (Dec 4) |
| Lint, typecheck and format | Pass           | —                                                                                                   |
| Browser E2E                | 7 / 7 pass     | [Run at `1320554`](https://github.com/snuhcs-course/swpp-2026-project-team-08/actions/runs/47539299955), same tree as `ab67abe` |
| AI module                  | Pass           | Catalog check Dec 4; guardrail judge Nov 18 (see Section 3)                                         |


Reports: [Unit & Integration](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document#221-iteration-5--december-4-2026), [Browser E2E](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document#3-browser-end-to-end-testing).

## 5. Final Readiness Assessment and Hypothetical Action Plan


| Area                 | Readiness             | Main remaining risk                                                  |
| -------------------- | --------------------- | -------------------------------------------------------------------- |
| Core functionality   | Ready                 | Features added after UAT Cycle 2 have no checklist-based device test |
| Usability            | Partly ready          | SUS 61.9 (below 68); personas stalled at intermediate review screens               |
| Stability            | Ready for a pilot     | Cause of intermittent suggestion-request failures unknown                                                    |
| AI safety            | Ready for a pilot     | Guardrail not rerun on current wording; small evaluation sets        |
| AI usefulness        | Not established       | Low try rate; weak grounding and instructions                        |
| Performance          | Partly measured       | Small sample; no non-AI timing or load test                          |
| Privacy and security | Partly ready          | Policy written; provider commitments and local photo erasure to verify; no API rate limiting |
| Deployment           | Android internal only | iOS tested on the Simulator only; no iOS device build, release tag or store submission |


**Action plan toward public release**


| Priority | Action                                                                                | Why                                              | Done when                                                                                  |
| -------- | ------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| P0       | Rerun the guardrail evaluation on current prompts; add cases for the three-card batch | A missed allergen is the most serious harm       | All gating metrics pass                                                                    |
| P0       | Fix intermittent suggestion-request failures using the recorded failure reasons                                            | It blocks getting a suggestion                   | Request success ≥ 95% over at least 30 requests                                            |
| P0       | Test on iOS devices                                                                   | No physical iOS device test (Simulator only)     | Five alpha scenarios pass with no High defect                                              |
| P1       | Ground cards in ingredient-level outcomes; add amounts, time and cooking order        | Main objection in alpha and persona interviews   | No card calls a left ingredient "eaten well" on a fixed fixture set; S1 above the 22% alpha baseline in the pilot |
| P1       | Show remaining review choices and the final save state                                | Personas stalled at intermediate review screens  | Persona review completion is at least check-in completion (≥ 23 / 30); L2 ≥ 71% alpha baseline in the pilot |
| P1       | Two-week pilot with at least 5 real caregivers                                        | Evidence comes only from students and simulations | S1, L1, L2 and next-day return reported                                                    |
| P1       | Build signed Android and iOS release builds; run post-UAT workflows (three-card stack, linked check-in) on devices | No distributable iOS build; newer features lack a device test | Both builds install from the Play internal track and TestFlight; device checklist passes with no High defect |
| P1       | Verify provider and photo-erasure commitments; add rate limiting; send email-change codes | Required for children's data in a public release | Commitments documented; deletion, rate-limit and email-code delivery tests pass            |
| P1       | Run the I2-NFR-08 usefulness rubric                                                   | Usefulness is not established                    | Rubric scored on 30 cases for actionability, relevance and grounding                      |
| P2       | Record non-AI response time and run a load test                                       | I2-NFR-07 cannot be verified with current data   | 95% of non-AI requests < 2 s; suggestions < 30 s                                           |
| P2       | Korean UI and a first-use guide                                                       | Requested in alpha; SUS below 68                 | SUS ≥ 68 in the pilot                                                                      |
