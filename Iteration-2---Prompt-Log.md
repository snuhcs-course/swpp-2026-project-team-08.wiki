## Iteration 2 Prompt history

**Iteration 2 – Team Prompt Log**

### Seoyeon Heo

**Contributor:** @허서연 · **Tools:** ChatGPT, Figma AI agent, and Codex. **Recorded Codex models:** gpt-6.1-sol (CX-01–03) and gpt-6-sol (CX-04). The Figma model is not shown in the screenshots.

**Scope and evidence:** I used AI for research and documentation, recommendation examples, UI exploration, repetitive design changes, schema review, and implementation. This log combines seven exported ChatGPT conversation PDFs, the earlier expert-discovery and midterm-material records, 11 Figma interaction screenshots with conversation-date evidence, and four exported Codex sessions containing 20 input-history entries. I distinguish retained outputs, my own outcome confirmations, agent-reported edits, and executed test results. These cases describe my contribution to Iteration 2.

**Recording method:** I preserve prompt wording and label excerpts or PDF transcriptions. URL/display wrapping may be normalized; clipped code or interface artifacts are identified rather than silently reconstructed. Each exported-chat case cites its PDF and page range. Interactive embeds that render blank in the PDFs are not treated as functioning exported prototypes. I summarize outputs, preserve the historical scope of each conversation, and distinguish task completion from independent verification. I do not infer a model name, exact timestamp, measured time saving, or manual edit when the source does not establish one.

#### I2-SY-01 · Expert and interview-contact discovery

**Date:** 2026-10-10 · **Source:** project chat “전문가 목록 추천”.

**Input prompt — verbatim text excerpt; preceding PRD link and app tag omitted**

```
이 프로젝트에서 자문을 구하거나 인터뷰를 하거나 다른 사람 연결을 구하거나 할 수 있는 교수 / 전문가 목록 리스트업 해줘. 다다익선.
```

**Output / review / manual edits:** I checked the lists for reference only but did not use them in the actual tasks. 

#### I2-SY-02 · Locate prior midterm-presentation material

**Date:** 2026-10-10 · **Source:** project chat “중간 발표 내용 확인”.

**Input prompt — complete visible text**

```
지금까지 내가 input한 프로젝트 파일 중에 midterm presentation과 관련한 내용이 있었어?
```

**Output / review / manual edits:** I was able to check the midterm presentation scope and info needed for preparation without going through the many pdf’s myself. 

#### I2-SY-03 · Rolled-omelet suggestion-card example

**Date:** 2026-10-11 · **Source:** Taste Translation Examples(1).pdf, pp. 8–9.

**Input — PDF transcription; table layout and page breaks reflect the export**

```
예시를 만들려고 하는데 Rolled omelet (계란말이) 에 대해

                                Element                   Display rule
                                Target                    Food name and relevant served
                                                          form (presentation and
                                                          preparation details) ; include
                                                          the parent dish for an
                                                          ingredient target.
                                What to try               One complete, actionable
                                                          sentence naming the change.
                                Why this may help         One or two sentences
                                                          connecting the change to a
                                                          recorded difficulty, preference,
                                                          or successful form.

                                     Element                        Display rule
                                     Serving tip (optional)         Show only when an additional
                                                                    instruction is needed to carry
                                                                    out the change. Omit repeated
                                                                    wording.
                                     Preference or data note        Show only when a supported
                                     (optional)                     preference is not followed or an
                                                                    optional approach is not
                                                                    applied.
                                     Actions                        Save / Not for us, with
                                                                    equivalent right / left swipes.
                                                                    Details provided in Record a try
                                                                    and the relevant Tracker action.

                                     다음 카드 내용을 만들어줘
```

**Output / review / manual edits:** I supplied the card display rules, including Target, What to try, Why this may help, optional serving/data notes, and Save / Not for us actions. ChatGPT produced a rolled-omelet card that omitted green onion while keeping the rest of the recipe unchanged, based on an explicitly stated assumption that the child avoided green foods. The output omitted a redundant serving tip. I treat this as hypothetical product copy, not an actual child profile or evidence that the change would improve acceptance. The PDF retains the card text; no subsequent manual correction is shown.

#### I2-SY-04 · Ingredient-level food-chaining example

**Follow-up input — complete previously recorded text**

```
Stir-fry vegetable and sausage(소세지야채볶음)
에서 파프리카만 남긴 경우에 대해 카드 예시 작성해줘
대충 다음 내용 - 파프리카를 어떤 특정 식감 (이것도 너가 정해) 때문에 싫어한다고 기록했는데, 이전 기록에서 다른 야채는 (이것도 너가 정해) 잘 먹은 기록이 있다. food chain 기법에 근거해 그 야채에서 파프리카로 나아갈 수 있는 제 3의 야채 C를 시도해보는 것을 추천한다.
```

**Output — Taste Translation Examples(1).pdf, pp. 9–10**

The response explicitly used fictional records: tough bell-pepper skin as the possible difficulty, soft-cooked carrots as the accepted food, and peeled, soft-cooked kabocha squash as the proposed intermediate vegetable.

**Generated card — original wording, display wrapping normalized**

```
Target
Bell pepper in sausage and vegetable stir-fry — stir-fried pieces with the skin on

What to try
Try replacing the bell pepper with peeled, soft-cooked kabocha squash in the sausage and vegetable stir-fry.

Why this may help
You noted that the bell pepper’s skin felt tough, while earlier records show {name} ate soft-cooked carrots. Kabocha squash offers a similar soft texture and sweetness, making it a possible bridge toward soft-cooked orange bell pepper.

Serving tip
Steam the squash until soft, then gently stir it into the dish near the end of cooking.

Actions
Save (right swipe) · Not for us (left swipe)
```

**Proposed example chain:** Soft-cooked carrot → peeled, soft-cooked kabocha squash → peeled, soft-cooked orange bell pepper.

**My review / manual edits:** I requested hypothetical texture and food-history details to make the recommendation-card example concrete. The response supplied an actionable substitution, an explanation connected to those assumptions, and a serving instruction. It described the chain as a candidate whose next step depends on the child’s response. I use this as example product copy; it is not an observed child outcome or a validated treatment sequence. No subsequent manual edit is recorded.

#### I2-SY-05 · PRD-based UI flows

**Date:** 2026-10-12 · **Source:** UI 구상 보여줘(1).pdf, pp. 1–4.

**Input 1 — PDF transcription; URL/display wrapping normalized and app tags omitted**

```
https://app.notion.com/p/her-she-y-personal/Product-Requirements-Document-ver1-3e7582b3bbeb80209a66cd9d47c7aee0?source=copy_link 해당 PRD 문서를 확인하고, https://app.notion.com/p/her-she-y-personal/Product-Requirements-Document-ver1-3e7582b3bbeb80209a66cd9d47c7aee0?source=copy_link#4234e61fb6b54df68e1338519dbdefee 해당 문서의 이 구체적인 블록에서 "Link an Existing Record"를 눌렀을 때 'choose a completed meal review or saved exposure attempt for the same child, then confirm the target and that the suggestion was used'가 UI적으로 어떻게 구상되면 좋을지 보여줘.
```

**Input 2 — PDF transcription; URL/display wrapping normalized and app tags omitted**

```
PRD를 바탕으로 Shared Suggestion Details sheet랑 Start learning this food 기능과 연관된 UI도 만들어줘 (
https://app.notion.com/p/her-she-y-personal/Product-Requirements-Document-ver1-3e7582b3bbeb80209a66cd9d47c7aee0?source=copy_link#25f06397445140098634a9539cca42ac )
```

**Input 3 — PDF transcription; URL/display wrapping normalized and app tags omitted**

```
https://app.notion.com/p/her-she-y-personal/Product-Requirements-Document-ver1-3e7582b3bbeb80209a66cd9d47c7aee0?source=copy_link#3e7582b3bbeb806e97c9ce2fbbd0d5b6 PRD의 설명을 확인하고 F. Meal History 기능에 대한 UI 흐름도 모두 만들어줘.
```

**Input 4 — PDF transcription; URL/display wrapping normalized and app tags omitted**

```
PRD를 바탕으로 마이페이지에 어떠한 기능이 있어야 할지 정리하여, 마이페이지 (child profile 포함 등) 의 UI 흐름을 그려줘.
```

**Output / review / manual edits:** I requested four connected UI explorations. For Link an Existing Record, ChatGPT proposed a two-step sheet: select a completed record, then confirm the target food/ingredient and actual suggestion use. For suggestion details and food learning, it separated setting a learning goal from recording a try. For Meal History, it described meal search/filter/detail/edit/draft/resume/delete, Patterns-to-evidence navigation, and error/empty states. For My Page, it grouped child basics, restrictions, family, and foodgroups, account/privacy/help, and distinguished explicit PRD items from suggested or unresolved features. The result was a tentative UI flow as interactive HTML — it wasn’t enough to be used as the final results, but was a sufficient basis for further development.spossdsiberacivxampl wihfitinal data,their embeded dmoare blak this PDF, so I an sbstantiatwritt flows rath thn stth xpotd nteract.Thexosur-goal flowsfec the PRDcntextatthat time; they aresabout the later s afrexosure rovl n CX-02. N code deploymeto anualUI edi stablshd

#### I2-SY-06 · Meeting-agenda summaries with an explicit evidence boundary

**Date:** 2026-10-12 · **Source:** 추가 논의 안건 작성(1).pdf, pp. 1–2.

**Initial input — verbatim previously recorded text; screenshot attachments omitted**

```
이 논의내용 회의록 안건으로 작성해서 추가 논의 진행할 수 있도록, bullet point 형식 안건으로 만들어줘
```

**Follow-up input — verbatim previously recorded text**

```
이것도 bullet point 형태의 안건으로 정리해줘. 지금까지 무슨 논의가 있었는지만 정리하고, 추가적인 그 외의 내용은 임의로 넣지마.
```

**Output / review / manual edits:** My first request produced additional agenda questions about onboarding sensory-profile detail, food-specific context, after-meal recording, and research-to-product scope. For the second screenshots, I explicitly requested only the discussion already held. The second reply summarized the proposal to exclude Exposure Tracker and concerns that linking it to recommendation, check-in, and review would increase complexity. The PDF retains both replies and embedded source screenshots. Those screenshots support the second summary’s core points, including the proposal to exclude the feature and other members’ agreement. The first request allowed agenda development; I do not label that expansion a hallucination. My follow-up clarified the distinction between proposing discussion questions and summarizing prior discussion.

#### I2-SY-07 · PM-summary presentation support

**Date:** 2026-10-19 · **Source:** PM Summary 편집(1).pdf, p. 1.

**Input — PDF transcription; URL/display wrapping normalized and app tags omitted**

```
https://docs.google.com/presentation/d/1UySTV7nW9Vt2PHkhFk6ZS4mPwAM0fDlW21S1s9f_-zg/edit?slide=id.h4fdc29309076a610_32_66#slide=id.h4fdc29309076a610_32_66
https://app.notion.com/p/her-she-y-personal/3dd582b3bbeb80e4b979d7db1d942e90?source=copy_link
based on the 업무 분배 page in the notion, edit the 'PM Summary' slide in google slides. use 'Seoyeon Heo''s written content and format as a reference, and do not edit the content or format of the said section.
```

**Output / review / manual edits:** I supplied the 업무 분배 page and the target PM Summary slide, using my completed section as both the format reference and a protected area. ChatGPT reported adding the other three members’ tasks in the same format while leaving my section’s content and formatting unchanged. The PDF contains that completion message and a presentation attachment card, not a before/after view of the slide. I therefore distinguish its reported edit from an independently inspected formatting comparison. This is my use of AI to prepare a team slide; it does not imply that the other members used AI.

#### I2-SY-08 · Architecture diagram grounded in repository context

**Date:** 2026-10-19 · **Source:** Architecture Diagram Update(1).pdf, p. 1.

**Input — visible prompt text; GitHub app tag omitted, diagram preserved**

```
```rust
flowchart LR
  Caregiver <--> RN["RN Mobile App"]
  RN <--> FastAPI
  FastAPI <--> DB
  FastAPI <--> AI
```

based on the current repository code, documentation, settings, https://github.com/snuhcs-course/swpp-2026-project-team-08

update the above architecture diagram so that overall architectural structure, roles of components, and data flows are visible. Make the output into an image.
```

**Output / review / manual edits:** I asked ChatGPT to expand the baseline diagram using the repository’s code, documentation, and settings. The exported reply identifies main at commit `2cacab6` and includes the rendered `nurturebites-architecture.png`. The visible image covers the React Native app, FastAPI/EC2, storage, API flows, and deployment/configuration, and marks the recommendation generator as an internal mock. Its AWS layout is explicitly based on repository deployment documentation, rather than a live infrastructure audit. The image is now retained evidence of delivery; the export does not include an independent audit of every component or a subsequent manual correction.

#### I2-SY-09 · Plain-language sensory labels and questionnaire copy

**Date:** 2026-10-11 (existing conversation date) · **Source:** Taste Translation Examples(1).pdf, pp. 1–8.

**Input 1 — PDF transcription, pp. 1; display wrapping retained**

```
Sweet
                                          Salty
                                          Sour
                                          Bitter
                                          Umami
                                     For the taste labels above, answer the following questions.
                                          what is the 'umami' taste? provide an easier wording.
                                          provide appropriate examples of each taste, up to 3 common
                                          food items.
                                          provide appropriate korean translations for each word.
```

**Input 2 — PDF transcription, pp. 1; display wrapping retained**

```
provide food examples in Korean versions as well
```

**Input 3 — PDF transcription, pp. 2; display wrapping retained**

```
Fruity
                                     Citrus
                                     Floral
                                     Herbal
                                     Fungal
                                     Roasted
                                     Sweet aromatic
                                     Dairy
                                     Savory
                                     Sulfurous
                                     Marine
                                     Fermented
                                     Spice
                                     Minty
                                     Smoky
                                     Off-note

                                for the food smell list above, provide
                                 1. alternative, easy wording for cases deemed necessary
                                 2. examples for each smells (english, korean both)
                                 3. korean versions for the smell names
```

**Input 4 — PDF transcription, pp. 4–5; display wrapping retained; research-list endings are clipped in the export**

```
4. Food Presentation
                                     Question : Are any of these presentation details important
                                     for {name}?
                                     Helper text : Select the ones that often affect whether
                                     {name} accepts a food.
                                     Input: Multi-select
                                          No clear presentation preference
                                          upon selection, unselect and disable all choices.
                                          Specific colors
                                          Prefers or avoids foods based on color.
                                          Consistent shapes or sizes
                                          Prefers food to be cut or served in a familiar shape.
                                          Foods kept separate
                                          Prefers different foods not to touch.
                                          Ingredients clearly visible
                                          Prefers to see what is in the food rather than having
                                          ingredients hidden or mixed together.
                                          Other presentation preference

                                    Used for : Serving and presentation suggestions, such as
                                    separating foods or using a familiar shape.

                                이 항목에 다음 조사 결과를 반영해서 문항을 수정해줘
                                 - Appearance
                                      - Color: Green / Yellow / Red / Brown / White
                                      - Visual Structure
                                           - porosity: non-porous, finely porous, co
                                           - Inclusion
                                                - size: fine, small, large
                                                - distribution: evenly, unevenly, clu
```

**Input 5 — PDF transcription, pp. 6–7; display wrapping retained**

```
Question : Are there any colors or visual features that affect
                                   whether {name} accepts a food?
                                   Helper text : Select the features that often matter. For
                                   color, indicate which colors {name} avoids.
                                   Input: Multi-select
                                       No clear appearance or presentation preference
                                       upon selection, unselect and disable all choices.
                                       Specific colors
                                       Choose colors {name} avoids:
                                             Green
                                             Yellow
                                             Red
                                             Brown
                                             White
                                             Other
                                       Visible pieces or inclusions

                                       For foods with visible pieces mixed in, choose what
                                       matters:
                                            Piece size:
                                                 Fine
                                                 small
                                                 large
                                            Arrangement:
                                                 Evenly distributed
                                                 unevenly distributed
                                                 clustered
                              이것에 대한 새로운 "Used for" 텍스트를 작성해줘.
                              "Serving and presentation suggestions, such as separating foods
                              or using a familiar shape."
```

**Input 6 — PDF transcription, pp. 7–8; display wrapping retained**

```
Hardness: Soft, Firm, Hard
                                   fracturability: crumbly, crunchy, brittle
                                   chewiness: tender, chewy, tough
                                   adhesiveness: non-sticky, sticky, gummy
                                   elasticity: springy, rubbery
                                   viscosity: fluid, thin, thick, viscous
                                   moisture: dry, moist, juicy, wet
                                   fattiness: non-fatty, oily, greasy
                                   granularity: grainy, gritty, sandy, mealy, powdery
                                   density: dense, airy
                                   surface structure: smooth, rough, bumpy, crusty, fuzzy
                                   internal structure: fibrous, fleshy, layered, spongy

                              format this list's each item as the following :
                                  {Category's easier naming (Korean translation)} : {each
                                  option's easier naming (Korean translation)}
```

**Output / review / manual edits:** I asked ChatGPT to make taste, smell, appearance, and texture terms easier to understand in English and Korean. It explained Umami as “savory, rich taste”, supplied common-food examples and Korean translations, and rewrote 16 smell categories with plainer names such as mushroom-like and egg- or cabbage-like. I then supplied an appearance questionnaire and research details; the answer proposed follow-ups for colors and visible pieces. My next prompt narrowed that questionnaire to avoided colors and the size/distribution of inclusions, and the revised Used for text followed that narrower scope. The last request produced bilingual plain-language labels for 12 texture dimensions.

**Review / limitation:** The Korean-example follow-up changed the salty examples from potato chips/pretzels/salted crackers to potato chips/seaweed/salted crackers, although I had asked for Korean versions. This is observable content drift, not evidence of a fabricated clinical claim. I keep hypothetical examples separate from recorded child data. The easy taste/smell phrases overlap with my later Figma requests FG-04/05, but the Figma smell prompt remains clipped; this PDF does not recover its missing ending or agent reply. The export records wording proposals, not clinical validation or proof that every questionnaire option was adopted.

#### I2-SY-10 · Acceptance-range validation and preparation enum placement

**Date:** October 19, 2026 (confirmed by me). **Source:** Acceptance 범위 검증(1).pdf, pp. 1–9.

**Source limitation:** The right edge of the first pasted ORM snippet is visibly cropped. I retain the visible question below and summarize the supplied code; I do not reconstruct missing code as if it were part of my input. In Input 2, copied comment-interface text and line wrapping are retained from the PDF.

**Input 1 — question excerpt; cropped ORM snippet omitted and display wrapping normalized**

```
이 db schema에서 acceptance가 0~3 사이의 값인데 (0, 1, 2, 3 중 하나) 이게 acceptance property에 현재 충분히 잘 반영되어있나?
```

**Input 2 — PDF transcription, pp. 3–4**

```
meal_logs/dto.py에 대신 다음과 같이 정의돼있는데
                           class MealFoodRequest(BaseModel):
                              id: str = Field(min_length=1, max_length=80)
                              name: str = Field(min_length=1, max_length=200)
                              ingredients: list[str]
                              preparation: str = ""
                              serving_note: str = ""Expand commentComment on lines R49
                           to R50
                              traits: dict[str, Any]
                              history: str | None = None
                              source: FoodSource
                              # AI-generated with GPT-6, 2026-10-18, reviewed by Haechan
                           Jung
                              acceptance: int | None = Field(default=None, ge=0, le=3,
                           strict=True)
                              origin: FoodSource | None = None

                            그러면 괜찮아?
```

**Input 3 — question text; selection-interface label omitted**

```
이 preparation이 사실 enum 형태이거든
근데 이걸 서버 dto 수준에서 명시해주는게 좋나 아니면 더 얕은 인터페이스 레벨에서 정의해주는게 좋나?
```

**Input 4 — PDF transcription; display wrapping normalized**

```
FoodPreparation 클래스를 따로 dto에서 import해서 쓸 필요는 없어? 타입을 다른 모델 폴더 안에 정의했다 했을때
```

**Output / review / manual edits:** I first asked whether the ORM schema enforced acceptance values 0–3. ChatGPT distinguished an Integer/nullable column from a database range constraint and suggested CheckConstraint. I then supplied the existing request DTO with `Field(default=None, ge=0, le=3, strict=True)`; the reply acknowledged that API-input validation was already present and distinguished it from database integrity. This follow-up added missing layer context rather than establishing that the original database-only observation was false. My next questions addressed a shared FoodPreparation enum, DTO validation, imports, and mapping a nullable API field into a non-null database column. The answer also raised single-select versus multi-select preparation as a requirement decision.

**Review / limitation:** This was a design/validation discussion, not a recorded implementation or executed test. I do not claim that a database constraint was installed. The suggested schemas/core/domain enum paths were generic options; the later repository-aware Codex discussion CX-01 identified `server/app/models/food_enums.py`. I distinguish those proposals from the chosen repository structure. The PDF contains no demonstrated factual hallucination or direct manual fix for this case.

#### I2-SY-11 · Git-log transcription and prompt refinement

**Date:** October 19, 2026 (confirmed by me). **Source:** 텍스트 정리(1).pdf, pp. 1–3.

**Input 1 — PDF transcription**

```
이거 텍스트로 정리해줘
```

**Input 2 — PDF transcription**

```
그래프 선+커밋 제목만 포함해서 텍스트로 정리해줘
```

**Input 3 — PDF transcription**

```
커밋 id도 제외해
```

**Output / review / manual edits:** I asked ChatGPT to transcribe an image of a Git log. Its first answer listed hashes, titles, relative ages, and authors while omitting graph lines. I clarified “그래프 선+커밋 제목만 포함해서 텍스트로 정리해줘”, and it produced an ASCII branch graph with titles but still kept hashes. I then said “커밋 id도 제외해”; the final response retained the graph and titles without hashes. The PDF records the resulting text, including the snapshot’s main HEAD at `2cacab6`. This is a historical transcription, not a claim about the repository’s current HEAD.

**Review / lesson:** Naming the exact fields to retain and remove made my desired output clearer than the initial general transcription request. The hash removal was achieved through a follow-up prompt, not a direct manual edit. The source image is embedded in the PDF but cropped at its sides, so it does not support an independent check of every hash or branch edge.

### Figma agent interaction logs — Seoyeon Heo

**Tool/model:** Figma AI agent; model not shown. **Date evidence:** I captured the interaction screenshots and conversation-list screenshots on October 22, 2026. The conversation list labels the onboarding, popup, sensory-option, dish-row, icon, and D-frame conversations “4d”, and the common-design and calendar conversations “5d”. I therefore record approximate dates of October 18 and October 17, respectively. These are estimates from conversation-level relative activity labels, not exact timestamps for each message. Source screenshots of the conversation list: image(8).png and image(9).png.

**Evidence and outcome:** I used the Figma agent for small, repetitive design changes that would have been tedious to apply manually. I specified the change scope and provided a clear reference, rather than asking the agent to make creative design decisions. I confirm that it carried out these design requests as I intended. The 11 screenshots retain 14 visible inputs and, except for the clipped smell-list case, the corresponding replies. I preserve their visible wording and normalize display wrapping. Exact item counts and runtimes come from the agent’s replies; I did not measure time saved. My confirmation concerns the requested design changes, not implemented application behavior or wired prototype interactions. The screenshots do not show a model name, file URL, node IDs, or exact message timestamps; approximate dates are documented from the conversation-list labels above.

#### I2-SY-FG-01 · Onboarding style propagation

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.12.38 AM.png

**Initial input — verbatim**

```
Apply the selected design to the rest of the pages in the A-Onboarding frame.
```

**Follow-up input — verbatim**

```
this
```

**Output and review:** The agent initially found A-Onboarding but no selected style reference. I selected the reference (the chip is truncated to “01 · Caregiver a...”) and sent “this”. It then reported applying typography, colors, fields, and buttons to 26 remaining screens while preserving content/state and leaving the reference unchanged. The displayed runtimes were 28s for clarification and 16m 2s for the update. My follow-up supplied missing selection context.

#### I2-SY-FG-02 · Continue/Skip button consistency

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.12.47 AM.png

**Input — verbatim**

```
for the selected 14 frames, make them use continue-skip button design of frame `Continue-Skip-True`
```

**Output and review:** The agent reported updating 10 screen frames with larger labels and a borderless Skip button, leaving four headings/separators unchanged (1m 29s). My prompt refers to 14 frames, while the selection chip shows 15 items. The reply distinguishes screens from headings/separators, but the record does not explain the complete mapping. I do not classify the differing counts alone as a proven hallucination.

#### I2-SY-FG-03 · Add-food popup structure and styling

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.14.48 AM.png

**Input — verbatim**

```
Edit the 'Add food item' popup such that it follows the input sections of 'Edit rolled omelet' popups, as well as it's overall design.
```

**Output and review:** I asked the agent to match the existing edit-food popups. It reported matching Food name, Ingredients, Cooking method, Additional detail, and Acceptance while leaving the new-item form empty and Save food disabled (2m 48s). The reply documents the stated treatment of shared styling and the new-item state; the retained screenshot does not show the resulting popup.

#### I2-SY-FG-04 · Smell-option replacement

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.15.50 AM.png

**Input — visible excerpt only**

```
edit the smell list to the following ; "- Fruit-like / 과일향 - Apple, strawberry, grape / 사과, 딸기, 포도
• Fresh herb or leafy smell / 허브향, 풀향
  • Basil, rosemary, parsley / 바질, 로즈마리, 파슬리
• Mushroom-like / 버섯향
  • Mushroom, truffle, shiitake / 버섯, 트러플, 표고버섯
• Toasted or browned smell / 볶은 향, 구운 향
  • Coffee, toast, roasted nuts / 커피, 토스트, 볶은 견과류
• Sweet-smelling, like vanilla or caramel / 달콤한 향
  • Vanilla, caramel, honey / 바닐라, 캐러멜, 꿀
• Milk, butter, or cheese-like / 유제품 향
  • Milk, butter, cheese / 우유, 버터, 치즈
• Meaty or broth-like / 고소하고 감칠맛 나는 향
  • Meat broth, roasted meat, soy sauce / 고기 육수, 구운 고기, 간장
• Egg- or cabbage-like smell / 황 냄새, 달걀·양배추 같은 향
  • Boiled egg, cabbage, onion / 삶은 달걀, 양배추, 양파
• Sea or seafood-like / 바다향, 해산물 향
  • Seaweed, oyster, fish / 김, 굴, 생선
• Aged or fermented-food smell / 발효 향
  • Kimchi, cheese, doenjang / 김치, 치즈, 된장
• Warm or sharp spice smell / 향신료 향
  • Cinnamon, black pepper, clove / 계피, 후추, 정향
• Cool mint-like smell / 민트향
  • Peppermint, spearmint, mint tea / 페퍼민트, 스피어민트, 민트차
```

**Output and review:** I retain only the visible portion of this smell-list prompt. The screenshot clips or obscures the following smoke/char category and contains no assistant reply. I omit the unreadable continuation and make no completion or correction claim for this case.

#### I2-SY-FG-05 · Taste options and Other input state

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.16.02 AM.png

**Input — verbatim**

```
change the taste value selection to the following options :
Sweet, Salty, Sour, Bitter, Savory · rich taste, Other where 'other' invokes text input instead of dropdown.
```

**Output and review:** I requested revised taste options and a text-input state for Other. The agent reported updating the menu and showing an “Enter taste” field (2m 36s), explicitly stating that the interaction was not wired. I record the result as a visual state, rather than a working prototype transition or implemented app feature.

#### I2-SY-FG-06 · Dish-row design propagation

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.16.09 AM.png

**Input — verbatim**

```
reflect the first selected design (`Dish row`) to all the other selected frames
```

**Output and review:** I asked the agent to propagate the selected Dish row design. It reported styling 72 matching rows across 24 selected screens while preserving content, selections, tags, notes, and dropdown states (4m 55s). The selection chip shows 30 items. Items, screens, and rows are different units; the retained record does not establish their exact mapping or provide an independent visual comparison.

#### I2-SY-FG-07 · Icons matching School and Others labels

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.16.59 AM.png

**Input — verbatim**

```
change the icons for 'school' and 'others' option so that it matches the label.
```

**Output and review:** I requested icons that matched the School and Others labels. The agent reported using a school-building icon and a three-dot “more” icon across three screens while preserving color and line weight (1m 7s). The retained screenshot contains neither the previous icons nor the resulting design, so I do not attribute the earlier mismatch to a particular author.

#### I2-SY-FG-08 · Recommendation-screen layout propagation

**Approximate interaction date:** October 18, 2026 (“4d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.17.08 AM.png

**Input — verbatim**

```
for the rest of the D frames, reflect the design changes made in the selected frame (D.01 Recommendations for this meal . Generating).
```

**Output and review:** I named D.01 Recommendations for this meal . Generating as the reference. The agent reported applying its compact header, inline date, and suggestion-control layout to 14 remaining D frames while preserving content/state (5m 30s). Naming the reference made my intended source explicit. This interaction record does not identify who made the reference edits.

#### I2-SY-FG-09 · Shared designs across F-part screens

**Approximate interaction date:** October 17, 2026 (“5d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.17.26 AM.png

**Initial input — verbatim**

```
apply the selected two frame's common component designs to rest of the frames in "F part - SY Feedback".
```

**Follow-up input — verbatim**

```
these two selected frames.
```

**Output and review:** The agent received only one selected frame and asked whether to use two nearby updated examples. I selected two frames and clarified “these two selected frames.” The next chip shows “2 selected”, and the agent then reported aligning headers, calendars, filters, cards, and meal sheets across 10 remaining screens while preserving content/state. The displayed runtimes were 36s for clarification and 7m 19s for the update. My intervention repaired the selection context.

#### I2-SY-FG-10 · Food-card folded/expanded chevrons

**Approximate interaction date:** October 17, 2026 (“5d” label on the same Apply common designs conversation, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.17.31 AM.png

**Input — verbatim**

```
in the selected two components, the chevron buttons showing the folded / expanded states are added. apply this to all the other designs of food cards, under "Foods and responses" of other pages.
```

**Output and review:** I requested the same folded/expanded chevrons on the other food cards. The agent identified linked library components and opened a library selector; the log then shows “3 libraries added”. It reported adding matching chevrons to six other cards in F part - SY Feedback, downward for expanded and right-pointing for folded cards, while preserving content, badges, and layouts. The displayed runtimes were 1m 11s and 1m 51s. The record does not establish a direct manual node edit by me.

#### I2-SY-FG-11 · Calendar typography and G-part design propagation

**Approximate interaction date:** October 17, 2026 (“5d” conversation-list label, captured October 22).

**Source screenshot:** Screenshot 2026-10-22 at 11.17.54 AM.png

**Initial input — verbatim**

```
make the date cell font sizes all 14 pt
```

**Follow-up input — verbatim**

```
apply the 'No meal records' frame (currently selected) 's common component design to rest of the frames in G part.
```

**Output and review:** I first requested 14 pt date cells, then asked the agent to propagate the selected No meal records frame’s shared design. It reported setting 34 Calendar date cells to 14 pt (25s), then updating 11 other G-part screens while preserving content, drafts, filters, and review states and retaining 14 pt dates (6m 25s). These were successive tasks, not a documented correction of a failed first result.

**Human contribution and manual fixes:** I defined the changes, selected clear references, and limited the agent’s scope to repetitive design edits. When the selection did not reach the agent correctly, I reselected the reference frames and clarified the request. The agent then made the requested changes as intended. This workflow let me delegate repetitive work while keeping control of the design decisions. The retained logs do not establish who originally created each reference design, so I do not claim their authorship here.

### Codex interaction logs

#### I2-SY-CX-01 · DTO boundaries and shared preparation enum

**Session ID:** `01a14fbf-29ce-7052-ae94-f216e3dc5e2d` · **Model:** `gpt-6.1-sol` · **KST time:** 01:04:22–01:12:14, October 19, 2026.

**Findings:** I asked Codex to examine overlapping DTOs and service dataclasses. It explained the separate API/service and request/response roles under the repository’s rule against importing DTOs into services, and suggested `server/app/models/food_enums.py` for the shared preparation vocabulary. Its example followed the str + Enum pattern I supplied; the later lint session required StrEnum. This session was a read-only design discussion.

**Output / verification:** Codex’s final explanations appear at rollout lines 33, 43, 53, and 65; the model is recorded in turn_context. The referenced files are `server/app/features/meal_logs/dto.py`, `server/app/features/meal_logs/link_data.py`, and `server/docs/architecture.md`. My fourth prompt asked where to place the enum, rather than requesting implementation.

**Input 1 — verbatim exported text**

```
is there a valid reason that the dto.py's MealSuggestionRequest and link_data.py's SuggestionLinkData largely overlap but are separate?
```

**Input 2 — verbatim exported text**

```
so the SuggestionLinkRequest and SuggestionLinkData better stay separate as well, you are saying?
```

**Input 3 — verbatim exported text**

```
what about the overlap between MealFoodRequest and MealFoodResponse?
```

**Input 4 — verbatim exported text**

```
I want to make the 'preparation' type into a enum type actually. like "from enum import Enum

class FoodPreparation(str, Enum):
    RAW = "raw"
    BOILED = "boiled"
    STEAMED = "steamed"
    PAN_FRIED = "pan_fried"
    STIR_FRIED = "stir_fried"
    BAKED_ROASTED = "baked_roasted"
    MASHED_BLENDED = "mashed_blended"
    OTHER = "other"" for example. Where could this definition be placed?
```

#### I2-SY-CX-02 · Remove obsolete fields, change feedback format, and recover an overwritten DTO

**Session ID:** `01a14fd7-d5bc-7e42-9f1b-350adb23e2b0` · **Model:** `gpt-6.1-sol` · **KST time:** 01:29:44–02:20:02, October 19, 2026.

**Findings:** I first asked Codex to identify exposure-goal remnants and obtain my confirmation before removing them. After I confirmed, it removed code across the client/server and added a migration joining two Alembic heads. I then requested per-suggestion `{ tried: boolean }` objects in place of tried/notTried strings; Codex added strict validation and legacy conversion. When I noticed that my `dto.py` edits might have overwritten the change, Codex restored missing Pydantic imports and SuggestionFeedback while preserving my deletion of MealFoodRequest.history. I separately confirmed the history and traits cleanups, explicitly distinguishing them from Meal History and after-meal rejection reasons. Codex also updated stored-data and recommendation-key compatibility.

**Output / verification:** Rollout lines 55/250: exposure inventory and result; 418: feedback result; 438/453: missing DTO definitions and repair; 478/550: food history scope/result; 575/685: traits scope/result. Tool output at line 666 records 88 client passes, 1 skip, 0 failures, and 71 server passes after traits cleanup. Earlier tests had 32 failures from a traits model/DTO mismatch; this later cleanup resolved them.

**Input 1 — verbatim exported text**

```
There has been a change in the feature design, and the scope now excludes any feature related to 'exposure goals' or 'exposure's. Find any remaining code that includes the feature, tell me what it is and ask for confirmation to remove it.
```

**Input 2 — verbatim exported text**

```
yes I confirm removing all of these remenants, and also adding a migration. the reviewer name is "Seoyeon Heo".
```

**Input 3 — verbatim exported text**

```
apply the migrations for me as well
```

**Input 4 — verbatim exported text**

```
suggestion_feedback의 "tried", "notTried" 값이 전체 코드에서 어떻게 사용되는지 찾아줘
```

**Input 5 — verbatim exported text**

```
tried / notTried 말고 tried: boolean property로 수정해줘
```

**Input 6 — verbatim exported text**

```
내가 dto.py수정하면서 작업내용이 좀 overridden된것같은데 다시 확인해줘
```

**Input 7 — verbatim exported text**

```
그리고 food item의 property중 history를 없애기로 했는데 이것도 포함하는 코드를 identify해서 제거 confirm을 나에게 구해
```

**Input 8 — verbatim exported text**

```
응 둘다 진행해
```

**Input 9 — verbatim exported text**

```
food item의 traits도 사용하지 않거든 (after-meal review response의 rejection reason과는 별개) 이것도 포함하는 코드를 확인하고 제거 confirm 받아줘
```

**Input 10 — verbatim exported text**

```
응 둘다 진행해.
```

#### I2-SY-CX-03 · Separate food provenance from parent confirmation

**Session ID:** `01a14fee-9eed-74f0-9e9b-e973c5e14740` · **Model:** `gpt-6.1-sol` · **KST time:** 01:53:45–02:24:38, October 19, 2026.

**Findings:** I asked why source and origin were both present, requested clearer naming, and then authorized the schema change. Codex kept source as provenance, introduced confirmed for parent confirmation, and removed origin across the client/server. This prevented confirmation from overwriting an AI food’s provenance. It added legacy-data conversion and strict boolean tests. The first test run exposed missing confirmation values in fixtures and an outdated migration expectation; Codex updated these and reran checks.

**Input 1 — verbatim exported text**

```
class MealFoodRequest(BaseModel):
    id: str = Field(min_length=1, max_length=80)
    name: str = Field(min_length=1, max_length=200)
    ingredients: list[str]
    cooking_method: FoodPreparation | None = None
    serving_note: str = ""
    traits: dict[str, Any]
    source: FoodSource
    # AI-generated with GPT-6, 2026-10-18, reviewed by Haechan Jung
    acceptance: int | None = Field(default=None, ge=0, le=3, strict=True)
    origin: FoodSource | None = None
```

**Input 2 — verbatim exported text**

```
class MealFoodRequest(BaseModel):
    id: str = Field(min_length=1, max_length=80)
    name: str = Field(min_length=1, max_length=200)
    ingredients: list[str]
    cooking_method: FoodPreparation | None = None
    serving_note: str = ""
    traits: dict[str, Any]
    source: FoodSource
    # AI-generated with GPT-6, 2026-10-18, reviewed by Haechan Jung
    acceptance: int | None = Field(default=None, ge=0, le=3, strict=True)
    origin: FoodSource | None = None

is there a valid reason that source and origin are both present here?
```

**Input 3 — verbatim exported text**

```
suggest an alternate naming
```

**Input 4 — verbatim exported text**

```
"**The distinction is valid, but the schema could be clearer.** I’d use one provenance field (`source` or `origin`) plus an explicit `confirmed` boolean if confirmation needs to be persisted. The client already has `confirmed`; overloading `source` makes these fields look redundant."

apply these changes, and make sure to leave a comment like "AI-generated with GPT-6, 2026-10-19, reviewed by Seoyeon Heo" on the modified files as it says in AGENT.md
```

#### I2-SY-CX-04 · Resolve FoodPreparation lint errors and add reviewer comments

**Session ID:** `01a1500e-de17-73a2-a730-de3431862acf` · **Model:** `gpt-6-sol` · **KST time:** 02:28:47–02:30:43, October 19, 2026.

**Findings:** I supplied Ruff I001 and UP042 diagnostics. Codex changed `server/app/models/food_enums.py` to use StrEnum, fixed spacing, and asked for the reviewer name. I supplied my name, and it added AI comments and reran checks. I requested this repair and supplied my name for the attribution comment; Codex performed the code changes. The retained log does not identify who originally implemented the enum file.

**Input 1 — verbatim exported text**

```
I001 [*] Import block is un-sorted or un-formatted
 --> app/models/food_enums.py:1:1
  |
1 | from enum import Enum
  | ^^^^^^^^^^^^^^^^^^^^^
2 |
3 | class FoodPreparation(str, Enum):
  |
help: Organize imports
  |
2 |
3 +
4 | class FoodPreparation(str, Enum):
  |

UP042 Class FoodPreparation inherits from both `str` and `enum.Enum`
 --> app/models/food_enums.py:3:7
  |
1 | from enum import Enum
2 |
3 | class FoodPreparation(str, Enum):
  |       ^^^^^^^^^^^^^^^
4 |     RAW_UNHEATED = "raw"
5 |     BOILED = "boiled"
  |
help: Inherit from `enum.StrEnum`

Found 2 errors.
[*] 1 fixable with the `--fix` option (1 hidden fix can be enabled with the `--unsafe-fixes` option).

fix the lint error
```

**Input 2 — verbatim exported text**

```
Seoyeon Heo
```

**Cross-session reflection:** Asking Codex to inspect, explain, and obtain my confirmation helped me control deletions. My explicit distinction between food-item traits and rejection reasons protected unrelated data. My concurrent DTO edits temporarily disrupted an earlier change; my recheck prompt led to an agent repair. I learned to coordinate changes across DTOs, ORM models, client mappings, stored data, and migrations, and to distinguish passing tests from a completed database upgrade.

**Takeaway:** I found the Figma agent effective for small, repetitive changes when I specified both the scope and a clear design reference. I will continue using it for this work while retaining control of design decisions. I will also retain complete prompts and output evidence, coordinate concurrent schema edits, and distinguish migration creation from database application.

### Doyeon Kim

**Contributor:** @2022-16228@snu.ac.kr  · **Tool:** cursor, figma,codex · **Model:** figma (not recorded), cursor (grok 4.6 high), codex (luna)

#### DY-01  — task / feature

- DY-01
    - **Date / tool / model:** October 15, 2026, tool: cursor, model: grok 4.6 high
    
    **Context supplied:** I had to make the part G section for the meal history tab. The prompt was given to provide a clean code that is a representative code for the figma and notion page given. 
    
    **Original prompt — paste verbatim**
    
    ```
    **“**Take a look at the part G in the page layer ‘luna wireframe (FG)’. We want to build meal log portion of the app. To enter this app, you click the ‘meal log’ on the bottom navigation menu. The calendar should be at the top, each day on the calendar is clickable (only can click one date a time). If you click on the calendar, it triggers the filter to get the logged records that was logged on that date. It fetches a get API call. you can also search for the food by filtering on the frontend.Different color on the log has different meaning on the calendar (for example, the darkest blue is 3+ logged). If you click on the record, it opens a meal details page, that’s a stack. Here it will fetch the meal data with get api call. Meal detail page should have before and after image if it exists and then food and response section. If the person has a ‘continue’ review button on the top, it means that they didn’t finish the review yet. If they click that button, it will lead to the page they didn’t finish. In the food response page, if you click ‘linked suggestions’, it will open up the corresponding suggestions outlined in figma. You can delete a meal by clicking the top right 3 button. That will call a delete api endpoint. Use the notion and figma to help you. Write clean code by looking through the code base and write it in REACT NATIVE.  Write both frontend and backend code to get the feature working and test. Make a plan for this.” 
    ```
    
    **AI output / evidence:** 
    
    - a clean code (however, there was some issues)
    
    **Human review / errors:** 
    
    - the design element was a bit off. It didn’t follow the figma’s font weight and bolding weight.
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    you didn't follow the figma. For example, the bolding of the heading should be less than the other sub bolding.
    ```
    
    **Revision result:** 
    
    - it provided the right bolding weight for the heading
    
    **Manual edits:** 
    
    - furthur edits were performed if the color or a certain font was off
    
    **Benefit / limitation:** 
    
    - benefit: gives a clean code efficiently
    - limitation: doesn’t follow exact design
- DY-02
    - **Date / tool / model:** October 16, 2026, tool: cursor , model: grok 4.6 high
    
    **Context supplied:** 
    
    - we found that the current figma design fonts are all too small. Instead of manually changing the figma font that will take too long, i wanted the cursor to automatically increase the font size
    
    **Original prompt — paste verbatim**
    
    ```
    font size needs some change. Look at the figma screenshot. You are not following the standard desing. for exapmle, the header "Continue logging" is not bolded, same for the Oct 12 breakfast. A lot of them doeson't follow the conventional figma. foro the meal log calednar, the 'g' gets cut off beacuse the padding is very small. The figma font should be increased by +3px for the heading and the rest, the bolding should be maximum 1.5px weight. fix this
    
    ```
    
    **AI output / evidence:** 
    
    - it was clear that the font has increased
    
    **Human review / errors:** 
    
    - even the font was changed, because of the change in font, the paddings were covered that made the design weird. I had to prompt another in order to let the design fit the aesthetic
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    some things to change: in the top seetion, its covered becasue the padding has to be there to make sure all the text are visible. make sure you follow a conventional ios looking. for the top banner for the 'resume button' Resume word is not even clearly shown . it shows as "resum" and "e" is cut. same for the 'rolled oomelet. follow the screenshot's design (only thing thats different from the screenshot is the blue button of the resume. keep the blue same. also when i click the meal record, it doesn't lead to the meal food card. make sure everything works the waythey are supposed to me. 
    ```
    
    **Revision result:** 
    
    - the ai output: “The continue card was too tight, so Resume lost the last letter and Rolled omelet was clipped. That row now matches the screenshot: more padding, a full iOS-height pill, and the button no longer shrinks. The button stays blue.”
    - it looked better and fit the figma plan
    
    **Manual edits:** 
    
    - there was no manual edits after this
    
    **Benefit / limitation:** 
    
    - benefit: it was fast that the font size has increased
    - limitation: it needed human review since because of the font increase, the padding had some issue.
- DY-03
    - **Date / tool / model:** October 13, 2026, tool: cursor, model: grok 4.6 high
    
    **Context supplied:** 
    
    - the technical document of the feature e and f was made (technical document = 기술 명세서). In order to save time, i had the agent help me craft the figma
    
    **Original prompt — paste verbatim**
    
    ```
    Please design the onboarding flow in the Figma file linked below. The file already contains a page with the existing screens and a completed panel to use as a visual reference. Please review the existing page and use the completed panel as the design reference. Create the onboarding screens needed to cover the full flow, including all relevant steps and states. Keep the new screens consistent with the reference panel’s layout, colors, typography, spacing, components, and overall visual style. Please make the screens clear and easy to follow, and arrange them in the order a user would experience them. Reuse existing components where possible, and include any necessary buttons, input fields, navigation, and supporting text so the flow feels complete. If a step or detail is not specified, use your judgment while staying consistent with the existing design. Please keep the work organized on the existing page and label the screens clearly so they’re easy to review
    ```
    
    **AI output / evidence:** 
    
    - it generated the figma link using the technical document as the support
    
    **Human review / errors:** 
    
    - however, since there was lack of panels that didn’t show the design logic clearly. i had to give the manual prompt telling what specific panels were missing
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    in here, can you makae more panels 1. when. the person clicks log out-> the alert panel 2. when the person tries to upload a photo, give 3 selection: 1. choose from photo gallery 2. take right now 
    ```
    
    **Revision result:** 
    
    - the panels were created according to my feedback.
    
    **Manual edits:** 
    
    - However, there had to me more manual edits such as creating the panels if the agent did not understand or generate the panel clearly according to the technical document and notion
    
    **Benefit / limitation:** 
    
    - benefit: fast and clear if it has a figma and technical document that the cursor agent can use
    - limitation: it still lacked the logic. Maybe it was lack of depth in the technical document but sometimes the logic was flawed (unlike what i thought)

### Jaemin Kim

**Contributor:** @김재민

### JM-01 — To vet an example server before bootstrapping `./server`

**Date / tool / model:** 10.10. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the `server_example/` directory and the repository docs (the AI read them itself)

**Original prompt — paste verbatim**

```
server_example을 예시로 삼아 swpp-2026-rproject-team-08에 ./server를 bootstrap하려고 해.

그 전에 server_example에서 ./server에 들어가기 부적절한 내용들을 걸러내려고 해. 점검해 줘.
```

- **AI output / evidence:** The AI inspected the example's directory structure and docs and listed content unsuitable for `./server`. The server skeleton and docs that came out of this and the following design prompts were merged in PR #5 (`eaa5ccf`).

**Human review / errors:** I decided which items to apply and asked to edit in `server_example` first and move everything at the end.

**Benefit / limitation:** A quick audit of a large example tree before copying it.

### JM-02 — To question HTTP status codes inside domain errors

**Date / tool / model:** 10.10. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the bootstrapped server code and `docs/architecture.md`

**Original prompt — paste verbatim**

```
도메인 예외가 HTTP 상태 코드를 들고 있는 건 뭐가 안 맞는 것 같은데 어떻게 생각해
```

- **AI output / evidence:** The AI agreed ("맞지 않습니다") and pointed out that `EmailAlreadyExistsError` carried `status_code = 409`, and that `entities.py` imported `core.exceptions`, which imported FastAPI, so the document's claim that entities are pure Python was false.

**Human review / errors:** I used this as the starting point for the error design in JM-04.

**Benefit / limitation:** The AI found a contradiction between code and documentation that I had only sensed.

### JM-03 — To push back on an over-structured layout

**Date / tool / model:** 10.14. / Claude Code / Claude Sonnet 5.5

**Context supplied:** earlier prompts in the same session about repositories, entities, and aggregate roots

**Original prompt — paste verbatim**

```
orms를 따로 쓰는 건 별로 관행적이지는 않나? 괜히 너무 DDD를 강조했나... ./api, ./core, ./features ./orms 이런 형태로 정리하는 경우는 별로 없나?
```

- **AI output / evidence:** The AI admitted it had stressed DDD too much for the project's size and compared three common FastAPI layouts (layered, feature-based, DDD-style) in a table. The structure was then cut back to `features/` plus `models/` (`server/docs/architecture.md`, PR #5).

**Human review / errors:** The earlier proposal (repositories, entities, aggregate roots) was too heavy for a four-person project. The question came after about 20 prompts of back-and-forth on 10.14.

**Benefit / limitation:** The discussion converged, but the over-engineered start cost a long design session.

### JM-04 — To decide where the HTTP status of an error is defined

**Date / tool / model:** 10.14. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the AI's proposal that `AppError` also inherits `ValueError` and a central handler looks up the status code

**Original prompt — paste verbatim**

```
아니 상태 코드 정책은 router.py에서 정의되길 원하는데.
```

- **AI output / evidence:** The AI first said a custom `APIRoute` could do it, but built a throwaway prototype in the scratchpad before proposing, because `include_router` does not copy custom route attributes.

**Human review / errors:** The first proposal (central handler holding the mapping) contradicted the requirement. About ten prompts were needed to settle the design.

**Revised prompt — paste verbatim if applicable**

```
error_body는 status_code, error_code와 details로 정리하면 좋겠고. 각 Service나 Validator에서는 클래스만 달리 정의된 에러(필요하면 에러에 내용을 넣어 던져줄 수는 있겠음)를 raise하기만 하면 됐으면 좋겠고. Router 단에서 각각의 에러를 어떻게 포장해서 내보낼지 정리할 수 있으면 좋겠어.
```

- **Revision result:** The restated three constraints (response body fields, services only raise classes, router decides the packaging) produced the `@error_specs` declarations and `ErrorMappedRoute` in `server/app/api/errors.py` (PR #5).

**Benefit / limitation:** Writing the constraints as a list worked better than correcting the proposal piece by piece.

### JM-05 — To set up CI/CD from GitHub Actions to EC2 and RDS

**Date / tool / model:** 10.17. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the existing server code; the AI first inspected CI and deploy files in the repository

**Original prompt — paste verbatim**

```
이제 AWS EC2와 Postgres RDS에 Github Actions 이용해 CI/CD 파이프라인 연결하려고 해.
```

Follow-up prompt:

```
잠깐. 그전에 환경변수는 어떻게 해야할까?
```

- **AI output / evidence:** The AI wrote the CI and CD workflows, `server/deploy/deploy.sh`, and `server/docs/deploy.md`, and gave step guides for creating the AWS resources (PR #8, `d065826`).

**Human review / errors:** I created the AWS resources and registered the Parameter Store values by hand and reported back the results. The follow-up prompt changed the order: environment variables were designed before the workflow.

**Benefit / limitation:** The pipeline and its documentation were produced in one session; the AWS-side setup still needed human execution.

### JM-06 — To triage a Copilot review of the deploy script

**Date / tool / model:** 10.17. / Claude Code / Claude Sonnet 5.5

**Context supplied:** two pasted Copilot review comments on `server/deploy/deploy.sh` (omitted here)

**Original prompt — paste verbatim**

```
내가 커밋하고 푸시했어.

다음 Copilot AI Review가 왔는데, 어떻게 생각해?
```

- **AI output / evidence:** The AI agreed with both comments but called the severity of the first ("every deployment fails") overstated because it depends on the EC2 OS, and it replaced the suggested one-line `grep` for the second with a check that does not duplicate the secret rules already in `Settings`. Fixed in `180cfa1`.

**Human review / errors:** Both defects were in the script the AI had written (the `export` lines placed before `#!/bin/bash`, and no check for missing required parameters). They were found by Copilot, not by the AI or by tests.

**Benefit / limitation:** The AI judged the review comments instead of accepting them; the original script was wrong.

### JM-07 — To fix the wording of a coding rule

**Date / tool / model:** 10.18. / Claude Code / Claude Sonnet 5.5

**Context supplied:** `server/README.md` and `server/AGENTS.md`

**Original prompt — paste verbatim**

```
server/README.md랑 AGENTS.md에 복잡한 dict 반환 시에는 가급적 dataclass 사용이 권장된다는 내용 작성해 줘.
```

- **AI output / evidence:** The AI added the dataclass recommendation to both files.

**Human review / errors:** The first wording mentioned `frozen=True` and could be read as a runtime type check.

**Revised prompt — paste verbatim if applicable**

```
frozen=True는 빼고. 타입 검사를 받을 수 있다는 내용은 런타임 타입 검사로 오해받을 수 있어서 이런 여지가 없는 표현이면 좋겠어.
```

- **Revision result:** Both files were rewritten in one pass. The README now says the recommended form makes field names and types visible in the code and helps IDE completion and spotting key typos while reading or writing code (PR #10, `b84716a`).

**Benefit / limitation:** Naming the exact misreading to avoid was enough.

### JM-08 — To design a LangGraph template and place the LLM client

**Date / tool / model:** 10.18. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the `suggestions` feature and `docs/architecture.md` (read by the AI)

**Original prompt — paste verbatim**

```
이제 langgraph workflow를 suggestions 쪽에 추가하려고 해. 다른 사람이 또 langgraph를 추가하려고 할 때, 기반으로 쓸 수 있는 코드를 작성하려고 하는 거야. 어떻게 모범 코드를 짜면 좋을까?
```

Follow-up prompt:

```
llm.py는 core에서 두는 게 정말 맞나?
LangSmith 추적도 정말 안 켜는 게 맞아? 관찰하고 싶으면 어떻게 해?
```

- **AI output / evidence:** For the follow-up the AI said its earlier explanation had been too assertive: it had proposed `core/llm.py` without pointing out that `architecture.md` contradicts itself (a rule that single-feature code stays in the feature, and a table listing `core/llm.py`). It then gave criteria for each choice. I chose to keep the LLM client in the feature the next day (`workflow/llm.py`, PR #16, `2a3dd0f`).

**Human review / errors:** The first answer was overconfident; the follow-up questions exposed it.

**Benefit / limitation:** The AI was able to correct itself when challenged, but did not raise the documentation conflict by itself.

### JM-09 — To define what the ingredient tool returns

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the preceding prompt, "사실 validation에는 child가 알러지 있는 ingredient가 들어가지는 않는가, 이런 걸 따지기 위한 로직이 들어가야 돼."

**Original prompt — paste verbatim**

```
아 tool에 search_available_ingredients를 둬야 해. 그래서 특정 ingredient가 available한지 여부를 확인하도록
```

- **AI output / evidence:** The AI searched the repository, found that "available" only appears as the rejection reason `ingredient_unavailable`, and asked which of two meanings was intended before designing the tool.

**Human review / errors:** The wording was my own misstatement (a yes/no check), not an AI error.

**Revised prompt — paste verbatim if applicable**

```
아냐. 아이에게 쓸 수 있는 재료들만 반환하는 거야. 그래서 도구와 validation에서 둘 다 검증하는 식으로 할 거야.
```

- **Revision result:** The AI designed the tool as a filter that returns only usable ingredients (first defense) and `validation.py` as an always-run check (second defense), with the restrictions passed by the server and not by the LLM (PR #16).

**Benefit / limitation:** Stating what the tool returns and where the second check lives removed the ambiguity.

### JM-10 — To verify model facts before use

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the AI's previous report, which said it had not verified the model ID and mentioned a possible function-calling constraint taken from a third-party page

**Original prompt — paste verbatim**

```
잠만 Model ID랑 reasoning_effort 관련 다시 한 번 확인해 봐
```

- **AI output / evidence:** The AI checked the provider documentation; the model name existed and the function-calling constraint was documented. The model was later switched to OpenRouter on request, and the tool was removed (see JM-13).

**Human review / errors:** I asked for the check instead of using the unverified value.

**Benefit / limitation:** The AI flagged its own uncertainty, which made the check cheap (one prompt).

### JM-11 — To correct how partial edits are marked

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the root `AGENTS.md` rule on AI-generated markers; the AI was editing part of `server/AGENTS.md`

**Original prompt — paste verbatim**

```
문서 일부만 바꾸는 경우는 해당 부분에 주석 별도로 달아야 해.
```

(This text was my reason for rejecting a file edit.)

- **AI output / evidence:** The rejected edit changed the date in the file-top marker. Afterwards partial edits carry a separate marker above the edited part, for example in `server/AGENTS.md`.

**Human review / errors:** The AI broke a repository rule it had read.

**Benefit / limitation:** Rejecting the edit with a one-line reason was enough to fix the behavior for the rest of the work.

### JM-12 — To ask whether the generated node structure is idiomatic

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the first version of the nodes and tools in `workflow/` (just before, I had asked whether the tools could be created separately instead of through one `make_tools` factory)

**Original prompt — paste verbatim**

```
node를 이렇게 만드는 게 일반적인가? llm을 config나 context로 주입받거나 하지는 않나?
```

- **AI output / evidence:** The AI checked the installed LangGraph version before answering and then moved the model into a `context_schema`, so that nodes became module-level functions taking `Runtime[SuggestionContext]` (`workflow/state.py`, `workflow/nodes.py`, PR #16).

**Human review / errors:** None recorded.

**Benefit / limitation:** Asking "is this common?" led the AI to verify against the installed library.

### JM-13 — To specify the recommendation logic

**Date / tool / model:** 10.19. (original) and 10.23. (revised) / Claude Code / Claude Sonnet 5.5

**Context supplied:** the existing suggestion code and the `SafeFood`, `UserProfile`, and review models

**Original prompt — paste verbatim**

```
일단 지금은 LLM을 통해 food["id"], food["name"] 별로 what_to_try, why_this_may_help, serving_tip을 반환하도록 해보는 거 어때. 그리고 mock tool도 하나 두자. 왜냐하면 bootstrap 코드가 돼야하기 때문에...방안 제안을 해줄래?
```

- **AI output / evidence:** The AI proposed a graph with an agent loop and a mock tool, then implemented it (PR #16). The model received only each food's id and name.

**Human review / errors:** I noticed the thin input on 10.23. by asking "어떤 음식인지에 대한 정보 없이?" while the AI was explaining its own code.

**Revised prompt — paste verbatim if applicable**

```
추천 로직을 어떻게 할지 설명해 줄게.
1. 이 user가 잘 먹었던 음식(safe_foods)을 불러옴.
2. 이 user의 user_profile에서 restriction들, 그리고 잘 못 먹었던 음식, 재료들도 불러옴.
3. user가 선택한 targets의 특징들 중 일부를 safe_foods 방향으로 살짝 바꾸어 추천하도록 LLM에게 지시하여 추천을 받아옴.
  이 때 LLM에게 들어가는 지시에서, 사용할 수 있는 재료의 리스트를 주고, 이 밖의 재료는 사용하면 안 되도록 지시해야 함.
4. 그렇게 LLM으로부터 받은 결과물을 반환함.
```

- **Revision result:** The AI added `queries.py` and `inputs.py`, extended the prompt and state, and removed the tool and the agent loop after my answers ("1. 안 B가 맞아. 2. 도구 제거해도 돼."). 20 files changed (`42b9621`). A real-model run returned suggestions that passed validation on the first attempt.

**Benefit / limitation:** Listing the data sources and the instruction content gave the AI enough to build the whole flow; the first version had been built from too little context

### Haechan Jung

**Contributor:** @정해찬 / 학생 / 컴퓨터공학부

#### I2-HC-01 · Publishing the testing document and CI fixes

**Date / tool / model:** 2026/10/23 (KST) · ChatGPT (6 Astra)

**Context supplied:** Client CI and lint fixes were ready to commit. A local draft of the test responsibilities and schedule needed to be published in the repository’s Testing Document Wiki. Its relative repository links would not work as intended on the Wiki.

**Original prompt**

```
이제 CI랑 lint 수정 커밋하고, draft 내용도 Testing Document Wiki에 반영해줘. 단, 지금 링크가 상대 경로로 적혀 있는데 wiki에 올리는 거 감안해서 이 부분은 링크 제대로 먹게 수정해.
```

**Output / evidence:** The assistant committed and pushed the CI and lint fixes as `98a24c7`. It published the draft in the Testing Document Wiki, replaced seven relative repository links with absolute links, and checked the published page. It reported 193 passing tests, a passing type check and lint check, and one remaining pre-existing lint warning. The local draft was left uncommitted. The code changes are in PR #19.

**Review / lesson:** Naming the publication destination and the link problem made the request specific enough for the assistant to finish and check the Wiki page. I could review the commit, published document, and test results separately; I did not measure time saved.

#### I2-HC-02 · Correcting the screen-by-screen structure of the Suggestion spec

**Date / tool / model:** 2026/10/16-17, Codex, ChatGPT (6 Sol)

**Context supplied:** The Suggestion specification was being rewritten to follow a reference format. Each screen needed to describe its default content, condition-dependent states, and button actions within that screen.

**Original prompt**

```jsx
제시해줬던 레퍼런스와 같은 형식으로 깔끔하게 다시 작성해.
```

**Revised prompt**

```jsx
노션 기준으로 Saved Suggestion -> 홈 - saved suggestion tab까지는 수정했어. 이 아래가 묶어놓은 게 각 화면에 대해서 어떤 버튼을 누르면 어떻게 되고, 어떤 버튼은 어떤 상태에서 보이고 이런 식으로 나뉘어야 되는데, 그냥 니맘대로 Remove도 따로 떼어놓고 개판으로 작성했네;  위에도 한 번에 수정해야 돼.
각 화면에 대해 default 하위에는 기본적으로 보여야 하는 것들을 작성하고, 어떤 상태일 때에는 어떤 게 어떻게 된다는 내용을 상태 밑에 만들고, 어떤 버튼을 누르면 어떻게 된다는 내용을 동작 밑에 만들어. 일단 바텀시트부터 그 하위 내용들을 이거에 맞게 수정해.
```

Output / evidence: After the original prompt, the assistant said it had reorganized the specification, but the user found actions such as Remove separated from their screens. After the revised prompt, it reorganized the five screens from the bottom sheet onward into default, state, action, and error sections, and moved Remove and Record a Try into the relevant screens. The result is in the Suggestion specification: https://app.notion.com/p/her-she-y-personal/3fb582b3bbeb8011a0fcea9c02a42701

Review / lesson: “Follow the reference format” did not define where each behavior belonged. I had to correct the home section myself and then specify the grouping rule and starting screen. Naming both made the next edit more targeted.

#### **I2-HC-03 · Correcting the Suggestion layout after Figma review**

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The updated Figma design and Suggestion implementation were available for comparison.
Original prompt

```jsx
너 FIgma 디자인 대조해본 거 맞음?? 왜 saved suggestions가 아래에 붙어있고 suggestion saved는 상단에 뜨냐? 제대로 수정해
```

Output / evidence: After an earlier claim of design review, the user found that Saved Suggestions and the saved notice were misplaced. The assistant moved the list below its heading and the notice with Undo below the card, checked the web layout, and ran nine related tests. The correction was committed as 2674d7d in PR #7.
Review / lesson: The first review missed a visible layout mismatch. A direct comparison in the web preview revealed it and gave the assistant two specific positions to correct.

#### I2-HC-04 · Drafting the Suggestion specification

Date / tool / model: 2026/10/16 (KST) · ChatGPT (6 Sol)
Context supplied: The team's specification template and Suggestion Figma screens.
Original prompt (excerpt):

```jsx
네 목표는 내가 직접 노션에 기능 명세서 페이지를 바로 만들 수 있도록, 어떤 내용을 어떤 식으로 구조화하면 되는지를 담은 markdown 문서를 만드는 거야.
```

Output / evidence: The assistant drafted a page-based Suggestion specification with screen descriptions, states, actions, Figma references, and a QA appendix. Later prompts changed its structure and placed the revised content in Notion.
Review / lesson: The first draft gave a reviewable starting point, but screen grouping and navigation details still required human correction.

#### I2-HC-05 · Applying PR #7 review feedback

Date / tool / model: 2026/10/18 (KST) · ChatGPT (6 Sol)
Context supplied: Two PR #7 review points about DTOs and class responsibilities.
Original prompt:

```jsx
“1, 2는 각각의 커밋으로 반영해. github 답변은 내가 달 거니까 달지 마. 이후에 이거 외에도 DTO / Class 관련해서 비슷하게, 책임 분리 면에서 신경쓸 부분이 있으면 찾아보고 제안해.”
```

Output / evidence: The assistant made separate commits 84e7d35 and 1941044, reported 56 server tests and lint passing, and left the GitHub reply to me.
Review / lesson: Separating the two fixes into commits and reserving the reply for me made the changes easier to inspect.

#### I2-HC-06 · Scoping shared data models

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Several implemented features needed consistent client models and server DTOs.
Original prompt:

```jsx
“가장 중요한 것들만 해보자. 보호자 계정, 식이 정보, safe food는 나중에 해도 되잖아. 식사, 음식 항목, 재료, 식후 리뷰, 섭취 결과, 어려움 기록, 추천, 추천 근거, 추천 링크에 대해서만 해보자. Draft를 관리해야 되는 것들을 정리하고, 각각 app에서 사용하는 모델을 어떻게 결정할지 제안하는 문서를 작성해줘.”
```

Output / evidence: The assistant limited docs/model.md to nine core concepts and added related architecture notes; this turn changed documentation only.
Review / lesson: Explicitly narrowing the entity list prevented the model design from expanding to unrelated account and dietary data.

#### I2-HC-07 · Auditing implementation against model.md

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Integration work was in progress; model.md said childId should be attached by the Provider.
Original prompt (excerpt):

```jsx
“현재까지 통합된 상황을 확인해보고, uncommitted 코드가 무엇을 통합인지 확인, 코드에 문제점이 없는지 확인해줘. … 지금은 클라이언트에서도 [childId를] 들고 다닌다.”
```

Output / evidence: The assistant identified unfinished Review and Suggestion integration, childId propagation, and possible compatibility issues with older local data. It reported 85 client passes, two failures and one skip, plus 92 server passes. No code was changed in that audit.
Review / lesson: Comparing the actual worktree with the written model exposed gaps before additional integration edits.

#### I2-HC-08 · Establishing the client testing baseline

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client test suite on main before reorganizing tests.
Original prompt (excerpt):

```jsx
“이 세션의 목적: frontend 테스트를 정리하고, 테스팅 문서를 작성한다. 1. 현재 main 브랜치의 client 테스트가 어떻게 짜여 있는지 파악하고 … Unit Test, Integration Test, E2E Test로 테스트를 구분한다.”
```

Output / evidence: The assistant inventoried 18 test files and reported 102 passing tests with one skip; it found no E2E tests. This was a read-only baseline.
Review / lesson: The baseline made later test moves and additions measurable.

#### I2-HC-09 · Separating client Unit and Integration tests

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client suite was mixed and needed consistent commands and shared setup.
Original prompt:

```jsx
“체크아웃해서 우선 Unit·Integration 테스트 분리, 공통 설정 정리, 종류별 실행 명령 통일까지만 진행해줘. test:unit, test:integration으로 할 필요는 굳이 없을듯.”
```

Output / evidence: The assistant reorganized the suite into 71 Unit and 32 Integration tests, with 102 passes and one skip overall; type and test lint checks passed at that point.
Review / lesson: A limited first step allowed the directory structure and commands to be checked before writing more tests.

#### I2-HC-10 · Restructuring the Suggestion draft around screens

Date / tool / model: 2026/10/16 (KST) · ChatGPT (6 Sol)
Context supplied: The first specification placed long conditions and actions in a form that was hard to scan.
Original prompt (excerpt):

```jsx
“야 생각해봐, 저렇게 조건이랑 동작 쭉 적어두면 사람이 읽기 불편하겠지? [reference] 이거 참고해서 다시 만들어봐.”
```

Output / evidence: The assistant split the draft into screen-level sections, shortened long tables, and grouped click results, cancellation, and errors under their screens.
Review / lesson: The reference and the specific readability problem guided a substantial document restructure.

#### I2-HC-11 · Moving the Suggestion spec into Notion

Date / tool / model: 2026/10/16 (KST) · ChatGPT (6 Sol)
Context supplied: A Markdown draft existed and I supplied the exact Notion page as the destination.
Original prompt (excerpt):

```jsx
“[보완], [화면] 표시도 싹 다 지워. 그냥 명세서 내가 읽어보고 검토할 거야. [Suggestion Notion page] 여기에 바로 작성해. 이미지는 넣을 필요 없고, 피그마 링크는 네가 마크다운에 써놓은대로 넣어.”
```

Output / evidence: After access was provided in the same conversation, the assistant placed the specification in Notion with 16 screen toggles and 32 Figma links. Images were added only after a later instruction.
Review / lesson: The destination and exclusions made the publishing step reviewable without silently adding design assets.

#### I2-HC-12 · Adding entry and exit flows to Suggestion scope

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The scope listed only actions inside Suggestion and omitted transitions to other features.
Original prompt (excerpt):

```jsx
“진입점과 이 기능이 호출하는 다른 화면/기능에 관한 이야기도 있어야 할 것 같아. 피드백 반영해서 여기에 새로 들어갈 내용을 bullet point text로 만들어.”
```

Output / evidence: The assistant supplied bullets for entry after Meal Review, the Suggestions menu, Saved Suggestions, Meal History, Meal Check-in, and navigation from Tried dates back to Meal Review.
Review / lesson: Calling out missing boundaries made the specification cover how the feature connects to the rest of the app.

#### I2-HC-13 · Correcting swipe behavior in the wireframes

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The Figma D02 card flow showed button transitions but did not show the visual swipe states.
Original prompt (excerpt):

```jsx
“이 동작도 보이도록 와이어프레임에 프레임 두 개를 추가하고, 지금처럼 올바르게 선으로도 이어줘.”
```

Output / evidence: The assistant added two swipe frames and links: left red to D06 and right green to D08, plus a return to D02 if the swipe is released early.
Review / lesson: Stating direction, color, completion state, and target screen removed ambiguity from the interaction design.

#### I2-HC-14 · Applying the screen structure to earlier screens

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: After I2-HC-02, the lower screens were organized, but upper screens still used old toggles.
Original prompt:

```jsx
“위에 것들도 그렇게 바꿔줘. 그리고 문구에는 code를 걸면 더 가독성이 좋아지니까 그렇게 해. default 토글 아래에 들어 있는 것들이 아직 있는데, 필요 없으니까 빼.”
```

Output / evidence: The assistant reorganized the upper recommendation screens into default, state, action, and error sections; removed five extra toggles and applied code styling to app copy.
Review / lesson: The follow-up applied the same rule across the full specification.

#### I2-HC-15 · Adding Figma captures to the specification

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The Notion specification linked to Figma but did not show the screens inline.
Original prompt:

```jsx
“각 화면 피그마 토글이랑 word description 사이에 피그마에서 사진 캡쳐해와서 image 토글로 만들어서 넣어줘.”
```

Output / evidence: The assistant added image toggles to nine screens in Figma → image → word description order and uploaded the captures to Notion.
Review / lesson: Specifying the exact placement kept the screenshots tied to their written screen descriptions.

#### I2-HC-16 · Revising Trial and Meal Review behavior

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: Suggestion needed to handle repeat trials and use the existing Meal History review screen.
Original prompt (excerpt):

```jsx
“이미 suggestion Trial이 있는 상태에서 추가 trial을 기록하는 경우, Record a Try 대신 Add a Try … Tried / trial 날짜 칩이 여러 개 … Linked Meal Review 화면은 … Meal History에 있는 Meal Review 화면으로 연결한다.”
```

Output / evidence: The assistant updated the Notion plan: zero trials show Record a Try, existing trials show Add a Try, each Tried date links to the matching Meal Review. Horizontal scrolling remained a design proposal, not a final decision.
Review / lesson: Giving both the condition and destination prevented an unnecessary new review screen.

#### I2-HC-17 · Syncing the Notion spec into the repository

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The updated Suggestion plan was in Notion and needed to be available to code reviewers.
Original prompt:

```jsx
“이제 이 문서를 MD으로 지금 해당하는 기능의 spec.md 위치에 가져와줘.”
```

Output / evidence: The assistant created client/specs/suggestion/spec.md from the latest Notion version, checked 30 image links, added AI reviewer attribution, and passed type and lint checks. It did not commit the file in that turn.
Review / lesson: Naming the repository destination connected the living plan to implementation review.

#### I2-HC-18 · Seeding QA suggestions

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The development database had no suggestions, so the Suggestion UI could not be checked.
Original prompt:

```jsx
“DB에 추천이 하나도 안 들어 있어서 QA가 안 돼. mock 데이터 몇 개 넣어줘.”
```

Output / evidence: The assistant added six temporary suggestions: three saved with zero, one, and two trials, and three pending cards. It added linked meals and feedback and checked the web list. The temporary data disappeared on server restart.
Review / lesson: Varied trial counts made the states testable during UI review.

#### I2-HC-19 · Resolving the Suggestion PR conflict

Date / tool / model: 2026/10/18 (KST) · ChatGPT (6 Sol)
Context supplied: PR #7 conflicted with recent Meal History changes.
Original prompt:

```jsx
“conflict 해결해줘”
```

Output / evidence: The assistant resolved the conflict in 9d455f0 while retaining Meal History and Suggestion/Trial/DTO changes. It reported 47 client and 56 server tests, type and lint passing, and a conflict-free PR. It did not merge the PR.
Review / lesson: I could inspect the merge result and checks before deciding on the PR.

#### I2-HC-20 · Standardizing the top bar

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Screens had inconsistent top bar sizes and margins.
Original prompt:

```jsx
“자 이제 UI 통일부터 진행하자. Top Bar 디자인(탑 바가 들어가는 여백 등도 고려해야 함)부터 맞춰봐.”
Follow-up prompts (excerpt): “My page에서 하위 컴포넌트들이 좌우 여백이 안 맞게 됐잖아”; “Meal Check-in인 곳이랑 Meal detail인 곳이랑 상단바 디자인이랑 크기가 다른데?”
```

Output / evidence: The assistant moved descriptions and progress bars into the body and aligned measured top bars to 56px height and 24px side margins. Type check passed; existing lint issues remained. It was uncommitted at that point.
Review / lesson: Visual comparison across screens was needed after a shared UI change.

#### I2-HC-21 · Reusing the date input component

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Different screens selected dates in different ways.
Original prompt:

```jsx
“다른 날짜 입력하는 필드가 어디 있는지 나열해주고, 모두 그거 사용하게 수정해.”
```

Output / evidence: The assistant found three date-entry locations and changed Meal Check-in, Meal History, and the Home calendar to use DateField. Type check passed; browser click verification was unavailable in that turn.
Review / lesson: Listing affected screens first helped ensure the shared component was applied consistently.

#### I2-HC-22 · Making model.md usable as a field reference

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: The first model document had long status prose and unclear field definitions.
Original prompt (excerpt):

```jsx
“각 객체에 대해서 각 필드가 의미하는 걸 정리해: 타입, nullable 여부, 의미 … Draft를 어떻게 정리할지도 각 객체 아래에 적도록 수정해. 모든 설명은 짧고 간결하게.”
```

Output / evidence: The assistant rewrote docs/model.md with object-shaped fields, types, nullability, meanings, and Draft plans, and shortened the architecture note. Only documents changed; they were not committed then.
Review / lesson: Explicit field-level criteria made the document useful for DTO and client model work.

#### I2-HC-23 · Removing unnecessary model fields

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: The model list still contained fields that were not needed for the current features.
Original prompt:

```jsx
“나머지도 한 번 쭉 검토하고, 기능 구현하기 위해 자연스러운 정도 내에서 필드는 최소한으로 만들어줘.”
```

Output / evidence: The assistant simplified intake outcome to one field and removed duplicate IDs, redundant status, ingredient lists, and historical AI comparison fields. It kept fields with a stated need and updated the architecture document. No code changed in that turn.
Review / lesson: Asking for the smallest workable model reduced the schema before implementation.

#### I2-HC-24 · Splitting date types from ingredient work

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Integration changes needed to be reviewed one concept at a time.
Original prompt:

```jsx
“날짜랑 Ingredient 쪼개서 할 거야. 날짜부터 진행해.”
```

Output / evidence: The assistant added DateOnly and DateTime string aliases and applied them to meal, review, suggestion, query, and date helpers. Type and changed-file lint passed. The change was uncommitted in this turn; these aliases did not validate formats at runtime.
Review / lesson: Isolating the date change made its limited effect clear before the Ingredient edit.

#### I2-HC-25 · Introducing shared Ingredient IDs

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Date types had been reviewed and Ingredient still differed across client and server.
Original prompt:

```jsx
“커밋해. 다음으로 Ingredient 진행해.”
```

Output / evidence: The assistant committed the date work as 8a2efb7, then changed the shared Ingredient model to {id, name}, preserving IDs through meals, reviews, server storage and responses. Type and lint passed; tests were not run. The Ingredient edit remained uncommitted at that point.
Review / lesson: One reviewed commit separated the date change from the larger schema change.

#### I2-HC-26 · Dropping the legacy Ingredient format

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: The initial Ingredient edit included conversion from older string-only data.
Original prompt:

```jsx
“그럼 보존하지 않는 방향으로 다시 짜.”
```

Output / evidence: The assistant removed string conversion and name-based ID recovery, required {id, name} objects, and changed sample data. Type and lint passed; tests were not run. It did not delete stored data in this turn.
Review / lesson: This decision narrowed compatibility behavior, so old data handling had to be planned explicitly.

#### I2-HC-27 · Preparing an Ingredient data-reset migration

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Older meal data could not be read under the new Ingredient format.
Original prompt:

```jsx
“마이그레이션으로 하자. 관련 데이터 지우는 마이그레이션도 준비해.”
```

Output / evidence: The assistant prepared a migration that would clear data from eight meal, food, review, and suggestion tables while retaining accounts and schema; it also documented application steps. SQL generation and lint were checked. The migration was neither committed nor applied to a database in that turn, and its deleted data could not be restored by downgrade.
Review / lesson: The data-reset effect needed explicit review before application.

#### I2-HC-28 · Aligning FoodItem with DTO and DB models

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Ingredient integration was ready to commit; FoodItem remained inconsistent.
Original prompt:

```jsx
“커밋하고 다음 수정 진행해.”
```

Output / evidence: The assistant committed Ingredient as 45856c7, then standardized FoodItem presentation to eight values, introduced FoodItemDraft, and aligned server request/response and DB models. The FoodItem work was not committed, tests and DB migration were not run, and some server lint errors remained.
Review / lesson: The assistant reported exactly which stage was committed and which still needed review.

#### I2-HC-29 · Updating MealPhoto alone

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: MealPhoto, MealDraft, and Meal needed sequential integration.
Original prompt:

```jsx
“MealPhoto -> MealDraft -> Meal 순서로 하면 돼? 맞다면 앞부터 하나만 진행하고 검토 기다려. 아니면 다시 제안해.”
```

Output / evidence: The assistant changed MealPhoto.mimeType to string | null and shared photo validation for before/after images. Type and changed-file lint passed. It did not commit or run tests in that turn; transmission still used a URI.
Review / lesson: The one-step instruction kept the next model change out of the review scope.

#### I2-HC-30 · Committing MealPhoto and integrating MealDraft

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: MealPhoto had been reviewed.
Original prompt:

```jsx
“그래 알겠어. 커밋하고 다음 진행해.”
```

Output / evidence: The assistant committed MealPhoto as 9fcab46. It then replaced MealDraft step numbers with named constants, removed savedMealId, and aligned storage, navigation, Home/Meal History, and existing test inputs. The MealDraft changes stayed uncommitted; type and changed-file lint passed, but tests were not run.
Review / lesson: The commit boundary separated the reviewed photo model from the new draft integration.

#### I2-HC-31 · Defining client test rules

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client test suite needed a stable Unit/Integration distinction before expansion.
Original prompt:

```jsx
“먼저 test.md를 만들어서 각 종류의 테스트에 대한 일관적이고 이해하기 쉬운, 간단한 기준을 고정시켜두자. unit_test.md, integration_test.md 각각으로 연결되게 달아둬도 괜찮아.”
```

Output / evidence: The assistant created client/tests/test.md defining scope, boundary/error cases, isolation, and npm test execution. Reclassification and test expansion were left for later turns.
Review / lesson: The document gave reviewers and future agents a common rule for where tests belong.

#### I2-HC-32 · Removing an unsupported live photo test

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: A test appeared to require a real server and file upload was not implemented.
Original prompt (excerpt):

```jsx
“실제 서버가 필요하면 테스트로서 부적합하지. 서버 테스트가 뭐 말하는 거야? 그리고 아직 photo 업로드 자체가 안 구현된 거로 알고 있는데, 필요 없는 테스트면 지워.”
```

Output / evidence: The assistant removed meal-photos-live.test.cjs, retained implemented URI/photo-draft behavior checks, and clarified in test.md that Unit and Integration run without a live server. It reported 151 passing tests and zero skips.
Review / lesson: The test suite was brought back in line with implemented behavior and repeatable local execution.

#### I2-HC-33 · Adding client boundary and search tests

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: client/tests/test.md was ready and gaps remained.
Original prompt:

```jsx
“test.md 커밋하고, 이 문서에 맞게 보강 진행해”
```

Output / evidence: The assistant committed test.md as 5d1d828 and added 32 tests: 28 Unit cases for dates and edge inputs, and four Integration cases for meal list search, retry, account separation, and empty results. It reported 183 passes and no skips; the new tests remained uncommitted in that turn.
Review / lesson: Applying the written rules produced concrete new edge cases.

#### I2-HC-34 · Covering saved suggestions and onboarding flows

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The previous expansion still omitted cross-module flows.
Original prompt:

```jsx
“추천 저장·온보딩 연결 등 남은 빈틈도 test.md 기준에 맞춰 계속 보강해줘.”
```

Output / evidence: The assistant added ten Integration tests and fixed three found defects: an old-account cache response, an unhandled autosave rejection, and draft recreation after reset. It reported 193 passing tests, no skips, passing type/test lint, and an existing app lint error and warning. Changes were uncommitted then.
Review / lesson: Integration tests found behavior bugs beyond the test organization task.

#### I2-HC-35 · Measuring client test coverage

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client tests had been organized and expanded; the Testing draft needed measured results.
Original prompt:

```jsx
“그럼 c8 설정해서 Unit·Integration 각각이랑 통합 커버리지 측정하고, 결과를 Testing 문서 초안에 반영해줘. 문서는 staging하지 말고.”
```

Output / evidence: The assistant added c8 measurement and reported line coverage of 37.66% Unit, 24.69% Integration, and 45.99% combined across 199 source files, with 193 passing tests. It added commands and measurement limits to the draft and did not stage it.
Review / lesson: Separate and combined measurements showed which test layer exercised which code.

#### I2-HC-36 · Shortening the joint Testing Plan and Results

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The team needed one Client+Server testing document, following a prior team Wiki example.
Original prompt (excerpt):

```jsx
“결국엔 백엔드, 프론트 합쳐서 하나의 문서로 써야 돼. Responsibility, Schedule은 나중에 합치게 두고, Plan, Results를 훨씬 중요한 내용들만 담게 짧게 줄여줘. … 그리고 커버리지 왜 저렇게 낮은 거임?”
```

Output / evidence: The assistant condensed the draft and explained the coverage mix: rules/utilities 96.66%, data 79.75%, hooks/providers 44.26%, UI/routes 25.09%; UI/routes accounted for 58% of measured lines. Responsibility and Schedule stayed open for team input.
Review / lesson: Layer figures explained the low overall percentage more clearly than one combined number.

#### I2-HC-37 · Writing server test rules

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client had test.md; the server needed a matching standard.
Original prompt:

```jsx
“다음으로 백엔드에 대해서 같은 작업 진행할 거야. 테스트 관리하는 문서 test.md를 똑같이 서버 test 아래에 만드는 것부터 시작해.”
```

Output / evidence: The assistant created server/tests/test.md with Unit/Integration criteria, boundary cases, API/service/DB coverage, fake LLM guidance, and SQLite limitations. The existing 85 tests and Ruff passed. The document was uncommitted in that turn.
Review / lesson: A matching server guide let the two suites use comparable categories.

#### I2-HC-38 · Reclassifying and expanding server tests

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: server/tests/test.md set the standard for classification and missing cases.
Original prompt:

```jsx
“test.md 커밋하고, 이 기준에 맞춰 기존 서버 테스트를 Unit·Integration으로 재분류하고, 클라이언트처럼 구분해줘. test.md에 따르지 않게 된 부족한 테스트도 보강해줘.”
```

Output / evidence: The assistant committed test.md as 9bf4e2b, split tests into unit/ and integration/, added boundary, recommendation graph, retry, and data-preservation cases, and reported 102 Unit plus 70 Integration passes with Ruff passing. The test edits remained uncommitted then; DB checks used SQLite, not Postgres.
Review / lesson: The classification and added cases followed a written rule and exposed the DB verification limit.

#### I2-HC-39 · Creating the first Testing document draft

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The expanded client tests and bug fixes had been reviewed; the Wiki document needed a local draft first.
Original prompt:

```jsx

“커밋해. 다음으론 Testing 문서 초안을 markdown 파일로 작성해줘. 이거 검토 후에 Github Wiki로 올릴 거니까 Staging할 필요 없어”
```

Output / evidence: The assistant committed test additions and fixes as 82e5cd8, then wrote docs/testing-draft.md with Plan/Results, commands, 193 passes, and known unfinished items. It did not stage or publish the draft in that turn.
Review / lesson: Keeping the draft local allowed review before Wiki publication.

#### I2-HC-40 · Restructuring the Client Testing Plan

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The course template specified four Plan sections, and the server section was not yet ready.
Original prompt:

```jsx
“testing draft.md 주어진 템플릿에 맞게, Plan 부분을 Frameworks, Coverage goals, Scope & Exclusions, Reproducible commands로 나눠서 써줘. 각각에 client, server로 나누고, client 부분만 쓰면 됨.”
```

Output / evidence: The assistant reorganized the draft into those four headings, wrote Client content, left Server marked To be added, and did not stage the document. Numerical coverage goals still needed team agreement.
Review / lesson: The explicit template and scope kept the draft aligned with the required submission format.

#### I2-HC-41 · Measuring server coverage by test type and layer

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The server suite had been split into Unit and Integration tests.
Original prompt:

```jsx
“서버도 커버리지 측정 설정해서 Unit·Integration 각각이랑 통합, Layer별 결과를 측정하고 draft에 반영해줘. 문서는 staging하지 말고.”
```

Output / evidence: The assistant measured line/branch coverage: Unit 46.61%/23.42%, Integration 86.75%/44.94%, combined 87.46%/48.73%. Service+DB was 74.50%/17.50%. It added the measurements to the draft; 172 tests and Ruff passed, and the draft was not staged.
Review / lesson: Layer results showed the low branch coverage hidden by the combined line figure.

#### I2-HC-42 · Aligning Server documentation with Client

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client and Server sections of the Testing draft used different levels of detail.
Original prompt:

```jsx
“Server document Client랑 비슷한 형식으로 써줘”
```

Output / evidence: The assistant revised the Server Plan and Results to match Client headings, commands, result tables, and layer gaps. Unagreed server coverage targets remained TBD; the draft was not staged.
Review / lesson: Matching the two sections made one joint testing document easier to scan.

#### I2-HC-43 · Publishing the combined Testing Document

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client and Server test results and screenshots were ready for the team Wiki.
Original prompt:

```jsx
“커밋하고 update된 testing document를 Github Wiki에 올려. 그리고 draft랑 필요없는 이미지들은 지워도 됨”
```

Output / evidence: The assistant committed server coverage work as e4ffc9f, published the combined Client+Server Testing Document with two screenshots, linked it from Wiki Home and Sidebar, and removed the local draft and unused images. I2-HC-01 later updated that Wiki page again.
Review / lesson: Publishing after the measurements and checks gave the team a single reviewable testing page.

#### I2-HC-44 · Adding Client CI and rewriting the policy draft

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client suite needed automated PR checks, and the responsibility draft still mixed languages.
Original prompt:

```jsx
“클라이언트 CI 설정해줘. 문서는 처음부터 끝까지 영어로 다시 써”
```

Output / evidence: The assistant added a Client CI workflow and rewrote the draft in English. Local tests (193) and type checking passed, but lint failed because an existing account screen imported the API directly. The workflow and draft were not committed in that turn.
Review / lesson: Running CI commands locally exposed a lint failure before the workflow was finalized.

#### I2-HC-45 · Adding AI workflow test responsibilities

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Jaemin's AI workflow test scope needed to fit the team's responsibility table.
Original prompt (excerpt):

```jsx
“Use controlled fake LLM responses while running the real graph, tools, validation and retry logic.”
```

Output / evidence: The assistant added an AI Workflow column, shortened the Client, Server, and DB cells, and stated that fake-model workflow tests are separate from evaluating real recommendation quality.
Review / lesson: The table made ownership clear while keeping model-quality evaluation distinct from deterministic code tests.

#### I2-HC-46 · Fixing lint and correcting CI policy wording

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client CI would fail on a direct API import; the draft's PR policy wording was being revised.
Original prompt (excerpt):

```jsx
“API 직접 import로 lint 실패하는 거 수정해. Server, Client 따로 PR 파서 따로 CI 돌리는 게 아니라, 어떤 수정이든 둘 다 돈다고 draft 수정해.”
Follow-up prompt: “아 경로 필터 있으면 원래대로 돌려”
```

Output / evidence: The assistant fixed the import and reported lint, type, and 193 tests passing. The draft briefly said both suites run for all PRs, then was corrected to the existing path-filter behavior: Client changes run Client CI, Server changes run Server CI, and changes to both run both. I2-HC-01 later committed the CI/lint work.
Review / lesson: Checking the actual workflow filters prevented the documentation from asserting a policy the CI did not implement.

### Doyeon Kim

**Contributor:** @2022-16228@snu.ac.kr  · **Tool:** cursor, figma,codex · **Model:** figma (not recorded), cursor (grok 4.6 high), codex (luna)

#### DY-01  — task / feature

- DY-01
    - **Date / tool / model:** October 15, 2026, tool: cursor, model: grok 4.6 high
    
    **Context supplied:** I had to make the part G section for the meal history tab. The prompt was given to provide a clean code that is a representative code for the figma and notion page given. 
    
    **Original prompt — paste verbatim**
    
    ```
    **“**Take a look at the part G in the page layer ‘luna wireframe (FG)’. We want to build meal log portion of the app. To enter this app, you click the ‘meal log’ on the bottom navigation menu. The calendar should be at the top, each day on the calendar is clickable (only can click one date a time). If you click on the calendar, it triggers the filter to get the logged records that was logged on that date. It fetches a get API call. you can also search for the food by filtering on the frontend.Different color on the log has different meaning on the calendar (for example, the darkest blue is 3+ logged). If you click on the record, it opens a meal details page, that’s a stack. Here it will fetch the meal data with get api call. Meal detail page should have before and after image if it exists and then food and response section. If the person has a ‘continue’ review button on the top, it means that they didn’t finish the review yet. If they click that button, it will lead to the page they didn’t finish. In the food response page, if you click ‘linked suggestions’, it will open up the corresponding suggestions outlined in figma. You can delete a meal by clicking the top right 3 button. That will call a delete api endpoint. Use the notion and figma to help you. Write clean code by looking through the code base and write it in REACT NATIVE.  Write both frontend and backend code to get the feature working and test. Make a plan for this.” 
    ```
    
    **AI output / evidence:** 
    
    - a clean code (however, there was some issues)
    
    **Human review / errors:** 
    
    - the design element was a bit off. It didn’t follow the figma’s font weight and bolding weight.
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    you didn't follow the figma. For example, the bolding of the heading should be less than the other sub bolding.
    ```
    
    **Revision result:** 
    
    - it provided the right bolding weight for the heading
    
    **Manual edits:** 
    
    - furthur edits were performed if the color or a certain font was off
    
    **Benefit / limitation:** 
    
    - benefit: gives a clean code efficiently
    - limitation: doesn’t follow exact design
- DY-02
    - **Date / tool / model:** October 16, 2026, tool: cursor , model: grok 4.6 high
    
    **Context supplied:** 
    
    - we found that the current figma design fonts are all too small. Instead of manually changing the figma font that will take too long, i wanted the cursor to automatically increase the font size
    
    **Original prompt — paste verbatim**
    
    ```
    font size needs some change. Look at the figma screenshot. You are not following the standard desing. for exapmle, the header "Continue logging" is not bolded, same for the Oct 12 breakfast. A lot of them doeson't follow the conventional figma. foro the meal log calednar, the 'g' gets cut off beacuse the padding is very small. The figma font should be increased by +3px for the heading and the rest, the bolding should be maximum 1.5px weight. fix this
    
    ```
    
    **AI output / evidence:** 
    
    - it was clear that the font has increased
    
    **Human review / errors:** 
    
    - even the font was changed, because of the change in font, the paddings were covered that made the design weird. I had to prompt another in order to let the design fit the aesthetic
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    some things to change: in the top seetion, its covered becasue the padding has to be there to make sure all the text are visible. make sure you follow a conventional ios looking. for the top banner for the 'resume button' Resume word is not even clearly shown . it shows as "resum" and "e" is cut. same for the 'rolled oomelet. follow the screenshot's design (only thing thats different from the screenshot is the blue button of the resume. keep the blue same. also when i click the meal record, it doesn't lead to the meal food card. make sure everything works the waythey are supposed to me. 
    ```
    
    **Revision result:** 
    
    - the ai output: “The continue card was too tight, so Resume lost the last letter and Rolled omelet was clipped. That row now matches the screenshot: more padding, a full iOS-height pill, and the button no longer shrinks. The button stays blue.”
    - it looked better and fit the figma plan
    
    **Manual edits:** 
    
    - there was no manual edits after this
    
    **Benefit / limitation:** 
    
    - benefit: it was fast that the font size has increased
    - limitation: it needed human review since because of the font increase, the padding had some issue.
- DY-03
    - **Date / tool / model:** October 13, 2026, tool: cursor, model: grok 4.6 high
    
    **Context supplied:** 
    
    - the technical document of the feature e and f was made (technical document = 기술 명세서). In order to save time, i had the agent help me craft the figma
    
    **Original prompt — paste verbatim**
    
    ```
    Please design the onboarding flow in the Figma file linked below. The file already contains a page with the existing screens and a completed panel to use as a visual reference. Please review the existing page and use the completed panel as the design reference. Create the onboarding screens needed to cover the full flow, including all relevant steps and states. Keep the new screens consistent with the reference panel’s layout, colors, typography, spacing, components, and overall visual style. Please make the screens clear and easy to follow, and arrange them in the order a user would experience them. Reuse existing components where possible, and include any necessary buttons, input fields, navigation, and supporting text so the flow feels complete. If a step or detail is not specified, use your judgment while staying consistent with the existing design. Please keep the work organized on the existing page and label the screens clearly so they’re easy to review
    ```
    
    **AI output / evidence:** 
    
    - it generated the figma link using the technical document as the support
    
    **Human review / errors:** 
    
    - however, since there was lack of panels that didn’t show the design logic clearly. i had to give the manual prompt telling what specific panels were missing
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    in here, can you makae more panels 1. when. the person clicks log out-> the alert panel 2. when the person tries to upload a photo, give 3 selection: 1. choose from photo gallery 2. take right now 
    ```
    
    **Revision result:** 
    
    - the panels were created according to my feedback.
    
    **Manual edits:** 
    
    - However, there had to me more manual edits such as creating the panels if the agent did not understand or generate the panel clearly according to the technical document and notion
    
    **Benefit / limitation:** 
    
    - benefit: fast and clear if it has a figma and technical document that the cursor agent can use
    - limitation: it still lacked the logic. Maybe it was lack of depth in the technical document but sometimes the logic was flawed (unlike what i thought)

### Jaemin Kim

**Contributor:** @김재민

#### JM-01 — To vet an example server before bootstrapping `./server`

**Date / tool / model:** 10.10. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the `server_example/` directory and the repository docs (the AI read them itself)

**Original prompt — paste verbatim**

```
server_example을 예시로 삼아 swpp-2026-rproject-team-08에 ./server를 bootstrap하려고 해.

그 전에 server_example에서 ./server에 들어가기 부적절한 내용들을 걸러내려고 해. 점검해 줘.
```

- **AI output / evidence:** The AI inspected the example's directory structure and docs and listed content unsuitable for `./server`. The server skeleton and docs that came out of this and the following design prompts were merged in PR #5 (`eaa5ccf`).

**Human review / errors:** I decided which items to apply and asked to edit in `server_example` first and move everything at the end.

**Benefit / limitation:** A quick audit of a large example tree before copying it.

#### JM-02 — To question HTTP status codes inside domain errors

**Date / tool / model:** 10.10. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the bootstrapped server code and `docs/architecture.md`

**Original prompt — paste verbatim**

```
도메인 예외가 HTTP 상태 코드를 들고 있는 건 뭐가 안 맞는 것 같은데 어떻게 생각해
```

- **AI output / evidence:** The AI agreed ("맞지 않습니다") and pointed out that `EmailAlreadyExistsError` carried `status_code = 409`, and that `entities.py` imported `core.exceptions`, which imported FastAPI, so the document's claim that entities are pure Python was false.

**Human review / errors:** I used this as the starting point for the error design in JM-04.

**Benefit / limitation:** The AI found a contradiction between code and documentation that I had only sensed.

#### JM-03 — To push back on an over-structured layout

**Date / tool / model:** 10.14. / Claude Code / Claude Sonnet 5.5

**Context supplied:** earlier prompts in the same session about repositories, entities, and aggregate roots

**Original prompt — paste verbatim**

```
orms를 따로 쓰는 건 별로 관행적이지는 않나? 괜히 너무 DDD를 강조했나... ./api, ./core, ./features ./orms 이런 형태로 정리하는 경우는 별로 없나?
```

- **AI output / evidence:** The AI admitted it had stressed DDD too much for the project's size and compared three common FastAPI layouts (layered, feature-based, DDD-style) in a table. The structure was then cut back to `features/` plus `models/` (`server/docs/architecture.md`, PR #5).

**Human review / errors:** The earlier proposal (repositories, entities, aggregate roots) was too heavy for a four-person project. The question came after about 20 prompts of back-and-forth on 10.14.

**Benefit / limitation:** The discussion converged, but the over-engineered start cost a long design session.

#### JM-04 — To decide where the HTTP status of an error is defined

**Date / tool / model:** 10.14. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the AI's proposal that `AppError` also inherits `ValueError` and a central handler looks up the status code

**Original prompt — paste verbatim**

```
아니 상태 코드 정책은 router.py에서 정의되길 원하는데.
```

- **AI output / evidence:** The AI first said a custom `APIRoute` could do it, but built a throwaway prototype in the scratchpad before proposing, because `include_router` does not copy custom route attributes.

**Human review / errors:** The first proposal (central handler holding the mapping) contradicted the requirement. About ten prompts were needed to settle the design.

**Revised prompt — paste verbatim if applicable**

```
error_body는 status_code, error_code와 details로 정리하면 좋겠고. 각 Service나 Validator에서는 클래스만 달리 정의된 에러(필요하면 에러에 내용을 넣어 던져줄 수는 있겠음)를 raise하기만 하면 됐으면 좋겠고. Router 단에서 각각의 에러를 어떻게 포장해서 내보낼지 정리할 수 있으면 좋겠어.
```

- **Revision result:** The restated three constraints (response body fields, services only raise classes, router decides the packaging) produced the `@error_specs` declarations and `ErrorMappedRoute` in `server/app/api/errors.py` (PR #5).

**Benefit / limitation:** Writing the constraints as a list worked better than correcting the proposal piece by piece.

#### JM-05 — To set up CI/CD from GitHub Actions to EC2 and RDS

**Date / tool / model:** 10.17. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the existing server code; the AI first inspected CI and deploy files in the repository

**Original prompt — paste verbatim**

```
이제 AWS EC2와 Postgres RDS에 Github Actions 이용해 CI/CD 파이프라인 연결하려고 해.
```

Follow-up prompt:

```
잠깐. 그전에 환경변수는 어떻게 해야할까?
```

- **AI output / evidence:** The AI wrote the CI and CD workflows, `server/deploy/deploy.sh`, and `server/docs/deploy.md`, and gave step guides for creating the AWS resources (PR #8, `d065826`).

**Human review / errors:** I created the AWS resources and registered the Parameter Store values by hand and reported back the results. The follow-up prompt changed the order: environment variables were designed before the workflow.

**Benefit / limitation:** The pipeline and its documentation were produced in one session; the AWS-side setup still needed human execution.

#$## JM-06 — To triage a Copilot review of the deploy script

**Date / tool / model:** 10.17. / Claude Code / Claude Sonnet 5.5

**Context supplied:** two pasted Copilot review comments on `server/deploy/deploy.sh` (omitted here)

**Original prompt — paste verbatim**

```
내가 커밋하고 푸시했어.

다음 Copilot AI Review가 왔는데, 어떻게 생각해?
```

- **AI output / evidence:** The AI agreed with both comments but called the severity of the first ("every deployment fails") overstated because it depends on the EC2 OS, and it replaced the suggested one-line `grep` for the second with a check that does not duplicate the secret rules already in `Settings`. Fixed in `180cfa1`.

**Human review / errors:** Both defects were in the script the AI had written (the `export` lines placed before `#!/bin/bash`, and no check for missing required parameters). They were found by Copilot, not by the AI or by tests.

**Benefit / limitation:** The AI judged the review comments instead of accepting them; the original script was wrong.

#### JM-07 — To fix the wording of a coding rule

**Date / tool / model:** 10.18. / Claude Code / Claude Sonnet 5.5

**Context supplied:** `server/README.md` and `server/AGENTS.md`

**Original prompt — paste verbatim**

```
server/README.md랑 AGENTS.md에 복잡한 dict 반환 시에는 가급적 dataclass 사용이 권장된다는 내용 작성해 줘.
```

- **AI output / evidence:** The AI added the dataclass recommendation to both files.

**Human review / errors:** The first wording mentioned `frozen=True` and could be read as a runtime type check.

**Revised prompt — paste verbatim if applicable**

```
frozen=True는 빼고. 타입 검사를 받을 수 있다는 내용은 런타임 타입 검사로 오해받을 수 있어서 이런 여지가 없는 표현이면 좋겠어.
```

- **Revision result:** Both files were rewritten in one pass. The README now says the recommended form makes field names and types visible in the code and helps IDE completion and spotting key typos while reading or writing code (PR #10, `b84716a`).

**Benefit / limitation:** Naming the exact misreading to avoid was enough.

#### JM-08 — To design a LangGraph template and place the LLM client

**Date / tool / model:** 10.18. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the `suggestions` feature and `docs/architecture.md` (read by the AI)

**Original prompt — paste verbatim**

```
이제 langgraph workflow를 suggestions 쪽에 추가하려고 해. 다른 사람이 또 langgraph를 추가하려고 할 때, 기반으로 쓸 수 있는 코드를 작성하려고 하는 거야. 어떻게 모범 코드를 짜면 좋을까?
```

Follow-up prompt:

```
llm.py는 core에서 두는 게 정말 맞나?
LangSmith 추적도 정말 안 켜는 게 맞아? 관찰하고 싶으면 어떻게 해?
```

- **AI output / evidence:** For the follow-up the AI said its earlier explanation had been too assertive: it had proposed `core/llm.py` without pointing out that `architecture.md` contradicts itself (a rule that single-feature code stays in the feature, and a table listing `core/llm.py`). It then gave criteria for each choice. I chose to keep the LLM client in the feature the next day (`workflow/llm.py`, PR #16, `2a3dd0f`).

**Human review / errors:** The first answer was overconfident; the follow-up questions exposed it.

**Benefit / limitation:** The AI was able to correct itself when challenged, but did not raise the documentation conflict by itself.

#### JM-09 — To define what the ingredient tool returns

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the preceding prompt, "사실 validation에는 child가 알러지 있는 ingredient가 들어가지는 않는가, 이런 걸 따지기 위한 로직이 들어가야 돼."

**Original prompt — paste verbatim**

```
아 tool에 search_available_ingredients를 둬야 해. 그래서 특정 ingredient가 available한지 여부를 확인하도록
```

- **AI output / evidence:** The AI searched the repository, found that "available" only appears as the rejection reason `ingredient_unavailable`, and asked which of two meanings was intended before designing the tool.

**Human review / errors:** The wording was my own misstatement (a yes/no check), not an AI error.

**Revised prompt — paste verbatim if applicable**

```
아냐. 아이에게 쓸 수 있는 재료들만 반환하는 거야. 그래서 도구와 validation에서 둘 다 검증하는 식으로 할 거야.
```

- **Revision result:** The AI designed the tool as a filter that returns only usable ingredients (first defense) and `validation.py` as an always-run check (second defense), with the restrictions passed by the server and not by the LLM (PR #16).

**Benefit / limitation:** Stating what the tool returns and where the second check lives removed the ambiguity.

#### JM-10 — To verify model facts before use

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the AI's previous report, which said it had not verified the model ID and mentioned a possible function-calling constraint taken from a third-party page

**Original prompt — paste verbatim**

```
잠만 Model ID랑 reasoning_effort 관련 다시 한 번 확인해 봐
```

- **AI output / evidence:** The AI checked the provider documentation; the model name existed and the function-calling constraint was documented. The model was later switched to OpenRouter on request, and the tool was removed (see JM-13).

**Human review / errors:** I asked for the check instead of using the unverified value.

**Benefit / limitation:** The AI flagged its own uncertainty, which made the check cheap (one prompt).

#### JM-11 — To correct how partial edits are marked

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the root `AGENTS.md` rule on AI-generated markers; the AI was editing part of `server/AGENTS.md`

**Original prompt — paste verbatim**

```
문서 일부만 바꾸는 경우는 해당 부분에 주석 별도로 달아야 해.
```

(This text was my reason for rejecting a file edit.)

- **AI output / evidence:** The rejected edit changed the date in the file-top marker. Afterwards partial edits carry a separate marker above the edited part, for example in `server/AGENTS.md`.

**Human review / errors:** The AI broke a repository rule it had read.

**Benefit / limitation:** Rejecting the edit with a one-line reason was enough to fix the behavior for the rest of the work.

#### JM-12 — To ask whether the generated node structure is idiomatic

**Date / tool / model:** 10.19. / Claude Code / Claude Sonnet 5.5

**Context supplied:** the first version of the nodes and tools in `workflow/` (just before, I had asked whether the tools could be created separately instead of through one `make_tools` factory)

**Original prompt — paste verbatim**

```
node를 이렇게 만드는 게 일반적인가? llm을 config나 context로 주입받거나 하지는 않나?
```

- **AI output / evidence:** The AI checked the installed LangGraph version before answering and then moved the model into a `context_schema`, so that nodes became module-level functions taking `Runtime[SuggestionContext]` (`workflow/state.py`, `workflow/nodes.py`, PR #16).

**Human review / errors:** None recorded.

**Benefit / limitation:** Asking "is this common?" led the AI to verify against the installed library.

#### JM-13 — To specify the recommendation logic

**Date / tool / model:** 10.19. (original) and 10.23. (revised) / Claude Code / Claude Sonnet 5.5

**Context supplied:** the existing suggestion code and the `SafeFood`, `UserProfile`, and review models

**Original prompt — paste verbatim**

```
일단 지금은 LLM을 통해 food["id"], food["name"] 별로 what_to_try, why_this_may_help, serving_tip을 반환하도록 해보는 거 어때. 그리고 mock tool도 하나 두자. 왜냐하면 bootstrap 코드가 돼야하기 때문에...방안 제안을 해줄래?
```

- **AI output / evidence:** The AI proposed a graph with an agent loop and a mock tool, then implemented it (PR #16). The model received only each food's id and name.

**Human review / errors:** I noticed the thin input on 10.23. by asking "어떤 음식인지에 대한 정보 없이?" while the AI was explaining its own code.

**Revised prompt — paste verbatim if applicable**

```
추천 로직을 어떻게 할지 설명해 줄게.
1. 이 user가 잘 먹었던 음식(safe_foods)을 불러옴.
2. 이 user의 user_profile에서 restriction들, 그리고 잘 못 먹었던 음식, 재료들도 불러옴.
3. user가 선택한 targets의 특징들 중 일부를 safe_foods 방향으로 살짝 바꾸어 추천하도록 LLM에게 지시하여 추천을 받아옴.
  이 때 LLM에게 들어가는 지시에서, 사용할 수 있는 재료의 리스트를 주고, 이 밖의 재료는 사용하면 안 되도록 지시해야 함.
4. 그렇게 LLM으로부터 받은 결과물을 반환함.
```

- **Revision result:** The AI added `queries.py` and `inputs.py`, extended the prompt and state, and removed the tool and the agent loop after my answers ("1. 안 B가 맞아. 2. 도구 제거해도 돼."). 20 files changed (`42b9621`). A real-model run returned suggestions that passed validation on the first attempt.

**Benefit / limitation:** Listing the data sources and the instruction content gave the AI enough to build the whole flow; the first version had been built from too little context

### Haechan Jung

**Contributor:** @정해찬 / 학생 / 컴퓨터공학부

#### I2-HC-01 · Publishing the testing document and CI fixes

**Date / tool / model:** 2026/10/23 (KST) · ChatGPT (6 Astra)

**Context supplied:** Client CI and lint fixes were ready to commit. A local draft of the test responsibilities and schedule needed to be published in the repository’s Testing Document Wiki. Its relative repository links would not work as intended on the Wiki.

**Original prompt**

```
이제 CI랑 lint 수정 커밋하고, draft 내용도 Testing Document Wiki에 반영해줘. 단, 지금 링크가 상대 경로로 적혀 있는데 wiki에 올리는 거 감안해서 이 부분은 링크 제대로 먹게 수정해.
```

**Output / evidence:** The assistant committed and pushed the CI and lint fixes as `98a24c7`. It published the draft in the Testing Document Wiki, replaced seven relative repository links with absolute links, and checked the published page. It reported 193 passing tests, a passing type check and lint check, and one remaining pre-existing lint warning. The local draft was left uncommitted. The code changes are in PR #19.

**Review / lesson:** Naming the publication destination and the link problem made the request specific enough for the assistant to finish and check the Wiki page. I could review the commit, published document, and test results separately; I did not measure time saved.

#### I2-HC-02 · Correcting the screen-by-screen structure of the Suggestion spec

**Date / tool / model:** 2026/10/16-17, Codex, ChatGPT (6 Sol)

**Context supplied:** The Suggestion specification was being rewritten to follow a reference format. Each screen needed to describe its default content, condition-dependent states, and button actions within that screen.

**Original prompt**

```jsx
제시해줬던 레퍼런스와 같은 형식으로 깔끔하게 다시 작성해.
```

**Revised prompt**

```jsx
노션 기준으로 Saved Suggestion -> 홈 - saved suggestion tab까지는 수정했어. 이 아래가 묶어놓은 게 각 화면에 대해서 어떤 버튼을 누르면 어떻게 되고, 어떤 버튼은 어떤 상태에서 보이고 이런 식으로 나뉘어야 되는데, 그냥 니맘대로 Remove도 따로 떼어놓고 개판으로 작성했네;  위에도 한 번에 수정해야 돼.
각 화면에 대해 default 하위에는 기본적으로 보여야 하는 것들을 작성하고, 어떤 상태일 때에는 어떤 게 어떻게 된다는 내용을 상태 밑에 만들고, 어떤 버튼을 누르면 어떻게 된다는 내용을 동작 밑에 만들어. 일단 바텀시트부터 그 하위 내용들을 이거에 맞게 수정해.
```

Output / evidence: After the original prompt, the assistant said it had reorganized the specification, but the user found actions such as Remove separated from their screens. After the revised prompt, it reorganized the five screens from the bottom sheet onward into default, state, action, and error sections, and moved Remove and Record a Try into the relevant screens. The result is in the Suggestion specification: https://app.notion.com/p/her-she-y-personal/3fb582b3bbeb8011a0fcea9c02a42701

Review / lesson: “Follow the reference format” did not define where each behavior belonged. I had to correct the home section myself and then specify the grouping rule and starting screen. Naming both made the next edit more targeted.

#### **I2-HC-03 · Correcting the Suggestion layout after Figma review**

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The updated Figma design and Suggestion implementation were available for comparison.
Original prompt

```jsx
너 FIgma 디자인 대조해본 거 맞음?? 왜 saved suggestions가 아래에 붙어있고 suggestion saved는 상단에 뜨냐? 제대로 수정해
```

Output / evidence: After an earlier claim of design review, the user found that Saved Suggestions and the saved notice were misplaced. The assistant moved the list below its heading and the notice with Undo below the card, checked the web layout, and ran nine related tests. The correction was committed as 2674d7d in PR #7.
Review / lesson: The first review missed a visible layout mismatch. A direct comparison in the web preview revealed it and gave the assistant two specific positions to correct.

#### I2-HC-04 · Drafting the Suggestion specification

Date / tool / model: 2026/10/16 (KST) · ChatGPT (6 Sol)
Context supplied: The team's specification template and Suggestion Figma screens.
Original prompt (excerpt):

```jsx
네 목표는 내가 직접 노션에 기능 명세서 페이지를 바로 만들 수 있도록, 어떤 내용을 어떤 식으로 구조화하면 되는지를 담은 markdown 문서를 만드는 거야.
```

Output / evidence: The assistant drafted a page-based Suggestion specification with screen descriptions, states, actions, Figma references, and a QA appendix. Later prompts changed its structure and placed the revised content in Notion.
Review / lesson: The first draft gave a reviewable starting point, but screen grouping and navigation details still required human correction.

#### I2-HC-05 · Applying PR #7 review feedback

Date / tool / model: 2026/10/18 (KST) · ChatGPT (6 Sol)
Context supplied: Two PR #7 review points about DTOs and class responsibilities.
Original prompt:

```jsx
“1, 2는 각각의 커밋으로 반영해. github 답변은 내가 달 거니까 달지 마. 이후에 이거 외에도 DTO / Class 관련해서 비슷하게, 책임 분리 면에서 신경쓸 부분이 있으면 찾아보고 제안해.”
```

Output / evidence: The assistant made separate commits 84e7d35 and 1941044, reported 56 server tests and lint passing, and left the GitHub reply to me.
Review / lesson: Separating the two fixes into commits and reserving the reply for me made the changes easier to inspect.

#### I2-HC-06 · Scoping shared data models

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Several implemented features needed consistent client models and server DTOs.
Original prompt:

```jsx
“가장 중요한 것들만 해보자. 보호자 계정, 식이 정보, safe food는 나중에 해도 되잖아. 식사, 음식 항목, 재료, 식후 리뷰, 섭취 결과, 어려움 기록, 추천, 추천 근거, 추천 링크에 대해서만 해보자. Draft를 관리해야 되는 것들을 정리하고, 각각 app에서 사용하는 모델을 어떻게 결정할지 제안하는 문서를 작성해줘.”
```

Output / evidence: The assistant limited docs/model.md to nine core concepts and added related architecture notes; this turn changed documentation only.
Review / lesson: Explicitly narrowing the entity list prevented the model design from expanding to unrelated account and dietary data.

#### I2-HC-07 · Auditing implementation against model.md

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Integration work was in progress; model.md said childId should be attached by the Provider.
Original prompt (excerpt):

```jsx
“현재까지 통합된 상황을 확인해보고, uncommitted 코드가 무엇을 통합인지 확인, 코드에 문제점이 없는지 확인해줘. … 지금은 클라이언트에서도 [childId를] 들고 다닌다.”
```

Output / evidence: The assistant identified unfinished Review and Suggestion integration, childId propagation, and possible compatibility issues with older local data. It reported 85 client passes, two failures and one skip, plus 92 server passes. No code was changed in that audit.
Review / lesson: Comparing the actual worktree with the written model exposed gaps before additional integration edits.

#### I2-HC-08 · Establishing the client testing baseline

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client test suite on main before reorganizing tests.
Original prompt (excerpt):

```jsx
“이 세션의 목적: frontend 테스트를 정리하고, 테스팅 문서를 작성한다. 1. 현재 main 브랜치의 client 테스트가 어떻게 짜여 있는지 파악하고 … Unit Test, Integration Test, E2E Test로 테스트를 구분한다.”
```

Output / evidence: The assistant inventoried 18 test files and reported 102 passing tests with one skip; it found no E2E tests. This was a read-only baseline.
Review / lesson: The baseline made later test moves and additions measurable.

#### I2-HC-09 · Separating client Unit and Integration tests

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client suite was mixed and needed consistent commands and shared setup.
Original prompt:

```jsx
“체크아웃해서 우선 Unit·Integration 테스트 분리, 공통 설정 정리, 종류별 실행 명령 통일까지만 진행해줘. test:unit, test:integration으로 할 필요는 굳이 없을듯.”
```

Output / evidence: The assistant reorganized the suite into 71 Unit and 32 Integration tests, with 102 passes and one skip overall; type and test lint checks passed at that point.
Review / lesson: A limited first step allowed the directory structure and commands to be checked before writing more tests.

#### I2-HC-10 · Restructuring the Suggestion draft around screens

Date / tool / model: 2026/10/16 (KST) · ChatGPT (6 Sol)
Context supplied: The first specification placed long conditions and actions in a form that was hard to scan.
Original prompt (excerpt):

```jsx
“야 생각해봐, 저렇게 조건이랑 동작 쭉 적어두면 사람이 읽기 불편하겠지? [reference] 이거 참고해서 다시 만들어봐.”
```

Output / evidence: The assistant split the draft into screen-level sections, shortened long tables, and grouped click results, cancellation, and errors under their screens.
Review / lesson: The reference and the specific readability problem guided a substantial document restructure.

#### I2-HC-11 · Moving the Suggestion spec into Notion

Date / tool / model: 2026/10/16 (KST) · ChatGPT (6 Sol)
Context supplied: A Markdown draft existed and I supplied the exact Notion page as the destination.
Original prompt (excerpt):

```jsx
“[보완], [화면] 표시도 싹 다 지워. 그냥 명세서 내가 읽어보고 검토할 거야. [Suggestion Notion page] 여기에 바로 작성해. 이미지는 넣을 필요 없고, 피그마 링크는 네가 마크다운에 써놓은대로 넣어.”
```

Output / evidence: After access was provided in the same conversation, the assistant placed the specification in Notion with 16 screen toggles and 32 Figma links. Images were added only after a later instruction.
Review / lesson: The destination and exclusions made the publishing step reviewable without silently adding design assets.

#### I2-HC-12 · Adding entry and exit flows to Suggestion scope

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The scope listed only actions inside Suggestion and omitted transitions to other features.
Original prompt (excerpt):

```jsx
“진입점과 이 기능이 호출하는 다른 화면/기능에 관한 이야기도 있어야 할 것 같아. 피드백 반영해서 여기에 새로 들어갈 내용을 bullet point text로 만들어.”
```

Output / evidence: The assistant supplied bullets for entry after Meal Review, the Suggestions menu, Saved Suggestions, Meal History, Meal Check-in, and navigation from Tried dates back to Meal Review.
Review / lesson: Calling out missing boundaries made the specification cover how the feature connects to the rest of the app.

#### I2-HC-13 · Correcting swipe behavior in the wireframes

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The Figma D02 card flow showed button transitions but did not show the visual swipe states.
Original prompt (excerpt):

```jsx
“이 동작도 보이도록 와이어프레임에 프레임 두 개를 추가하고, 지금처럼 올바르게 선으로도 이어줘.”
```

Output / evidence: The assistant added two swipe frames and links: left red to D06 and right green to D08, plus a return to D02 if the swipe is released early.
Review / lesson: Stating direction, color, completion state, and target screen removed ambiguity from the interaction design.

#### I2-HC-14 · Applying the screen structure to earlier screens

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: After I2-HC-02, the lower screens were organized, but upper screens still used old toggles.
Original prompt:

```jsx
“위에 것들도 그렇게 바꿔줘. 그리고 문구에는 code를 걸면 더 가독성이 좋아지니까 그렇게 해. default 토글 아래에 들어 있는 것들이 아직 있는데, 필요 없으니까 빼.”
```

Output / evidence: The assistant reorganized the upper recommendation screens into default, state, action, and error sections; removed five extra toggles and applied code styling to app copy.
Review / lesson: The follow-up applied the same rule across the full specification.

#### I2-HC-15 · Adding Figma captures to the specification

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The Notion specification linked to Figma but did not show the screens inline.
Original prompt:

```jsx
“각 화면 피그마 토글이랑 word description 사이에 피그마에서 사진 캡쳐해와서 image 토글로 만들어서 넣어줘.”
```

Output / evidence: The assistant added image toggles to nine screens in Figma → image → word description order and uploaded the captures to Notion.
Review / lesson: Specifying the exact placement kept the screenshots tied to their written screen descriptions.

#### I2-HC-16 · Revising Trial and Meal Review behavior

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: Suggestion needed to handle repeat trials and use the existing Meal History review screen.
Original prompt (excerpt):

```jsx
“이미 suggestion Trial이 있는 상태에서 추가 trial을 기록하는 경우, Record a Try 대신 Add a Try … Tried / trial 날짜 칩이 여러 개 … Linked Meal Review 화면은 … Meal History에 있는 Meal Review 화면으로 연결한다.”
```

Output / evidence: The assistant updated the Notion plan: zero trials show Record a Try, existing trials show Add a Try, each Tried date links to the matching Meal Review. Horizontal scrolling remained a design proposal, not a final decision.
Review / lesson: Giving both the condition and destination prevented an unnecessary new review screen.

#### I2-HC-17 · Syncing the Notion spec into the repository

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The updated Suggestion plan was in Notion and needed to be available to code reviewers.
Original prompt:

```jsx
“이제 이 문서를 MD으로 지금 해당하는 기능의 spec.md 위치에 가져와줘.”
```

Output / evidence: The assistant created client/specs/suggestion/spec.md from the latest Notion version, checked 30 image links, added AI reviewer attribution, and passed type and lint checks. It did not commit the file in that turn.
Review / lesson: Naming the repository destination connected the living plan to implementation review.

#### I2-HC-18 · Seeding QA suggestions

Date / tool / model: 2026/10/17 (KST) · ChatGPT (6 Sol)
Context supplied: The development database had no suggestions, so the Suggestion UI could not be checked.
Original prompt:

```jsx
“DB에 추천이 하나도 안 들어 있어서 QA가 안 돼. mock 데이터 몇 개 넣어줘.”
```

Output / evidence: The assistant added six temporary suggestions: three saved with zero, one, and two trials, and three pending cards. It added linked meals and feedback and checked the web list. The temporary data disappeared on server restart.
Review / lesson: Varied trial counts made the states testable during UI review.

#### I2-HC-19 · Resolving the Suggestion PR conflict

Date / tool / model: 2026/10/18 (KST) · ChatGPT (6 Sol)
Context supplied: PR #7 conflicted with recent Meal History changes.
Original prompt:

```jsx
“conflict 해결해줘”
```

Output / evidence: The assistant resolved the conflict in 9d455f0 while retaining Meal History and Suggestion/Trial/DTO changes. It reported 47 client and 56 server tests, type and lint passing, and a conflict-free PR. It did not merge the PR.
Review / lesson: I could inspect the merge result and checks before deciding on the PR.

#### I2-HC-20 · Standardizing the top bar

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Screens had inconsistent top bar sizes and margins.
Original prompt:

```jsx
“자 이제 UI 통일부터 진행하자. Top Bar 디자인(탑 바가 들어가는 여백 등도 고려해야 함)부터 맞춰봐.”
Follow-up prompts (excerpt): “My page에서 하위 컴포넌트들이 좌우 여백이 안 맞게 됐잖아”; “Meal Check-in인 곳이랑 Meal detail인 곳이랑 상단바 디자인이랑 크기가 다른데?”
```

Output / evidence: The assistant moved descriptions and progress bars into the body and aligned measured top bars to 56px height and 24px side margins. Type check passed; existing lint issues remained. It was uncommitted at that point.
Review / lesson: Visual comparison across screens was needed after a shared UI change.

#### I2-HC-21 · Reusing the date input component

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Different screens selected dates in different ways.
Original prompt:

```jsx
“다른 날짜 입력하는 필드가 어디 있는지 나열해주고, 모두 그거 사용하게 수정해.”
```

Output / evidence: The assistant found three date-entry locations and changed Meal Check-in, Meal History, and the Home calendar to use DateField. Type check passed; browser click verification was unavailable in that turn.
Review / lesson: Listing affected screens first helped ensure the shared component was applied consistently.

#### I2-HC-22 · Making model.md usable as a field reference

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: The first model document had long status prose and unclear field definitions.
Original prompt (excerpt):

```jsx
“각 객체에 대해서 각 필드가 의미하는 걸 정리해: 타입, nullable 여부, 의미 … Draft를 어떻게 정리할지도 각 객체 아래에 적도록 수정해. 모든 설명은 짧고 간결하게.”
```

Output / evidence: The assistant rewrote docs/model.md with object-shaped fields, types, nullability, meanings, and Draft plans, and shortened the architecture note. Only documents changed; they were not committed then.
Review / lesson: Explicit field-level criteria made the document useful for DTO and client model work.

#### I2-HC-23 · Removing unnecessary model fields

Date / tool / model: 2026/10/19 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: The model list still contained fields that were not needed for the current features.
Original prompt:

```jsx
“나머지도 한 번 쭉 검토하고, 기능 구현하기 위해 자연스러운 정도 내에서 필드는 최소한으로 만들어줘.”
```

Output / evidence: The assistant simplified intake outcome to one field and removed duplicate IDs, redundant status, ingredient lists, and historical AI comparison fields. It kept fields with a stated need and updated the architecture document. No code changed in that turn.
Review / lesson: Asking for the smallest workable model reduced the schema before implementation.

#### I2-HC-24 · Splitting date types from ingredient work

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Integration changes needed to be reviewed one concept at a time.
Original prompt:

```jsx
“날짜랑 Ingredient 쪼개서 할 거야. 날짜부터 진행해.”
```

Output / evidence: The assistant added DateOnly and DateTime string aliases and applied them to meal, review, suggestion, query, and date helpers. Type and changed-file lint passed. The change was uncommitted in this turn; these aliases did not validate formats at runtime.
Review / lesson: Isolating the date change made its limited effect clear before the Ingredient edit.

#### I2-HC-25 · Introducing shared Ingredient IDs

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Date types had been reviewed and Ingredient still differed across client and server.
Original prompt:

```jsx
“커밋해. 다음으로 Ingredient 진행해.”
```

Output / evidence: The assistant committed the date work as 8a2efb7, then changed the shared Ingredient model to {id, name}, preserving IDs through meals, reviews, server storage and responses. Type and lint passed; tests were not run. The Ingredient edit remained uncommitted at that point.
Review / lesson: One reviewed commit separated the date change from the larger schema change.

#### I2-HC-26 · Dropping the legacy Ingredient format

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: The initial Ingredient edit included conversion from older string-only data.
Original prompt:

```jsx
“그럼 보존하지 않는 방향으로 다시 짜.”
```

Output / evidence: The assistant removed string conversion and name-based ID recovery, required {id, name} objects, and changed sample data. Type and lint passed; tests were not run. It did not delete stored data in this turn.
Review / lesson: This decision narrowed compatibility behavior, so old data handling had to be planned explicitly.

#### I2-HC-27 · Preparing an Ingredient data-reset migration

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Older meal data could not be read under the new Ingredient format.
Original prompt:

```jsx
“마이그레이션으로 하자. 관련 데이터 지우는 마이그레이션도 준비해.”
```

Output / evidence: The assistant prepared a migration that would clear data from eight meal, food, review, and suggestion tables while retaining accounts and schema; it also documented application steps. SQL generation and lint were checked. The migration was neither committed nor applied to a database in that turn, and its deleted data could not be restored by downgrade.
Review / lesson: The data-reset effect needed explicit review before application.

#### I2-HC-28 · Aligning FoodItem with DTO and DB models

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: Ingredient integration was ready to commit; FoodItem remained inconsistent.
Original prompt:

```jsx
“커밋하고 다음 수정 진행해.”
```

Output / evidence: The assistant committed Ingredient as 45856c7, then standardized FoodItem presentation to eight values, introduced FoodItemDraft, and aligned server request/response and DB models. The FoodItem work was not committed, tests and DB migration were not run, and some server lint errors remained.
Review / lesson: The assistant reported exactly which stage was committed and which still needed review.

#### I2-HC-29 · Updating MealPhoto alone

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: MealPhoto, MealDraft, and Meal needed sequential integration.
Original prompt:

```jsx
“MealPhoto -> MealDraft -> Meal 순서로 하면 돼? 맞다면 앞부터 하나만 진행하고 검토 기다려. 아니면 다시 제안해.”
```

Output / evidence: The assistant changed MealPhoto.mimeType to string | null and shared photo validation for before/after images. Type and changed-file lint passed. It did not commit or run tests in that turn; transmission still used a URI.
Review / lesson: The one-step instruction kept the next model change out of the review scope.

#### I2-HC-30 · Committing MealPhoto and integrating MealDraft

Date / tool / model: 2026/10/20 (KST) · ChatGPT (6 Sol / 6 Astra; turn-level model unverified)
Context supplied: MealPhoto had been reviewed.
Original prompt:

```jsx
“그래 알겠어. 커밋하고 다음 진행해.”
```

Output / evidence: The assistant committed MealPhoto as 9fcab46. It then replaced MealDraft step numbers with named constants, removed savedMealId, and aligned storage, navigation, Home/Meal History, and existing test inputs. The MealDraft changes stayed uncommitted; type and changed-file lint passed, but tests were not run.
Review / lesson: The commit boundary separated the reviewed photo model from the new draft integration.

#### I2-HC-31 · Defining client test rules

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client test suite needed a stable Unit/Integration distinction before expansion.
Original prompt:

```jsx
“먼저 test.md를 만들어서 각 종류의 테스트에 대한 일관적이고 이해하기 쉬운, 간단한 기준을 고정시켜두자. unit_test.md, integration_test.md 각각으로 연결되게 달아둬도 괜찮아.”
```

Output / evidence: The assistant created client/tests/test.md defining scope, boundary/error cases, isolation, and npm test execution. Reclassification and test expansion were left for later turns.
Review / lesson: The document gave reviewers and future agents a common rule for where tests belong.

#### I2-HC-32 · Removing an unsupported live photo test

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: A test appeared to require a real server and file upload was not implemented.
Original prompt (excerpt):

```jsx
“실제 서버가 필요하면 테스트로서 부적합하지. 서버 테스트가 뭐 말하는 거야? 그리고 아직 photo 업로드 자체가 안 구현된 거로 알고 있는데, 필요 없는 테스트면 지워.”
```

Output / evidence: The assistant removed meal-photos-live.test.cjs, retained implemented URI/photo-draft behavior checks, and clarified in test.md that Unit and Integration run without a live server. It reported 151 passing tests and zero skips.
Review / lesson: The test suite was brought back in line with implemented behavior and repeatable local execution.

#### I2-HC-33 · Adding client boundary and search tests

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: client/tests/test.md was ready and gaps remained.
Original prompt:

```jsx
“test.md 커밋하고, 이 문서에 맞게 보강 진행해”
```

Output / evidence: The assistant committed test.md as 5d1d828 and added 32 tests: 28 Unit cases for dates and edge inputs, and four Integration cases for meal list search, retry, account separation, and empty results. It reported 183 passes and no skips; the new tests remained uncommitted in that turn.
Review / lesson: Applying the written rules produced concrete new edge cases.

#### I2-HC-34 · Covering saved suggestions and onboarding flows

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The previous expansion still omitted cross-module flows.
Original prompt:

```jsx
“추천 저장·온보딩 연결 등 남은 빈틈도 test.md 기준에 맞춰 계속 보강해줘.”
```

Output / evidence: The assistant added ten Integration tests and fixed three found defects: an old-account cache response, an unhandled autosave rejection, and draft recreation after reset. It reported 193 passing tests, no skips, passing type/test lint, and an existing app lint error and warning. Changes were uncommitted then.
Review / lesson: Integration tests found behavior bugs beyond the test organization task.

#### I2-HC-35 · Measuring client test coverage

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client tests had been organized and expanded; the Testing draft needed measured results.
Original prompt:

```jsx
“그럼 c8 설정해서 Unit·Integration 각각이랑 통합 커버리지 측정하고, 결과를 Testing 문서 초안에 반영해줘. 문서는 staging하지 말고.”
```

Output / evidence: The assistant added c8 measurement and reported line coverage of 37.66% Unit, 24.69% Integration, and 45.99% combined across 199 source files, with 193 passing tests. It added commands and measurement limits to the draft and did not stage it.
Review / lesson: Separate and combined measurements showed which test layer exercised which code.

#### I2-HC-36 · Shortening the joint Testing Plan and Results

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The team needed one Client+Server testing document, following a prior team Wiki example.
Original prompt (excerpt):

```jsx
“결국엔 백엔드, 프론트 합쳐서 하나의 문서로 써야 돼. Responsibility, Schedule은 나중에 합치게 두고, Plan, Results를 훨씬 중요한 내용들만 담게 짧게 줄여줘. … 그리고 커버리지 왜 저렇게 낮은 거임?”
```

Output / evidence: The assistant condensed the draft and explained the coverage mix: rules/utilities 96.66%, data 79.75%, hooks/providers 44.26%, UI/routes 25.09%; UI/routes accounted for 58% of measured lines. Responsibility and Schedule stayed open for team input.
Review / lesson: Layer figures explained the low overall percentage more clearly than one combined number.

#### I2-HC-37 · Writing server test rules

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client had test.md; the server needed a matching standard.
Original prompt:

```jsx
“다음으로 백엔드에 대해서 같은 작업 진행할 거야. 테스트 관리하는 문서 test.md를 똑같이 서버 test 아래에 만드는 것부터 시작해.”
```

Output / evidence: The assistant created server/tests/test.md with Unit/Integration criteria, boundary cases, API/service/DB coverage, fake LLM guidance, and SQLite limitations. The existing 85 tests and Ruff passed. The document was uncommitted in that turn.
Review / lesson: A matching server guide let the two suites use comparable categories.

#### I2-HC-38 · Reclassifying and expanding server tests

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: server/tests/test.md set the standard for classification and missing cases.
Original prompt:

```jsx
“test.md 커밋하고, 이 기준에 맞춰 기존 서버 테스트를 Unit·Integration으로 재분류하고, 클라이언트처럼 구분해줘. test.md에 따르지 않게 된 부족한 테스트도 보강해줘.”
```

Output / evidence: The assistant committed test.md as 9bf4e2b, split tests into unit/ and integration/, added boundary, recommendation graph, retry, and data-preservation cases, and reported 102 Unit plus 70 Integration passes with Ruff passing. The test edits remained uncommitted then; DB checks used SQLite, not Postgres.
Review / lesson: The classification and added cases followed a written rule and exposed the DB verification limit.

#### I2-HC-39 · Creating the first Testing document draft

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The expanded client tests and bug fixes had been reviewed; the Wiki document needed a local draft first.
Original prompt:

```jsx

“커밋해. 다음으론 Testing 문서 초안을 markdown 파일로 작성해줘. 이거 검토 후에 Github Wiki로 올릴 거니까 Staging할 필요 없어”
```

Output / evidence: The assistant committed test additions and fixes as 82e5cd8, then wrote docs/testing-draft.md with Plan/Results, commands, 193 passes, and known unfinished items. It did not stage or publish the draft in that turn.
Review / lesson: Keeping the draft local allowed review before Wiki publication.

#### I2-HC-40 · Restructuring the Client Testing Plan

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The course template specified four Plan sections, and the server section was not yet ready.
Original prompt:

```jsx
“testing draft.md 주어진 템플릿에 맞게, Plan 부분을 Frameworks, Coverage goals, Scope & Exclusions, Reproducible commands로 나눠서 써줘. 각각에 client, server로 나누고, client 부분만 쓰면 됨.”
```

Output / evidence: The assistant reorganized the draft into those four headings, wrote Client content, left Server marked To be added, and did not stage the document. Numerical coverage goals still needed team agreement.
Review / lesson: The explicit template and scope kept the draft aligned with the required submission format.

#### I2-HC-41 · Measuring server coverage by test type and layer

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The server suite had been split into Unit and Integration tests.
Original prompt:

```jsx
“서버도 커버리지 측정 설정해서 Unit·Integration 각각이랑 통합, Layer별 결과를 측정하고 draft에 반영해줘. 문서는 staging하지 말고.”
```

Output / evidence: The assistant measured line/branch coverage: Unit 46.61%/23.42%, Integration 86.75%/44.94%, combined 87.46%/48.73%. Service+DB was 74.50%/17.50%. It added the measurements to the draft; 172 tests and Ruff passed, and the draft was not staged.
Review / lesson: Layer results showed the low branch coverage hidden by the combined line figure.

#### I2-HC-42 · Aligning Server documentation with Client

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client and Server sections of the Testing draft used different levels of detail.
Original prompt:

```jsx
“Server document Client랑 비슷한 형식으로 써줘”
```

Output / evidence: The assistant revised the Server Plan and Results to match Client headings, commands, result tables, and layer gaps. Unagreed server coverage targets remained TBD; the draft was not staged.
Review / lesson: Matching the two sections made one joint testing document easier to scan.

#### I2-HC-43 · Publishing the combined Testing Document

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client and Server test results and screenshots were ready for the team Wiki.
Original prompt:

```jsx
“커밋하고 update된 testing document를 Github Wiki에 올려. 그리고 draft랑 필요없는 이미지들은 지워도 됨”
```

Output / evidence: The assistant committed server coverage work as e4ffc9f, published the combined Client+Server Testing Document with two screenshots, linked it from Wiki Home and Sidebar, and removed the local draft and unused images. I2-HC-01 later updated that Wiki page again.
Review / lesson: Publishing after the measurements and checks gave the team a single reviewable testing page.

#### I2-HC-44 · Adding Client CI and rewriting the policy draft

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: The client suite needed automated PR checks, and the responsibility draft still mixed languages.
Original prompt:

```jsx
“클라이언트 CI 설정해줘. 문서는 처음부터 끝까지 영어로 다시 써”
```

Output / evidence: The assistant added a Client CI workflow and rewrote the draft in English. Local tests (193) and type checking passed, but lint failed because an existing account screen imported the API directly. The workflow and draft were not committed in that turn.
Review / lesson: Running CI commands locally exposed a lint failure before the workflow was finalized.

#### I2-HC-45 · Adding AI workflow test responsibilities

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Jaemin's AI workflow test scope needed to fit the team's responsibility table.
Original prompt (excerpt):

```jsx
“Use controlled fake LLM responses while running the real graph, tools, validation and retry logic.”
```

Output / evidence: The assistant added an AI Workflow column, shortened the Client, Server, and DB cells, and stated that fake-model workflow tests are separate from evaluating real recommendation quality.
Review / lesson: The table made ownership clear while keeping model-quality evaluation distinct from deterministic code tests.

#### I2-HC-46 · Fixing lint and correcting CI policy wording

Date / tool / model: 2026/10/23 (KST) · ChatGPT (6 Astra)
Context supplied: Client CI would fail on a direct API import; the draft's PR policy wording was being revised.
Original prompt (excerpt):

```jsx
“API 직접 import로 lint 실패하는 거 수정해. Server, Client 따로 PR 파서 따로 CI 돌리는 게 아니라, 어떤 수정이든 둘 다 돈다고 draft 수정해.”
Follow-up prompt: “아 경로 필터 있으면 원래대로 돌려”
```

Output / evidence: The assistant fixed the import and reported lint, type, and 193 tests passing. The draft briefly said both suites run for all PRs, then was corrected to the existing path-filter behavior: Client changes run Client CI, Server changes run Server CI, and changes to both run both. I2-HC-01 later committed the CI/lint work.
Review / lesson: Checking the actual workflow filters prevented the documentation from asserting a policy the CI did not implement.