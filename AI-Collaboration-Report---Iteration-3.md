# AI Collaboration Report – Iteration 3
**Team 8 (AZT) · Project: NurtureBites** · Full prompts: [Iteration 3 – Prompt Log](Iteration-3---Prompt-Log)

## 1. Where AI Was Used

Seoyeon used Codex (gpt-6.1-sol; gpt-6-luna in CX-38/CX-42) for onboarding, ingredient input, Meal History, the recommendation animation, Dietary Pattern, after-meal review, CI, and migrations, and ChatGPT (model unverified) for PR and specification reviews, UX prompts, and presentation scripts (I3-SY-).

Doyeon used Figma AI (model unknown) for UI options, ChatGPT (GPT-6 Luna) for recruitment messages, and Grok 4.6 (high) for code review (DY-01–03).

Jaemin used Claude Code (Claude Sonnet 5.5) for the DB schema overhaul (PR #25, `1db01de`): plans, ORM and Alembic changes, and adapting the features and client. The schema decisions, migration runs, and CI were Jaemin’s; the ingredient dataset was not AI-generated (I3-JM-01–12).

Haechan used Codex (GPT-6 Astra; GPT-6.1 Sol for the November 4 coverage summary) for PR review, integration tests, coverage and testing guides, ingredient-data preparation, APK builds, mobile bug fixes, and ERD preparation (I3-HC-01–24).

## 2. Prompt History

Full inputs are in the Prompt Log (Seoyeon: 130 Codex inputs and 28 chat turns; Haechan: I3-HC-00–24; Doyeon: DY-01–03; Jaemin: 115 inputs, I3-JM-01–12). Examples:

- Seoyeon (CH-06): “good - now, based on the notion block '4. Dietary Pattern', write an implementation prompt to feed to codex”
- Haechan (I3-HC-07): “차라리 예시를 하나 잘 만들어서 그거대로 하도록 하자.”
- Doyeon (DY-01): “Run AI code review locally and run one round of code review by GPT then rate out of 10 …”
- Jaemin (I3-JM-01): “우선 모든 계획부터 세우고 진행하는 걸로 할까?”

## 3. What AI Did Well

Seoyeon: ChatGPT’s review of [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/19) found outdated suggestion hooks, a missing `waitFor`, and a fixture violating `family_foods`/consent rules, all fixed in `190d1e4` (CH-02). Haechan: Codex reproduced a wrong “1900” month label in iOS Hermes, and `8d44ad6` was checked across 1,524 months (I3-HC-13); it also exported 18,711 restriction judgments (I3-HC-10). Doyeon: Grok first named the three main concerns in a 27-commit review (DY-01). Jaemin: Claude Code found that `Meal.id` already auto-incremented and listed the six foreign-key columns a change would touch, avoiding a needless migration (I3-JM-02). Time saved was not measured; test counts are historical assistant reports.

## 4. Hallucinations / Errors

Seoyeon: ChatGPT’s nine-option answer contradicted the later seven-option prompt (CH-06/CX-31), and Codex called the card blur fixed while it persisted (CX-26). Haechan: the first APK “fix” built from a temporary English path instead of repairing the Korean-path command; `68b4058` corrected it (I3-HC-12). Doyeon: the first email drafts had the wrong tone, so about five were rewritten (DY-02). Jaemin: an AI-written migration failed on a real PostgreSQL because the SQLite tests never run migrations (`55f1185`, I3-JM-09), and an AI report of passing tests missed `tests/run_client_integration.py`, which CI then failed (`4e34abf`, I3-JM-12).

## 5. Prompt Revisions

Seoyeon: “…write an implementation prompt to feed to codex” → “edit the prompt to focus on client-based implementation changes with minimal api/server/db schema changes” narrowed the task (CX-31). Haechan: a long request for a highly specific test guide became “차라리 예시를 하나 잘 만들어서 그거대로 하도록 하자.”, and 47 example cases passed (I3-HC-07). Doyeon: naming the iPhone format and connected panels fixed the Figma dimensions (DY-03). Jaemin: “DB 스키마 개편을 진행할 거야. 일단 User부터. …” became “우선 모든 계획부터 세우고 진행하는 걸로 할까?”, which produced `docs/db-overhaul.md` (I3-JM-01).

## 6. Manual Fixes and Team Takeaway

Seoyeon: the records show review decisions, not a hand-written repair (CX-04/CX-14). Haechan: rejected a navigation change and reported a failure under a real finger that led to `e9e475e` (I3-HC-14, I3-HC-20). Doyeon: reviewed the 27 commits and rewrote messages by hand (DY-01–03). Jaemin: no hand edit of AI-written code is recorded; Jaemin overruled AI designs, ran the migration on PostgreSQL, and read the CI failure (I3-JM-09, I3-JM-12).

**Team takeaway:** Give the AI the scope, current contracts, tone, and standing rules up front, and treat its “done” as unverified until it is checked where it matters: a real database, every CI script, a physical device, or the running screen.
