# AI Collaboration Report – Iteration 3
**Team 8 (AZT) · Project: NurtureBites** · Full prompts: [Iteration 3 – Prompt Log](Iteration-3---Prompt-Log)

## 1. Where AI Was Used

Seoyeon used Codex (gpt-6.1-sol in 41 sessions; gpt-6-luna in CX-38/CX-42) for onboarding, ingredient input, native controls, Meal History, the recommendation animation, Dietary Pattern, Korean copy, after-meal review, shared components, CI, and migrations. ChatGPT (model unverified) supported PR and specification reviews, UX prompts, presentation scripts, troubleshooting, and hypothetical recommendation examples. Evidence: I3-SY-.

Doyeon used Figma AI (model unknown) to prototype and compare UI options for “Safe Food” and “Reasons for Difficulties,” ChatGPT (GPT-6 Luna) to draft recruitment emails and TikTok messages, and Grok 4.6 (high) to review code.

Jaemin used Claude Code (Claude Sonnet 5.5) for the DB schema overhaul (PR #25, `1db01de`): planning documents, ORM and Alembic changes, and adapting the auth, ingredient, onboarding, meal, and suggestion features and the client to the new schema. The schema decisions were Jaemin’s, and Jaemin applied the migrations and ran CI; the ingredient dataset was not AI-generated. Evidence: I3-JM-01–12.

Haechan used Codex (GPT-6 Astra; GPT-6.1 Sol for the November 4 coverage summary) for PR review, integration tests and fixtures, coverage reports and testing guides, ingredient-data preparation, schema-merge analysis, APK builds, mobile bug fixes, demo planning, release research, and ERD preparation. Evidence: I3-HC-01–24.

## 2. Prompt History

The full inputs are in the [Prompt Log](Iteration-3---Prompt-Log): 130 exported Codex inputs and 28 project-chat turns (Seoyeon), I3-HC-00–24 (Haechan), DY-01–03 (Doyeon), and 115 inputs in I3-JM-01–12 (Jaemin). Representative prompts:

- Seoyeon (CH-06): “good - now, based on the notion block '4. Dietary Pattern', write an implementation prompt to feed to codex”
- Haechan (I3-HC-07): “차라리 예시를 하나 잘 만들어서 그거대로 하도록 하자.”
- Doyeon (DY-01): “Run AI code review locally and run one round of code review by GPT then rate out of 10 … Focus on the goal of the PR and shipping the feature with no bugs.”
- Jaemin (I3-JM-01): “우선 모든 계획부터 세우고 진행하는 걸로 할까?”

## 3. What AI Did Well

Seoyeon: ChatGPT’s review of [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/19) found outdated suggestion hooks and API routes, an async assertion missing `waitFor`, and an onboarding fixture violating `family_foods`/consent rules; `190d1e4` corrected all three (CH-02). Codex reproduced the email-refilling bug in `OnboardingProvider.tsx` with five failing tests (CX-07). Time saved was not measured.

Haechan: Codex separated a wrong “1900” month label from a correct day count by reproducing it in iOS Hermes; the fix `8d44ad6` was checked across 1,524 months and four time zones (I3-HC-13). It traced a failed signup after logout to stale profile-edit state; `3509fbe` added six scenarios (I3-HC-21). It exported 1,613 ingredients and 18,711 confirmed restriction judgments (I3-HC-10). Test counts are historical assistant reports.

Doyeon: Grok 4.6 reviewed 27 commits and first named the three main concerns, which made the manual review more systematic (DY-01).

Jaemin: Claude Code found that `Meal.id` already auto-incremented and listed the six foreign-key columns a type change would touch, avoiding a needless migration (I3-JM-02). Its plan documents (`docs/db-overhaul.md`) fixed the schema first so teammates could adapt their code (PR #25, I3-JM-01).

## 4. Hallucinations / Errors

Seoyeon: ChatGPT kept a food-inclusion question when dietary-pattern selection was wanted, and its nine-option answer contradicted the later seven-option prompt (CH-06/CX-31). Codex called the recommendation-card blur fixed, yet the issue was reported twice more (CX-26). These were interpretation and scope failures, not confirmed factual hallucinations.

Haechan: The first APK “fix” built from a temporary English path instead of repairing the Korean-path command; Haechan rejected it, and `68b4058` corrected the paths (I3-HC-12). The coverage explanation oversimplified c8 Statements and missed stale text in `coverage.md` (I3-HC-06).

Doyeon: The Figma suggestions were no more creative than the original, and the first email drafts had the wrong tone, so about five emails were rewritten with examples (DY-02, DY-03).

Jaemin: The AI-written migration `20261030_1500_ingredient_restrictions.py` failed on a real PostgreSQL (“column id … already has a default value”) because the SQLite tests never run migrations; fixed in `55f1185` (I3-JM-09). The AI reported 283 server and 264 client tests passing, but `tests/run_client_integration.py` still used the renamed `name` column and CI failed; fixed in `4e34abf` (I3-JM-12). An architecture rule wrongly said ORM column types validate values; `8f2db8b` corrected it (I3-JM-08).

## 5. Prompt Revisions

Seoyeon: Before: “good - now, based on the notion block '4. Dietary Pattern', write an implementation prompt to feed to codex”. After: “edit the prompt to focus on client-based implementation changes with minimal api/server/db schema changes”. The task narrowed to existing flows and a small optional persistence change (CH-06; CX-31).

Haechan: Before (summary): write a highly specific guide covering test layers, inputs, mocks, and fixtures. After: “차라리 예시를 하나 잘 만들어서 그거대로 하도록 하자.” One concrete example replaced expanding prose; 47 example cases passed (I3-HC-07).

Doyeon: The first Figma prompt produced unwanted dimensions; the revision specified a standard iPhone format and connected panels (DY-03). Email prompts added that the senders are students respectfully asking professors (DY-02).

Jaemin: Before: “DB 스키마 개편을 진행할 거야. 일단 User부터. …” After: “우선 모든 계획부터 세우고 진행하는 걸로 할까?” Planning every table first produced `docs/db-overhaul.md` (I3-JM-01). Before: “reason은 cause로 바꿀까? …” After: “근데 저건 LLM이 문장 형태로 제시해야 해서 causes로 하고 TEXT로 두는 게 좋을 듯”; saying how the value is produced fixed both the name and the column type (I3-JM-07).

## 6. Manual Fixes and Team Takeaway

Seoyeon: The records show review decisions and scope corrections, not a hand-written repair; code-history markers remain in `MealFoodEditorDialog.tsx` and `OnboardingProvider.tsx` (CX-04/CX-14).

Haechan: Haechan rejected moving navigation inside the sheet and required the middle slider labels to stay aligned (`90d19b4`, `ff24b28`), and reported that the Android sheet still failed under a finger despite injected taps, which led to `e9e475e` (I3-HC-14, I3-HC-20).

Doyeon: Doyeon reviewed the 27 commits manually, rewrote the recruitment messages, and combined Figma suggestions with their own ideas (DY-01–03).

Jaemin: No hand edit of AI-written code is recorded. Jaemin overruled AI designs by instruction (the case of enum values, the PRD as source of truth), applied the migration to a real PostgreSQL, and read the CI failure (I3-JM-02, I3-JM-05, I3-JM-09, I3-JM-12).

**Team takeaway:** Give the AI the scope, current contracts, tone, and standing rules up front, and treat its “done” as unverified until it is checked where it matters: a real database, every CI script, a physical device, or the running screen.
