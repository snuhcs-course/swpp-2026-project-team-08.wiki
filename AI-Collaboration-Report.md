# AI Collaboration Report – Iteration 2
**Team 8 (AZT) · Project: NurtureBites**

## 1. Where AI Was Used

Seoyeon used ChatGPT (6.1 Sol) for research, bilingual sensory copy, example cards, UI flows, slides, architecture visualization, and schema questions; Figma agent for repetitive design changes; and Codex (gpt-6.1-sol/gpt-6-sol) for schema cleanup, migrations, compatibility, tests, and lint repairs. Evidence: I2-SY-01–11, I2-SY-FG-01–11, I2-SY-CX-01–04.

Doyeon used Cursor (Grok 4.6 high) to implement Profile and Meal History, generate Meal History tests, and create Figma designs. Evidence: DY-01–03.

Jaemin used AI for CI/CD, deployment scripts, server coding rules, and suggestion workflows, including ingredient safety and recommendation logic. Evidence: JM-01–13; PRs #5, #8, #10, #11, #16.

Haechan used ChatGPT (6 Sol/6 Astra) for Suggestion specifications, cards, saved suggestions, test organization, documentation, and integration across database schemas, DTOs, and client models. Evidence: PRs #7, #17, #19.

## 2. Representative Prompts and Outputs

Seoyeon asked whether the ORM enforced acceptance values 0–3, then supplied the existing DTO. The additional context enabled AI to distinguish existing API validation from database range constraints (I2-SY-10).

Doyeon requested a React Native Meal History implementation using Notion and Figma, specifying calendar filtering, food search, detail navigation, unfinished reviews, linked suggestions, deletion, APIs, and tests.

Jaemin clarified that HTTP status policies belonged in routers, ingredient tools should return only suitable ingredients, and safety checks should occur in both tools and validation (JM-04, JM-09).

Haechan requested a specification matching a reference format. After AI misplaced actions, he specified default, state, and action sections for each screen; AI reorganized five screens accordingly (I2-HC-02).

## 3. What AI Did Well

Seoyeon obtained reviewable sensory wording, hypothetical food-chain cards, and an architecture image tied to commit 2cacab6. Repetitive Figma changes worked as intended. Recorded Codex checks showed 89 client tests passing, one skipped, and 79 server tests passing (CX-03).

Doyeon found AI effective at translating detailed Figma and Notion plans into working features.

Jaemin developed router-level error specifications while keeping services responsible for raising error classes. Scripted fake models enabled suggestion tests without real LLM calls; 89 server tests passed when recommendation logic was completed (42b9621).

Haechan used AI to publish testing documentation, repair seven Wiki repository links, and complete Client CI/lint fixes. Recorded checks showed 193 passing tests and successful type and lint checks, with one pre-existing warning (98a24c7). Time savings were not measured by Seoyeon or Haechan.

## 4. Hallucinations / Errors

Seoyeon observed fidelity errors: translation changed examples, and Git transcription retained unwanted hashes. UI-demo embeds were blank in exported PDFs.

Doyeon encountered font sizes and weights that differed from Figma.

Haechan caught incorrect Saved Suggestions positioning and notice placement in the web preview. AI corrected these and checked nine related tests (2674d7d).

Jaemin’s AI-written deployment script misplaced the shebang and launched production with incomplete settings. Copilot review caught both; they were fixed in 180cfa1. AI also proposed excessive architectural layers, which Jaemin reduced to features and models.

These cases demonstrate output and implementation errors;
## 5. Prompt Revisions

Seoyeon replaced a generic transcription request with explicit instructions to retain graph lines and commit titles while removing hashes (I2-SY-11).

Doyeon identified specific mismatched labels and requested matching font size, color, and weight against screenshots (DY-03).

Haechan replaced “follow the reference format” with explicit rules grouping default content, conditional states, and actions under each screen (I2-HC-02).

Jaemin requested removing frozen=True and clarifying that dataclass typing did not imply runtime validation. Naming the exact ambiguity enabled a single revision (JM-07).

## 6. Manual Fixes and Team Takeaway

Seoyeon detected overwritten DTO edits; Codex restored imports and StrictBool while preserving her history-field deletion. Doyeon manually corrected typography. Haechan manually refined schemas and DTOs because AI missed feature-specific data requirements. Jaemin recorded no manual code edits, instead rejecting or redirecting unsuitable designs.

Across the team, missing constraints caused repeated revisions. Review must match the artifact: compare interfaces against Figma and running previews, verify code through tests and CI, and inspect schemas and migrations. Clear prompts helped, but human inspection remained necessary to catch omissions, visual mismatches, and deployment defects before accepting generated work.

The prompt history preserves inputs and outputs, while commits and test records provide evidence of specific changes rather than relying solely on AI’s claims.