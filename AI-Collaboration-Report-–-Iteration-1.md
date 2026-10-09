# AI Collaboration Report

Wiki: [Report](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/AI-Collaboration-Report-%E2%80%93-Iteration-1) · [Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Iteration-1-%E2%80%93-Prompt-Log)

## 1. Where AI Was Used

| Member | AI-assisted work / tool and model | Evidence |
| --- | --- | --- |
| Seoyeon Heo (허서연) | Drafted and clarified the PRD and requirements specification with ChatGPT; exact model unrecorded. | SY-01–SY-03; PRD B.6/D.6; specification §1.1/US-16 |
| Doyeon Kim (김도연) | Used Figma AI for brainstorming and two prototypes, checked UI flow, found autism researchers’ contacts, drafted outreach email, and made recruitment material; exact model unrecorded. | DY-01–DY-03; Figma “prototype 1” and “prototype 2” |
| Jaemin Kim (김재민) | Researched scholarly background for recommendation methods with ChatGPT, GPT-5.6. | JM-01–JM-02 |
| Haechan Jung (정해찬) | Developed the RN prototype, drafted design documentation, and researched recruitment channels with GPT-6 Sol; researched dietary rules and food data with GPT-6 Astra. | HC-01–HC-03; commit `df77d33`; “Dietary Rule & Food Data 확인”; “사용자 추가 모집 창구 조사” |

## 2. Representative Prompts and Outputs

- **Seoyeon / SY-02:** “Here, what does creating trial link mean?” PRD D.6 now defines a trial as confirmed suggestion use linked to a meal review or exposure attempt; bookmarking alone does not count.
- **Doyeon / DY-01:** “this is the prototype that i outlined with figma. i don't like it- not visually attractive. Follow the design i made and implement that design into the other sections of the screenshots. also this is the userflow as outlined in notion”. The resulting design applied her style to other screens.
- **Jaemin / JM-01:** “프로젝트 컨텍스트의 PRD를 읽어보고 자폐 아동의 편식을 완화하기 위한 대안적 요법에 대해 이론적으로 탐구한 사례가 있는지 찾아줘”. The output is documented in JM-01.
- **Haechan / HC-02:** “폴더 구조 shared를 버리고 data types features components util 정도로 둬.” The AI replaced its proposed `shared` folder with the requested structure.

## 3. What AI Did Well

- **Seoyeon:** Produced reviewable drafts of Product Requirements Document (ver1) and Requirement Specification v1. US-16 and AC-16.1–16.4 make trial timing, duplicate links, and helpfulness separately testable.
- **Doyeon:** Automated repetitive changes such as font updates (DY-01), reportedly making that work at least three times faster.
- **Haechan:** Implemented a specified feature after receiving scoped requirements and layered documentation (HC-03; commit `e38a740`).
- **Jaemin:** Explored articles on recommendation methods for feeding aversion in children with ASD.

## 4. Hallucinations and Errors

- **Seoyeon:** Follow-up questions revealed unclear trial-link and food-matching rules, abstract wording, and limited readability in the PRD.
- **Doyeon:** Figma sometimes generated panels from outdated designs. She had to name the relevant design specification explicitly in later prompts to correct this.
- **Haechan:** Unit tests, lint, type checking, and the web build passed, but a comparison-flow failure appeared in manual Expo web testing. The prompt had not requested an end-to-end check.
- **Jaemin:** The model presented a reconstructed taxonomy as though it matched the article’s taxonomy. It combined the article with the draft PRD without clearly identifying that synthesis, causing confusion about the article’s support for the team’s categories.

## 5. Prompt Revisions

- **Seoyeon / SY-01:** Added “Regard **readability** very highly. **Refrain from using abstract sentences**” after requesting competitor-section content. Specification §1.1 records an editorial revision.
- **Doyeon / DY-03:** After an outreach email sounded rough, requested a more polite tone and different vocabulary. The revision improved it, but some sentences still needed manual editing.
- **Haechan / HC-02:** Specified `data / types / features / components / util` after the AI introduced `shared`. The revised structure followed those constraints. He learned to state architectural requirements explicitly when requesting code structure.
- **Jaemin / JM-02:** Asked whether the article’s author actually used the taxonomy stated in the earlier answer.

## 6. Manual Fixes and Why

- **Seoyeon:** Recorded corrections were follow-up prompts; any direct manual edits still need confirmation.
- **Doyeon:** Manually softened the outreach email after repeated prompts did not produce a sufficiently polite draft (DY-03).
- **Haechan:** None recorded.
- **Jaemin:** Sent further questions to verify the claimed taxonomy; no manual edit was recorded.

## 7. Team Takeaway

Across the team, AI helped with requirements writing, prototype iteration, research, and RN implementation when prompts included concrete goals, source material, and design or architecture constraints. Human review remained essential: follow-up questions and manual testing exposed unclear requirements, outdated designs, an unsupported taxonomy, and a missed comparison-flow failure. For future work, we should preserve prompt histories, verify claims against their sources, and test complete user flows before treating AI-assisted outputs as final.
