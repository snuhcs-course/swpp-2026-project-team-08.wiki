# AI Collaboration Report – Iteration 4
**Team 8 (AZT) · Project: NurtureBites** · Full prompts: [Iteration 4 – Prompt Log](Iteration-4---Prompt-Log)

## 1. Where AI Was Used

Seoyeon used Codex for release/CD guidance, privacy-policy drafting/linking, APK/TestFlight diagnosis, splash/UI edits, Safe Food deduplication, and test/CI repairs. Recorded models were `gpt-6.1-sol`, `gpt-6-luna`, and `gpt-6.1-terra`. ChatGPT also assisted store descriptions/release notes, platform icons, a deletion-form script, and Xcode/AAB troubleshooting; those PDFs do not identify models. No deliberately AI-free implementation task is documented. References: I4-SY-01–14.

Haechan used Codex to assist with recommendation flows, the English ingredient catalog, deployment preparation, onboarding and Meal Check-in tests, UAT fixes, and recommendation entry from Home and Meal Detail. He decided the requirements and scope, while Codex implemented and checked the changes. References: I4-HC-01–23.

Doyeon used Cursor (Grok) and Codex to assist with client UI/UX changes, Expo Go testing, UAT documentation, demo and wiki materials, and written explanations of the recommendation flow. References: DY-01–03.

Jaemin used Claude Code (Claude Sonnet 5.5) on `server/app/features/suggestions/`. It refined the prompts (PR #38, `d1bb827`: `reasons.py`, `outcomes.py`, `cooking_methods.py`, `prompts.py`), built a guardrail node in which a judge model estimates whether a suggestion breaks the child's restrictions (`typesafe/jev-1.14` through OpenRouter, traced in LangSmith; branch `feat/guardrail-agent`: `912e640`, `7ff5222`, `7193eb2`, not merged into `main` as of 11-20), and wrote the AI-module evaluation (PR #30, `b4887f7`, `tests/eval/`) and the judge evaluation script and cases (`scripts/evaluate_guardrail.py`, `tests/eval/test_guardrail_judge_set.py`). Commits carry the Co-Authored-By trailer. References: I4-JM-01–08. Product decisions were Jaemin’s: the reverse of Food Chaining, adding a judge, calling it with `httpx` instead of the TypeSafe LangChain package, skipping personal-data masking at this stage, and the final threshold of 0.4. Expected answers of the evaluation cases were not reviewed by a clinician or dietitian.

## 2. Prompt History

Full inputs are in the Prompt Log (Seoyeon: I4-SY-01–14; Haechan: I4-HC-01–23; Doyeon: DY-01–03; Jaemin: I4-JM-01–08). Haechan’s ten Codex chats from November 9–19 used GPT-6 Astra. Seoyeon retains 30 verbatim Codex input records plus 14 user turns transcribed from six chat PDFs. Jaemin retains 32 verbatim inputs from three Claude Code sessions (2026-11-11 to 2026-11-18 KST), grouped into eight entries. Examples:

- Seoyeon (I4-SY-13): “write these in english” → “focus more on the fact we focus on autistic children”
- Haechan (I4-HC-18): “Rewrite them as user flows, not like Unit tests. Modify the test code now.”
- Doyeon (DY-01): “propose a better ui that looks better than current but doesn't change the functionality”
- Jaemin (I4-JM-03): “그런데 우리는 Food Chaining의 반전 버전이라 …”

## 3. What AI Did Well

Seoyeon: Codex connected three policy entry points through `ExternalLink.tsx` and separated details from consent selection (`d5b7638`). After adding a native-module mock, 361 tests passed (I4-SY-03). It guarded Safe Food duplicates in both the button and state update (`7d2a47f`). CI-log inspection then identified missing lockfile dependencies; regeneration with npm 11.12.1 produced a passing install dry run and 442 local tests, with remote CI unverified (I4-SY-08). ChatGPT revised store copy to foreground caregivers of autistic children after feedback (I4-SY-13). For account deletion, it disclosed that it could not create a live Form and supplied `NurtureBites_Deletion_Form.gs` instead (I4-SY-10).

Haechan: While strengthening tests, Retry did not resubmit to the server and the completion button allowed duplicate taps. Codex helped uncover those gaps; resubmission and a disabled pending button were implemented rather than relaxing tests (I4-HC-10).

Doyeon: After HE, Cursor proposed a three-panel save state that was reviewed on device without changing save logic (DY-01). Figma updates (saved-suggestion linking, photo/tag scale, difficulty Add placement) were checked in Expo Go and split into PRs (DY-02). Interview briefing was framed around product, child inputs, and weak logic rather than a feature tour (DY-03).

Jaemin: The AI searched the code and reported that no guardrail agent existed after 11-02; the guardrail was deterministic validation (I4-JM-01). It looked up Jev (`typesafe/jev-1.14`) and designed around a yes/no probability (I4-JM-04). A temporary `uv run --with` environment showed `langchain-core` 1.8.2 with all 328 server tests passing, which led to a small `httpx` client (I4-JM-05). Judge evaluation sent 38 hypothetical suggestions (115 questions); after removing five product-dependent ingredient questions, risky answers were 0.54+ and safe answers 0.28−, so any threshold between them separated the remaining questions (I4-JM-08). Time saved was not measured.

## 4. Hallucinations / Errors

Seoyeon: Store copy claimed photo-based food recognition/intake estimation, whereas Codex history described local-only photos without analysis (I4-SY-13–14). Generic Gradle guidance preceded project-specific EAS context (I4-SY-12). A slider-marker JSX edit passed lint/types; the later suite exposed a stale selector, repaired in `8893c3c` (I4-SY-07–08). Scene-lifecycle, TestFlight, icon-catalog, and layout diagnoses lacked successful follow-up build/device evidence (I4-SY-05–07, 09, 14).

Haechan: Codex expanded Meal Check-in work into unapproved feature and UI changes, requiring 27 commits to be rolled back. After that, tasks were kept smaller and reviewed before commit (I4-HC-15).

Doyeon: The first save-screen proposal was treated as finished though layout still needed work; surfaces had to be locked before any PR (DY-01). Figma scale (photo height, tags, Add placement) was wrong on the first pass, and Expo Go was reported ready when the build was not on the device (DY-02). The first professor briefing did not state product, audience, or behavior; post-interview notes overstated the expert’s advice until the transcript was checked (DY-03).

Jaemin: The AI said `outcome` could be `PARTIAL`; real values are `EATEN`, `TASTED`, `UNTOUCHED`, and `UNCLEAR` (I4-JM-03). An end-to-end LangSmith check used a fake model and a script that loaded `.env` itself, so traces appeared while the real server process had no `LANGSMITH_*` variables (`7ff5222`, I4-JM-05). The design proposed threshold 0.3 with no data; a later sweep supported a range, not 0.3 in particular (I4-JM-07–08).

## 5. Prompt Revisions

Seoyeon: “write these in english” → “focus more on the fact we focus on autistic children” (I4-SY-13). A generic Gradle question became project-specific after the terminal listing and `eas.json` were supplied (I4-SY-12). “inspect the project's configuration and code” produced a repository inventory (I4-SY-04). “xcode에서 archive했어” narrowed TestFlight advice to the Xcode path (I4-SY-05).

Haechan: “Reorganize and strengthen the food-editor tests” became “Rewrite them as user flows, not like Unit tests,” after Integration tests had copied Unit-test shape (I4-HC-18).

Doyeon: A request to propose better save-screen UI became “implement only those six panels; write the code first; show me the demo through goexpo; do not push” (DY-01). “implement a change based on the figma” became three numbered deltas, before/after screenshots, questions before coding, and no GitHub until review (DY-02).

Jaemin: Asking whether unfinished food should be in the system prompt still produced ordinary Food Chaining; “우리는 Food Chaining의 반전 버전” reversed the rule (I4-JM-03). “무슨 말인지 이해돼?” then “Jev에 대해 찾아봐” produced a design from the official docs (I4-JM-04). “0.5로 두는 게 맞지 않나?” then “Threshold별로 그래프 그려줄 수 있나?” produced evidence instead of an argument (I4-JM-07–08).

## 6. Manual Fixes and Team Takeaway

Seoyeon: No specific hand-written code repair is established. Policy/operator details, audience emphasis, build evidence, and test-repair direction were supplied; agents made the recorded edits. Takeaway: provide the actual build configuration first, test JSX with affected tests, and check every store-copy feature claim against implementation.

Haechan: Excluded features not in the specification and kept button design consistent with Continue Review; Codex then edited the code (I4-HC-23). A testing-guideline A/B comparison slightly reduced tokens but not the number of required corrections (I4-HC-12). Takeaway: small reviewable changes, tests of actual user flows, and preserving human decisions.

Doyeon: Checked layout on device before merge (photo height, tags, Add placement). Rewrote interview briefing and post-interview notes from Notion and the transcript so claims matched what was built and said.

Jaemin: No hand edit of AI-written code is recorded. Decisions instead: reversed suggestion direction (I4-JM-03); `httpx` plus `@traceable` instead of the TypeSafe package (I4-JM-05); no personal-data masking at this stage (I4-JM-05); threshold 0.4 after removing five product-dependent ingredient questions from the plot (`7193eb2`; I4-JM-08). The guardrail remains on `feat/guardrail-agent` and was not merged into `main` as of 11-20. Takeaway: say which direction a suggestion should take; ask for a plot before fixing a number; run tracing on the real server process.

**Team takeaway:** Give the AI the scope, current contracts, and merge gate up front, and treat its “done” as unverified until it is checked where it matters: a device, the real server process, affected tests, or the source document.
