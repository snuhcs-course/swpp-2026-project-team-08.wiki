# Requirements and Specifications - Iteration 4

## 1. Document Control

<aside>

**Project:** NurtureBites — Track and Plan Sustainable Meals for Autistic Children
**Team:** Team 8 (AZT)
**Version:** 4.0
**Updated:** Nov 19, 2026

</aside>

### Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| 1.0 | Oct 9, 2026 | Iteration 1 baseline: project overview, customers, competitive landscape, 24 user stories with acceptance criteria, non-functional requirements, and UI requirements. Preserved in the separate Iteration 1 document. |
| 2.0 | Oct 23, 2026 | • Started the Iteration 2 revision using PRD v2 as the primary source. Established source precedence in Section 1 and drafted Section 2 with a 200-word abstract, revised manual meal-entry flow, shared terms, and record states.<br>• Added Section 3 to define the primary caregiver customer, the child's beneficiary role, and six overlapping customer use cases. Updated Section 4 with a sourced comparison of Playful Eats, MyFitnessPal, and See How You Eat, using PRD v2's planned workflow and separating documented overlap from proposed differences.<br>• Added Section 5 with 23 Iteration 2 user stories, 73 Given–When–Then acceptance criteria, controlled difficulty-reason values, and ten open decisions. |
| 3.0 | Nov 6, 2026 | Selected and froze five key UAT user stories with 15 acceptance criteria and traceability to the existing detailed requirements. Updated Dietary Pattern and Safe Foods to the current PRD, retained Eaten / Tasted / Untouched / Unclear as the authoritative meal outcomes, and required outcomes for ingredients selected for separate review. Added confirmed decisions and a working open-decision register, and aligned profile summaries, UI rules, and UAT evaluation. |
| 3.1 | Nov 6, 2026 | Aligned allergy and dietary-restriction inputs with the predefined choices and explicit-none options. Removed catalog-search UI references and obsolete custom-entry validation states and test cases. |
| 3.2 | Nov 6, 2026 | Applied inline UAT feedback: meal logging now checks optional photo upload and per-food outcomes with optional difficulty reasons; Meal History checks calendar navigation, daily meal-log lists, and meal details. Retained the already-updated saved-suggestion retrieval and per-suggestion use-history criteria. Aligned the evaluation rules and UI traceability with the current 13 acceptance criteria. |
| 4.1 | Nov 9, 2026 | From the selected 5 user stories, applied Heuristic Evaluation feedback (QA tickets #32–#36), including same-string inputs for tags (QA#32) and generating a further suggestion after entering dismissal reasoning (#33, #34, #35, #36). |
| 4.2 | Nov 14, 2026 | Applied in-group evaluation feedback for UI/UX changes before UAT and after HE: restyling check-in and after-meal save screens; restyling before-meal check-in; difficulty-reason small UI changes. |
| 4.2.1 | Nov 18, 2026 | Removed ‘Others’ from the food-editor modal’s cooking-method dropdown. |
| 4.2.2 | Nov 19, 2026 | Clarified onboarding completion progress and Retry, removed onboarding Save & exit while retaining autosave/resume, and aligned suggestion linking with the food editor. |
| 4.2.3 | Nov 19, 2026 | Updated requirements from UAT tickets 10.2, 28.1, and 34.2: reject Safe Foods matching all three fields; remove recommendation-card Skip for now and provide Home entries to unfinished recommendation reviews; explicitly allow bookmark removal after confirmed tries while preserving meals, trials, and helpfulness. Aligned detailed acceptance criteria and UI rules. This revision records required behavior, not implementation-completion status. |
| 4.2.4 | Nov 22, 2026 | Outcome reselection keeps the current answer. Outcome definitions are not shown in the UI. Difficulty reasons remain optional for Eaten. Clarified resumed-review Back navigation. Combined after-photo confirmation with side-by-side Before/After references and aligned photo controls with Before-meal photo. Clarified onboarding None and autosave, the ten cooking methods including Other, suggestion links and Tried on check-in save, and Back after resuming a check-in. Clarified read-only access to completed reviews. |

## 2. Project Overview

### 2.1 Project Abstract

NurtureBites is a meal tracker and a navigation tool for parents of autistic children, who have difficulty figuring out whfood toheir sensory selective children every day. — It helps parents and caregivers of autistic children record meals and decide what to offer next. 

Caregivers create an account, provide data consent, and set up a child profile containing allergies, required dietary restrictions, a family dietary pattern, and Safe Foods. For each meal, they enter served foods manually, with optional ingredients, cooking methods, additional details, and acceptance levels. 

After eating, caregivers record each food as Eaten, Tasted, Untouched, or Unclear, optionally track individual ingredients, and add possible reasons for difficulty. These observations, accumulated meal history, and profile information inform personalized suggestions for practical food or preparation changes. Automatic suggestions require answered safety questions and candidates that pass every applicable restriction check; family preferences guide choices among eligible options. Caregivers can review suggestions, save ideas, dismiss unsuitable ones, and record a try when saving a linked check-in or confirming a link to an existing meal.

Meal History lets caregivers revisit meal records, resume unfinished entries, and inspect recorded responses and linked suggestions. My Page provides access to caregiver and child profile information. 

The app keeps caregiver observations, profile answers, and suggestion use distinct, supporting choices over meals while leaving the caregiver in control of what is offered and recorded for their child.

### 2.2 Core User Flow

1. **Set up the child profile.** Create a caregiver account, give data consent, and enter child basics, allergies, required dietary restrictions, a family dietary pattern, and Safe Foods.
2. **Record what was served.** Set meal details, optionally add a before-meal photo, and manually enter food items. Add ingredients, cooking methods, additional details, and food acceptance levels when useful. Review the list and save the check-in.
3. **Record what happened.** Reopen the same meal for After-meal Review, optionally add an after-meal photo, and select each food's outcome. Track ingredient outcomes separately and add possible reasons for difficulty when useful, then save the review.
4. **Review what to try next.** Open meal suggestions informed by the review, earlier meal records, and the child profile. Required restriction checks determine eligibility; family preferences guide eligible choices. Review the explanation and save or dismiss suggestions.
5. **Try a saved suggestion.** For a new meal, link the suggestion to a food and save the check-in on the server to record the try. For an existing meal, choose the meal and target in Record a try and confirm the link.
6. **Revisit and update.** Use Meal History to find meals, inspect food responses and linked suggestions, and continue unfinished entries. Use My Page to access account and child profile information; profile edits inform future suggestions.

### 2.3 Shared Terms

| Term | Meaning |
| --- | --- |
| Food / food item | One food or dish as served, with its own food-level outcome. “Food” is the usual caregiver-facing term. Example: sausage and vegetable stir-fry. |
| Ingredient | A component belonging to a served food. Bell pepper in stir-fry can have an optional, separately recorded outcome without becoming a second dish. |
| Dish / menu | A complete prepared dish or meal idea. Use this term for whole-dish recommendations rather than for an individual ingredient. |
| Food form | The food in its relevant served context, described by cooking method and additional preparation or presentation details. An ingredient retains its parent dish context. |
| Safe Food | A familiar food the caregiver reports that the child reliably accepts. Each item has a required food name and separate optional Presentation and Additional details fields. This is profile information; required restriction checks still apply. |
| Dietary Pattern | An optional, single caregiver-selected family dietary practice. It guides preferences among eligible suggestions without replacing required allergy or restriction checks. Not answered and No specific dietary pattern are distinct. |
| Food acceptance level | An optional caregiver-entered value from 0 to 3 in food details, with a higher value indicating stronger acceptance. It is distinct from the observed outcome of the current meal. |
| Meal outcome | A caregiver-entered observation: Eaten means some food was swallowed; Tasted means licked or tasted without confirmed swallowing; Untouched means neither tasted nor ate; Unclear means the caregiver cannot determine what happened. |
| Reason for difficulty | An optional caregiver-reported possible explanation, stored as a category and value. Texture also records an aspect. Reasons may be recorded for any outcome; skipping leaves the reason list empty. |
| Suggestion link / confirmed try | A draft link associates an idea with a food. A successful server save of that check-in records the try. For an existing meal, Confirm & Link Record records the try for the chosen target. |

### 2.4 Record States

These labels describe user-visible workflow states.

| Record / state | Meaning |
| --- | --- |
| Meal check-in · Draft | An unfinished entry that can be resumed. When an ongoing meal draft exists, the caregiver continues it before starting another meal. |
| Meal · Awaiting Review | The served-food check-in has been saved, but the after-meal review has not yet been completed. |
| After-meal review · Draft | Outcomes, optional reasons, and photo selections are still being entered or saved. Saving the review updates the existing meal. |
| Meal · Reviewed | Outcomes for every food and every ingredient selected for separate review have been entered, and the review save has succeeded. Unselected ingredients need no outcome. Unclear is an explicit outcome; an unanswered outcome is not equivalent to Unclear. |
| Suggestion · Saved / Dismissed | The caregiver has bookmarked or rejected an idea. Either action describes feedback, not actual use. |
| Suggestion use · Draft link / Tried | The suggestion shows Tried once the server records a try for a meal and target. A try records use of the suggestion regardless of the child's meal outcome. |

## 3. Customer

### 3.1 Primary Customer

NurtureBites is designed for parents and caregivers of autistic children who find everyday meal planning difficult because of the child's sensory sensitivities, selective eating, strong food preferences, or dietary restrictions. The primary customer is the caregiver who chooses and prepares food, observes the child's response, and keeps the meal records.

These caregivers need a practical way to remember what was served, how the child responded, and what might be worth trying next. They may already know several reliably accepted foods but need help using that knowledge alongside actual meal observations and required restrictions.

The caregiver operates the app, enters the child profile and meal information, and confirms suggestion use. The child is the beneficiary of those decisions. Profile answers represent the caregiver's stated knowledge, while meal outcomes record observations from individual meals.

### 3.2 Customer Types and Use Cases

The situations below may overlap for the same caregiver.

| Customer situation | Specific use case | Value the app provides |
| --- | --- | --- |
| Caregiver of a child who accepts a limited range of foods or particular food forms. | Record Safe Foods and their preparation details, then consider a practical ingredient or cooking change informed by previous meals. | A familiar starting point for deciding what to offer next. |
| Caregiver whose child responds differently to ingredients within the same dish. | Record the dish's overall outcome and separately record an ingredient left untouched, such as bell pepper in a stir-fry. Add a possible reason when known. | A record that preserves the difference between the dish and its individual ingredients. |
| Caregiver managing food allergies or required dietary restrictions. | Enter explicit allergy and restriction answers and keep them current so automatic suggestions can be checked against those requirements. | Required exclusions remain distinct from optional family food preferences. |
| Caregiver with limited time for meal logging. | Enter foods manually, omit optional photos and details, and resume an unfinished check-in or review. | A usable record without requiring photos or every optional field. |
| Caregiver deciding whether to try a previously saved idea. | Record its use by saving a linked check-in or by confirming a target in an existing meal. | A clear distinction between interest in an idea and an actual trial. |
| Caregiver who needs to recall earlier meal responses. | Find a past meal and inspect its foods, recorded outcomes, possible reasons, and linked suggestion. | Concrete observations to inform the next meal decision. |

Across these situations, the product supports the caregiver's judgment with organized records and explained suggestions. The caregiver remains responsible for deciding what to offer and for reporting what happened.

## 4. Competitive Landscape

### 4.1 Customer Need

NurtureBites addresses a recurring caregiver task: remember which foods and preparations the child accepted, record what happened in the latest meal, and decide what to offer next. 

It connects manually entered meal records, caregiver-reported outcomes and possible reasons for difficulty, the child's profile, and personalized suggestions.

The comparison below covers an overlapping child-feeding product and two broader meal-recording alternatives. It describes documented product features and NurtureBites' planned emphasis for Iteration 2.

### 4.2 Comparison with Existing Products

**Sources checked:** Oct 23, 2026. Competitor descriptions reflect the official product pages and developer documentation linked below. The NurtureBites column describes intended behavior and UI flows. 

| Product / comparison role | Documented features and overlap | NurtureBites' planned emphasis in Iteration 2 |
| --- | --- | --- |
| **Playful Eats**<br>Overlapping child-feeding product | • Designed for families with children aged 0–8: provides parent learning modules, food-themed games, guided food-exploration activities, recipes, and a Food Tracker for progress with target foods.<br>• It therefore overlaps with supporting food variety and keeping food-related progress records.<br>[Official site](https://www.playfuleats.org/) · [Developer's Google Play description](https://play.google.com/store/apps/details?id=com.playfuleats.playfuleats) | • Focus on caregivers of autistic children: connect actual meal-level food and ingredient outcomes and possible difficulty reasons to practical suggestions informed by the child's records.<br>• Apply required restriction checks and distinguish saving an idea from confirming its later use. |
| **MyFitnessPal**<br>Broader meal-logging alternative | • Meal Scan suggests foods from a meal photo. Users select the suggested foods, adjust serving sizes or counts, and add foods the scanner missed.<br>• This overlaps with keeping a structured record of foods in a meal.<br>[Official Meal Scanner documentation](https://support.myfitnesspal.com/hc/en-us/articles/360045761612-How-to-use-the-Meal-Scanner) | • Enter served foods manually with optional reference photos, then record Eaten, Tasted, Untouched, or Unclear for each food, with optional ingredient outcomes and possible reasons.<br>• Use those observations to inform what to try next. |
| **See How You Eat**<br>Broader photo-diary alternative | • Provides a photo food diary without calorie counting, reminders, written reflections and recipes, a progress chart, and PDF food-log sharing.<br>• This overlaps with recording meals and revisiting eating habits over time.<br>[Official product site](https://seehowyoueat.com/) | • Keep structured observations for the child's foods and ingredients alongside profile restrictions and Safe Foods.<br>• Connect reviewed meals with explained suggestions and later trial records; meal logging remains available without a photo. |

### 4.3 Planned Differences

- **Caregiver and child context:** Keep the child's allergies, required restrictions, family food preferences, and Safe Foods available as distinct inputs. Family preferences guide choices among candidates that satisfy required checks.
- **Food and ingredient observations:** Record each served food's outcome and optionally distinguish an ingredient's response within that dish. Keep the caregiver's possible explanation, such as texture or smell, linked to the relevant record.
- **Practical next steps:** Use the current review and relevant history to explain a proposed food or preparation change, including what to try and why it may help.
- **Required restriction checks:** Make automatic suggestions available only after required safety questions are answered, and display a candidate only when every applicable required check passes. Missing required information does not count as a pass.
- **Traceable follow-through:** Let caregivers save or dismiss suggestions and record a try by saving a linked check-in or confirming a link to an existing meal. Meal History provides access to the recorded responses and linked suggestion.

## 5. Functional Requirements

### 5.1 Scope, Sources, and Requirement IDs

Each user story follows **As a caregiver, I want … so that …**. Acceptance criteria use **Given–When–Then** and describe expected behavior.

### 5.1.1 Key User Stories for UAT

The five stories group existing detailed requirements into complete user goals; Existing I2-US, I2-AC, I2-NFR, and I2-UI IDs retain their iteration of origin for traceability. The 23 detailed stories remain in Sections 5.2–5.8, and all features specified in them remain implementation commitments. Detailed requirements outside the fixed UAT scope may be added, deleted, or modified in later revisions.

| Key story | User goal | Supporting detailed requirements |
| --- | --- | --- |
| UAT-US-01 | Complete account and child profile setup | I2-US-01–04 |
| UAT-US-02 | Record a meal and its after-meal responses | I2-US-05–08, 10–14 |
| UAT-US-03 | Receive and save a relevant meal suggestion | I2-US-15–17 |
| UAT-US-04 | Use a saved suggestion and record an actual try | I2-US-09, 18–19 |
| UAT-US-05 | Find and revisit meal records | Calendar browsing in I2-US-20 and meal inspection in I2-US-21 |

#### UAT-US-01 — Complete account and child profile setup

**Story:** As a caregiver, I want to create an account and complete my child's profile, so that I can begin recording meals with my child's information available.

**Acceptance criteria**

- **UAT-AC-01.1 — Given** required data-use consent has not been provided, **when** I attempt to continue, **then** further onboarding is blocked and the missing consent is identified.
- **UAT-AC-01.2 — Given** I have entered profile answers, **when** I review and edit one section, **then** its summary updates without losing answers from other sections.
- **UAT-AC-01.3 — Given** I complete the required setup inputs, **when** finishing setup succeeds, **then** the profile is saved, meal logging becomes available, and reopening the profile shows the saved answers.

#### UAT-US-02 — Record a meal and its after-meal responses

**Story:** As a caregiver, I want to record what I served and how my child responded, so that I can keep an accurate record of the same meal.

**Acceptance criteria**

- **UAT-AC-02.1 — Given** I am recording or reviewing a meal and want to attach a photo, **when** I select a supported image and save the meal or review, **then** the photo is uploaded and retained with that meal for later viewing.
- **UAT-AC-02.2 — Given** the meal's foods are available for after-meal review, **when** I record each food's outcome and optionally add one or more difficulty reasons for any food, **then** the outcomes and all added reasons are saved with their respective foods in the same meal.

#### UAT-US-03 — Receive and save a relevant meal suggestion

**Story:** As a caregiver, I want to receive an explained suggestion based on my child's records and required restrictions, so that I can choose a practical next step.

**Acceptance criteria**

- **UAT-AC-03.1 — Given** required safety questions are answered and a reviewed meal contains relevant observations, **when** a suggestion is displayed, **then** it identifies the target and an actionable change, explains its connection to supplied records, introduces no unsupported child-specific facts, and passes every applicable required restriction check.
- **UAT-AC-03.2 — Given** generation fails or receives no response within 60 seconds, **when** the failure is shown, **then** retry is available and the saved meal review remains accessible.

#### UAT-US-04 — Use a saved suggestion and record an actual try

**Story:** As a caregiver, I want to revisit a saved suggestion and link its actual use to a meal, so that I can distinguish an idea I saved from one I tried.

**Acceptance criteria**

- **UAT-AC-04.1 — Given** I have saved multiple suggestions, **when** I return to Saved Suggestions later, **then** the saved suggestions appear together in a list and I can open each one to review its full details.
- **UAT-AC-04.2 — Given** I have used a saved suggestion in a meal, **when** I explicitly record its use and later reopen that suggestion, **then** the use is saved against the relevant meal and food, and all recorded tries for that suggestion are shown together with their meal dates and links to the corresponding meal records.

#### UAT-US-05 — Find and revisit meal records

**Story:** As a caregiver, I want to browse meal logs using a calendar and open their details, so that I can review what was recorded on each day.

**Acceptance criteria**

- **UAT-AC-05.1 — Given** I open Meal History, **when** I navigate between months and years using the calendar controls, **then** the calendar displays the selected month and indicates dates with saved meal logs.
- **UAT-AC-05.2 — Given** meal logs have been saved for a date, **when** I select that date on the calendar, **then** I can view the meal logs recorded for that date.
- **UAT-AC-05.3 — Given** a date's meal logs are displayed, **when** I select a meal log, **then** I can view that meal's saved photos when available, foods, recorded ingredients, and recorded responses.

### 5.2 Account, Onboarding, and Child Profile

#### I2-US-01 — Create an account and give data consent

**Story:** As a caregiver, I want to create an account and review how my information is used, so that I can decide whether to continue setup.

- Collect caregiver full name, email address, and password separately from the child survey.
- Present personal-information collection/use consent before further onboarding.

**Acceptance criteria**

- **I2-AC-01.1 — Given** account details have been entered but required consent has not been given, **when** the caregiver attempts to continue, **then** further onboarding is blocked and the required consent is identified.
- **I2-AC-01.2 — Given** a photo is selected or explicitly saved, **when** no separate AI-processing action has been requested, **then** the app starts no AI request.

#### I2-US-02 — Enter child basics and required food restrictions

**Story:** As a caregiver, I want to enter my child's basics, allergies, and required restrictions, so that suggestions can be checked against those answers.

**Source:** PRD A.2–3 and Answer-state rules.

- Collect a child nickname and age range. Final age bands remain open as I3-OD-01 in Section 5.9.2.
- Allergy choices: Peanuts, Tree Nuts, Milk / Dairy, Eggs, Soy, Wheat, Fish, Shellfish, Sesame, and No known food allergies.
- Restrictions: Gluten-free, Casein-free, Lactose-free, or No additional dietary restrictions.
- Selecting None clears all choices in that question. Selecting another option while None is active replaces None with that option. Tapping None again leaves the question unanswered.

**Acceptance criteria**

- **I2-AC-02.1 — Given** Eggs is selected, **when** No known food allergies is selected, **then** only explicit none is stored. Selecting Eggs next replaces none with Eggs. The same rule applies to No additional dietary restrictions and its options.
- **I2-AC-02.3 — Given** the caregiver leaves either required safety question unanswered, **when** automatic suggestions are requested, **then** suggestions remain unavailable rather than treating the missing answer as no restrictions.

#### I2-US-03 — Record a Dietary Pattern and Safe Foods

**Story:** As a caregiver, I want to record my family's dietary pattern and familiar accepted foods, so that suggestions have practical starting points.

**Source:** Current PRD A.4–5 and How to use profile data; confirmed decisions I3-DEC-01 and I3-DEC-04.

- Ask “Which dietary pattern does your family follow?” with a helper explaining that the answer describes the family's intended dietary choices for the child, rather than the child's current likes or dislikes.
- Offer one single-select radio choice with its explanation: Vegan, Lacto-vegetarian, Ovo-vegetarian, Lacto-ovo vegetarian, Pescatarian, Flexitarian, or No specific dietary pattern. Start with no selection. Selecting another option replaces the previous choice.
- Preserve Not answered, No specific dietary pattern, and a selected pattern as distinct states. Save and restore the selected pattern when editing the child profile; do not infer a vegan or vegetarian diet from an unanswered question.
- Show: “We'll try to follow this dietary pattern when suggesting meals, but it may not be fully reflected in every suggestion.” The pattern is a family preference; every applicable allergy and required restriction still takes priority. Map the pattern internally to the preferences below; caregivers do not separately select food groups.
- Add each Safe Food through a form containing required Food name, optional Presentation, and optional Additional details. Examples are apple slices; sliced, mashed, or warmed; and blue bowl or cut into coins. A blank or whitespace-only name cannot be added.
- Iteration 4 addition: Reject a Safe Food if its Food name, Presentation, and Additional details all match an existing Safe Food. The same name with different details remains allowed. Apply this rule during onboarding and profile editing. On rejection, identify the duplicate and retain the entered values.
- Display each Safe Food as a separate removable tag above the form, with its name and any supplied details. Omit blank detail lines. Removing a tag removes only that food and its details. Allow multiple items; the form stays available, including before the first item is added.
- No Safe Foods Yet starts unchecked. Selecting it disables the three fields and Add; continuing submits the explicit null/no-foods answer. Preserve added items and in-progress field values in the draft so unchecking restores them.
- Onboarding saves changes automatically. Previous keeps the draft. Continue advances with added Safe Foods or the explicit no-foods answer. Keep the auto-save indication and current progress visible.
- Keep caregiver-entered profile information separate from meal observations. The system does not automatically rewrite the pattern or Safe Foods from meal outcomes.

| Dietary pattern | Plant foods | Dairy | Eggs | Seafood | Poultry / red meat |
| --- | --- | --- | --- | --- | --- |
| Vegan | Can include | Prefer to leave out | Prefer to leave out | Prefer to leave out | Prefer to leave out |
| Lacto-vegetarian | Can include | Can include | Prefer to leave out | Prefer to leave out | Prefer to leave out |
| Ovo-vegetarian | Can include | Prefer to leave out | Can include | Prefer to leave out | Prefer to leave out |
| Lacto-ovo vegetarian | Can include | Can include | Can include | Prefer to leave out | Prefer to leave out |
| Pescatarian | Can include | Can include | Can include | Can include | Prefer to leave out |
| Flexitarian | Prefer | Can include | Can include | Can include occasionally | Can include occasionally |

“Can include” means compatible with this preference, subject to all required checks; it does not require using that food group in every suggestion.

**Acceptance criteria**

- **I2-AC-03.1 — Given** apple slices and optional Presentation and Additional details have been entered, **when** Add is pressed, **then** one removable Safe Food tag retains those fields, all three inputs clear, and focus returns to Food name; blank detail lines are omitted.
- **I2-AC-03.2 — Given** Safe Foods and in-progress form values exist, **when** No Safe Foods Yet is selected and then reversed before continuing, **then** the items and form values are restored; continuing with the option active instead submits the explicit no-foods answer.
- **I2-AC-03.3 — Given** a reviewed meal records a different response to a Safe Food, **when** that review is saved, **then** the meal observation is saved without automatically changing the caregiver's Safe Foods profile.
- **I2-AC-03.4 — Given** a new Dietary Pattern question is open, **when** it is skipped, **then** its answer remains Not answered; explicitly choosing No specific dietary pattern stores that distinct answer.
- **I2-AC-03.5 — Given** Vegan is selected, **when** Pescatarian is selected instead and saved, **then** only Pescatarian remains selected and reopening its profile editor restores it.
- **I2-AC-03.6 — Given** Lacto-ovo vegetarian and an egg allergy are recorded, **when** candidates are evaluated, **then** the pattern's egg preference cannot override the required egg-allergy check.
- **I2-AC-03.7 — Given** Food name is empty or whitespace-only, **when** Add is evaluated, **then** no Safe Food can be added; a valid name permits both optional fields to remain blank, and keyboard Next only moves focus.
- **I2-AC-03.8 — Given** multiple Safe Food tags exist, **when** one is removed, **then** only that item and its details are removed; the remaining items and entry form stay available.
- **I2-AC-03.9 — Given** an existing Safe Food, **when** the caregiver attempts to add another item with the same Food name, Presentation, and Additional details, **then** no duplicate tag is created, a duplicate message is shown, and the entered values remain available for editing. (Iteration 4 addition)
- **I2-AC-03.10 — Given** an existing Safe Food, **when** another item has the same name but different Presentation or Additional details, **then** it can be added as a separate Safe Food. (Iteration 4 addition)

#### I2-US-04 — Resume and finish onboarding

**Story:** As a caregiver, I want to save progress and review my answers before finishing, so that I can complete setup without re-entering information.

**Source:** PRD A, Review the child profile and Onboarding Interaction Requirements.

- Auto-save after each step or meaningful change; restore the latest saved state after reopening.
- Provide Previous and Continue, with Skip for optional questions where appropriate. Show step text and visual progress.
- Review current in-scope profile sections and support Edit returning to the corresponding input without losing other answers.
- Finish setup saves the profile and makes meal logging available; failure retains the review and answers with Retry. Do not launch the excluded tutorial. The exact landing screen remains I3-OD-08 in Section 5.9.2 without changing the required successful-setup behavior.
- Iteration 4 addition: When Finish setup or Retry is pending, the completion control shows a spinning progress indicator, remains disabled, and repeated taps produce no extra submission. Success completes setup; failure permits retry without losing answers. Autosave and resume remain available.

**Acceptance criteria**

- **I2-AC-04.1 — Given** onboarding answers have been saved, **when** the app is closed and reopened, **then** the latest saved onboarding state is restored.
- **I2-AC-04.2 — Given** profile review is open, **when** one section is edited and the caregiver returns, **then** its summary updates and unrelated answers are retained.
- **I2-AC-04.3 — Given** Finish setup fails, **when** the failure is displayed, **then** the review and answers remain available with Retry and no false completion confirmation.
- **I2-AC-04.4 — Given** Finish setup or its Retry is tapped, **when** saving is pending, **then** the completion button shows a spinning progress indicator, remains disabled, and repeated taps produce no extra submission; success completes setup, while failure permits retry without losing answers. (Iteration 4 addition)

### 5.3 Meal Check-in

#### I2-US-05 — Start or resume the ongoing meal

**Story:** As a caregiver, I want to start a meal or continue the current draft, so that one meal is recorded consistently across steps.

**Source:** PRD B.1; Figma HomeScreen and B.1 suggestion handoff.

- Entry routes include Home, Meal Log, the empty-history action, and Record a try → Log a meal.
- Iteration 4 addition: Home also provides an entry to each meal's unfinished recommendation review, independently of an unfinished meal check-in; use the resume rules in I2-US-16.
- When an unfinished meal check-in exists, show Ongoing meal and its next step and make starting another meal unavailable.
- Back keeps the draft. Reopening restores the last unfinished screen. Back closes an open popup first.
- After Continue draft, Back returns to Ongoing Meal until the caregiver advances to a later step. Editing inputs, opening or closing a popup, or viewing a full photo does not count as advancing.
- After the first forward step, Back follows the normal step order, even at the screen where the caregiver resumed. Each new Continue draft starts this rule again.

**Acceptance criteria**

- **I2-AC-05.1 — Given** an unfinished check-in exists, **when** meal logging is opened, **then** the ongoing meal and continuation action are shown and a second new meal cannot be started.
- **I2-AC-05.2 — Given** meal details and foods have been entered, **when** the caregiver navigates back or resumes the unfinished flow, **then** the same draft and valid inputs are restored.
- **I2-AC-05.3 — Given** a caregiver has resumed a draft and stayed on that step, **when** they press Back with no popup open, **then** Ongoing Meal opens with their inputs retained.
- **I2-AC-05.4 — Given** the caregiver has advanced at least once since resuming, **when** they press Back from the food list, **then** photo confirmation opens if a photo exists, or photo selection opens otherwise. Back continues to follow the normal order on returning to the originally resumed step.

#### I2-US-06 — Set meal details with local defaults

**Story:** As a caregiver, I want to set the meal date, type, and optional setting, so that the record describes the meal I served.

**Source:** PRD B.2.

- Default the date to the draft creation date in the caregiver's timezone. Allow today or an earlier date; store meal date separately from creation time.
- Meal types: Breakfast, Lunch, Dinner, Snack. Initialize using the table below; caregivers can change the value.
- Resuming a draft or changing its date preserves the selected meal type. No separate meal-time input is defined.
- Setting starts unanswered and is optional: Home, Restaurant, School, Others.

| Local time at draft creation | Initial meal type |
| --- | --- |
| 05:00–10:59 | Breakfast |
| 11:00–14:59 | Lunch |
| 15:00–16:59 | Snack |
| 17:00–21:59 | Dinner |
| 22:00–04:59 | Snack |

**Acceptance criteria**

- **I2-AC-06.1 — Given** a new draft is created at 11:00 in the caregiver's timezone, **when** details open, **then** the date is the local creation date, Lunch is selected, and setting is unanswered.
- **I2-AC-06.2 — Given** the caregiver selected Dinner, **when** the draft is resumed or its date is changed, **then** Dinner remains selected.
- **I2-AC-06.3 — Given** a future meal date is chosen, **when** the caregiver attempts to confirm it, **then** that future date is not accepted.

#### I2-US-07 — Add, replace, or omit a before-meal photo

**Story:** As a caregiver, I want an optional meal photo, so that I can keep a visual reference while entering foods myself.

**Source:** PRD B.2 and C-1.

- Offer camera, gallery, files, preview, full view, replacement, removal, and Skip photo.
- Photo selection stays local until Save check-in or Save as Draft & Exit is explicitly selected. No automatic recognition request follows selection or saving.
- A valid replacement before food entry replaces the image. If foods already exist, explain and confirm the clearing of the food list, details, and associated mappings before replacing; retain meal details.
- Cancel or invalid replacement preserves the original photo and entries. Removing the photo leaves manual entry available.
- Supported image formats/size limits are unresolved; do not invent limits.

**Acceptance criteria**

- **I2-AC-07.1 — Given** no photo is selected, **when** Skip photo is chosen, **then** the caregiver can manually add foods and save a valid check-in.
- **I2-AC-07.2 — Given** a photo and food list exist, **when** replacement is canceled or invalid, **then** the original photo, foods, details, and mappings remain intact.
- **I2-AC-07.3 — Given** a valid replacement is confirmed after the clearing warning, **when** it is applied, **then** the old food list and associated mappings clear while meal details remain.

#### I2-US-08 — Manage served foods and ingredients

**Story:** As a caregiver, I want to add and edit served foods with optional detail, so that later outcomes refer to the correct food and form.

**Source:** PRD B.3–4 and Food items and ingredients.

- Require only a nonblank food name. Optional fields: removable ingredient chips, cooking method, additional details, and food acceptance level 0–3.
- Cooking methods: Raw, Boiled, Steamed, Pan-fried, Stir-fried, Baked, Roasted, Mashed, Blended, Other.
- Acceptance is a caregiver-entered food property; it is distinct from the current meal's outcome. Higher values indicate stronger acceptance.
- Save food updates its card; Cancel/Back/close restores the popup's opening values. Only one food card is expanded at a time.
- Ingredients belong to their served food; the same ingredient in two dishes remains two contextual entries.
- Removing a food removes its ingredients and meal-specific suggestion mappings. Undo restores the food, ingredients, and selections. Removing one ingredient retains its parent and siblings and detaches mappings to that removed target. Original saved suggestions, earlier meals, and Safe Foods remain unchanged.

**Acceptance criteria**

- **I2-AC-08.1 — Given** a blank or whitespace-only name, **when** Save food is evaluated, **then** saving is unavailable; a nonblank name permits saving with all optional fields empty.
- **I2-AC-08.2 — Given** egg appears in two served dishes, **when** one dish's ingredients are edited, **then** the other dish's egg entry is unchanged.
- **I2-AC-08.3 — Given** a food has ingredients and a suggestion mapping, **when** it is removed and Undo is selected, **then** the food, ingredients, and selections are restored; the original saved suggestion is never deleted.
- **I2-AC-08.4 — Given** acceptance is 0, **when** the food is saved, **then** 0 remains a valid recorded value rather than becoming missing or an Untouched outcome.

#### I2-US-09 — Link a saved suggestion to a food during check-in

**Story:** As a caregiver, I want to link a saved suggestion to the food I am adding or editing, so that saving the check-in records which food I served with that suggestion.

**Source:** PRD B.5 and C-4.

- Open Link a saved suggestion or Change in the food editor. The food being edited is the target. Choose one saved suggestion. Tapping the selected suggestion again keeps it selected.
- Link suggestion is disabled until a suggestion is selected. Choosing Link suggestion returns to the editor with the selected suggestion. Save food applies the link to the food card. Cancel or close keeps the card's original link.
- Within a meal, each food can have one suggestion and each suggestion can target one food. Saving the same suggestion on a different food moves the link to that food.
- The editor's × takes effect on Save food. The food card's × removes the link immediately and keeps the original saved suggestion.
- When the server saves a check-in with a linked suggestion, it records a try for that meal and food and marks the suggestion Tried.

**Acceptance criteria**

- **I2-AC-09.1 — Given** the picker is open for the current food, **when** no suggestion is selected, **then** Link suggestion is disabled. Selecting a suggestion enables it.
- **I2-AC-09.2 — Given** a suggestion is selected, **when** Link suggestion is tapped, **then** the food editor reopens with that suggestion. Save food displays the link on the food card.
- **I2-AC-09.3 — Given** a check-in contains a linked suggestion, **when** the server saves the meal, **then** the server creates a try for that meal and food and Saved Suggestions shows Tried.
- **I2-AC-09.4 — Given** a food has an existing suggestion link, **when** the caregiver selects a replacement through Change or removes the popup chip using ×, **then** Save food applies the change, while cancelling or closing the popup preserves the original link. (Iteration 4 addition)
- **I2-AC-09.5 — Given** a food card has a suggestion, **when** its × is tapped, **then** the card loses the link immediately and the suggestion remains in Saved Suggestions.
- **I2-AC-09.6 — Given** a suggestion is linked to food A, **when** the caregiver selects it in food B's editor, **then** Save food moves the link from A to B. Cancelling leaves the link on A.

#### I2-US-10 — Save the check-in or keep it as a draft

**Story:** As a caregiver, I want to save a completed food list or an unfinished draft, so that I can review the same meal after eating.

**Source:** PRD B.1–3 and C, Purpose and Entry.

- Enable Save check-in only when at least one food item exists.
- Save check-in creates the served-food record used by After-meal Review. A successful server save records a try for each linked suggestion and its food.
- Save as Draft & Exit retains the unfinished check-in and returns Home. Draft status must not imply a completed review.

**Acceptance criteria**

- **I2-AC-10.1 — Given** there are zero foods, **when** the review screen is displayed, **then** Save check-in is disabled and the screen prompts manual food entry.
- **I2-AC-10.2 — Given** at least one valid food exists, **when** check-in saving succeeds, **then** that meal is available for after-meal review with the same details, foods, ingredients, and suggestion attachment.
- **I2-AC-10.3 — Given** an unfinished check-in, **when** Save as Draft & Exit succeeds, **then** Home is opened and continuing restores the draft rather than creating a second meal.

### 5.4 After-meal Review

#### I2-US-11 — Review the existing meal with an optional after photo

**Story:** As a caregiver, I want to reopen a meal and optionally add an after photo, so that my observations stay with the original meal.

**Source:** PRD C, Purpose and Entry; C-1.

- For a meal awaiting review, Add after-meal review from check-in, Home, or History opens the existing meal and resumes its unfinished draft if one exists.
- A completed review is read-only in the app. Meal details show the available photos, food and separately tracked ingredient outcomes, and recorded difficulty reasons.
- Opening After-meal Review again for the same meal shows the completion screen.
- Camera/gallery/files → Check your photo → Use this photo → manual outcomes. Check your photo combines after-photo confirmation and before/after references in one screen. Continue without photo goes directly to outcomes.
- Show Before meal on the left and After meal on the right, with a label for each image. If the before photo is missing, show a labeled placeholder and allow continuation. Each available image can be enlarged independently.
- Display Replace photo and Remove photo side by side, matching the Before-meal photo controls. These actions affect only the after photo.
- Replace photo opens a source-selection sheet with camera, gallery, files, and Cancel, matching the Before-meal replacement sheet. Canceling the sheet or photo selection, or selecting an invalid image, preserves the current photo and review inputs.
- Successful replacement updates only the after photo. Removal clears only the after photo and returns to photo selection. Both actions preserve the existing meal, foods, food and ingredient outcomes, separate ingredient selections, and difficulty reasons.
- Save as Draft & Exit retains the review and photo selections. Normal Back navigation from outcomes returns to Check your photo when an after photo exists, otherwise to photo selection. The resumed-review Back rules remain applicable.

**Acceptance criteria**

- **I2-AC-11.1 — Given** a saved check-in without an after photo, **when** Continue without photo is chosen, **then** outcome entry opens for the same meal.
- **I2-AC-11.2 — Given** an after photo and entered review data exist, **when** replacement succeeds, is canceled, or fails, or the photo is removed, **then** the existing meal, foods, outcomes, ingredient selections, and difficulty reasons remain intact. Successful replacement changes only the after photo. Cancellation or failure preserves the current photo. Removal clears only the after photo and opens photo selection.
- **I2-AC-11.3 — Given** an unfinished review draft was saved, **when** that meal is reopened, **then** the unfinished outcomes, complete reasons, and photo selections are restored.
- **I2-AC-11.4 — Given** an unfinished review has been resumed without advancing to a later step, **when** Back is selected, **then** the caregiver returns to the screen that opened the review. Changing inputs, opening/closing a popup, or enlarging a photo does not count as advancing.
- **I2-AC-11.5 — Given** the caregiver has advanced at least once after resuming, **when** Back is selected, **then** navigation follows the normal previous-step order, even after returning to the originally resumed step. Reopening the review starts a new resume session with no advancement history.
- **I2-AC-11.6 — Given** a valid after photo is selected, **when** Check your photo opens, **then** Before meal appears on the left and After meal on the right. A missing before photo has a labeled placeholder, and each available photo can be enlarged independently. Use this photo opens manual outcomes directly.
- **I2-AC-11.7 — Given** Check your photo is open, **when** Replace photo is selected, **then** the same source-selection sheet pattern as Before-meal photo opens. Cancel closes the sheet and preserves the photo and review inputs.

#### I2-US-12 — Record food and optional ingredient outcomes

**Story:** As a caregiver, I want to record what happened to each food and selected ingredients, so that the meal captures both whole-dish and ingredient responses.

**Source:** PRD C-2 and B.4 for the flow; confirmed decision I3-DEC-02 retains this specification's meal-outcome labels and meanings over conflicting PRD wording.

- Each food starts unanswered and accepts one outcome. Selecting the same outcome again keeps it selected; selecting a different outcome replaces the previous selection. This also applies to separately tracked ingredient outcomes. Every food and every ingredient selected for separate review must have an explicit outcome before Continue is enabled.
- Eaten: observed swallowing of some food. Tasted: licked/tasted without confirmed swallowing. Untouched: neither tasted nor ate, even if handled, smelled, or moved. Unclear: cannot determine what happened.
- Outcome definitions remain in this specification only; the outcome screen does not display definitions or provide a definition helper.
- Selecting an ingredient chip adds its own outcome row beneath its parent; deselection stops separate tracking. Do not copy the dish outcome automatically to ingredients.
- Add a food and Edit reuse the food popup without leaving the meal. A food's acceptance level remains separate from these outcomes.
- Selecting ingredients for separate review is optional. Once selected, each ingredient requires its own Eaten / Tasted / Untouched / Unclear answer. Unselected ingredients require no answer. Removing an ingredient from separate tracking removes that response row without changing its parent food or other ingredient responses. Save & exit remains available for an incomplete draft.

**Acceptance criteria**

- **I2-AC-12.1 — Given** one food outcome is unanswered, **when** the caregiver attempts to continue, **then** continuation is blocked until it is explicitly answered; no automatic Unclear value is stored.
- **I2-AC-12.2 — Given** pasta was eaten and bacon was untouched, **when** the caregiver records Pasta = Eaten and selects Bacon for separate tracking, **then** Bacon = Untouched is retained under that pasta without changing the dish outcome.
- **I2-AC-12.3 — Given** a food or separately tracked ingredient has a selected outcome, **when** the caregiver selects the same outcome again, **then** the outcome remains selected; selecting a different outcome replaces it without changing other rows.
- **I2-AC-12.4 — Given** the caregiver opens the outcome screen, **when** outcome choices are displayed, **then** Eaten / Tasted / Untouched / Unclear labels are shown without outcome definitions or a definition-helper control.
- **I2-AC-12.5 — Given** every food has an outcome but a selected ingredient is unanswered, **when** Continue is evaluated, **then** Continue remains disabled until that ingredient is answered or removed from separate tracking; no Unclear answer is assigned automatically.
- **I2-AC-12.6 — Given** all foods and selected ingredients have outcomes, **when** other ingredients remain unselected, **then** those unselected ingredients do not block Continue.
- **I2-AC-12.7 — Given** a review is incomplete, **when** Save & exit is used, **then** the draft retains its answers and separate-tracking selections and can be resumed without being marked Reviewed.

#### I2-US-13 — Add optional possible reasons for difficulty

**Story:** As a caregiver, I want to record possible reasons for a food's difficulty, so that future suggestions can use my observations without treating them as certain causes.

**Source:** PRD C-3.

- Show foods and separately tracked ingredients with recorded outcomes, including Eaten and Unclear. Reasons are optional for every outcome.
- Add multiple removable reasons to each target. Store category and mapped value; Texture also stores aspect.
- Changing category or Texture aspect resets incompatible pending values while retaining complete added reasons.
- Skipping with no reasons leaves an empty list rather than inventing Not sure. Back/resume retains outcomes and completed reasons.
- Use the controlled mappings in Section 5.5. The final Texture aspect is What the inside feels like, as specified in the current PRD. Only the encoding of Not sure remains open; see I3-OD-04 in Section 5.9.2.

**Acceptance criteria**

- **I2-AC-13.1 — Given** an omelet is Eaten, **when** the caregiver adds Color = Yellow as a possible difficulty, **then** the reason is stored against that omelet without changing Eaten.
- **I2-AC-13.2 — Given** Texture → How hard it feels → Hard is selected, **when** Add is chosen, **then** category, aspect, and value are stored together; changing aspect clears only the incompatible pending value.
- **I2-AC-13.3 — Given** Other is selected with empty custom text, **when** Add is evaluated, **then** that incomplete reason cannot be added.
- **I2-AC-13.4 — Given** no reasons were entered, **when** Skip is chosen, **then** the review continues with an empty reason list and no inferred Not sure entry.

#### I2-US-14 — Save or retry the after-meal review

**Story:** As a caregiver, I want a clear save result and recovery path, so that my observations are retained even if saving fails.

**Source:** PRD C-4.

- Save outcomes, optional reasons, and available photos against the existing meal.
- While pending, show Saving this Review, retain the draft, disable duplicate save submission, and allow Return back to edit.
- A late save response must not overwrite newer edits.
- Only confirmed success shows the saved status and meal summary, with View Meal Suggestions or Return to Home for now.
- If submission fails, the unfinished review keeps its photos and answers. The caregiver can retry or return to edit the draft. Retry submits the review for the same meal.

**Acceptance criteria**

- **I2-AC-14.1 — Given** a review save is pending, **when** the screen is shown, **then** saving status appears, duplicate submission is prevented, and returning to edit preserves the inputs.
- **I2-AC-14.2 — Given** a save fails, **when** Retry later succeeds, **then** one existing meal receives the review and the retained draft supplies its outcomes, reasons, and selected photos.
- **I2-AC-14.3 — Given** the caregiver returned to edit and changed an outcome, **when** an earlier save response arrives, **then** it does not overwrite the newer edit.
- **I2-AC-14.4 — Given** saving succeeds, **when** the success screen opens, **then** it shows the actual meal summary and routes to suggestions or Home. Reopening the review flow for that meal shows the same completion screen.

### 5.5 Controlled Reason Values

These values are transcribed from PRD C-3. Display spelling may be normalized consistently, but must not change meaning. This is the permitted vocabulary for I2-US-13, not a list of inferred child traits.

| Category | Mapped values |
| --- | --- |
| Food Smells | Fruit-like; Fresh herb or leafy smell; Mushroom-like; Toasted or browned smell; Sweet-smelling, like vanilla or caramel; Milk, butter, or cheese-like; Meaty or broth-like; Egg- or cabbage-like smell; Sea or seafood-like; Aged or fermented-food smell; Warm or sharp spice smell; Cool mint-like smell; Smoke- or char-like smell |
| Tastes | Sweet; Salty; Sour; Bitter; Savory, rich taste |
| Food Arrangement | Evenly distributed; Unevenly distributed; Clustered; Other |
| Ingredient Pieces Size | Fine; Small; Large |
| Serving Temperature | Hot; Warm; Cool / chilled; Room temperature |
| Colors | Red; Yellow; Green; Brown; White; Others |
| Not sure | Category is offered; value/encoding rule remains I3-OD-04 in Section 5.9.2 |
| Other within a value menu | Non-empty caregiver text where that menu offers Other |

| Texture aspect | Mapped values |
| --- | --- |
| How hard it feels | Soft; Firm; Hard |
| How it breaks when bitten | Crumbly; Crunchy; Brittle |
| How much chewing it needs | Tender; Chewy; Tough |
| How much it sticks | Non-sticky; Sticky; Gummy |
| How springy it feels | Springy; Rubbery |
| How thick a liquid feels | Fluid; Thin; Thick; Viscous |
| How moist it feels | Dry; Moist; Juicy; Wet |
| How oily it feels | Non-fatty; Oily; Greasy |
| How grainy it feels | Grainy; Gritty; Sandy; Mealy; Powdery |
| How dense it feels | Dense; Airy |
| How the surface feels | Smooth; Rough; Bumpy; Crusty; Fuzzy |
| What the inside feels like | Fibrous; Fleshy; Layered; Spongy |

### 5.6 Personalized Recommendations and Saved Suggestions

#### I2-US-15 — Apply required checks before suggesting food

**Story:** As a caregiver, I want suggestions checked against every required restriction, so that conflicting or unverified candidates are withheld.

**Source:** PRD A.3 Recommendation rules and Recommendation Priority; linked PRD D for the recommendation workflow.

- Require explicit answers to both safety questions. An unanswered question pauses automatic suggestions.
- Apply all requirements together. Use reviewed ingredient data before generation and validate all proposed ingredients again before display, including sauces, coatings, and composite ingredients.
- Each applicable check returns Pass, Conflict, or Unknown. Display only candidates for which every required check passes; missing data remains Unknown.
- Gluten-free checks mapped gluten sources and product-specific verification when needed. Casein-free checks casein/caseinates and product composition. Lactose-free requires confirmed lactose-free ingredients/products; it does not satisfy milk-allergy or casein-free checks.
- After eligibility, use the current review, relevant same-food/form observations, accumulated meal context, and Safe Foods to choose practical changes. The Dietary Pattern mapping in I2-US-03 guides eligible choices; it does not override a required restriction check.
- Apply caregiver profile edits to future generation; do not automatically modify profile answers.

**Acceptance criteria**

- **I2-AC-15.1 — Given** one required ingredient check is Unknown, **when** a candidate is validated, **then** it is withheld even if its other checks pass.
- **I2-AC-15.2 — Given** both milk allergy and lactose-free requirements are recorded, **when** a lactose-free candidate fails milk-allergy checking, **then** it is withheld.
- **I2-AC-15.3 — Given** a dish's main ingredient passes but its sauce conflicts, **when** the candidate is validated for display, **then** the entire candidate is withheld.
- **I2-AC-15.4 — Given** the caregiver updates a required restriction, **when** a future suggestion is generated, **then** validation uses the updated answer rather than the previous profile value.

#### I2-US-16 — Choose targets and review explained suggestions

**Story:** As a caregiver, I want to select meal foods and read an explained next step, so that I can decide what to try.

**Source:** Linked PRD D, Before recommendation completion, Change Foods, Completed recommendations, and Common rules; PRD A/C for personalization inputs.

- Show meal date/type, target foods, Change Foods, Back, and generation progress. Apply results together only after valid results for all requested targets are available.
- No network, no response within 60 seconds from generation start, zero results, missing results, an invalid food ID, or blank required body text produces a generation-failure state with Retry. Retry requests suggestions for the selected foods; the saved meal review remains intact.
- Re-entry restores progress directly: show the next unprocessed card or All Suggestions Reviewed rather than restarting generation. When After-meal Review changes, regenerate recommendations. If the source meal is deleted or inaccessible, prevent entry to its recommendation flow and return Home; retained saved suggestions follow I2-US-18.
- Change Foods allows one to three selected foods. At three, disable unselected choices. Update is disabled for zero selections or the same selection set, and enabled for a changed set of one to three.
- Cancel, close, background tap, downward dismissal, or system Back discards temporary choices and restores the preceding card, face, and scroll position.
- Update closes the sheet and generates only for newly added foods. Show cards for the final target set; removing a target does not delete its already saved suggestion.
- Show one card at a time with position, food name, What to try, Why this may help, Serving tip, and a food-details hint. Tap flips between the suggestion and FOOD DETAILS: Ingredients, Cooking method, and Linked reason for recommendation. Long body text scrolls vertically.
- On app restart, restore committed targets and card-processing state, beginning on the card front; do not restore temporary sheet choices.
- Initial target-selection and evidence-sufficiency rules remain open as I3-OD-05 in Section 5.9.2. This does not relax the frozen requirements for grounded explanations, required checks, or truthful generation failure.

**Acceptance criteria**

- **I2-AC-16.1 — Given** three foods are selected, **when** Change Foods is open, **then** additional choices are disabled until one is deselected; Update remains disabled for an unchanged set or zero selections.
- **I2-AC-16.2 — Given** target selections were edited temporarily, **when** Cancel or another sheet-dismissal route is used, **then** existing targets, card face, and scroll position are restored.
- **I2-AC-16.3 — Given** generation fails after a review was saved, **when** the failure screen appears, **then** Retry is offered and the saved meal review remains available.
- **I2-AC-16.4 — Given** a generation request has no response after 60 seconds, or returns zero/missing results, an invalid food ID, or blank required text, **when** completion is evaluated, **then** generation fails and no partial set is presented as a successful result.
- **I2-AC-16.5 — Given** all requested targets have valid results, **when** generation completes, **then** the complete result set is applied together; tapping a card flips between its recommendation and corresponding food details.
- **I2-AC-16.6 — Given** target A has a saved suggestion and the target set changes from A/B to B/C, **when** Update suggestions is applied, **then** only C requires new generation, the displayed targets become B/C, and A's saved suggestion remains in Saved Suggestions.
- **I2-AC-16.7 — Given** some cards were processed before leaving or restarting the app, **when** recommendations reopen, **then** committed targets and processing states are restored at the next unprocessed card's front; if all were processed, the completion screen opens.
- **I2-AC-16.8 — Given** the meal's after-meal review has changed, **when** recommendations are revisited, **then** recommendations are regenerated; if the source meal is deleted or inaccessible, entry instead returns Home.
- **I2-AC-16.9 — Given** a meal has unprocessed suggestions, **when** the caregiver returns to Home, including after restarting the app, **then** an entry to that meal's unfinished recommendation review is available and opens the next unprocessed card; once all suggestions are processed, that meal no longer appears in this entry. (Iteration 4 addition)

#### I2-US-17 — Save, dismiss, skip, and undo suggestion actions

**Story:** As a caregiver, I want to keep useful suggestions and dismiss unsuitable ones, so that the saved list reflects ideas I want to revisit.

**Source:** Linked PRD D, Completed recommendations, All Suggestions Reviewed, and Common rules.

- Provide save/dismiss buttons and right/left swipe equivalents. An incomplete swipe returns the card and hint to their original state.
- Dismissal first opens an in-card reason selector without saving a reason. Reasons allow multiple independent selections: restriction conflict; child dislikes the food/form; family preferences; too much preparation; hard-to-get ingredient; already tried. Done requires at least one selected reason; Skip completes dismissal without reasons.
- Save or completed dismissal commits the action and advances to the next card with confirmation and Undo. Skip for now returns Home without recording a bookmark, dismissal, or confirmed trial. This explicit route takes precedence over the source's conflicting skipped-review completion wording; see I3-DEC-07.
- Undo reverses actions one at a time in reverse order, returning to the restored card's front at the top. Undoing dismissal clears its reasons. Undoing save cancels only a bookmark newly created by that action; pre-existing saves and separately recorded trials are retained.
- Leaving the screen or closing the app clears Undo history but preserves committed processing states. A failed save/dismiss/Undo retains the preceding state and Undo history.
- All Suggestions Reviewed provides Saved Suggestions and Back to Meal; show Undo only if history exists. Back to Meal preserves processing state. With applicable processing history, Undo/system Back from completion reverses the last applicable action. Skip for now follows the Home route in I3-DEC-07.
- Saving, dismissing, or choosing Already tried as a dismissal reason does not create a confirmed trial.
- Iteration 4 addition: Recommendation cards provide Save and Dismiss, with no Skip for now action. Leaving through Back or closing the app retains unprocessed suggestions without recording a save, dismissal, or confirmed trial; see I4-DEC-01.
- Iteration 4 addition: Clicking Dismiss (X) for a suggestion collects reason(s) why the caregiver rejected it and offers a regenerate-another-suggestion control. If that control is used, one further suggestion is generated for viewing.

**Acceptance criteria**

- **I2-AC-17.1 — Given** a suggestion is newly saved by the current action, **when** Undo is selected, **then** that bookmark is canceled and its card front is restored at the top without deleting any independent trial.
- **I2-AC-17.2 — Given** dismissal is initiated, **when** its optional reason is skipped, **then** dismissal completes without an invented reason and the next card appears.
- **I2-AC-17.3 — Given** a swipe is released before completion, **when** the gesture ends, **then** the original card is restored without a save or dismissal.
- **I2-AC-17.4 — Given** the dismissal reason selector has no choices selected, **when** its state is evaluated, **then** Done is disabled; selecting multiple reasons retains each selection and enables Done, and clearing all disables it again.
- **I2-AC-17.5 — Given** A was saved and B was dismissed in the current screen session, **when** Undo is pressed twice, **then** B is restored with dismissal reasons removed, followed by cancellation of the new save for A; pre-existing saves and trials remain.
- **I2-AC-17.6 — Given** a card is open, **when** Skip for now is chosen, **then** Home opens without recording a save, dismissal, or trial for that action.
- **I2-AC-17.7 — Given** a save, dismissal, or Undo fails, **when** failure is handled, **then** both the state before the action and its Undo history remain intact.
- **I2-AC-17.8 — Given** card-processing actions were committed, **when** the caregiver leaves the screen or restarts the app, **then** processing states persist but Undo history does not; the completion screen hides Undo when no history remains.
- **I2-AC-17.9 — Given** Dismiss (X) is chosen, **when** the caregiver selects reason(s) why they rejected the suggestion, **then** a control that can generate another suggestion is offered. (Iteration 4 addition)
- **I2-AC-17.10 — Given** a recommendation card is open, **when** its actions are displayed, **then** Save and Dismiss are available and Skip for now is absent; leaving without either action keeps the suggestion unprocessed. (Iteration 4 addition)

#### I2-US-18 — Revisit and remove saved ideas

**Story:** As a caregiver, I want to reopen saved suggestions, so that I can inspect an idea before using it.

**Source:** Linked PRD D, Saved Suggestions tab, detail bottom sheet, and Common rules.

- List saved suggestions by save time descending, with food name, a one-sentence What to try preview truncated with an ellipsis if needed, source meal date/type, and Tried when trials exist. Re-entering refreshes saved status and restores list scroll; closing details retains it.
- Details show source date/type and recommendation text, with fixed title/date/close/footer controls and vertically scrolling body. Record a Try is shown for zero trials; Add a Try for one or more.
- Show one Tried/meal-date chip per trial. Add meal type only to distinguish separate trials on the same date; overflow chips scroll horizontally. Each chip opens that trial's linked meal ID.
- Remove affects the saved list only; it does not delete meals, trials, or helpfulness. Disable duplicate removal while pending and keep the item/sheet until success. Success closes the sheet, refreshes the list, and confirms removal; removing the last item shows the empty state with View Meal History.
- Iteration 4 addition: Remove is allowed whether or not the suggestion has confirmed tries. It removes only the bookmark from Saved Suggestions and preserves the suggestion's meals, trials, and helpfulness.
- Failed removal shows “Changes couldn't be saved. Please try again.” and retains the item/sheet. If a suggestion is no longer saved, show that message and refuse to open details, or close already-open details and refresh.
- Deleting a suggestion's source meal retains its saved text/source date and leaves Remove and trial recording usable; only navigation to the source meal is blocked.
- If a trial's linked meal is inaccessible, show “The linked meal is no longer available.” and keep details open.
- Close/background/downward-dismiss/system Back closes details; if the method menu is open, close the menu first.

**Acceptance criteria**

- **I2-AC-18.1 — Given** a suggestion is saved without a confirmed try, **when** it is reopened, **then** its source and explanation are visible, Record a Try is offered, and no Tried status appears.
- **I2-AC-18.2 — Given** the final saved suggestion is removed successfully, **when** the list refreshes, **then** the empty state and meal-history route appear; its meals, trials, and helpfulness remain stored.
- **I2-AC-18.3 — Given** confirmed tries are shown in details, **when** one Tried/date chip is selected, **then** that trial's linked meal opens; trials sharing a date are distinguished by meal type.
- **I2-AC-18.4 — Given** saved suggestions have different save times, **when** the list is opened, **then** they appear newest-save first; returning from a detail sheet or another tab restores list scroll after refreshing saved status.
- **I2-AC-18.5 — Given** removal is pending or fails, **when** its state is displayed, **then** duplicate pending requests are blocked and the item/sheet remain until success; failure displays a retryable error.
- **I2-AC-18.6 — Given** the source meal was deleted, **when** its saved suggestion opens, **then** its text/source date, Remove, and Record a Try/Add a Try remain available while source-meal navigation is blocked.
- **I2-AC-18.7 — Given** the meal for a selected Tried chip is inaccessible, **when** navigation is attempted, **then** the unavailable-meal message is shown and the detail sheet stays open.
- **I2-AC-18.8 — Given** a suggestion is no longer saved, **when** its details are requested or refreshed, **then** the no-longer-saved message appears, any open sheet closes, and the saved list refreshes.
- **I2-AC-18.9 — Given** a saved suggestion has one or more confirmed tries, **when** Remove succeeds, **then** it disappears from Saved Suggestions while its meals, confirmed tries, and helpfulness remain stored; existing tries do not block removal. (Iteration 4 addition)

#### I2-US-19 — Confirm actual use and optional helpfulness

**Story:** As a caregiver, I want to link an actual try to a meal and target food, so that using a suggestion is recorded separately from saving it.

**Source:** Linked PRD D, Link record (select meal), Link record (confirm and link), Try record feedback, and Common rules; PRD B.5/C-4 for new-meal attachments.

- Record a Try and Add a Try offer Link an existing record or Log a meal. Log a meal opens check-in with Trying this suggestion selected; an unfinished check-in must be continued first.
- Query the same child's meals **first saved after the suggestion's creation timestamp**, ordered by meal date descending. Eligibility uses first-save time, not the meal's date or a later edit timestamp. Both Reviewed and Not reviewed records can be selected.
- Start with no meal selected; Continue requires a single selection. Loading disables Continue without showing a premature empty state. Show No eligible meal records yet only after a successful empty response; failed loading offers Retry and keeps Continue disabled until fresh data arrives.
- Confirmation lists foods and separately tracked ingredients from the selected meal. Require exactly one target, either a food or a tracked ingredient; no tracked ingredients is not an error. Without a target, Confirm & Link Record is disabled.
- Change/Back returns to meal selection with the meal retained and previous food selection cleared. If there are no foods, Edit meal opens the chosen meal's food editor; after save, refresh targets and clear vanished selections.
- Confirm & Link Record saves a trial relating suggestion, meal, and target. Disable duplicates while pending and retain the selection. Show Try recorded only on success. A changed/deleted/inaccessible meal or target triggers refreshed data, cleared selection, and “The selected record has changed. Select it again.” A failed save retains choices and offers retry without a false Tried state.
- A successful trial exists before the optional helpfulness screen opens. Helpful / Not helpful / Not sure is single-select, initially unanswered; Save requires a selection and is disabled while saving. Save stores feedback against that trial and returns to Saved Suggestions.
- Skip for now or Back discards only unsaved feedback and returns to Saved Suggestions; the trial and previously saved feedback remain. Failed feedback save retains the selection and trial, offers retry or Skip, and does not retract Tried.
- Additional tries preserve earlier trials. Tried reflects use, not swallowing or helpfulness.
- For an API timeout with an uncertain outcome, check the result of the original request before retrying, rather than blindly repeating a potentially successful operation. App restart does not restore unsaved feedback; an account change clears locally cached account data.
- I3-OD-06 covers duplicate-trial identity and trial correction or removal. For a new meal, the server records the try when it saves a check-in with the link. For an existing record, Confirm & Link Record saves the try.

**Acceptance criteria**

- **I2-AC-19.1 — Given** an eligible meal and exactly one target are selected, **when** Confirm & Link Record succeeds, **then** the dated trial links the suggestion to that meal/target and the feedback screen opens only after the trial is saved.
- **I2-AC-19.2 — Given** a try was confirmed, **when** helpfulness is skipped or Back is used, **then** the trial and previously saved feedback remain, unsaved feedback is discarded, and Saved Suggestions opens.
- **I2-AC-19.3 — Given** the linked food outcome is Tasted, **when** suggestion use is confirmed, **then** the suggestion can be Tried while the food remains Tasted.
- **I2-AC-19.4 — Given** one try already exists, **when** a further try is confirmed through Add a Try, **then** the additional dated link is retained without replacing the earlier try.
- **I2-AC-19.5 — Given** one same-child meal was first saved before suggestion creation and another afterward, **when** eligible records are fetched, **then** only the latter qualifies, even if the former was edited later; a qualifying Not reviewed meal remains selectable and eligible results are ordered by meal date descending.
- **I2-AC-19.6 — Given** meal-record loading is pending or failed, **when** the selection screen is shown, **then** Continue stays disabled; pending loading shows no empty-state claim, and failure offers Retry.
- **I2-AC-19.7 — Given** a target was selected, **when** Change or Back returns to meal selection, **then** the meal selection remains and the food/ingredient selection clears; a replacement selection can contain only one target.
- **I2-AC-19.8 — Given** a selected meal/target becomes deleted, changed, or inaccessible, **when** linking is attempted, **then** the changed-record message appears, the data refreshes, and the invalid selection is cleared.
- **I2-AC-19.9 — Given** saving a trial fails, **when** the error is shown, **then** the selected meal/target remain retryable and no success screen or new Tried state is displayed; for an uncertain timeout, the original request's outcome is checked before retrying.
- **I2-AC-19.10 — Given** a trial already exists but feedback saving fails, **when** the failure screen is shown, **then** the trial and selected feedback remain available and the caregiver can retry Save or skip; the trial is not removed.
- **I2-AC-19.11 — Given** a trial's feedback screen opens, **when** no option has been selected, **then** Save is disabled; choosing an option enables it and a successful Save attaches that one answer to the trial.
- **I2-AC-19.12 — Given** the selected meal has no foods, **when** Edit meal is used and its edit is saved, **then** the confirmation target list refreshes and any vanished selection is cleared.

### 5.7 Meal History

#### I2-US-20 — Find and resume meal records

**Story:** As a caregiver, I want to browse and search meal history, so that I can recall earlier responses or finish a record.

**Source:** Linked PRD F.1–F.4; PRD B/C for check-in/review continuation.

- Show Continue Logging only when unfinished work exists, with date/type, Draft, food summary, and Resume. Resume opens the saved stage: unfinished B continues check-in; a saved B with unfinished C continues review/photo/manual input.
- Provide a monthly calendar with month/year controls and previous/next arrows, a selected-date indicator, and separate record-count cues for 1, 2, and 3+ logs. Keep the calendar visible even without records.
- With no selected date, list/search **all dates regardless of the displayed month**, newest meals first. Selecting another date immediately replaces the current date. Tapping the selected date again or Clear removes date selection and restores all-date scope.
- Submit food/ingredient searches using the search icon or keyboard Search. Keep the field visible above the keyboard; show scope and matching-meal count.
- Apply date, query, and Unreviewed logs only together. With the filter off, include reviewed and awaiting-review saved meals; with it on, include awaiting-review meals only. An empty query uses the current date/filter conditions.
- Show cards with meal type/date/weekday, food summary, and explicit Reviewed/Awaiting Review status. Thumbnail priority is before photo, after photo, then a default icon; unfinished entries belong in Continue Logging.
- No matches preserves date/query/filter and shows the entered query in the message. No saved meals instead shows Please record your meal / Saved meals will show up here and Go to Meal Check-in. The precise empty-history entry screen remains I3-OD-09 in Section 5.9.2.
- Single-date selection and Clear-to-all-date scope follow the detailed Meal History rules and remain the baseline under I3-DEC-05; the older start/end date-range overview is superseded.

**Acceptance criteria**

- **I2-AC-20.1 — Given** a date is selected, **when** a food or ingredient is searched, **then** only that date's meals are searched; with no selected date, results use all dates regardless of the visible calendar month.
- **I2-AC-20.2 — Given** reviewed and awaiting-review meals exist, **when** Unreviewed logs only is enabled, **then** only awaiting-review meals satisfying both the date and query conditions appear.
- **I2-AC-20.3 — Given** saved meals exist but none match the query, **when** search finishes, **then** the no-matches message includes the actual query and preserves date/query/filter; no saved meals instead shows the meal-check-in empty state.
- **I2-AC-20.4 — Given** a calendar date is selected, **when** a different date is tapped, **then** selection and results update immediately; tapping that date again or Clear returns to all-date scope.
- **I2-AC-20.5 — Given** unfinished work exists, **when** Resume is selected, **then** the saved check-in or after-meal-review stage opens; without unfinished work, Continue Logging is hidden.
- **I2-AC-20.6 — Given** meal cards have different available images, **when** thumbnails are chosen, **then** the before photo takes priority, otherwise the after photo is used, otherwise a default icon appears.
- **I2-AC-20.7 — Given** no date is selected and the calendar is changed to another month, **when** the meal list is displayed, **then** all-date records remain ordered newest to oldest rather than being restricted to that month.

#### I2-US-21 — Inspect or delete a meal

**Story:** As a caregiver, I want to inspect a meal and deliberately delete an unwanted record, so that history remains useful and accurate.

**Source:** Linked PRD F.5–F.7; D detail-sheet source/linked-meal deletion rules; PRD C for review editing.

- Show date/weekday/type/setting, review status, photos, food/ingredient responses, cooking/additional details, acceptance, reasons, and any linked suggestions.
- Awaiting Review offers Continue Review into C. Reviewed hides Continue Review. Missing outcomes show No record rather than Unclear.
- Use labeled before and after photo areas: before left, after right, with default icons for missing images. The detailed rules take precedence over the shorter awaiting-review description that mentions only Before Image; see I3-DEC-05.
- Separately tracked ingredients have their own response/linked-suggestion cards. Show Linked Suggestion only when one exists; selection flips that card to its target, What to try, Why this may help, and Serving Tip. Go back to meal flips the same card back to its response face.
- The linked-suggestion face includes a bookmark with save/selected state. Its fuller interaction semantics beyond saving are not specified.
- Delete Meal Record from overflow opens a confirmation identifying date/type and warning that deletion cannot be undone. Opening the menu or confirmation alone deletes nothing. Cancel returns to details unchanged.
- Successful Delete removes that meal and returns to the default main calendar with date selection cleared. Any remaining detail about default query/filter reset after deletion is tracked in I3-OD-09 in Section 5.9.2.
- If the deleted meal is a suggestion's source, retain the saved suggestion text/source date and trial-recording actions as required by D. An unavailable trial-linked meal produces D's unavailable-meal message.
- Physical photo cleanup and deletion effects on retained trial data are not defined; do not equate removing a history record with an established storage-retention policy.

**Acceptance criteria**

- **I2-AC-21.1 — Given** a meal awaits review and has unanswered outcomes, **when** details open, **then** Awaiting Review, Continue Review, and No record are shown; missing photos use labeled missing-image states.
- **I2-AC-21.2 — Given** a delete confirmation is open, **when** Cancel is chosen, **then** the meal remains and details reopen; when deletion succeeds after confirmation, the meal is removed from history.
- **I2-AC-21.3 — Given** a meal has a linked suggestion, **when** it is opened and Go back to meal is chosen, **then** that card flips to its linked suggestion and back to the same response face.
- **I2-AC-21.4 — Given** deletion succeeds, **when** navigation completes, **then** the main calendar opens in its default query state with no date selected rather than leaving deleted-meal details open.
- **I2-AC-21.5 — Given** the deleted meal is the source of a saved suggestion, **when** that suggestion opens, **then** its saved text and source date remain and Remove/trial recording are available while source-meal navigation is blocked.
- **I2-AC-21.6 — Given** no suggestion is linked to a food or ingredient, **when** its card opens, **then** Linked Suggestion is hidden; a linked card instead exposes the suggestion face and bookmark state.

### 5.8 My Page

#### I2-US-22 — View and edit account and child information

**Story:** As a caregiver, I want to review and update profile information, so that the app uses my current answers.

**Source:** Linked PRD G, My Page default, Child Profile, individual-card editing, food-related editing links, and Caregiver Account; PRD A for profile use.

- My Page shows Child Profile with image/default person icon, name and age range; caregiver name/email summary; Caregiver Account; Privacy and photo data; Help; Log out; and Delete Account.
- Child Profile shows saved basics and summaries of Allergies & Restrictions, Dietary Pattern, and Safe Foods with any Presentation and Additional details. The pattern summary displays the saved single selection and reopens the same radio-choice editor. Empty summaries must preserve the difference between unanswered, explicit no pattern, and explicit no Safe Foods; a display label must not change the stored answer state.
- Edit changes the basic-information card in place: name becomes text input, image becomes an upload control, age becomes a dropdown, and Edit becomes Save. Image sources are camera, gallery, and files. Save shows progress and prevents duplicate submission.
- Each food-related summary opens its corresponding onboarding editor with current values. **In this profile-edit context**, Continue saves and returns to Child Profile; Continue with no edits returns unchanged; Previous discards uncommitted changes. These commit rules are distinct from first-time onboarding's auto-save rules.
- Caregiver Account provides name text input and current email with Change. Change shows current email, a new-email input, and Send verification code.
- Sending a code shows the destination email and six-digit code input. Verify remains disabled until six digits are entered. Successful verification updates the account email and shows “email updated” with the new sign-in address.
- Failed verification retains the destination/code flow, marks the code field as invalid, shows the mismatch message and Resend code, and permits another complete six-digit Verify attempt.
- G's detailed email-verification flow is used here; its later generic “verification needs confirmation” note is stale relative to that concrete description. Code expiry/resend limits and the caregiver-name save trigger remain unspecified.
- Profile edits inform future generation without rewriting historical observations. Final age bands and child-photo policy still need decisions.
- Help is an entry point, but tutorial replay remains deferred under PRD A's explicit Iteration 2 exclusion and G's own deferral note.

**Acceptance criteria**

- **I2-AC-22.1 — Given** a child profile exists, **when** View profile is opened, **then** saved basics, Allergies & Restrictions, the saved Dietary Pattern, and Safe Foods with their supplied Presentation and Additional details appear; missing images use a person icon and empty summaries preserve the underlying answer state.
- **I2-AC-22.2 — Given** the caregiver saves an edited restriction, **when** future suggestions are generated, **then** the updated restriction is used without rewriting earlier meal outcomes.
- **I2-AC-22.3 — Given** Caregiver Account opens, **when** account information is displayed, **then** name input, current email, and Change are available; selecting Change opens new-email entry and Send verification code.
- **I2-AC-22.4 — Given** a food-related profile section is edited through its onboarding screen, **when** Continue is chosen, **then** changes save and Child Profile reopens; if Previous is chosen instead, uncommitted changes are discarded, and Continue without edits leaves saved values unchanged.
- **I2-AC-22.5 — Given** the child basic-information card is in view mode, **when** Edit is selected, **then** name/image/age become editable in that card and Save replaces Edit; while saving, duplicate submission is blocked and progress is shown.
- **I2-AC-22.6 — Given** a verification code was sent to the new email, **when** fewer than six digits are entered, **then** Verify is disabled; completing six digits enables verification.
- **I2-AC-22.7 — Given** verification succeeds, **when** the result is displayed, **then** the current-email summary updates and confirmation states the new sign-in email.
- **I2-AC-22.8 — Given** the verification code is incorrect, **when** verification fails, **then** the field shows an invalid state, the mismatch message and Resend code appear, and the account email is not reported as updated.

#### I2-US-23 — Access privacy information and confirm account actions

**Story:** As a caregiver, I want to inspect data-use information and confirm account actions, so that I can make deliberate choices about my account.

**Source:** Linked PRD G, Privacy and photo data, Help, and Log out / Delete Account; D Common rules for account-cache clearing; PRD A.1 for privacy-policy topics. The logout confirmation is supplemented by the final Figma reference.

- Privacy and photo data opens the data-privacy consent page. The standard and policy text remain undecided; no provider/retention guarantee is supplied by this story.
- Provide separate Log out and Delete Account actions. Account processing shows progress and prevents duplicate execution. Clear local cached account data when the account changes.
- The Figma logout confirmation's affirmative label must identify logout rather than Delete. A logout confirmation cannot invoke account deletion; final session-handling details remain open.
- Delete Account opens an account-deletion confirmation with scope guidance, Cancel, and Delete. Confirming Delete executes deletion; successful deletion returns to the initial sign-up page.
- Failed deletion displays “There was an error. The account is not deleted” and does not claim success.
- Account-deletion execution and the success route are specified; the exact profile/meal/photo/trial deletion scope and physical retention timing remain policy decisions. Confirmation alone does not establish that every stored copy has been erased.
- Help/tutorial replay is deferred as described in I2-US-22.

**Acceptance criteria**

- **I2-AC-23.1 — Given** a logout or delete-account confirmation is open, **when** Cancel is selected, **then** the account action is not executed.
- **I2-AC-23.2 — Given** Log out was requested, **when** its confirmation is displayed, **then** its affirmative action identifies logout and cannot invoke account deletion.
- **I2-AC-23.3 — Given** Privacy and photo data is selected, **when** navigation completes, **then** the data-privacy consent page opens; its content must reflect the finalized policy rather than invented provider/retention guarantees.
- **I2-AC-23.4 — Given** account deletion is confirmed, **when** deletion succeeds, **then** the account is deleted and the initial sign-up page opens; while logout or deletion is pending, duplicate execution is blocked and progress is shown.
- **I2-AC-23.5 — Given** account deletion fails, **when** the error is displayed, **then** the specified account-not-deleted message appears and no deletion-success state is shown.
- **I2-AC-23.6 — Given** a different account becomes active, **when** account context changes, **then** the prior account's local cached data is cleared.

### 5.9 Confirmed Decisions and Open Items

#### 5.9.1 Confirmed Decisions and Source Precedence

The following decisions reconcile the sources for Version 3.0. The first four reflect the approved Iteration 3 reconciliation; the remaining rows record an available PRD clarification or preserve an interpretation already stated in the detailed requirements.

| ID | Confirmed rule | Affected requirements |
| --- | --- | --- |
| I3-DEC-01 | Use the current PRD's single-select Dietary Pattern, its preference mapping, and distinct unanswered/no-specific-pattern states. Required restrictions always take priority. | I2-US-03, 15, 22; I2-UI-02, 17 |
| I3-DEC-02 | Retain Eaten / Tasted / Untouched / Unclear and their definitions in this specification. Conflicting PRD familiarity/acceptance labels do not replace meal observations. Food acceptance level and profile Safe Foods remain separate. | Section 2.3; I2-US-08, 12, 19–21; UAT-US-02 |
| I3-DEC-03 | Separate ingredient tracking is optional, but every selected ingredient requires its own outcome before Continue. Unselected ingredients need no answer; incomplete reviews may be saved as drafts. | I2-US-12; I2-UI-10 |
| I3-DEC-04 | Use required Food name plus separate optional Presentation and Additional details for Safe Foods. Add commits an item; keyboard Next moves focus. No Safe Foods Yet preserves draft items and in-progress values until continuing submits the explicit no-foods answer. | I2-US-03, 22; I2-UI-02, 17 |
| I3-DEC-05 | Retain single-date calendar selection, Clear-to-all-date scope independent of the visible month, and labeled before/after photo areas with missing-image states. These detailed rules supersede the conflicting shorter overview descriptions. | I2-US-20–21; I2-UI-16; UAT-US-05 |
| I3-DEC-06 | The final Texture aspect is What the inside feels like, with Fibrous, Fleshy, Layered, and Spongy, as stated in the current PRD. | I2-US-13; Section 5.5 |
| I3-DEC-07 | Skip for now on recommendations returns Home and records no save, dismissal, or trial. Undo concerns committed save/dismiss actions with applicable history. | I2-US-17; I2-UI-13 |
| I4-DEC-01 | UAT ticket 28.1: recommendation cards have no Skip for now action. Back/app closure preserves unprocessed suggestions without recording a save, dismissal, or trial. Home provides a per-meal entry until all suggestions are saved or dismissed. Undo concerns committed save/dismiss actions with applicable history. | I2-US-05, 16–17; I2-UI-03, 13 |

#### 5.9.2 Remaining Decision Register

These items remain open; the register supplies traceable references rather than inventing product or policy commitments. Resolve each item against the current source and implementation, record the agreed rule and affected requirements, and retain its decision history. Resolution must preserve the frozen UAT stories and acceptance criteria in Section 5.1.1.

| ID | Remaining decision | Affected requirements and fixed boundary |
| --- | --- | --- |
| I3-OD-01 | Final child age-range options. | I2-US-02, 22. Use age ranges; do not introduce a date-of-birth requirement. |
| I3-OD-02 | Final privacy/consent wording, providers and regions, access scope, storage/transport details, retention, child-photo policy, and physical deletion effects for profiles, meals, photos, suggestions, and trials. | I2-US-01, 07, 21–23; I2-NFR-06, 10. Selecting or saving a photo alone starts no AI request; do not claim an unspecified retention or deletion guarantee. |
| I3-OD-03 | Supported photo formats, file-size limits, and corresponding validation guidance. | I2-US-07, 11. Photo-free entry and preservation on canceled/invalid replacement remain required. |
| I3-OD-04 | Representation and saving behavior of an explicitly selected Not sure difficulty reason. | I2-US-13; Section 5.5. Skipping reasons leaves an empty list and must not fabricate Not sure. |
| I3-OD-05 | Initial recommendation target selection and behavior when personalization evidence is insufficient. | I2-US-16; UAT-US-03. Preserve the one-to-three target rule, required checks, evidence-grounded explanations, and truthful failure handling. |
| I3-OD-06 | Duplicate-trial identity and trial correction or removal. | I2-US-09, 14, 19 and UAT-US-04. New meals follow the server-save rule in I2-US-09. Existing-record trials require one eligible meal and one target. |
| I3-OD-07 | Caregiver-name save trigger, verification-code expiry/resend limits, and remaining logout/session handling. | I2-US-22–23. Preserve the specified verification results, separate logout/deletion confirmations, and account-cache clearing. |
| I3-OD-08 | Exact destination screen after successful onboarding while the tutorial remains excluded. | I2-US-04; UAT-US-01. The profile must be saved and meal logging made available; no tutorial dependency may block that completion. |
| I3-OD-09 | Exact entry screen from empty history, remaining query/filter reset details after deletion, and full linked-suggestion bookmark-toggle semantics beyond the specified save state. | I2-US-20–21. Preserve single-date/all-date behavior, saved-stage continuation, deletion confirmation, and cleared date selection after successful deletion. |

## 6. Non-functional Requirements

### 6.1 Interpretation and Scope

This section defines quality requirements for the Iteration 2 functions in Section 5. It describes expected behavior and how to verify it.

- **PRD-derived requirement** expresses a quality constraint supported by the current PRD and its linked feature specifications.
- **Proposed target** is a measurable evaluation threshold or release baseline for team review. It is not an existing PRD commitment or a measured result.
- Tests must use the current Iteration 2 scope: manual food entry, manual outcomes, optional photos, personalized suggestions, saved ideas and trials, Meal History, and My Page. Image-recognition accuracy, automatic photo-comparison accuracy, exposure tracking, and weekly-report metrics are outside this revision.
- Iteration 4 addition: Tests must also use the current Iteration 4 scope: manual food entry, manual outcomes, optional photos, personalized suggestions, saved ideas and trials, Meal History, and My Page.

**Sources:** PRD v2 A–C; linked recommendation specification D; the linked Meal History and My Page specifications referenced in 5.1. Requirement IDs below are specific to Iteration 2.

### 6.2 PRD-derived Quality Requirements

| ID / quality | Requirement | Verification and traceability |
| --- | --- | --- |
| **I2-NFR-01 · Data integrity** | After-meal Review updates the existing meal. Food outcomes, separately tracked ingredient outcomes, acceptance levels, possible reasons, draft suggestion links, confirmed trials, and helpfulness remain distinct. Block duplicate submissions during pending operations. For a timed-out suggestion operation whose result is uncertain, check the original request's result before retrying. A stale review-save response must not overwrite newer edits. | Exercise repeated taps, delayed responses, and a timeout after server completion. Check that one intended operation produces one resulting change, that no second meal is created by review saving, and that trials retain the intended meal/target. Verify that a successful linked check-in records a try for the linked food. **Section 5:** I2-US-08–10, 12–14, 17–19, 22–23. |
| **I2-NFR-02 · Recovery and draft preservation** | Restore onboarding from its latest saved state and resume an unfinished meal at its saved stage. Retain the unfinished review and its selected photos on save failure. Navigation preserves data according to the flow's commit rules: profile-editor Previous discards uncommitted edits; reopening recommendations restores committed targets/card states but does not restore Undo history, temporary sheet choices, or unsaved feedback. | Interrupt each flow after a confirmed save and reopen it; compare with the saved state. Inject review-save failures and verify Retry and return-to-edit preserve the draft. Check the intentional discard cases separately, including profile Previous and feedback Skip/Back. Do not interpret draft recovery as a promise to recover changes never saved or to provide full offline operation. **Section 5:** I2-US-04–05, 11, 14, 16–19, 22. |
| **I2-NFR-03 · Failure containment and truthful completion** | Suggestion-generation failure must not discard a saved meal review or prevent access to it. Generation fails on no network, no response within **60 seconds** from its start, zero/missing results, invalid food IDs, or blank required body text. Apply a successful result set only after all requested targets have valid results. Show save, trial, feedback, removal, and deletion success only after the relevant operation succeeds. | Simulate each generation failure and partial-result case. Confirm Retry remains available and the meal stays saved. Fail trial save, feedback save, bookmark removal, and account deletion separately: retain the state prescribed by the corresponding story and show no false success. A saved trial remains saved when its later feedback save fails. **Section 5:** I2-US-14, 16–19, 23. |
| **I2-NFR-04 · Required-restriction validation** | Automatic suggestions require explicit answers to both safety questions. Check all applicable restrictions together, including sauces, coatings, composite ingredients, and product-specific data where needed. Display a candidate only when every required check is Pass; Conflict or Unknown withholds it. Use updated profile answers for future generation. | In a fixed, reviewed test suite, **zero displayed candidates may have a Conflict or Unknown required check**. Include predefined allergy/restriction selections, unanswered versus explicit-none answers, missing product data, mixed ingredients, and overlapping milk-allergy/casein/lactose requirements. Record expected and actual eligibility per case. This verifies the app's filtering logic on those cases, not real-world allergy safety. **Section 5:** I2-US-02, 15, 22. |
| **I2-NFR-05 · Consistent records and navigation** | Preserve source and target context across meal, ingredient, suggestion, and trial views. Unanswered outcomes remain No record rather than Unclear. A confirmed try describes suggestion use rather than food consumption. Removing a saved idea retains meals, trials, and helpfulness; deleting its source meal retains the saved suggestion text/date and blocks unavailable navigation. History applies date, query, and review filter together, with all-date scope independent of the visible month. | Use a small fixture with two dishes sharing an ingredient, multiple trials, missing outcomes, and meals across months. Compare history results and linked-detail content before/after bookmark removal and source-meal deletion. Check that each trial chip opens its own meal and that unavailable meals produce the specified error. **Section 5:** I2-US-08, 12, 18–21. |
| **I2-NFR-06 · Consent and account-context controls** | Required personal-information consent precedes further onboarding. Selecting or saving a photo alone starts no AI request; photo storage and external processing remain separate actions governed by the applicable consent. Clear the previous account's locally cached data when the active account changes. Email changes follow the specified verification flow and must not be reported as complete on code mismatch. | Inspect consent gating and outgoing requests during photo selection and saving. Switch between two test accounts and check that prior-account cached content does not remain visible. Submit incorrect and correct verification codes and compare the displayed email with the stored result. Exact retention, storage, and external-processing policy remains to be finalized. **Section 5:** I2-US-01, 07, 19, 22–23. |

### 6.3 Proposed Evaluation Targets

The targets below need team acceptance before being used as release criteria. They add measurable evaluation conditions without claiming that the PRD already specifies these numbers.

**Test participants:** Recruiting many actual caregivers may be difficult, so testers and reviewers may include non-caregivers, such as peers or other available participants. Actual caregivers will be included where feasible. The five-person usability sample does not require five actual caregivers, and the 30 caregiver scenarios are test cases rather than a requirement to recruit 30 caregivers.

| ID / quality | Proposed target | How to evaluate |
| --- | --- | --- |
| **I2-NFR-07 · Responsiveness** | Visible feedback within **300 ms** for primary actions. For non-AI list/detail loads and text-only saves, **at least 95% complete within 2 seconds**. For suggestion-generation requests, **at least 95% return a valid complete result within 30 seconds**. The PRD's mandatory 60-second failure boundary still applies to requests that do not respond. | On an agreed physical Android/iOS devices and fixed network/load profile, measure at least 100 non-AI operations and 30 suggestion requests. Start timing at the user action and stop at usable content or confirmed save. Include slow and failed operations in the success-within-threshold denominator; report errors separately. For generation, validate completeness rather than counting any response as success. Measure photo uploads and cold starts separately. |
| **I2-NFR-08 · Suggestion usefulness and grounding** | Evaluate at least **30 distinct caregiver scenarios** against a pre-agreed rubric. Proposed minimum: **80%** of scenarios produce a suggestion rated both actionable and relevant by the designated reviewers, and **zero generated child-specific factual claims lack supporting supplied records or profile answers**. Required-restriction filtering is evaluated separately under I2-NFR-04. | Include different food forms, ingredient-specific outcomes, optional or missing reasons, limited history, contradictory observations, and Safe Foods. Record scenario inputs, generated outputs, claim-to-input evidence, and individual rubric judgments. Actionable means a concrete food/preparation change that can be followed; relevant means its explanation fits the actual recorded difficulty or accepted form. Fix the scenario set and scoring rules before the evaluation run and report disagreements and failed/no-result cases. This evaluates suggestion quality, not clinical effectiveness or nutritional benefit. |
| **I2-NFR-09 · Usability and accessibility** | At least **4 of 5 test participants**, who may be actual caregivers or non-caregiver participants using a standardized caregiver scenario, complete a photo-free three-food check-in and review, including one separately tracked ingredient and one optional reason, independently within **3 minutes**, excluding time spent observing the meal. Every core action is available without a swipe-only gesture; status, selection, and errors can be understood without relying on color alone. | Provide the same task instructions and scenario data to participants, including non-caregivers. Observe completion, time, assistance, mistakes, and abandoned steps on the agreed device. Ask participants to distinguish acceptance from outcome, unanswered from Unclear, and saved suggestion from Tried. Inspect explicit labels, keyboard visibility, and save/dismiss button alternatives. Record caregiver/non-caregiver participant counts and report their results separately where feasible. Non-caregiver findings support assessment of task usability and label comprehension; they do not establish suitability for actual caregiving routines. |
| **I2-NFR-10 · Security baseline** | Proposed release baseline: server-side authorization rejects attempts to access another caregiver's account/child/meal/photo/suggestion/trial data; authenticated endpoints reject unauthenticated access; passwords are never stored or logged as readable text and use a suitable password-hashing mechanism; personal data uses encrypted transport; verification codes and access credentials are absent from ordinary application logs. | Test two accounts against record and media access paths, including direct identifier changes and retained photo links. Inspect authentication handling, password storage, logs, and transport configuration. Verify that email verification succeeds only for the intended account/address. Do not treat these checks as proof of a particular legal or security certification. Encryption at rest, provider access, deletion/retention, and full session policy still require explicit decisions. |

### 6.4 Evaluation Conditions and Remaining Limits

Use a fixed release build and record its identifier, the device/OS, network conditions, test-account data volume, concurrent load, and AI model/prompt configuration. For latency comparisons, use the same conditions across runs. Before testing I2-NFR-07, agree on the device and data/load profile; until then, its numbers are proposed thresholds without a fully specified benchmark environment.

Define the I2-NFR-08 scenario set, rubric, reviewers, and evidence references before running evaluation. Scenarios may use clearly identified synthetic meal/profile data, allowing non-caregiver reviewers to assess actionability, relevance to the supplied information, and factual grounding. Record reviewers' caregiver status and relevant expertise. Include failed generation attempts in the reported scenario denominator and report restriction failures separately from usefulness. Retain failed cases so improvements can be checked against the same inputs.

**Recruitment and interpretation:** Report the number of actual caregivers and non-caregiver participants, how they were recruited, and whether tasks used simulated scenarios or real caregiving experience. If no actual caregivers participate, state this explicitly. Interpret non-caregiver testing as formative usability and scenario-based evaluation; claims about practical usefulness in daily caregiving require feedback from actual caregivers. Do not describe a mixed or non-caregiver sample as caregiver validation.

### 6.5 UAT Execution and Result Recording

The acceptance baseline is Section 5.1.1. A key story passes only when all of its listed acceptance criteria pass; UAT passes only when all five key stories pass. The current baseline contains 13 criteria: three for UAT-US-01, two for UAT-US-02, three for UAT-US-03, two for UAT-US-04, and three for UAT-US-05. Test all behavior stated in those criteria, including photo upload, food outcomes and optional difficulty reasons, recommendation failure/retry, saved-suggestion retrieval and use history, calendar navigation, date selection, and meal details. A failed or unexecuted criterion is not a pass. Detailed requirements outside these criteria remain covered by the functional and quality checks.

Use a fixed build and the conditions in Section 6.4. Prepare explicit test-account/profile/meal data for each story so an earlier failure does not prevent independent evaluation of later stories. Include meal photos, food outcomes with zero or multiple difficulty reasons, several saved suggestions with repeated tries grouped by suggestion, and meal logs across calendar months. For eligible trial linking, include a meal first saved after suggestion creation. Identify synthetic data clearly.

For UAT-AC-03.1, evaluate the actual displayed output: the target and change must be concrete enough to follow, its explanation must fit the supplied observations, child-specific factual statements must trace to profile or meal evidence, and every applicable required check must pass. Do not require a particular generated sentence. Use controlled QA conditions for restriction failures, missing responses, and save failures, and retain the supporting evidence.

| Result field | Record for each criterion |
| --- | --- |
| Traceability | UAT story/criterion ID and supporting detailed requirements |
| Conditions | Build, device/OS, network, account/fixture, and relevant model/prompt configuration |
| Execution | Inputs, actions, expected behavior, actual behavior, and date |
| Evidence | Screenshots, recordings, or relevant observed request/save results |
| Outcome | Pass / Fail / Not run, issue reference where applicable, and retest result |
| Participant context | Actual caregiver or non-caregiver, scenario data source, and assistance given |

Actual caregivers and non-caregivers may participate as described in Sections 6.3–6.4; report their counts and results distinctly where feasible. Non-caregiver execution supports usability and scenario-based evaluation and does not establish daily-caregiving usefulness.

The broader recommendation-quality evaluation under I2-NFR-08 remains separate from these five key user goals. The proposed numerical targets in Section 6.3 retain their proposed status until adopted; selecting the UAT stories does not silently adopt those thresholds.

## 7. User Interface Requirements

### 7.1 Design References and Scope

Use the [ITER 3 FINAL DESIGN page](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-1277) as the existing wireframe baseline. Retain the screen links below for navigation; the Version 3.0 requirements and confirmed decisions in Section 5.9.1 govern where older labels, controls, or source text conflict. These retained links do not assert that the design has already been updated for Iteration 3.

| Key UAT story | Screen families | Required transition and recovery coverage |
| --- | --- | --- |
| UAT-US-01 | I2-UI-01–02; profile summary in I2-UI-17 | Consent gating, current Dietary Pattern/Safe Foods inputs, review/edit, successful completion, and retained answers on failure |
| UAT-US-02 | I2-UI-03–06, 08–12 | Optional meal-photo upload, food outcomes, and optional multiple difficulty reasons saved with their respective foods in the same meal |
| UAT-US-03 | I2-UI-13–14 | Generation/progress, explained result, required checks, failure/retry, and saved-list persistence |
| UAT-US-04 | I2-UI-14–16 | Saved-suggestion list and details, explicit recording of use, and per-suggestion trial history with dates and meal links |
| UAT-US-05 | I2-UI-16 | Calendar navigation, selection of a date's meal logs, and meal details showing available photos, foods, ingredients, and responses |

The detailed screen references follow.

| Screen family | Wireframe / design reference | Related user stories |
| --- | --- | --- |
| Account and onboarding | [Onboarding group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=815-4315) · [Consent](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-3095) · [Profile review](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-1748) | I2-US-01–04 |
| Home | [Fresh account](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-9007) · [Saved meals / review entry](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-8912) | I2-US-05, 10–11, 18, 20 |
| Meal Check-in | [Check-in group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-1731) · [Food review](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-8123) · [Food editor](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-8593) | I2-US-05–10 |
| After-meal Review | [Review group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-1732) · [Unanswered outcomes](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-10470) · [Ingredient outcomes](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-10391) | I2-US-11–14 |
| Recommendations | [Ready card](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-1829) · [Change foods](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-1894) · [Failure](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-3618) | I2-US-15–17 |
| Saved suggestions and tries | [Saved list](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-2659) · [Target confirmation](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-2995) · [Helpfulness](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-3047) | I2-US-18–19 |
| Meal History | [History group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4687) · [Reviewed meal](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-5363) · [Deletion confirmation](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-5689) | I2-US-20–21 |
| My Page and account | [My Page](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4036) · [Child profile](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4088) · [Profile editing](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4139) | I2-US-22–23 |

The linked PRD pages are the recommendations, Meal History, and My Page sources in 5.1. Their older letter labels differ from the parent PRD; the feature names above identify the intended areas.

### 7.2 Screens, Controls, and Main Actions

Each I2-UI ID identifies a screen family or shared interaction, rather than an additional user story. Field values and validation follow Section 5.

| ID / screen | Required content and controls | Actions, validation, and destination |
| --- | --- | --- |
| **I2-UI-01 · Account and consent** | Caregiver name, email, password, and the personal-information consent explanation/control. | Required consent gates further setup. Keep caregiver-account data separate from the child survey. Photo selection or saving alone starts no AI request. |
| **I2-UI-02 · Child setup and review** | Child nickname/age range; predefined allergy/restriction choices and explicit-none options; single-select Dietary Pattern with option explanations and preference caution; Safe Food name, optional Presentation and Additional details, tags, Add, and No Safe Foods Yet; progress and profile summary with Edit. | Previous / Continue, with Skip for optional questions where applicable. Onboarding resumes from the last autosaved step. Preserve unanswered and explicit-none states. Pattern selection replaces the previous choice. Safe Food Add commits and clears all three fields; keyboard Next moves focus. No Safe Foods Yet disables input without erasing draft values. Finish setup saves the profile; failure retains answers with Retry. The excluded tutorial is not part of this flow. Iteration 4 addition: Safe Food Add commits and clears all three fields only after a valid, nonduplicate item is added. Reject an item matching all three fields, show a duplicate message, and retain its inputs. Finish setup / Retry shows pending progress and blocks extra submissions. |
| **I2-UI-03 · Home and ongoing work** | Child context, meal-logging entry, available unfinished-work context, awaiting-review entries, and access to saved ideas/history. Empty states describe the absence of records. Iteration 4 addition: per-meal entries for unfinished recommendation reviews. | Log this meal starts check-in when allowed. An unfinished check-in offers continuation and blocks another new meal. Review entry opens the existing meal. Saved ideas are not labeled as tries solely because they appear on Home. Iteration 4 addition: An unfinished recommendation entry resumes the next unprocessed card, including after app restart, and disappears once all suggestions for that meal are saved or dismissed. |
| **I2-UI-04 · Meal details** | Back, segmented progress, date with inline picker/Confirm date, single-select Breakfast/Lunch/Dinner/Snack grid, and optional Home/Restaurant/School/Others setting. | Continue to photo opens optional photo input. Apply the local defaults in I2-US-06; prevent future dates. Resuming/changing the date retains the selected meal type. |
| **I2-UI-05 · Before-meal photo** | Camera/gallery/files, supported-images guidance, Skip photo, preview, full view, Replace, and Remove where offered. | Valid selection opens preview, then Add food items proceeds to manual entry. Skip opens manual entry directly. Replacing after foods exist requires the PRD's clearing warning/confirmation; cancel or invalid replacement retains the current data. |
| **I2-UI-06 · Food list and popup** | Empty-list guidance or food cards, Add food, Edit/Remove, ingredients, cooking method/details, and optional acceptance 0–3. Popup requires only a nonblank name and provides Cancel/Save food. | One card expands at a time. Save food returns to its card; Cancel/Back/close restores popup opening values. Removal follows the food/ingredient context rules and offers Undo for food removal. The cooking-method dropdown offers the ten options in I2-US-08. |
| **I2-UI-07 · Saved suggestion in the food editor** | Link a saved suggestion, a single-select suggestion list, and a linked suggestion with Change and ×. | Link suggestion returns to the editor. Save food applies the edit to the card. Cancelling preserves the existing link. The card's × unlinks immediately. See I2-US-09. |
| **I2-UI-08 · Check-in save** | Save check-in, enabled only with at least one valid food; Save as Draft & Exit; saving/result status. | Successful check-in makes the same meal available for After-meal Review. Saving a draft returns Home and allows resumption. Check-in save/retry visual states are shown in Figma; detailed recovery must preserve the draft consistently with Section 6. |
| **I2-UI-09 · After-meal photo** | Optional photo source page, one Check your photo screen with Before meal on the left and After meal on the right, independent enlargement, side-by-side Replace photo and Remove photo controls, Replace source sheet, Use this photo, Continue without photo, and Save as Draft & Exit. | Follow I2-US-11 for photo actions and data preservation. Use this photo proceeds directly to manual outcomes. A missing before photo uses a labeled placeholder. Photo controls and the replacement sheet match Before-meal photo. |
| **I2-UI-10 · Outcomes** | Meal context/count, one outcome row per food, ingredient-selection chips, separate rows for tracked ingredients, Edit, Add a food, and Save & exit. Outcome definitions and a definition-helper control are not displayed. | Eaten / Tasted / Untouched / Unclear are single-select. Selecting the same outcome again keeps it selected; selecting a different outcome replaces it. Outcomes cannot be cleared by selecting them again. Every food and every ingredient selected for separate review requires an explicit outcome before Continue. Unselected ingredients need no answer; ingredient outcomes stay independent of the dish. Save & exit retains an incomplete draft. Edit reuses the food popup and returns here. |
| **I2-UI-11 · Possible reasons** | Optional label, target name/outcome badges, category/value controls, conditional Texture aspect and Other text, Add, removable reason chips, Continue, and Skip. | Use the mappings in 5.5. Add requires a complete reason; changing category/aspect clears incompatible pending values. Continue retains complete reasons; Skip without reasons leaves an empty list. Back retains outcomes and completed reasons. |
| **I2-UI-12 · Review save/result** | Saving status, meal summary with available photos, draft-retention message, pending Save control, Return back to edit, success/failure states. | Confirmed success offers View Meal Suggestions or Return to Home for now. Failure keeps the unfinished draft available for Retry or editing. Block duplicate saves and prevent late responses overwriting newer edits. |
| **I2-UI-13 · Recommendation review** | Meal/target context, Change Foods sheet, generating/failed/ready states, card counter, What to try / Why this may help / Serving tip, food-details face, save/dismiss buttons, Skip for now, and Undo. | Up to three targets; Update requires a changed nonempty set. Tapping flips the card; swipes have button equivalents. Dismiss reasons allow multiple selections and optional Skip. Skip for now returns Home. All Suggestions Reviewed offers Saved Suggestions / Back to Meal and Undo only when available. Iteration 4 addition: Save and Dismiss remain; Skip for now is absent on recommendation cards. Dismiss (X) collects rejection reasons and may offer regenerate-another-suggestion. |
| **I2-UI-14 · Saved list and details** | Empty state or newest-save-first list; source date/type and short preview; details with fixed header/footer, scrolling body, Remove, Record a Try/Add a Try, and dated trial chips. | Reopen details without losing list scroll. Remove affects the bookmark, preserving meals/trials/feedback. Tried/date opens the corresponding meal; inaccessible links show the specified error. Close the method menu before closing the underlying sheet. Iteration 4 addition: Remove remains available after confirmed tries and still preserves meals, trials, and helpfulness. |
| **I2-UI-15 · Record a try and feedback** | Method menu; eligible same-child meal list with Reviewed/Not reviewed; food/tracked-ingredient confirmation; loading/error/empty states; Try recorded and optional Helpful/Not helpful/Not sure. | Existing-record eligibility uses first-save time after suggestion creation. Require one meal and one target. Confirm & Link saves the trial before helpfulness. Change retains the meal but clears target selection. Feedback Save requires one answer; Skip/Back retains the trial. Log a meal opens check-in with Trying this suggestion selected. The server records a try if the saved check-in links the suggestion to a food. |
| **I2-UI-16 · Meal History and details** | Calendar/date selection and count legend, search/scope/result count, Unreviewed logs only, conditional Continue Logging, meal cards, detail photos/responses, linked-suggestion face, overflow/delete confirmation. | Date/query/filter apply together. Selecting a new date updates directly; selecting the same date or Clear restores all-date scope regardless of displayed month. Resume/Continue Review opens the saved stage. Delete requires confirmation and returns to the default calendar on success. |
| **I2-UI-17 · My Page and child editing** | Child/account summaries, privacy/Help links, Child Profile, inline name/image/age editing, and summaries of Allergies & Restrictions, Dietary Pattern, and Safe Foods with supplied Presentation and Additional details. | Open each summary's corresponding editor with saved values. Dietary Pattern uses the same single-select options; Safe Foods use the current three-field Add form. Inline Edit becomes Save; saving blocks duplicates. In a profile-section editor, Continue saves and returns to Child Profile, while Previous discards uncommitted edits. These are distinct from first-time onboarding auto-save. |
| **I2-UI-18 · Account changes and privacy** | Caregiver name/current email, Change/new-email entry, Send verification code, six-digit code, Verify, resend/mismatch/success states, privacy-consent-page access, separate logout/deletion actions and confirmations. | Verify is disabled until six digits. Success updates the email summary; mismatch retains correction/resend. Account deletion success returns to initial sign-up; failure explicitly says the account was not deleted. Pending account actions block duplicates. |

### 7.3 Meal Entry and Review Transitions

**Check-in:** choosing a suggestion and saving the food updates the meal draft. A successful server save of the linked check-in records the try.

```mermaid
flowchart TD
    D["Meal details"] --> P{"Add before photo?"}
    P -->|Yes| V["Preview photo"]
    P -->|Skip| F["Review food items"]
    V -->|Add foods| F
    F -->|Add or edit food| E["Food editor"]
    E -->|Link a saved suggestion or Change| L["Choose one saved suggestion"]
    L -->|Link suggestion or Back| E
    E -->|Save food or cancel| F
    F -->|Save check-in| S["Save request"]
    S -->|Success| A["Awaiting Review"]
    S -->|Failure| R["Draft retained"]
    R -->|Retry| S
    F -->|Save draft and exit| H["Home"]
```

When an unfinished check-in exists, continue it before starting another meal. Save food closes the editor into the food list; it is distinct from Save check-in.

**After-meal Review:** optional photos and reasons do not prevent a valid manually entered review. Every food and every ingredient selected for separate review must have an explicit outcome; unselected ingredients need no answer.

```mermaid
flowchart TD
    E["Start a review for an existing meal"] --> P{"Add after photo?"}
    P -->|Yes| V["Preview and review photos"]
    P -->|Skip| O["Enter outcomes"]
    V --> O
    O -->|Required outcomes answered| Q["Optional reasons"]
    Q -->|Continue or skip| S["Save review"]
    S -->|Failure| R["Draft retained"]
    R -->|Retry| S
    S -->|Confirmed success| C["Review saved"]
    E2["Reopen a completed After-meal Review"] --> C
    C -->|View suggestions| N["Meal recommendations"]
    C -->|For now| H["Home"]
```

Outcome editing and reason entry return to the same meal. A recommendation failure after successful review saving leaves that saved review available.

### 7.4 Suggestion Actions and Trial Transitions

| Origin / action | Destination and retained state |
| --- | --- |
| Recommendations reopened | Restore committed targets and the next unprocessed card, or All Suggestions Reviewed. Start on the card front; do not restore temporary sheet selections or Undo after leaving the screen/app. |
| Change Foods → Cancel/close/background/system Back | Discard temporary choices and restore the previous card, face, and scroll position. Update generates only newly added targets; removed targets' saved ideas remain bookmarked. |
| Card → dismiss | Open reason selection first; Done commits selected reasons, while Skip dismisses without reasons. Save/dismiss advances only after the action succeeds. |
| Undo | Reverse actions in order, restoring the card front at the top; undo dismissal reasons or only the bookmark newly created by that save. Preserve pre-existing saves and independent trials. |
| Saved detail → Remove | Retain sheet/item while pending. Success closes details and refreshes the list; failure retains them with an error. Meals, trials, and helpfulness are retained. |
| Trial confirmation → Change/Back | Return to meal selection with that meal retained and the previous target cleared. A changed/inaccessible record instead refreshes data and clears invalid selection. |
| Trial feedback → Skip/Back | Return to Saved Suggestions and discard only unsaved feedback; the already-saved trial and prior feedback remain. |
| History detail → Linked Suggestion → Go back to meal | Flip the selected food/ingredient card to its suggestion face and back to its original response face. |

**Recording use:** a new meal records the try on successful check-in save. An existing meal records the try on Confirm & Link Record.

```mermaid
flowchart TD
    D["Saved suggestion details"] --> M{"Record a Try or Add a Try"}
    M -->|Log a meal| B["Meal check-in with Trying this suggestion selected"]
    M -->|Link existing record| L["Select eligible meal"]
    L --> T["Select one food or tracked ingredient"]
    T -->|Confirm and link| S["Save trial"]
    S -->|Failure| R["Keep selections and retry"]
    R --> S
    S -->|Success| F["Optional helpfulness"]
    F -->|Save or skip| V["Saved list with Tried"]
    B -->|Server saves linked check-in| P["Try recorded for the meal and food"]
```

The new-meal route follows I2-US-09. The existing-record route can select an unreviewed meal. Recording a try leaves the food outcome unchanged.

### 7.5 Shared Interaction and Recovery Rules

| Situation | Required UI behavior |
| --- | --- |
| Required, optional, and unanswered data | Clearly identify required inputs and optional stages. Keep unanswered, explicit none, Unclear, and No record distinct. Show the required missing input rather than assigning an answer automatically. |
| Progress and draft context | Use step text/visual progress for onboarding and segmented progress for meal flows. Step counts must reflect the active onboarding and meal-flow steps, rather than legacy 18-step labels. Retain child/meal context where the PRD specifies it. |
| Popup or sheet cancellation | Restore opening values where specified. Change Foods cancels temporary choices; the food popup cancels unsaved food edits; profile-editor Previous discards that editor's uncommitted changes. Do not apply a blanket auto-save rule to every screen. |
| Loading and empty states | Show loading while data is being fetched. Do not show No eligible records before loading finishes. Distinguish no saved meals, no query matches, no saved ideas, and no eligible trial records. |
| Pending mutations and errors | Disable duplicate submissions, preserve the flow's retained data, and show explicit success only after confirmation. Offer the specified Retry/edit route. On uncertain suggestion-operation timeouts, check the original outcome before retrying. |
| Photos and permissions | Keep photo-free entry accessible. Preserve a valid photo on canceled/invalid replacement. Where a source is unavailable or permission denied, the alternative-source/manual path shown in the design remains available; source-specific permission copy is design-derived. |
| Restrictions and generation | Unanswered safety questions pause automatic suggestions; Conflict/Unknown candidates are withheld. Do not present missing results or an error as a valid recommendation. Loading/failure messaging follows the 60-second rule in I2-US-16. |
| Labels, gestures, and long content | Use the defined outcome labels and visible selected/error/status text. Provide save/dismiss buttons alongside swipes. Long card/sheet content scrolls while its required actions remain accessible; distinguish meal outcome, acceptance, bookmark, trial, and helpfulness. |
| Destructive changes | Confirm the PRD's destructive before-photo replacement and meal/account deletions. Cancel preserves the current record. Logout uses a logout confirmation label, avoiding the mockup's misleading Delete label. |
| Missing or deleted links | Retain saved suggestion text/date after source-meal deletion. Opening an unavailable trial-linked meal shows its error without closing the detail sheet. Do not invent an unavailable photo or silently navigate to a different meal. |
