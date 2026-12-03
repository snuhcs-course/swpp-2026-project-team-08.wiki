# Requirements and Specifications - Iteration 5

## 1. Document Control

<aside>

**Project:** NurtureBites — Track and Plan Sustainable Meals for Autistic Children
**Team:** Team 8 (AZT)
**Version:** 5.5 (proposed)
**Status:** Proposed on Dec 3, 2026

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
| 4.2.3 | Nov 19, 2026 | Updated requirements from UAT tickets [10.2](https://app.notion.com/p/41a582b3bbeb803e95bddd63732de767), [28.1](https://app.notion.com/p/41a582b3bbeb8056941cf6a9d3824e95), and [34.2](https://app.notion.com/p/41a582b3bbeb808bb504f7ba6b704b56): reject Safe Foods matching all three fields; remove recommendation-card Skip for now and provide Home entries to unfinished recommendation reviews; explicitly allow bookmark removal after confirmed tries while preserving meals, trials, and helpfulness. Aligned detailed acceptance criteria and UI rules. This revision records required behavior, not implementation-completion status. |
| [4.2.4](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Requirement-Specification/11274843e4ddc12168ba8ae1aca4f5fddffe6a33) | Nov 22, 2026 | Outcome reselection keeps the current answer. Outcome definitions are not shown in the UI. Difficulty reasons remain optional for Eaten. Clarified resumed-review Back navigation. Combined after-photo confirmation with side-by-side Before/After references and aligned photo controls with Before-meal photo. Clarified onboarding None and autosave, the ten cooking methods including Other, suggestion links and Tried on check-in save, and Back after resuming a check-in. Clarified read-only access to completed reviews. |
| 5.0 | Nov 22, 2026 | Replaced Safe Foods and other Dietary Restrictions in new onboarding with Refused Foods, food-specific reasons, and a Sensory Profile. Moved suggestion generation to Home and removed generation after meal review. |
| 5.1 | Nov 25, 2026 | Defined eight-step onboarding, Refused Foods, Sensory Profile, custom reasons, and account-specific drafts. Added six-second Undo for check-in draft deletion and cleanup for skipped photos. UAT now lists 13 criteria, including Save or Use now from Home (UAT-AC-03.3). |
| 5.2 (proposed) | Dec 3, 2026 (draft) | Home can generate a suggestion before the first meal from an explicit allergy answer. Defines generation and retry timing, Use now entry into check-in, personalization inputs, and consent-based telemetry. |
| 5.2.1 | Proposed | Excluded app-launched photo pickers from abandonment metrics and classified suggestion failures without recording error text. |
| 5.3 | Proposed | Defined offline access, local draft recovery, manual resubmission, and duplicate check-in handling after a lost response. |
| 5.4 | Proposed | Home displays three validated suggestions. Each card keeps its own decision and regeneration state. Persona evaluation records the first displayed card or initial failure. |
| 5.5 | Proposed | Updated check-in prefills, photo comparison in Food Outcomes, and Meal History filters. Revised Sensory Traits labels and texture choices. |

## 2. Project Overview

### 2.1 Project Abstract

NurtureBites helps parents and caregivers of autistic children record meals and decide what to offer next.

Caregivers create an account, provide data consent, and set up child basics, allergies, an optional Dietary Pattern, optional Sensory Traits, and optional Refused Foods with food-specific reasons. Safe Foods and other Dietary Restrictions are excluded from the new onboarding sequence. For each meal, caregivers enter served foods manually, with optional ingredients, cooking methods, and additional details.

After eating, caregivers record each food as Eaten, Tasted, Untouched, or Unclear, optionally track individual ingredients, and add possible reasons for difficulty. These observations, accumulated meal history, and profile information inform personalized suggestions for practical food or preparation changes. Suggestion generation requires an explicit allergy answer and candidates that pass checks for every reported allergy and recorded mandatory dietary restriction; family preferences guide choices among eligible options. Caregivers can review suggestions, save ideas, dismiss unsuitable ones, and record a try by saving a linked check-in or confirming a link to an existing meal.

Meal History lets caregivers revisit meal records, resume unfinished entries, and inspect recorded responses and linked suggestions. My Page provides access to caregiver and child profile information.

The app keeps caregiver observations, profile answers, and suggestion use distinct, supporting choices over meals while leaving the caregiver in control of what is offered and recorded for their child.

### 2.2 Core User Flow

1. **Set up the child profile.** Follow eight steps: Account → Consent → Child basics → Allergies → Dietary Pattern → Sensory Traits → Refused Foods → Review. Review and edit the five child-profile sections before saving. Safe Foods and other Dietary Restrictions are excluded from this new onboarding sequence.
2. **Record what was served.** Set meal details, optionally add a before-meal photo, and manually enter food items. Add ingredients, cooking methods, and additional details when useful. Review the list and save the check-in.
3. **Record what happened.** Reopen the same meal for After-meal Review, optionally add an after-meal photo, and select each food's outcome. Track ingredient outcomes separately and add possible reasons for difficulty when useful, then save the review.
4. **Generate suggestions from Home.** Open Get a suggestion to request three distinct meal ideas. Browse the stack, read each explanation and choose Save, Dismiss or Use now on an individual card.
5. **Try a saved suggestion.** For a new meal, link the suggestion to a food and save the check-in on the server to record the try. For an existing meal, choose the meal and target in Record a try and confirm the link.
6. **Revisit and update.** Use Meal History to find meals, inspect food responses and linked suggestions, and continue unfinished entries. Use My Page to access account and child profile information; profile edits inform future suggestions.

### 2.3 Shared Terms

| Term | Meaning |
| --- | --- |
| Food / food item | One food or dish as served, with its own food-level outcome. “Food” is the usual caregiver-facing term. Example: sausage and vegetable stir-fry. |
| Ingredient | A component belonging to a served food. Bell pepper in stir-fry can have an optional, separately recorded outcome without becoming a second dish. |
| Dish / menu | A complete prepared dish or meal idea. Use this term for whole-dish recommendations rather than for an individual ingredient. |
| Food form | The food in its relevant served context, described by cooking method and additional preparation or presentation details. An ingredient retains its parent dish context. |
| Refused Food | A food the caregiver reports that the child has refused in a recorded form. Each entry has a required food name, an optional cooking method, and optional food-specific reasons. It is contextual profile information, not an allergy or a permanent prohibition. |
| Sensory Traits | Optional caregiver-reported sensitivities stored at child-profile level, separately from food-specific refusal reasons. It contains multiple texture aspect/value pairs and an optional free-text description of other sensory characteristics. |
| Familiar food / historical Safe Food | Food marked Eaten in a saved meal review provides evidence of familiarity. Safe Foods was a separate caregiver-entered list in earlier iterations. The merged migration removes its dedicated table. Section 5.9.3 records the deployment boundary. |
| Dietary Pattern | An optional, single caregiver-selected family dietary practice. It guides preferences among eligible suggestions without replacing required allergy checks. Not answered and No specific dietary pattern are distinct. |
| Meal outcome | A caregiver-entered observation: Eaten means some food was swallowed; Tasted means licked or tasted without confirmed swallowing; Untouched means neither tasted nor ate; Unclear means the caregiver cannot determine what happened. |
| Reason for difficulty | An optional caregiver-reported possible explanation attached to a Refused Food or a food/ingredient in an after-meal review. Store its category and predefined value or custom text; Texture also records an aspect. Review reasons may accompany any outcome. Skipping leaves an empty list and does not imply Not sure. |
| Suggestion link / confirmed try | A draft link associates an idea with a food. A successful server save of that check-in records the try. For an existing meal, Confirm & Link Record records the try for the chosen target. |

### 2.4 Record States

These labels describe user-visible workflow states.

| Record / state | Meaning |
| --- | --- |
| Meal check-in · Draft | An unfinished check-in that can be resumed or deliberately deleted. While it exists, another new check-in is unavailable. Confirmed deletion removes it from continuation and permits starting a new check-in; Undo is available for six seconds under I2-US-05. |
| Meal · Awaiting Review | The served-food check-in has been saved, but the after-meal review has not yet been completed. |
| After-meal review · Draft | Outcomes, optional reasons, and photo selections are still being entered or saved. Saving the review updates the existing meal. |
| Meal · Reviewed | Outcomes for every food and every ingredient selected for separate review have been entered, and the review save has succeeded. Unselected ingredients need no outcome. Unclear is an explicit outcome; an unanswered outcome is not equivalent to Unclear. |
| Suggestion · Generated (unsaved) | Three validated ideas appear together. Bringing a card to the front leaves it unprocessed until the caregiver acts. |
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
| Caregiver of a child who accepts a limited range of foods or particular food forms. | Record Refused Foods, optional cooking methods, and food-specific reasons, then consider a practical ingredient or cooking change informed by previous meals. | A recorded starting point for deciding what to offer next. |
| Caregiver whose child responds differently to ingredients within the same dish. | Record the dish's overall outcome and separately record an ingredient left untouched, such as bell pepper in a stir-fry. Add a possible reason when known. | A record that preserves the difference between the dish and its individual ingredients. |
| Caregiver managing food allergies. | Keep the child’s allergy answer current so suggestions generated from Home can be checked against all recorded allergies. | Required exclusions remain distinct from optional family food preferences. |
| Caregiver with limited time for meal logging. | Enter foods manually, omit optional photos and details, and resume an unfinished check-in or review. | A usable record without requiring photos or every optional field. |
| Caregiver deciding whether to try a previously saved idea. | Record its use by saving a linked check-in or by confirming a target in an existing meal. | A clear distinction between interest in an idea and an actual trial. |
| Caregiver who needs to recall earlier meal responses. | Find a past meal and inspect its foods, recorded outcomes, possible reasons, and linked suggestion. | Concrete observations to inform the next meal decision. |

Across these situations, the product supports the caregiver's judgment with organized records and explained suggestions. The caregiver remains responsible for deciding what to offer and for reporting what happened.

## 4. Competitive Landscape

### 4.1 Customer Need

NurtureBites addresses a recurring caregiver task: remember which foods and preparations the child accepted, record what happened in the latest meal, and decide what to offer next.

It connects manually entered meal records, caregiver-reported outcomes and possible reasons for difficulty, the child's profile, and personalized suggestions.

The comparison below covers an overlapping child-feeding product and two broader meal-recording alternatives. It describes documented product features and NurtureBites' planned emphasis.

### 4.2 Comparison with Existing Products

**Sources checked:** Oct 23, 2026. Competitor descriptions reflect the official product pages and developer documentation linked below. The NurtureBites column describes intended behavior and UI flows.

| Product / comparison role | Documented features and overlap | NurtureBites' planned emphasis |
| --- | --- | --- |
| **Playful Eats**<br>Overlapping child-feeding product | • Designed for families with children aged 0–8: Provides parent learning modules, food-themed games, guided food-exploration activities, recipes, and a Food Tracker for progress with target foods.<br>• It therefore overlaps with supporting food variety and keeping food-related progress records.<br>[Official site](https://www.playfuleats.org/) · [Developer's Google Play description](https://play.google.com/store/apps/details?id=com.playfuleats.playfuleats) | • Focus on caregivers of autistic children: connect actual meal-level food and ingredient outcomes and possible difficulty reasons to practical suggestions informed by the child's records.<br>• Apply required restriction checks and distinguish saving an idea from confirming its later use. |
| **MyFitnessPal**<br>Broader meal-logging alternative | • Meal Scan suggests foods from a meal photo. Users select the suggested foods, adjust serving sizes or counts, and add foods the scanner missed.<br>• This overlaps with keeping a structured record of foods in a meal.<br>[Official Meal Scanner documentation](https://support.myfitnesspal.com/hc/en-us/articles/360045761612-How-to-use-the-Meal-Scanner) | • Enter served foods manually with optional reference photos, then record Eaten, Tasted, Untouched, or Unclear for each food, with optional ingredient outcomes and possible reasons.<br>• Use those observations to inform what to try next. |
| **See How You Eat**<br>Broader photo-diary alternative | • Provides a photo food diary without calorie counting, reminders, written reflections and recipes, a progress chart, and PDF food-log sharing.<br>• This overlaps with recording meals and revisiting eating habits over time.<br>[Official product site](https://seehowyoueat.com/) | • Keep structured observations for the child's foods and ingredients alongside profile information. Meals can be logged without photos and linked to suggestions and later trials. |

### 4.3 Planned Differences

- **Caregiver and child context:** Keep the child's allergies, family food preferences, Refused Foods, and Sensory Traits available as distinct inputs. Family preferences guide choices among candidates that satisfy required checks.
- **Food and ingredient observations:** Record each served food's outcome and optionally distinguish an ingredient's response within that dish. Keep the caregiver's possible explanation, such as texture or smell, linked to the relevant record.
- **Practical next steps:** Use saved meal records and the child’s profile to explain a proposed food or preparation change, including what to try and why it may help.
- **Required allergy checks:** Make suggestion generation available only after the allergy question has an explicit answer, and display a candidate only when every applicable required check passes. Missing required information does not count as a pass.
- **Traceable follow-through:** Let caregivers save or dismiss suggestions and record a try by saving a linked check-in or confirming a link to an existing meal. Meal History provides access to the recorded responses and linked suggestion.

## 5. Functional Requirements

### 5.1 Scope, Sources, and Requirement IDs

Each user story follows **As a caregiver, I want … so that …**. Acceptance criteria use **Given–When–Then** and describe expected behavior.

### 5.1.1 Key User Stories for UAT

The five UAT stories cover 13 acceptance criteria. Sections 5.2–5.8 specify all 25 detailed stories, including work outside UAT. Requirement IDs keep their original iteration prefix. The UAT baseline is fixed; other detailed requirements may change in later revisions.

| Key story | User goal | Supporting detailed requirements |
| --- | --- | --- |
| UAT-US-01 | Complete account and child profile setup | I2-US-01–04; I5-US-01–02 |
| UAT-US-02 | Record a meal and its after-meal responses | I2-US-05–08, 10–14 |
| UAT-US-03 | Generate, view, and save a relevant meal suggestion | I2-US-15–17 |
| UAT-US-04 | Use a saved suggestion and record an actual try | I2-US-09, 18–19 |
| UAT-US-05 | Find and revisit meal records | Calendar browsing in I2-US-20 and meal inspection in I2-US-21 |

#### UAT-US-01 — Complete account and child profile setup

**Story:** As a caregiver, I want to create an account and complete my child's profile, so that I can begin recording meals with my child's information available.

**Acceptance criteria**

- **UAT-AC-01.1 — Given** required data-use consent has not been provided, **when** I attempt to continue, **then** further onboarding is blocked and the missing consent is identified.
- **UAT-AC-01.2 — Given** I have entered profile answers, **when** I review and edit one section, **then** its summary updates without losing answers from other sections.
- **UAT-AC-01.3 — Given** I complete the required setup inputs, **when** finishing setup succeeds, **then** the profile is saved, meal logging becomes available, and reopening the profile shows the saved answers.

#### UAT-US-02 — Record a meal and its after-meal responses

**Story:** As a caregiver, I want to record what I served and how my child responded, so that I can keep an accurate record of the meal.

**Acceptance criteria**

- **UAT-AC-02.1 — Given** I am recording or reviewing a meal and want to attach a photo, **when** I select a supported image and save the meal or review, **then** the photo is uploaded and retained with that meal for later viewing.
- **UAT-AC-02.2 — Given** the meal's foods are available for after-meal review, **when** I record each food's outcome and optionally add one or more difficulty reasons for any food, **then** the outcomes and all added reasons are saved with their respective foods in the same meal.

#### UAT-US-03 — Generate, view, and save a relevant meal suggestion

**Story:** As a caregiver, I want to generate an explained suggestion from Home, so that I can decide whether to save it for later or use it now.

**Acceptance criteria**

- **UAT-AC-03.1 — Given** I have answered the allergy question, including No known food allergies, **when** I request suggestions from Home, **then** I see three distinct, actionable cards only after all pass every reported allergy and recorded mandatory dietary restriction check. Each explanation uses the current profile and available meal records. With no meal records, each explanation uses the profile alone. Every child-specific claim must have supporting evidence.
- **UAT-AC-03.2 — Given** generation fails, **when** the server reports an error or the app reaches 70 seconds without a response, **then** Retry is available immediately and saved meal reviews remain accessible. The server allows up to 60 seconds for generation and guardrail checks.
- **UAT-AC-03.3 — Given** three suggestions are available, **when** I browse with a horizontal swipe or a position dot and choose Save or Use now, **then** the action applies to the front card. Save bookmarks it. Use now saves the suggestion and opens its meal check-in.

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

#### I2-US-02 — Enter child basics and food allergies

**Story:** As a caregiver, I want to enter my child's basics and allergies, so that suggestions can be checked against those answers.

**Source:** PRD A.2–3 and Answer-state rules.

- Collect a child nickname and age range. New onboarding offers Under 2 years, 2–3 years, 4–5 years, 6–8 years, and 9–10 years; do not offer 13+ years. Profile-editor consistency and handling of existing older age-band data remain tracked in I3-OD-01.
- Allergy choices: Peanuts, Tree Nuts, Milk / Dairy, Eggs, Soy, Wheat, Fish, Shellfish, Sesame, and No known food allergies.
- Selecting No known food allergies clears the other selections. Selecting an allergy while None is active replaces None with that allergy. Tapping None again leaves the question unanswered. Not answered, No known food allergies, and Selected allergies remain distinct.

**Acceptance criteria**

- **I2-AC-02.1 — Given** Eggs is selected, **when** No known food allergies is selected, **then** only explicit none is stored. Selecting Eggs next replaces None with Eggs.
- **I2-AC-02.3 — Given** the caregiver leaves the allergy question unanswered, **when** automatic suggestions are requested, **then** suggestions remain unavailable rather than treating the missing answer as no allergies.
- **I2-AC-02.4 — Given** new onboarding is open, **when** the age-range menu is displayed, **then** it offers Under 2 years, 2–3 years, 4–5 years, 6–8 years, and 9–10 years, with no 13+ choice.

#### I2-US-03 — Record a Dietary Pattern

**Story:** As a caregiver, I want to record my family's dietary pattern, so that suggestions have practical starting points.

**Source:** Current PRD A.4–5 and How to use profile data; confirmed decision I3-DEC-01.

- Ask “Which dietary pattern does your family follow?” with the concise helper “Choose the option that best describes the diet your family follows for \[child name\].” The answer represents the family's intended dietary choices for the child, separately from the child's food preferences.
- Offer single-select radio choices in this order: No specific dietary pattern, Vegan, Lacto-vegetarian, Ovo-vegetarian, Lacto-ovo vegetarian, Pescatarian, and Flexitarian. Retain the applicable option explanations. Start with no selection; placing No specific dietary pattern first does not select it automatically. Selecting another option replaces the previous choice.
- Preserve Not answered, No specific dietary pattern, and a selected pattern as distinct states. Save and restore the selected pattern when editing the child profile; do not infer a vegan or vegetarian diet from an unanswered question.
- Show “We'll try to follow this dietary pattern when suggesting meals, but it may not be fully reflected in every suggestion.” The pattern is a family preference; every applicable allergy check still takes priority. Map the pattern internally to the preferences below; caregivers do not separately select food groups.

| Dietary pattern | Plant foods | Dairy | Eggs | Seafood | Poultry / red meat |
| --- | --- | --- | --- | --- | --- |
| Vegan | Can include | Prefer to leave out | Prefer to leave out | Prefer to leave out | Prefer to leave out |
| Lacto-vegetarian | Can include | Can include | Prefer to leave out | Prefer to leave out | Prefer to leave out |
| Ovo-vegetarian | Can include | Prefer to leave out | Can include | Prefer to leave out | Prefer to leave out |
| Lacto-ovo vegetarian | Can include | Can include | Can include | Prefer to leave out | Prefer to leave out |
| Pescatarian | Can include | Can include | Can include | Can include | Prefer to leave out |
| Flexitarian | Prefer | Can include | Can include | Can include occasionally | Can include occasionally |

“Can include” means compatible with this preference, subject to all applicable allergy checks; it does not require using that food group in every suggestion.

**Acceptance criteria**

- **I2-AC-03.3 — Given** a child’s profile contains a Dietary Pattern or Refused Foods, **when** a meal review records a different response, **then** the meal observation is saved and the caregiver’s profile answers stay unchanged.
- **I2-AC-03.4 — Given** a new Dietary Pattern question is open, **when** it is skipped, **then** its answer remains Not answered; explicitly choosing No specific dietary pattern stores that distinct answer.
- **I2-AC-03.5 — Given** Vegan is selected, **when** Pescatarian is selected instead and saved, **then** only Pescatarian remains selected and reopening its profile editor restores it.
- **I2-AC-03.6 — Given** Lacto-ovo vegetarian and an egg allergy are recorded, **when** candidates are evaluated, **then** the pattern's egg preference cannot override the required egg-allergy check.

#### I5-US-01 — Record Refused Foods

**Story:** As a caregiver, I want to record foods my child has refused, their cooking methods, and possible reasons, so that suggestions can use food-specific information.

- Refused Foods is optional. Each entry requires a nonblank food name; cooking method and refusal reasons are optional. The trimmed food name must contain 1–200 characters.
- Use the shared reason categories, values, Texture aspects, and custom-text rules in Section 5.5. Allow multiple complete reasons to be added to an entry and individually removed.
- Add Refused Food commits the current food to the list and clears its input form. Permit multiple entries and individual removal. The unadded food form is separate from the committed food list.
- During first-time onboarding, show Skip when the committed list is empty and Continue when at least one food has been added. Skipping keeps an empty list rather than inventing an explicit no-refused-foods answer.
- Auto-save and restore the committed list and in-progress food form, including reasons already added to that form. Only committed food entries are included when saving the profile; selecting a reason without adding it does not commit that reason.
- Keep reasons associated with their own food. Reopening the profile editor restores the saved list. Saving a meal review does not automatically modify these caregiver-entered profile answers.
- Recommendation generation considers recorded refused-food names, cooking methods, and reasons as contextual information about those forms. A refusal is not an allergy or a permanent prohibition.

**Acceptance criteria**

- **I5-AC-01.1 — Given** a nonblank food name of at most 200 characters, **when** Add Refused Food is selected, **then** the food is added even without a cooking method or reasons; a blank or whitespace-only name cannot be added.
- **I5-AC-01.2 — Given** a food has an optional cooking method and multiple added reasons, **when** the profile is saved and reopened, **then** that method and all reasons remain associated with the same food.
- **I5-AC-01.3 — Given** no foods have been added, **when** Skip is selected, **then** onboarding continues with an empty committed list and does not submit an unadded food form.
- **I5-AC-01.4 — Given** added foods and an in-progress food form have been auto-saved, **when** onboarding is reopened, **then** both are restored separately; removing one added food preserves the others.
- **I5-AC-01.5 — Given** a recorded Refused Food has a cooking method and reasons, **when** recommendation context is prepared, **then** those details are available as contextual evidence without classifying the food as an allergy or permanent prohibition.

#### I5-US-02 — Record Sensory Traits

**Story:** As a caregiver, I want to record my child's overall sensory characteristics, so that suggestions can consider those characteristics across different foods.

- Store sensory answers at child-profile level, separately from individual Refused Food entries and meal observations.
- Allow a texture aspect and corresponding predefined value to be selected and added as a pair. Use the 12 Texture aspects and predefined values in Section 5.5; the Sensory Traits texture selector does not include Other.
- Permit multiple pairs, prevent duplicate aspect/value pairs, and allow individual removal. Changing the pending aspect clears its incompatible pending value.
- Provide a separate optional free-text field for other sensory characteristics. Both the texture list and this text may be empty; continuing must not require a sensory answer.
- Auto-save and restore the added pairs and free text. Show them in onboarding review and Child Profile; display Not entered when both are empty.
- Profile editing follows I2-US-22: saving commits changes and returns to Child Profile, while Previous discards that editor's uncommitted changes. Saving a meal review does not automatically change the saved sensory answers.
- The existing requirement to consider current sensory answers during future generation in I2-US-15–16 remains in force. Input persistence alone does not demonstrate recommendation integration; see the implementation gap in Section 5.9.3.

**Acceptance criteria**

- **I5-AC-02.1 — Given** a texture aspect and valid value are selected, **when** Add is selected, **then** the pair appears once; adding the same pair again is unavailable, and removing one pair preserves other pairs and free text.
- **I5-AC-02.2 — Given** added texture pairs and optional text have been saved, **when** onboarding is resumed or the saved profile is reopened, **then** those answers are restored and shown in the corresponding summary.
- **I5-AC-02.3 — Given** no texture pairs or text have been entered, **when** Continue is selected, **then** onboarding can proceed and the summary shows Not entered without inventing a sensory characteristic.
- **I5-AC-02.4 — Given** the Sensory Traits section is edited from Child Profile, **when** saving succeeds, **then** its summary updates and unrelated answers remain; choosing Previous instead discards the uncommitted changes.

#### I2-US-04 — Resume and finish onboarding

**Story:** As a caregiver, I want to save progress and review my answers before finishing, so that I can complete setup without re-entering information.

**Source:** PRD A, Review the child profile and Onboarding Interaction Requirements.

- Auto-save after each step or meaningful change; restore the latest saved state after reopening.
- Provide Previous and Continue, with Skip for optional questions where appropriate. Previous keeps the draft. Show the autosave indication, step text, and visual progress.
- Use eight steps in order: Account, Consent, Child basics, Allergies, Dietary Pattern, Sensory Traits, Refused Foods, and Review. Display the active step number and progress out of eight.
- Safe Foods and other Dietary Restrictions are excluded from first-time onboarding. The Dietary Restrictions editor remains available through allergy editing. See Section 5.9.3 for the Safe Foods migration.
- Review five sections: Child basics, Allergies, Dietary Pattern, Sensory Traits, and Refused Foods. Edit returns to the corresponding input and then to review without losing unrelated answers.
- When a signed-in caregiver has an onboarding draft, provide Sign in to another account from the setup entry screen. Preserve the draft under the current account before signing out, then open login. Signing in again to that same account restores its saved draft; another account must never display or submit it.
- If preserving the draft or switching accounts fails, show an error without claiming a successful switch or silently discarding the saved draft.
- Finish setup saves the profile and makes meal logging available; failure retains the review and answers with Retry. Do not launch the excluded tutorial. The exact landing screen remains I3-OD-08 in Section 5.9.2 without changing the required successful-setup behavior.

**Acceptance criteria**

- **I2-AC-04.1 — Given** onboarding answers have been saved, **when** the app is closed and reopened, **then** the latest saved onboarding state is restored.
- **I2-AC-04.2 — Given** profile review is open, **when** one section is edited and the caregiver returns, **then** its summary updates and unrelated answers are retained.
- **I2-AC-04.3 — Given** Finish setup fails, **when** the failure is displayed, **then** the review and answers remain available with Retry and no false completion confirmation.
- **I2-AC-04.4 — Given** Finish setup or its Retry is tapped, **when** saving is pending, **then** the completion button shows a spinning progress indicator, remains disabled, and repeated taps produce no extra submission; success completes setup, while failure permits retry without losing answers.
- **I2-AC-04.5 — Given** first-time onboarding is open, **when** the caregiver advances through setup, **then** the eight steps follow the specified order, Safe Foods and other Dietary Restrictions are not requested, and review contains the five current child-profile sections.
- **I2-AC-04.6 — Given** account A has a saved onboarding draft, **when** the caregiver selects Sign in to another account and later signs back in to A, **then** A's saved answers and step are restored.
- **I2-AC-04.7 — Given** account A's onboarding draft has been preserved during switching, **when** account B signs in, **then** B cannot see or submit A's draft.
- **I2-AC-04.8 — Given** draft preservation or account switching fails, **when** the failure is handled, **then** an error is shown, no false switch-success state appears, and the saved draft remains recoverable by its account.
- **I2-AC-04.9 — Given** a saved login and completed profile for the same account, **when** the app opens offline, **then** Home opens. An account mismatch clears the credentials and local profile and returns to sign-in. A signed-in caregiver can continue an unfinished onboarding draft offline. Sign-in, sign-up, and Finish setup require a server response.

### 5.3 Meal Check-in

#### I2-US-05 — Start or resume the ongoing meal

**Story:** As a caregiver, I want to start a meal or continue the current draft, so that one meal is recorded consistently across steps.

**Source:** PRD B.1; Figma HomeScreen and B.1 suggestion handoff.

- Entry routes include Home, Meal Log, the empty-history action, and Record a try → Log a meal.
- Home provides Get a suggestion independently of the meal check-in flow; see I2-US-16.
- When an unfinished meal check-in exists, show Ongoing meal and its next step. Another new check-in is unavailable until the current draft is completed or deliberately deleted.
- On the Ongoing Meal card and the check-in draft in Meal History's Continue Logging area, provide an overflow menu with Delete draft and a confirmation. Cancel preserves the draft; only successful confirmed deletion removes it from continuation and permits a new check-in.
- After successful deletion, show a deletion message with Undo for six seconds. Undo restores the same draft and its inputs only if no new draft exists; it must not overwrite a newer draft.
- Show deletion or restoration errors without false success. Leaving the screen after deletion must not auto-save and resurrect the deleted draft. This action applies to an unfinished Meal Check-in draft, not an after-meal-review draft or a saved meal record.
- Back keeps the draft. Reopening restores the last unfinished screen. Back closes an open popup first.
- After Continue draft, Back returns to Ongoing Meal until the caregiver advances to a later step. Editing inputs, opening or closing a popup, or viewing a full photo does not count as advancing.
- After the first forward step, Back follows the normal step order, even at the screen where the caregiver resumed. Each new Continue draft starts this rule again.

**Acceptance criteria**

- **I2-AC-05.1 — Given** an unfinished check-in exists, **when** meal logging is opened, **then** the ongoing meal, continuation action, and draft-deletion menu are shown; a second new meal remains unavailable until the draft is completed or successfully deleted.
- **I2-AC-05.2 — Given** meal details and foods have been entered, **when** the caregiver navigates back or resumes the unfinished flow, **then** the same draft and valid inputs are restored.
- **I2-AC-05.3 — Given** a check-in draft deletion confirmation is open, **when** Cancel is selected, **then** the draft remains unchanged; confirming and successfully deleting it removes its continuation entry.
- **I2-AC-05.4 — Given** a draft was successfully deleted, **when** Undo is selected within six seconds and no new draft exists, **then** the original draft and its inputs are restored; after the window expires, Undo is unavailable.
- **I2-AC-05.5 — Given** a new draft exists after an earlier deletion, **when** restoration of the earlier draft is attempted, **then** the new draft is preserved and restoration failure is reported.
- **I2-AC-05.6 — Given** draft deletion succeeded, **when** the caregiver leaves and reopens meal logging without Undo, **then** the deleted draft is not auto-saved or restored; a failed deletion instead leaves the original draft available and shows an error.
- **I2-AC-05.7 — Given** a caregiver has resumed a draft and stayed on that step, **when** they press Back with no popup open, **then** Ongoing Meal opens with their inputs retained.
- **I2-AC-05.8 — Given** the caregiver has advanced at least once since resuming, **when** they press Back from the food list, **then** photo confirmation opens if a photo exists, or photo selection opens otherwise. Back continues to follow the normal order on returning to the originally resumed step.

In version 4.2.4, the two Back-navigation criteria above were I2-AC-05.3 and I2-AC-05.4. Their current IDs are I2-AC-05.7 and I2-AC-05.8.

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
- Choosing Skip photo from the before-photo step clears the current draft's before-photo state and persisted file/URL reference, including when a photo was selected earlier. After the cleared draft is saved, remove its app-managed local photo file where applicable. Keep meal details, foods, ingredients, and suggestion mappings; continue manual entry and do not restore the old photo when reopening. This rule does not promise deletion of remote copies or the caregiver's source image.
- Supported image formats/size limits are unresolved; do not invent limits.

**Acceptance criteria**

- **I2-AC-07.1 — Given** no photo is selected, **when** Skip photo is chosen, **then** the caregiver can manually add foods and save a valid check-in.
- **I2-AC-07.2 — Given** a photo and food list exist, **when** replacement is canceled or invalid, **then** the original photo, foods, details, and mappings remain intact.
- **I2-AC-07.3 — Given** a valid replacement is confirmed after the clearing warning, **when** it is applied, **then** the old food list and associated mappings clear while meal details remain.
- **I2-AC-07.4 — Given** the current check-in draft has a before-meal photo, **when** the caregiver returns to the photo step and chooses Skip photo, **then** its photo state and persisted file/URL reference are cleared, its app-managed local photo file is removed where applicable after persistence, and manual entry continues with meal details and foods preserved; reopening does not restore the old photo.

#### I2-US-08 — Manage served foods and ingredients

**Story:** As a caregiver, I want to add and edit served foods with optional detail, so that later outcomes refer to the correct food and form.

**Source:** PRD B.3–4 and Food items and ingredients.

- Require a nonblank food name. Optional fields include removable ingredient chips, cooking method, and additional details.
- Cooking methods: Raw, Boiled, Steamed, Pan-fried, Stir-fried, Baked, Roasted, Mashed, Blended, Other.
- Save food updates its card; Cancel/Back/close restores the popup's opening values. Only one food card is expanded at a time.
- Ingredients belong to their served food; the same ingredient in two dishes remains two contextual entries.
- Removing a food removes its ingredients and meal-specific suggestion mappings. Undo restores the food, ingredients, and selections. Removing one ingredient retains its parent and siblings and detaches mappings to that removed target. Original saved suggestions and earlier meals remain unchanged.

**Acceptance criteria**

- **I2-AC-08.1 — Given** a blank or whitespace-only name, **when** Save food is evaluated, **then** saving is unavailable; a nonblank name permits saving with all optional fields empty.
- **I2-AC-08.2 — Given** egg appears in two served dishes, **when** one dish's ingredients are edited, **then** the other dish's egg entry is unchanged.
- **I2-AC-08.3 — Given** a food has ingredients and a suggestion mapping, **when** it is removed and Undo is selected, **then** the food, ingredients, and selections are restored; the original saved suggestion is never deleted.

#### I2-US-09 — Link a saved suggestion to a food during check-in

**Story:** As a caregiver, I want to link a saved suggestion to the food I am adding or editing, so that saving the check-in records which food I served with that suggestion.

**Source:** PRD B.5 and C-4.

- Open Link a saved suggestion or Change in the food editor. The food being edited is the target. Choose one saved suggestion. Tapping the selected suggestion again keeps it selected.
- Link suggestion requires a selection. For a new food, it fills an empty name or ingredient list from the suggestion, preserves fields the caregiver already entered, adds the linked food immediately, and closes the editor. For an existing food, it returns to the editor. Save food commits the link; Cancel or close preserves the card's original link.
- Each food can have one suggestion; a suggestion can target one food in the meal. Committing a link to another food moves it to that food.
- The editor's × takes effect on Save food. The food card's × removes the link immediately and keeps the original saved suggestion.
- When the server saves a check-in with a linked suggestion, it records a try for that meal and food and marks the suggestion Tried.

**Acceptance criteria**

- **I2-AC-09.1 — Given** the picker is open for the current food, **when** no suggestion is selected, **then** Link suggestion is disabled. Selecting a suggestion enables it.
- **I2-AC-09.2 — Given** a suggestion is selected for a new food, **when** Link suggestion is tapped, **then** only the empty name or ingredient list is filled from the suggestion and the linked food is added immediately. For an existing food, the picker returns to the editor and Save food commits the link.
- **I2-AC-09.3 — Given** a check-in contains a linked suggestion, **when** the server saves the meal, **then** the server creates a try for that meal and food and Saved Suggestions shows Tried.
- **I2-AC-09.4 — Given** a food has an existing suggestion link, **when** the caregiver selects a replacement through Change or removes the popup chip using ×, **then** Save food applies the change, while cancelling or closing the popup preserves the original link. (Iteration 4 addition)
- **I2-AC-09.5 — Given** a food card has a suggestion, **when** its × is tapped, **then** the card loses the link immediately and the suggestion remains in Saved Suggestions.
- **I2-AC-09.6 — Given** a suggestion is linked to food A, **when** the caregiver applies it to food B, **then** the link moves from A to B on Save food for an existing B or on Link suggestion for a new B. Canceling an uncommitted edit leaves the link on A.
- **I2-AC-09.7 — Given** Use now or Record a Try opens a new-meal check-in, **when** its food list opens, **then** the suggested food is appended once with its name, ingredients and link. Other draft foods remain. An existing link, removal of the food, or unlinking during the same entry does not add it again. Turning off Trying this suggestion removes the link and retains the food.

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
- **I2-AC-10.4 — Given** final check-in submission fails, **when** the app saves the last input step locally, **then** it reports a saved draft only after the local write succeeds. The draft retains food, ingredients, device photos, and suggestion links for its owning account. Reopening the app or regaining connectivity never submits it automatically.
- **I2-AC-10.5 — Given** the server saved a check-in but its response was lost, **when** the caregiver submits the same check-in again, **then** the server returns the existing meal. The app reports that the meal was already saved, completes the draft, and returns Home. Matching uses the same account and meal contents regardless of food or ingredient order.

### 5.4 After-meal Review

#### I2-US-11 — Review the existing meal with an optional after photo

**Story:** As a caregiver, I want to reopen a meal and optionally add an after photo, so that my observations stay with the original meal.

**Source:** PRD C, Purpose and Entry; C-1.

- For a meal awaiting review, Add after-meal review from check-in, Home, or History opens the existing meal and resumes its unfinished draft if one exists.
- A completed review is read-only in the app. Meal details show the available photos, food and separately tracked ingredient outcomes, and recorded difficulty reasons.
- Opening After-meal Review again for the same meal shows the completion screen.
- Camera/gallery/files → Check your photo → Use this photo → Food Outcomes. Confirmation shows only the selected after photo, which can be enlarged. Continue without photo opens Food Outcomes directly.
- Food Outcomes displays available meal photos above the food list, labeled Before meal on the left and After meal on the right when both are available. Each opens independently. Omit missing or unreadable images and omit the photo area if neither can be shown. Returning from an enlarged image retains all outcome inputs.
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
- **I2-AC-11.6 — Given** an after photo has been selected, **when** Check your photo opens, **then** only the after photo is shown and can be enlarged. Use this photo opens Food Outcomes with the available before and after images above the foods. Returning from enlargement preserves answers; no placeholder appears for a missing image.
- **I2-AC-11.7 — Given** Check your photo is open, **when** Replace photo is selected, **then** the same source-selection sheet pattern as Before-meal photo opens. Cancel closes the sheet and preserves the photo and review inputs.

#### I2-US-12 — Record food and optional ingredient outcomes

**Story:** As a caregiver, I want to record what happened to each food and selected ingredients, so that the meal captures both whole-dish and ingredient responses.

**Source:** PRD C-2 and B.4 for the flow; confirmed decision I3-DEC-02 retains this specification's meal-outcome labels and meanings over conflicting PRD wording.

- Each food starts unanswered and accepts one outcome. Selecting the same outcome again keeps it selected; selecting a different outcome replaces the previous selection. This also applies to separately tracked ingredient outcomes. Every food and every ingredient selected for separate review must have an explicit outcome before Continue is enabled.
- Eaten: observed swallowing of some food. Tasted: licked/tasted without confirmed swallowing. Untouched: neither tasted nor ate, even if handled, smelled, or moved. Unclear: cannot determine what happened.
- Outcome definitions remain in this specification only; the outcome screen does not display definitions or provide a definition helper.
- Selecting an ingredient chip adds its own outcome row beneath its parent; deselection stops separate tracking. Do not copy the dish outcome automatically to ingredients.
- Add a food and Edit reuse the food popup without leaving the meal.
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
- Other is available as a top-level category and within the value menus specified in Section 5.5, including every Texture aspect. It requires nonblank custom text of at most 2,000 characters. Store that text with its category and any Texture aspect, restore it when reopened, and display the entered wording. Distinct custom reasons in the same category may coexist; do not add an identical reason twice. An incomplete reason is not saved.
- Skipping with no reasons leaves an empty list rather than inventing Not sure. Back/resume retains outcomes and completed reasons.
- Use the controlled mappings in Section 5.5. The final Texture aspect is What the inside feels like, as specified in the current PRD. Only the encoding of Not sure remains open; see I3-OD-04 in Section 5.9.2.

**Acceptance criteria**

- **I2-AC-13.1 — Given** an omelet is Eaten, **when** the caregiver adds Color = Yellow as a possible difficulty, **then** the reason is stored against that omelet without changing Eaten.
- **I2-AC-13.2 — Given** Texture → How hard it feels → Hard is selected, **when** Add is chosen, **then** category, aspect, and value are stored together; changing aspect clears only the incompatible pending value.
- **I2-AC-13.3 — Given** top-level Other or Other in a value menu is selected, **when** the custom text is empty, whitespace-only, or exceeds 2,000 characters, **then** the incomplete or invalid reason cannot be added; a valid custom reason retains its category and any Texture aspect.
- **I2-AC-13.4 — Given** no reasons were entered, **when** Skip is chosen, **then** the review continues with an empty reason list and no inferred Not sure entry.
- **I2-AC-13.5 — Given** two distinct custom reasons have been added under the same category, **when** the review is saved and reopened, **then** both retain their category, any Texture aspect, and text against the intended target; an identical reason is not duplicated.

#### I2-US-14 — Save or retry the after-meal review

**Story:** As a caregiver, I want a clear save result and recovery path, so that my observations are retained even if saving fails.

**Source:** PRD C-4.

- Save outcomes, optional reasons, and available photos against the existing meal.
- While pending, show Saving this Review, retain the draft, disable duplicate save submission, and allow Return back to edit.
- A late save response must not overwrite newer edits.
- Only confirmed success shows the saved status and meal summary, with actions to return Home or open Saved Suggestions. Saving the review does not start suggestion generation or record a second try for a linked suggestion.
- If submission fails, the unfinished review keeps its photos and answers. The caregiver can retry or return to edit the draft. Retry submits the review for the same meal.

**Acceptance criteria**

- **I2-AC-14.1 — Given** a review save is pending, **when** the screen is shown, **then** saving status appears, duplicate submission is prevented, and returning to edit preserves the inputs.
- **I2-AC-14.2 — Given** a save fails, **when** Retry later succeeds, **then** one existing meal receives the review and the retained draft supplies its outcomes, reasons, and selected photos.
- **I2-AC-14.3 — Given** the caregiver returned to edit and changed an outcome, **when** an earlier save response arrives, **then** it does not overwrite the newer edit.
- **I2-AC-14.4 — Given** saving succeeds, **when** the success screen opens, **then** it shows the actual meal summary and offers Home or Saved Suggestions without starting generation. Reopening the review flow for that meal shows the same completion screen.
- **I2-AC-14.5 — Given** a saved meal's details are available on the device, **when** the caregiver opens it offline, **then** photos, outcomes, and reasons can be entered in a review draft scoped to that account and meal. If the meal details are unavailable after restart, show a connection message until they can be loaded. Adding or deleting a review food also needs a connection.
- **I2-AC-14.6 — Given** final review submission fails, **when** the app preserves the last input step, **then** it confirms draft storage only after a successful local write. The caregiver can edit or manually resubmit the same review. Across devices, the last server submission updates the meal.

### 5.5 Controlled Reason Values

The predefined values originate from PRD C-3. Refused Foods (I5-US-01) and after-meal difficulty reasons (I2-US-13) share the categories, values, and custom-text rules below. They describe caregiver-reported possibilities, not inferred child traits.

- Offer Other as a top-level category without a predefined value selector; require custom text.
- Offer Other in the value menus for Food Smells, Tastes, Food Arrangement, Ingredient Pieces Size, Serving Temperature, Colors, and every Texture aspect.
- Custom text must be nonblank and at most 2,000 characters. Preserve its category, any Texture aspect, and entered text across save, reload, and display. Distinct custom reasons under one category may coexist; prevent identical duplicates.
- Sensory Traits (I5-US-02) reuses only the 12 predefined Texture aspect/value mappings. Its texture selector does not include Other; other sensory characteristics use its separate optional free-text field.
- Display spelling may be normalized consistently without changing meaning. Skipping reasons stores an empty list, not Not sure.

| Category | Mapped values |
| --- | --- |
| Food Smells | Fruit-like; Fresh herb or leafy smell; Mushroom-like; Toasted or browned smell; Sweet-smelling, like vanilla or caramel; Milk, butter, or cheese-like; Meaty or broth-like; Egg- or cabbage-like smell; Sea or seafood-like; Aged or fermented-food smell; Warm or sharp spice smell; Cool mint-like smell; Smoke- or char-like smell; Other (custom text) |
| Tastes | Sweet; Salty; Sour; Bitter; Savory, rich taste; Other (custom text) |
| Food Arrangement | Evenly distributed; Unevenly distributed; Clustered; Other |
| Ingredient Pieces Size | Fine; Small; Large; Other (custom text) |
| Serving Temperature | Hot; Warm; Cool / chilled; Room temperature; Other (custom text) |
| Colors | Red; Yellow; Green; Brown; White; Others |
| Not sure | Category is offered; value/encoding rule remains I3-OD-04 in Section 5.9.2 |
| Other category / Other within a value menu | Nonblank caregiver text, maximum 2,000 characters, retaining its category and any Texture aspect. Top-level Other requires no additional predefined value. |

| Texture aspect | Predefined values |
| --- | --- |
| How hard it feels | Soft; Hard |
| How it breaks when bitten | Crumbly; Crunchy |
| How much chewing it needs | Tender; Chewy; Tough |
| How much it sticks | Non-sticky; Sticky |
| How springy it feels | Springy; Rubbery |
| How thick a liquid feels | Thin; Thick |
| How moist it feels | Dry; Moist; Juicy; Wet |
| How oily it feels | Non-fatty; Oily |
| How grainy it feels | Grainy; Powdery |
| How dense it feels | Dense; Airy |
| How the surface feels | Smooth; Rough; Bumpy; Crusty; Fuzzy |
| What the inside feels like | Fibrous; Fleshy; Layered; Spongy |

### 5.6 Personalized Recommendations and Saved Suggestions

#### I2-US-15 — Apply required checks before suggesting food

**Story:** As a caregiver, I want suggestions checked against my child's allergies and recorded mandatory dietary restrictions and informed by Refused Foods, Sensory Traits, and meal records, so that conflicting or unverified candidates are withheld.

**Source:** PRD A.3 Recommendation rules and Recommendation Priority; linked PRD D for the recommendation workflow; Iteration 5 profile and Home-generation decisions.

- Home generation requires an explicit allergy answer, including No known food allergies. An unanswered allergy question pauses generation. Apply all reported allergies and recorded mandatory dietary restrictions together. Check reviewed ingredient data before generation and recheck every proposed ingredient before display, including sauces, coatings, and composite ingredients. Missing data yields Unknown. Withhold a candidate if any applicable allergy check returns Conflict or Unknown.
- After eligibility, use accumulated meal-log observations, including Eaten meals as evidence of familiar foods and responses to the same food or preparation, along with Refused Foods with their cooking methods and reasons, and the child's Sensory Traits to choose a practical next step. The Dietary Pattern mapping in I2-US-03 guides eligible choices; it does not override an allergy check. Refused Foods and sensory answers inform personalization; they are not allergy substitutes, and a refusal is not a permanent prohibition. Implementation gaps in profile-input integration are recorded separately in Section 5.9.3.
- Apply caregiver profile edits to future Home generation; do not automatically modify profile answers or rewrite historical meals.

**Acceptance criteria**

- **I2-AC-15.1 — Given** one applicable allergy check is Unknown, **when** a candidate is validated, **then** it is withheld even if its other checks pass.
- **I2-AC-15.2 — Given** a milk allergy is recorded, **when** a candidate, even one labeled lactose-free, fails the milk-allergy check, **then** it is withheld.
- **I2-AC-15.3 — Given** a dish's main ingredient passes but its sauce conflicts with a recorded allergy, **when** the candidate is validated for display, **then** the entire candidate is withheld.
- **I2-AC-15.4 — Given** the caregiver updates allergies, Refused Foods, reasons, Sensory Traits, or Dietary Pattern, **when** a future suggestion is generated from Home, **then** validation and personalization use the updated answers rather than the previous profile values.

#### I2-US-16 — Generate and review an explained suggestion

**Story:** As a caregiver, I want to generate a suggestion from Home and read an explained next step, so that I can save it or use it when I choose.

**Source:** Linked PRD D card content, generation failure, and common rules; Home as the generation entry; profile and meal-log inputs from Sections 5.2–5.4.

- Generation starts when the caregiver selects Get a suggestion on Home, Regenerate on a decided card, or Retry after generation failure. Completing meal check-in or after-meal review does not generate a suggestion and does not open the recommendation flow.
- Use the current child’s profile, including age, allergies, recorded mandatory dietary restrictions and Refused Foods with any preparation and reasons. Meal observations and earlier suggestions add evidence when available. A missing meal history does not block generation. The requirement for sensory personalization and its implementation status are recorded separately in Section 5.9.3.
- Show progress for the initial batch. Display all three distinct cards only after all pass validation. Keep the other two cards available during regeneration of an individual card.
- For both initial generation and regeneration, the server allows 60 seconds for generation and guardrail checks. The app stops waiting 70 seconds after the request starts. A network failure, server failure, empty or incomplete result, invalid response ID or blank required text shows Retry as soon as the failure is known. Retry leaves existing meals and saved reviews available.
- The three cards form a circular horizontal stack. Position dots select a card directly. Each card keeps its state while the caregiver browses. Only the front card accepts input and is exposed to assistive technology.
- Save, Dismiss and Use now act on the front card.
- Leaving the suggestion screen or closing the app during generation or while an unsaved card is shown does not record a save, dismissal, or try. Retry remains available after a failure. Unprocessed generated cards are not listed as per-meal unfinished recommendation reviews on Home.
- Saving an after-meal review does not start generation. The next Home request uses the latest saved profile and meal records.
- If the allergy question is unanswered, Home identifies the missing answer and sends no request. With an explicit answer and no saved meals, request three distinct suggestions using the confirmed profile. The explanation must not invent a meal observation.

**Acceptance criteria**

- **I2-AC-16.1 — Given** I am on Home and have not tapped Get a suggestion, **when** the screen is shown, **then** no new suggestion is created, including after a meal review has just been saved.
- **I2-AC-16.2 — Given** the caregiver has answered the allergy question, **when** Get a suggestion is selected on Home, **then** the app requests three distinct cards in one batch, including when meal history is empty. Each validated card offers Save, Use now and Dismiss.
- **I2-AC-16.3 — Given** generation fails after meal reviews were already saved, **when** the failure screen appears, **then** Retry is offered on the Home suggestion UI and the saved meal reviews remain available unchanged.
- **I2-AC-16.4 — Given** a generation request fails or its results are empty, incomplete, duplicated or invalid, **when** the app receives the response, **then** Retry is available immediately and no partial batch or example card appears. The server allows 60 seconds for generation and validation. Without a response the app stops waiting at 70 seconds, for both initial generation and single-card regeneration.
- **I2-AC-16.5 — Given** all three cards pass validation, **when** I browse with a horizontal swipe or a position dot, **then** the selected card comes to the front with its position, food name, What to try and Why this may help. A tap flips it to its ingredient and preparation tip. Vertical dragging scrolls its text.
- **I2-AC-16.6 — Given** a suggestion card is visible, **when** I leave the suggestion screen or close the app without Save, Use now, or Dismiss, **then** the suggestion is not saved and no try is recorded.
- **I2-AC-16.7 — Given** I have updated an unfinished after-meal review and saved it, **when** I return to Home, **then** generation does not start by itself; the next Get a suggestion uses the updated records.
- **I2-AC-16.8 — Given** earlier meals are deleted or inaccessible, **when** I request a suggestion with an explicit allergy answer, **then** the app accepts a result grounded in available profile evidence. If generation fails I can retry. No explanation attributes an unrecorded response to my child.

#### I2-US-17 — Save, use now, dismiss, and undo suggestion actions

**Story:** As a caregiver, I want to keep useful suggestions, use one immediately, or dismiss unsuitable ones, so that the saved list and try records reflect what I chose.

**Source:** Linked PRD D, Completed recommendations, All Suggestions Reviewed, and Common rules; Home Save / Use now.


- The front card offers Dismiss, Use now and Save. Horizontal swipes and position dots browse the circular stack. Tapping flips the card and vertical dragging scrolls its text. Browsing preserves each card's state and sends no generation request.
- Save bookmarks the card. Dismiss opens that card's reason selector. Available reasons include restriction conflict, dislike of the food or its form, family preferences, preparation burden, ingredient availability and already tried. Done commits one or more selected reasons. Skip dismisses with an empty reason list. A bookmark or dismissal alone creates no try.
- After a successful decision the card stays in its slot with its saved or dismissed status. Undo applies only to that card. Undoing dismissal clears its reasons. Undoing Save removes only a bookmark created by that action and preserves independent tries and pre-existing bookmarks. Regenerating the slot ends the previous card's Undo opportunity.
- Regenerate replaces only the decided card with one validated suggestion. Other cards can be browsed and acted on while it loads. Repeated taps on that slot cannot start duplicate requests. There is no daily regeneration limit. Failed regeneration retains that card's decision and offers Retry. Top Back returns Home.
- Use now saves the selected idea and opens a new meal check-in with that suggestion selected. Returning without a successfully saved meal linked to that suggestion automatically reverses the new bookmark. This includes saving a meal after unlinking the suggestion. If reversal fails, show the saved card and an error, with Undo available. If the linked meal is saved, preserve Tried and offer Regenerate on the completed card.
- A failed Save, Dismiss or Undo preserves that card's preceding state. The caregiver can return Home offline and explicitly retry a failed decision after reconnecting. Leaving the screen preserves committed decisions and clears temporary choices.

**Acceptance criteria**

- **I2-AC-17.1 — Given** the front card was newly saved, **when** I select Undo on that card, **then** the new bookmark is removed and its front face returns in the same slot. Other cards and independent trials are preserved.
- **I2-AC-17.2 — Given** dismissal is initiated, **when** its optional reason is skipped, **then** dismissal completes without an invented reason.
- **I2-AC-17.3 — Given** I drag the front card horizontally, **when** I release it, **then** a completed swipe brings the neighboring card to the front and a short drag returns the current card to place. Neither gesture saves or dismisses a card.
- **I2-AC-17.4 — Given** the dismissal reason selector has no choices selected, **when** its state is evaluated, **then** Done is disabled; selecting multiple reasons retains each selection and enables Done, and clearing all disables it again.
- **I2-AC-17.5 — Given** card A is saved and card B is dismissed, **when** I choose Undo on B, **then** only B returns to its front face with its dismissal reasons cleared. A remains saved.
- **I2-AC-17.6 — Given** the front card is undecided, **when** I inspect its actions, **then** Dismiss, Use now and Save are available. Top Back returns Home without processing an undecided card.
- **I2-AC-17.7 — Given** a Save, Dismiss or Undo fails on a card, **when** the error appears, **then** that card retains its previous state and the other two cards remain available.
- **I2-AC-17.8 — Given** a card has a committed decision, **when** I leave the screen, **then** the decision remains saved. Returning Home does not undo any decision or generate additional cards.
- **I2-AC-17.9 — Given** a card is saved or dismissed, **when** I choose Regenerate, **then** only its slot requests a new card. I can act on the other slots during the request. Repeated taps do not duplicate the in-flight request. Failure preserves the original decision and offers Retry.
- **I2-AC-17.10 — Given** Use now has opened check-in, **when** I return without saving a meal linked to that suggestion, **then** the new bookmark is automatically reversed and that slot returns to its undecided face. Reversal failure leaves that card saved, displays an error and offers Undo. A successful linked save retains the try and the completed card offers Regenerate.

#### I2-US-18 — Revisit and remove saved suggestions

**Story:** As a caregiver, I want to reopen saved suggestions, so that I can inspect an idea before using it.

**Source:** Linked PRD D, Saved Suggestions tab, detail bottom sheet, and Common rules.

- List saved suggestions by save time descending, with food name, a one-sentence What to try preview truncated with an ellipsis if needed, source date/type when available, and Tried when trials exist. Re-entering refreshes saved status and restores list scroll; closing details retains it.
- Details show recommendation text and any available source date/type, with fixed title/date/close/footer controls and vertically scrolling body. Record a Try is shown for zero trials; Add a Try for one or more.
- Show one Tried/meal-date chip per trial. Add meal type only to distinguish separate trials on the same date; overflow chips scroll horizontally. Each chip opens that trial's linked meal ID.
- Remove is allowed whether or not the suggestion has confirmed tries. It removes only that item from Saved Suggestions and preserves the suggestion's meals, trials, and helpfulness. Disable duplicate removal while pending and keep the item/sheet until success. Success closes the sheet, refreshes the list, and confirms removal; removing the last item shows the empty state with View Meal History.
- Failed removal shows “Changes couldn't be saved. Please try again.” and retains the item/sheet. If a suggestion is no longer saved, show that message and refuse to open details, or close already-open details and refresh.
- Deleting a suggestion's source meal, when a source meal exists, retains its saved text/source date and leaves Remove and trial recording usable; only navigation to the source meal is blocked. Suggestions generated from Home without a single source meal still support Remove and trial recording.
- If a trial's linked meal is inaccessible, show “The linked meal is no longer available.” and keep details open.
- Close/background/downward-dismiss/system Back closes details; if the method menu is open, close the menu first.

**Acceptance criteria**

- **I2-AC-18.1 — Given** a suggestion is saved without a confirmed try, **when** it is reopened, **then** its explanation and any available source information are visible, Record a Try is offered, and no Tried status appears.
- **I2-AC-18.2 — Given** the final saved suggestion is removed successfully, **when** the list refreshes, **then** the empty state and meal-history route appear; its meals, trials, and helpfulness remain stored.
- **I2-AC-18.3 — Given** confirmed tries are shown in details, **when** one Tried/date chip is selected, **then** that trial's linked meal opens; trials sharing a date are distinguished by meal type.
- **I2-AC-18.4 — Given** saved suggestions have different save times, **when** the list is opened, **then** they appear newest-save first; returning from a detail sheet or another tab restores list scroll after refreshing saved status.
- **I2-AC-18.5 — Given** removal is pending or fails, **when** its state is displayed, **then** duplicate pending requests are blocked and the item/sheet remain until success; failure displays a retryable error.
- **I2-AC-18.6 — Given** the source meal was deleted, **when** its saved suggestion opens, **then** its text/source date, Remove, and Record a Try/Add a Try remain available while source-meal navigation is blocked.
- **I2-AC-18.7 — Given** the meal for a selected Tried chip is inaccessible, **when** navigation is attempted, **then** the unavailable-meal message is shown and the detail sheet stays open.
- **I2-AC-18.8 — Given** a suggestion is no longer saved, **when** its details are requested or refreshed, **then** the no-longer-saved message appears, any open sheet closes, and the saved list refreshes.
- **I2-AC-18.9 — Given** a saved suggestion has one or more confirmed tries, **when** Remove succeeds, **then** it disappears from Saved Suggestions while its meals, confirmed tries, and helpfulness remain stored; existing tries do not block removal.

#### I2-US-19 — Confirm actual use and optional helpfulness

**Story:** As a caregiver, I want to link an actual try to a meal and target food, so that using a suggestion is recorded separately from saving it.

**Source:** Linked PRD D, Link record (select meal), Link record (confirm and link), Try record feedback, and Common rules; PRD B.5/C-4 for new-meal attachments; Home Use now in I2-US-17.

- Record a Try and Add a Try in Saved Suggestions must offer Link an existing record or Log a meal. Section 5.9.3 records the gap in the current app. Home Use now saves the card and opens check-in directly. Trying this suggestion starts selected; an unfinished check-in must be continued first.
- Query the same child's meals **first saved after the suggestion's creation timestamp**, ordered by meal date descending. Eligibility uses first-save time, not the meal's date or a later edit timestamp. Both Reviewed and Not reviewed records can be selected.
- Start with no meal selected; Continue requires a single selection. Loading disables Continue without showing a premature empty state. Show No eligible meal records yet only after a successful empty response; failed loading offers Retry and keeps Continue disabled until fresh data arrives.
- Confirmation lists foods and separately tracked ingredients from the selected meal. Require exactly one target, either a food or a tracked ingredient; no tracked ingredients is not an error. Without a target, Confirm & Link Record is disabled.
- Change/Back returns to meal selection with the meal retained and previous food selection cleared. If there are no foods, Edit meal opens the chosen meal's food editor; after save, refresh targets and clear vanished selections.
- Confirm & Link Record saves a trial relating suggestion, meal, and target. Disable duplicates while pending and retain the selection. Show Try recorded only on success. A changed/deleted/inaccessible meal or target triggers refreshed data, cleared selection, and “The selected record has changed. Select it again.” A failed save retains choices and offers retry without a false Tried state.
- A successful trial exists before the optional helpfulness screen opens. Helpful / Not helpful / Not sure is single-select, initially unanswered; Save requires a selection and is disabled while saving. Save stores feedback against that trial and returns to Saved Suggestions.
- Skip for now or Back discards only unsaved feedback and returns to Saved Suggestions; the trial and previously saved feedback remain. Failed feedback save retains the selection and trial, offers retry or Skip, and does not retract Tried.
- Additional tries preserve earlier trials. Tried reflects use, not swallowing or helpfulness.
- For an API timeout with an uncertain outcome, check the result of the original request before retrying, rather than blindly repeating a potentially successful operation. App restart does not restore unsaved feedback; an account change clears the previous account’s active caches under I2-US-23.
- I3-OD-06 covers duplicate-trial identity and trial correction or removal. For a new meal, the server records the try when it saves a check-in with the suggestion linked to a food. For an existing meal, Confirm & Link Record records the try for the chosen target. Generating, viewing, or saving a Home suggestion alone leaves its trial history unchanged.

- For a new-meal try, the food list applies I2-AC-09.7. Only a successful server save with the suggestion linked records the try.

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
- **I2-AC-19.13 — Given** Use now saved a card and opened its check-in, **when** a meal linked to that suggestion is saved on the server, **then** the suggestion is Tried. Returning without that linked save follows the card-specific reversal in I2-AC-17.10. Selecting Save alone bookmarks the card without starting a trial.

### 5.7 Meal History

#### I2-US-20 — Find and resume meal records

**Story:** As a caregiver, I want to browse and search meal history, so that I can recall earlier responses or finish a record.

**Source:** Linked PRD F.1–F.4; PRD B/C for check-in/review continuation.

- Show Continue Logging only when unfinished work exists, with date/type, Draft, food summary, and Resume. Resume opens the saved stage: unfinished B continues check-in; a saved B with unfinished C continues review/photo/manual input.
- Provide a monthly calendar with month/year controls and previous/next arrows, a selected-date indicator, and separate record-count cues for 1, 2, and 3+ logs. Keep the calendar visible even without records.
- Open the current month with no date selected, unless the entry specifies a valid date on or before today. A valid date selects its day and month; an invalid or future date opens the default view.
- With no selected date, list/search **all dates regardless of the displayed month**, newest meals first. Selecting another date immediately replaces the current date. Tapping the selected date again or Clear removes date selection and restores all-date scope.
- Submit food/ingredient searches using the search icon or keyboard Search. Keep the field visible above the keyboard; show scope and matching-meal count.
- The Food outcome filter narrows the Meal History list to reviewed meals where the caregiver recorded a particular response to a food. Open the filter panel and choose one or more responses: Eaten, Tasted, Untouched, or Unclear. A meal appears if at least one food has any selected response.
- For example, a caregiver who wants to revisit meals where the child tasted a food or left it untouched can select Tasted and Untouched. A lunch with carrots marked Tasted and a dinner with soup marked Untouched both appear. If the caregiver also selects a date or submits a search, each listed meal must match those conditions.
- The search field gives a food or ingredient example. Closing the filter panel keeps the selected responses active. Show how many responses are selected. Clear removes the outcome selection and keeps the date and search. Show a no-matches message if no reviewed meal qualifies.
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
- **I2-AC-20.8 — Given** no date was supplied, **when** Meal History opens, **then** the current calendar month appears with no selected date. An explicit valid past or current date opens that day.
- **I2-AC-20.9 — Given** one reviewed meal contains a food marked Tasted and another contains a food marked Untouched, **when** the caregiver selects both outcomes, **then** both meals appear if they also match the selected date and search. Closing the panel retains the selections.
- **I2-AC-20.10 — Given** one or more outcomes are selected, **when** the caregiver switches on Unreviewed logs only to find meals still awaiting review, **then** the outcome selections clear. Choosing an outcome instead switches off Unreviewed logs only and shows matching reviewed meals.

#### I2-US-21 — Inspect or delete a meal

**Story:** As a caregiver, I want to inspect a meal and deliberately delete an unwanted record, so that history remains useful and accurate.

**Source:** Linked PRD F.5–F.7; D detail-sheet source/linked-meal deletion rules; PRD C for review editing.

- Show date/weekday/type/setting, review status, photos, food/ingredient responses, cooking/additional details, acceptance, reasons, and any linked suggestions.
- Awaiting Review offers Continue Review into C. A completed review is read-only in Meal Details and hides Continue Review. Missing outcomes show No record rather than Unclear.
- Use labeled before and after photo areas: before left, after right, with default icons for missing images. The detailed rules take precedence over the shorter awaiting-review description that mentions only Before Image; see I3-DEC-05.
- Separately tracked ingredients have their own response/linked-suggestion cards. Show Linked Suggestion only when one exists; selection flips that card to its target, What to try, Why this may help, and Serving Tip. Go back to meal flips the same card back to its response face. The suggestion face shows whether its bookmark is selected.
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
- Child Profile shows saved basics and separate summaries of Allergies, Dietary Pattern, Sensory Traits, and Refused Foods. The Sensory Traits summary shows added texture pairs and optional text; Refused Foods shows food names and supplied cooking methods, with saved food-specific reasons retained in the profile. Do not require legacy Presentation or Additional details fields for Refused Foods. The pattern summary displays the saved single selection and reopens the same radio-choice editor. Empty summaries preserve unanswered and explicit no-pattern states; an empty Sensory Traits or Refused Foods list displays Not entered. Safe Foods is not a summary card.
- Edit changes the basic-information card in place: name becomes text input, image becomes an upload control, age becomes a dropdown, and Edit becomes Save. Image sources are camera, gallery, and files. Save shows progress and prevents duplicate submission.
- Each profile-section summary opens its corresponding onboarding editor with current values. **In this profile-edit context**, Continue or the section's Save action commits changes and returns to Child Profile; saving with no edits returns unchanged; Previous discards uncommitted changes. These commit rules apply to Sensory Traits and Refused Foods and are distinct from first-time onboarding's auto-save rules. From allergy editing, the existing Dietary Restrictions screen offers Gluten-free, Casein-free, Lactose-free, and No additional dietary restrictions. Choosing None clears other choices, choosing a restriction replaces None, and tapping None again leaves the question unanswered.
- Caregiver Account provides name text input and current email with Change. Change shows current email, a new-email input, and Send verification code.
- Sending a code shows the destination email and six-digit code input. Verify remains disabled until six digits are entered. Successful verification updates the account email and shows “email updated” with the new sign-in address.
- Failed verification retains the destination/code flow, marks the code field as invalid, shows the mismatch message and Resend code, and permits another complete six-digit Verify attempt.
- G's detailed email-verification flow is used here; its later generic “verification needs confirmation” note is stale relative to that concrete description. Code expiry/resend limits and the caregiver-name save trigger remain unspecified.
- Profile edits inform future generation without rewriting historical observations. New-onboarding age bands are specified in I2-US-02; profile-editor consistency and existing older age-band data remain I3-OD-01. Child-photo policy remains I3-OD-02.
- Help is an entry point, but tutorial replay remains deferred under PRD A's explicit Iteration 4 exclusion and G's own deferral note.

**Acceptance criteria**

- **I2-AC-22.1 — Given** a child profile exists, **when** View profile is opened, **then** saved basics and separate Allergies, Dietary Pattern, Sensory Traits, and Refused Foods summaries appear; sensory pairs/text and refused-food names/supplied cooking methods reflect saved values, with food-specific reasons retained in the profile. Missing images use a person icon, empty sensory/refused-food summaries show Not entered, and labels preserve underlying answer states.
- **I2-AC-22.2 — Given** the caregiver saves an edited allergy answer, **when** future suggestions are generated, **then** the updated allergy answer is used without rewriting earlier meal outcomes.
- **I2-AC-22.3 — Given** Caregiver Account opens, **when** account information is displayed, **then** name input, current email, and Change are available; selecting Change opens new-email entry and Send verification code.
- **I2-AC-22.4 — Given** a profile section, including Sensory Traits or Refused Foods, is edited through its corresponding onboarding screen, **when** Continue or Save is chosen and saving succeeds, **then** changes save and Child Profile reopens with unrelated values retained; choosing Previous discards uncommitted changes, and saving without edits leaves saved values unchanged.
- **I2-AC-22.5 — Given** the child basic-information card is in view mode, **when** Edit is selected, **then** name/image/age become editable in that card and Save replaces Edit; while saving, duplicate submission is blocked and progress is shown.
- **I2-AC-22.6 — Given** a verification code was sent to the new email, **when** fewer than six digits are entered, **then** Verify is disabled; completing six digits enables verification.
- **I2-AC-22.7 — Given** verification succeeds, **when** the result is displayed, **then** the current-email summary updates and confirmation states the new sign-in email.
- **I2-AC-22.8 — Given** the verification code is incorrect, **when** verification fails, **then** the field shows an invalid state, the mismatch message and Resend code appear, and the account email is not reported as updated.

#### I2-US-23 — Access privacy information and confirm account actions

**Story:** As a caregiver, I want to inspect data-use information and confirm account actions, so that I can make deliberate choices about my account.

**Source:** Linked PRD G, Privacy and photo data, Help, and Log out / Delete Account; D Common rules for account-cache clearing; PRD A.1 for privacy-policy topics. The logout confirmation is supplemented by the final Figma reference.

- Privacy and photo data opens the data-privacy consent page. The standard and policy text remain undecided; no provider/retention guarantee is supplied by this story.
- Provide separate Log out and Delete Account actions. Account processing shows progress and prevents duplicate execution. On account change, clear the previous account's active local caches and visible state. An onboarding draft explicitly preserved under I2-US-04 may remain scoped to that account and may be restored only when that same account signs in.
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
- **I2-AC-23.6 — Given** a different account becomes active, **when** account context changes, **then** the prior account's active local caches and visible state are cleared; any onboarding draft preserved under I2-US-04 is isolated from the active account and restored only on sign-in to its owning account.

### 5.9 Confirmed Decisions and Open Items

#### 5.9.1 Confirmed Decisions and Source Precedence

The decision IDs link earlier PRD and UAT decisions to the current requirements. Historical rules identify the behavior that applied in earlier iterations.

| ID | Confirmed rule | Affected requirements |
| --- | --- | --- |
| I3-DEC-01 | Use the current PRD's single-select Dietary Pattern, its preference mapping, and distinct unanswered/no-specific-pattern states. Recorded food allergies always take priority over Dietary Pattern preferences. | I2-US-03, 15, 22; I2-UI-02, 17 |
| I3-DEC-02 | Retain Eaten / Tasted / Untouched / Unclear and their definitions in this specification. Conflicting PRD familiarity/acceptance labels do not replace meal observations. Food acceptance levels remain separate from observed outcomes. | Section 2.3; I2-US-08, 12, 19–21; UAT-US-02 |
| I3-DEC-03 | Separate ingredient tracking is optional, but every selected ingredient requires its own outcome before Continue. Unselected ingredients need no answer; incomplete reviews may be saved as drafts. | I2-US-12; I2-UI-10 |
| I3-DEC-04 | Historical Safe Foods decision: Food name, optional Presentation, Add-to-commit, and explicit no-foods behavior belonged to the former Safe Foods input. Safe Foods is excluded from new onboarding and the current child-profile summary. Preserve this decision as history; do not apply its Presentation or explicit no-foods rules to Refused Foods. Refused Foods uses I5-US-01. | Section 2.3; I5-US-01; I2-US-04, 22; I2-UI-02, 17 |
| I3-DEC-05 | Retain single-date calendar selection, Clear-to-all-date scope independent of the visible month, and labeled before/after photo areas with missing-image states. These detailed rules supersede the conflicting shorter overview descriptions. | I2-US-20–21; I2-UI-16; UAT-US-05 |
| I3-DEC-06 | The final Texture aspect is What the inside feels like, with Fibrous, Fleshy, Layered, and Spongy, as stated in the current PRD. | I2-US-13; Section 5.5 |
| I3-DEC-07 | Home opens the three-card recommendation stack. Decisions and Undo belong to individual cards. Top Back returns Home. An undecided card remains unprocessed. | I2-US-16–17, I2-UI-03 and I2-UI-13. |
| I4-DEC-01 | UAT ticket 28.1 removed Skip for now from recommendation cards. Iteration 5 keeps this rule and replaces the former per-meal unfinished-review entries on Home with Get a suggestion. | I2-US-05, 16–17; I2-UI-03, 13 |

#### 5.9.2 Remaining Decision Register

These items remain open; the register supplies traceable references rather than inventing product or policy commitments. Resolve each item against the current source and implementation, record the agreed rule and affected requirements, and retain its decision history. Resolution must preserve the frozen UAT stories and acceptance criteria in Section 5.1.1.

| ID | Remaining decision | Affected requirements and fixed boundary |
| --- | --- | --- |
| I3-OD-01 | Partially resolved: new onboarding uses Under 2, 2–3, 4–5, 6–8, and 9–10 years. Remaining decisions concern consistent choices in profile editing and handling existing 11–12 / 13+ age-band data. | I2-US-02, 22. The examined PR hides 13+ only in onboarding, retains it in profile editing, and relabels the legacy 9–12 identifier as 9–10. Do not silently infer an existing child's exact age or introduce date of birth. See Section 5.9.3. |
| I3-OD-02 | Final privacy/consent wording, providers and regions, access scope, storage/transport details, retention, child-photo policy, and physical deletion effects for profiles, meals, photos, suggestions, and trials. | I2-US-01, 07, 21–23; I2-NFR-06, 10. Selecting or saving a photo alone starts no AI request; do not claim an unspecified retention or deletion guarantee. |
| I3-OD-03 | Supported photo formats, file-size limits, and corresponding validation guidance. | I2-US-07, 11. Photo-free entry and preservation on canceled/invalid replacement remain required. |
| I3-OD-04 | Representation and saving behavior of an explicitly selected Not sure difficulty reason. | I2-US-13; Section 5.5. Skipping reasons leaves an empty list and must not fabricate Not sure. |
| I3-OD-05 | Remaining criteria for grounding when available observations are sparse or contradictory. Zero meal records is an eligible profile-only case. | I2-US-16; UAT-US-03. Preserve required checks, evidence-grounded explanations, and truthful failure handling. |
| I3-OD-06 | Duplicate-trial identity and trial correction or removal. | I2-US-09, 14, 19 and UAT-US-04. New meals follow the server-save rule in I2-US-09. Existing-record trials require one eligible meal and one target. |
| I3-OD-07 | Caregiver-name save trigger, verification-code expiry/resend limits, and remaining logout/session handling. | I2-US-22–23. Preserve the specified verification results, separate logout/deletion confirmations, and account-cache clearing. |
| I3-OD-08 | Exact destination screen after successful onboarding while the tutorial remains excluded. | I2-US-04; UAT-US-01. The profile must be saved and meal logging made available; no tutorial dependency may block that completion. |
| I3-OD-09 | Exact entry screen from empty history, remaining query/filter reset details after deletion, and full linked-suggestion bookmark-toggle semantics beyond the specified save state. | I2-US-20–21. Preserve single-date/all-date behavior, saved-stage continuation, deletion confirmation, and cleared date selection after successful deletion. |

#### 5.9.3 Implementation Gaps and Scope Boundaries

The PR #46 profile review was based on [commit 5360bd9](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/46) on Nov 25, 2026. The following updates reflect the merged [Home entry](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/47), [recommendation implementation](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/48), and [native telemetry](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/51). Deployment and acceptance results require separate evidence.

| Item | Examined implementation / boundary | Requirement or follow-up |
| --- | --- | --- |
| Sensory Profile in recommendation generation | The profile stores and displays sensory entries. The generation context in PR #48 includes Refused Foods, but the recommendation policy identifies sensory profile input as pending. | I2-US-15–16 and I2-AC-15.4 retain the sensory personalization requirement. Verify its effect on generation separately from profile persistence. |
| Age choices and existing profiles | New onboarding hides 13+ and displays 9–10 using the legacy 9–12 identifier. Child Profile editing still offers 13+. | Apply the new-onboarding choices in I2-US-02. Keep editor consistency and handling of existing older age-band data open under I3-OD-01; do not claim a completed migration. |
| Other Dietary Restrictions and Safe Foods | New onboarding omits both. Existing required dietary restrictions remain available through allergy editing and apply to recommendations. The merged database migration removes the dedicated Safe Foods table. Familiar foods come from Eaten meal reviews. | Confirm production migration status separately. |
| Existing-meal trial linking | The current Saved Suggestions screen opens check-in from Record a Try. It does not offer the required existing-meal selection or helpfulness flow from this entry. | Keep the existing-meal and helpfulness requirements in I2-US-19, and test the two routes separately. |
| Telemetry consent and privacy text | Supported native builds enable analytics and crash reporting for an authenticated account after required consent. | Review the privacy policy’s description of third-party analytics SDKs against the collection described in I2-NFR-06. |

## 6. Non-functional Requirements

### 6.1 Interpretation and Scope

This section defines quality requirements for the Iteration 5 functions in Section 5. It describes expected behavior and how to verify it.

- **PRD-derived requirement** expresses a quality constraint supported by the current PRD and its linked feature specifications.
- **Proposed target** is a measurable evaluation threshold or release baseline for team review. It is not an existing PRD commitment or a measured result.
- Tests cover account and child setup, manual food entry, manual outcomes, optional photos, personalized suggestions, saved ideas and trials, Meal History, and My Page. Image-recognition accuracy, automatic photo-comparison accuracy, exposure tracking, and weekly-report metrics are outside this revision.

**Sources:** PRD v2 A–C; linked recommendation specification D; the linked Meal History and My Page specifications referenced in 5.1. The I2-NFR identifiers remain stable across revisions.

### 6.2 PRD-derived Quality Requirements

| ID / quality | Requirement | Verification and traceability |
| --- | --- | --- |
| **I2-NFR-01 · Data integrity** | After-meal Review updates the existing meal. Food outcomes, separately tracked ingredient outcomes, acceptance levels, possible reasons, draft suggestion links, confirmed trials, and helpfulness remain distinct. Block duplicate submissions during pending operations. For a timed-out suggestion operation whose result is uncertain, check the original request's result before retrying. A stale review-save response must not overwrite newer edits. | Exercise repeated taps, delayed responses, and a timeout after server completion. Check that one intended operation produces one resulting change, that no second meal is created by review saving, and that trials retain the intended meal/target. Verify that a successful linked check-in records a try for the linked food. **Section 5:** I2-US-08–10, 12–14, 17–19, 22–23. |
| **I2-NFR-02 · Recovery and draft preservation** | Restore onboarding from its latest saved state, including added sensory answers, committed Refused Foods, and their in-progress food form, and resume an unfinished meal at its saved stage. Confirmed check-in draft deletion suppresses later autosave resurrection; its six-second Undo restores only when no newer draft exists. Retain the unfinished review and its selected photos on save failure. Navigation preserves data according to the flow's commit rules: profile-editor Previous discards uncommitted edits; committed save/dismiss states persist after leaving the suggestion screen or app, but Undo history, temporary sheet choices, and unsaved feedback are not restored. | Interrupt each flow after a confirmed save and reopen it; compare with the saved state. Inject review-save failures and verify Retry and return-to-edit preserve the draft. Check the intentional discard cases separately, including profile Previous and feedback Skip/Back. Exercise draft deletion, Cancel, Undo within/after six seconds, deletion/restoration failure, reopening after deletion, and a newer-draft restoration conflict. Exercise Skip photo on a draft that previously had a photo and confirm its persisted reference stays cleared. Verify successful local writes, restart with and without cached meal details, and manual resubmission after reconnection (I2-AC-10.4–10.5 and I2-AC-14.5–14.6). **Section 5:** I2-US-04–05, 07, 11, 14, 16–19, 22; I5-US-01–02. |
| **I2-NFR-03 · Failure containment and truthful completion** | Suggestion-generation failure must not discard a saved meal review or prevent access to it. Generation fails on no network, a server error or **60-second** generation timeout, no response by the app’s **70-second** limit, zero/missing results, invalid food IDs, or blank required body text. Apply the initial batch only after all three distinct cards pass validation. A replacement card must pass the same checks before its slot changes. Show save, trial, feedback, removal, and deletion success only after the relevant operation succeeds. | Simulate an early server error, a 60-second server timeout, 70 seconds of silence and a partial result. In each case verify Retry appears when failure is known. Confirm Retry remains available and the meal stays saved. Fail trial save, feedback save, bookmark removal, and account deletion separately: retain the state prescribed by the corresponding story and show no false success. A saved trial remains saved when its later feedback save fails. **Section 5:** I2-US-14, 16–19, 23. |
| **I2-NFR-04 · Food-allergy validation** | Suggestion generation requires an explicit allergy answer, including No known food allergies. Check all recorded food allergies and mandatory dietary restrictions, including sauces, coatings, composite ingredients, and product-specific data where needed. Display a candidate only when every applicable allergy check is Pass; Conflict or Unknown withholds it. Use updated allergy answers for future generation. | In a fixed, reviewed test suite, **zero displayed candidates may have a Conflict or Unknown allergy check**. Include predefined allergy selections, unanswered versus explicit-none answers, missing product data, mixed ingredients, and multiple recorded food allergies. Record expected and actual eligibility per case. This verifies the app's filtering logic on those cases, not real-world allergy safety. **Section 5:** I2-US-02, 15, 22. |
| **I2-NFR-05 · Consistent records and navigation** | Preserve source and target context across meal, ingredient, suggestion, and trial views. Unanswered outcomes remain No record rather than Unclear. A confirmed try describes suggestion use rather than food consumption. Removing a saved idea retains meals, trials, and helpfulness; deleting its source meal retains the saved suggestion text/date and blocks unavailable navigation. History applies date, query, and review filter together, with all-date scope independent of the visible month. | Use a small fixture with two dishes sharing an ingredient, multiple trials, missing outcomes, and meals across months. Compare history results and linked-detail content before/after bookmark removal and source-meal deletion. Check that each trial chip opens its own meal and that unavailable meals produce the specified error. **Section 5:** I2-US-08, 12, 18–21. |
| **I2-NFR-06 · Consent and account-context controls** | Required personal-information consent precedes further onboarding. Supported native builds enable analytics and crash reporting only for a signed-in account with confirmed required consent. Usage events exclude names, emails, photos, and free-text input. Selecting or saving a photo alone starts no AI request; photo storage and external processing remain separate actions governed by the applicable consent. Clear the previous account's active local caches and visible state when the active account changes. Explicitly preserved onboarding drafts may remain scoped to their owning account under I2-US-04; restore them only on sign-in to that account. Email changes follow the specified verification flow and must not be reported as complete on code mismatch. | Check collection before consent, after sign-in with confirmed consent, and after logout. Inspect usage event payloads for excluded fields. Inspect consent gating and outgoing requests during photo selection and saving. Switch between two test accounts and check that prior-account cached content does not remain visible or get submitted. Preserve account A's onboarding draft, sign in to B, then return to A and verify that only A restores that draft. Inject preservation/switch failures and verify error reporting without draft loss or a false success state. Submit incorrect and correct verification codes and compare the displayed email with the stored result. Exact retention, storage, and external-processing policy remains to be finalized. **Section 5:** I2-US-01, 04, 07, 19, 22–23. |

**I2-NFR-06 measurement rules**

- Opening the app's camera, gallery, or file picker suppresses background-exit events while the picker is active. Back, Close, and later background exits still count. An actual exit during the picker cannot be distinguished from opening the picker and is also excluded.
- A suggestion failure records its stage, duration, and reason (network, timeout, server, invalid response, or unknown). For server errors, record the HTTP status and a fixed-format error code, using OTHER for unexpected codes. Never send raw error messages.

### 6.3 Proposed Evaluation Targets

The targets below need team acceptance before being used as release criteria. They add measurable evaluation conditions without claiming that the PRD already specifies these numbers.

**Test participants:** Recruiting many actual caregivers may be difficult, so testers and reviewers may include non-caregivers, such as peers or other available participants. Actual caregivers will be included where feasible. The five-person usability sample does not require five actual caregivers, and the 30 caregiver scenarios are test cases rather than a requirement to recruit 30 caregivers.

| ID / quality | Proposed target | How to evaluate |
| --- | --- | --- |
| **I2-NFR-07 · Responsiveness** | Visible feedback within **300 ms** for primary actions. For non-AI list/detail loads and text-only saves, **at least 95% complete within 2 seconds**. For suggestion-generation requests, **at least 95% return a valid complete result within 30 seconds**. This 30-second measurement is a performance target. The separate operational limits are 60 seconds for server generation and 70 seconds for an unanswered app request. | On agreed physical Android/iOS devices and fixed network/load profile, measure at least 100 non-AI operations and 30 suggestion requests. Start timing at the user action and stop at usable content or confirmed save. Include slow and failed operations in the success-within-threshold denominator; report errors separately. For generation, validate completeness rather than counting any response as success. Measure photo uploads and cold starts separately. |
| **I2-NFR-08 · Suggestion usefulness and grounding** | Evaluate at least **30 distinct caregiver scenarios** against a pre-agreed rubric. Proposed minimum: **80%** of scenarios produce a suggestion rated both actionable and relevant by the designated reviewers, and **zero generated child-specific factual claims lack supporting supplied records or profile answers**. Food-allergy filtering is evaluated separately under I2-NFR-04. | Include different food forms, ingredient-specific outcomes, optional or missing reasons, no meal history, limited history, and contradictory observations. Record scenario inputs, generated outputs, claim-to-input evidence, and individual rubric judgments. Actionable means a concrete food/preparation change that can be followed; relevant means its explanation fits the actual recorded difficulty or accepted form. Fix the scenario set and scoring rules before the evaluation run and report disagreements and failed/no-result cases. This evaluates suggestion quality, not clinical effectiveness or nutritional benefit. |
| **I2-NFR-09 · Usability and accessibility** | At least **4 of 5 test participants**, who may be actual caregivers or non-caregiver participants using a standardized caregiver scenario, complete a photo-free three-food check-in and review, including one separately tracked ingredient and one optional reason, independently within **3 minutes**, excluding time spent observing the meal. Every core action is available without a swipe-only gesture; status, selection, and errors can be understood without relying on color alone. | Provide the same task instructions and scenario data to participants, including non-caregivers. Observe completion, time, assistance, mistakes, and abandoned steps on the agreed device. Ask participants to distinguish acceptance from outcome, unanswered from Unclear, and saved suggestion from Tried. Inspect explicit labels, keyboard visibility, and the stack's position dots and labeled decision buttons. Record caregiver/non-caregiver participant counts and report their results separately where feasible. Non-caregiver findings support assessment of task usability and label comprehension; they do not establish suitability for actual caregiving routines. |
| **I2-NFR-10 · Security baseline** | Proposed release baseline: server-side authorization rejects attempts to access another caregiver's account/child/meal/photo/suggestion/trial data; authenticated endpoints reject unauthenticated access; passwords are never stored or logged as readable text and use a suitable password-hashing mechanism; personal data uses encrypted transport; verification codes and access credentials are absent from ordinary application logs. | Test two accounts against record and media access paths, including direct identifier changes and retained photo links. Inspect authentication handling, password storage, logs, and transport configuration. Verify that email verification succeeds only for the intended account/address. Do not treat these checks as proof of a particular legal or security certification. Encryption at rest, provider access, deletion/retention, and full session policy still require explicit decisions. |

### 6.4 Evaluation Conditions and Remaining Limits

Use a fixed release build and record its identifier, the device/OS, network conditions, test-account data volume, concurrent load, and AI model/prompt configuration. For latency comparisons, use the same conditions across runs. Before testing I2-NFR-07, agree on the device and data/load profile; until then, its numbers are proposed thresholds without a fully specified benchmark environment.

Define the I2-NFR-08 scenario set, rubric, reviewers, and evidence references before running evaluation. Scenarios may use clearly identified synthetic meal/profile data, allowing non-caregiver reviewers to assess actionability, relevance to the supplied information, and factual grounding. Record reviewers' caregiver status and relevant expertise. Include failed generation attempts in the reported scenario denominator and report allergy-check failures separately from usefulness. Retain failed cases so improvements can be checked against the same inputs.

**Recruitment and interpretation:** Report the number of actual caregivers and non-caregiver participants, how they were recruited, and whether tasks used simulated scenarios or real caregiving experience. If no actual caregivers participate, state this explicitly. Interpret non-caregiver testing as formative usability and scenario-based evaluation; claims about practical usefulness in daily caregiving require feedback from actual caregivers. Do not describe a mixed or non-caregiver sample as caregiver validation.

### 6.5 UAT Execution and Result Recording

The acceptance baseline is Section 5.1.1. A key story passes only when all of its listed acceptance criteria pass; UAT passes only when all five key stories pass. The current baseline contains 13 criteria: three for UAT-US-01, two for UAT-US-02, three for UAT-US-03, two for UAT-US-04, and three for UAT-US-05. Test all behavior stated in those criteria, including photo upload, food outcomes and optional difficulty reasons, recommendation failure/retry, saved-suggestion retrieval and use history, calendar navigation, date selection, and meal details. A failed or unexecuted criterion is not a pass. Detailed requirements outside these criteria remain covered by the functional and quality checks. Regression cases for Refused Foods, Sensory Traits, custom reasons, check-in draft deletion/Undo, Skip photo cleanup, and account-scoped onboarding draft restoration supplement those checks without adding UAT criteria or changing the 13-criterion denominator.

Use a fixed build and the conditions in Section 6.4. Prepare explicit test-account/profile/meal data for each story so an earlier failure does not prevent independent evaluation of later stories. Include meal photos, food outcomes with zero or multiple difficulty reasons, several saved suggestions with repeated tries grouped by suggestion, and meal logs across calendar months. For eligible trial linking, include a meal first saved after suggestion creation. Identify synthetic data clearly.

For UAT-US-03, include one profile with an explicit allergy answer and zero meals. Test generation and regeneration with an early server failure, a server timeout after 60 seconds, and no response for 70 seconds. Record time to Retry separately from the successful-response target in I2-NFR-07. Use these timings for the Testing Document’s UAT procedure.

For UAT-AC-03.1, evaluate the actual displayed output: the target and change must be concrete enough to follow, its explanation must fit the supplied observations, child-specific factual statements must trace to profile or meal evidence, and every applicable allergy check must pass. Do not require a particular generated sentence. Check all three initial cards for UAT-AC-03.1. Use controlled QA conditions for allergy-check failures, missing responses, and save failures, and retain the supporting evidence.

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

**Persona evaluation.** Ten scenarios span five synthetic caregiver personas. Record the first card actually displayed, preserving its wording, or the initial generation failure. Retain the failure even if a later attempt succeeds. Keep simulated caregiver interview responses separate from the team member's evaluation. For screen tasks, record the screenshot, proposed action, team member's actual action and observed result. These cases supplement the five UAT stories and 13 criteria. [Persona evaluation procedure](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/57)

## 7. User Interface Requirements

### 7.1 Design References and Scope

Use the [Iteration 3 wireframes](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-1277) and [Iteration 4 design changes](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=1160-76) for screen references. The current requirements and confirmed decisions in Section 5.9.1 govern where older designs show different labels or behavior.

| Key UAT story | Screen families | Required transition and recovery coverage |
| --- | --- | --- |
| UAT-US-01 | I2-UI-01–02; profile summary in I2-UI-17 | Consent gating, current Dietary Pattern, Sensory Traits, and Refused Foods inputs, review/edit, successful completion, and retained answers on failure |
| UAT-US-02 | I2-UI-03–06, 08–12 | Optional meal-photo upload, food outcomes, and optional multiple difficulty reasons saved with their respective foods in the same meal |
| UAT-US-03 | I2-UI-03, 13–14 | Home batch generation, three grounded and eligible cards, per-card decisions, failure/retry, and saved-list persistence |
| UAT-US-04 | I2-UI-14–16 | Saved-suggestion list and details, explicit recording of use, and per-suggestion trial history with dates and meal links |
| UAT-US-05 | I2-UI-16 | Calendar navigation, selection of a date's meal logs, and meal details showing available photos, foods, ingredients, and responses |

The detailed screen references follow.

| Screen family | Wireframe / design reference | Related user stories |
| --- | --- | --- |
| Account and onboarding | [Onboarding group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=815-4315) · [Consent](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-3095) · [Profile review](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-1748) | I2-US-01–04, I5-US-01–02 |
| Home | [Fresh account](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-9007) · [Saved meals / review entry](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-8912) | I2-US-05, 10–11, 15–18, 20 |
| Meal Check-in | [Check-in group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-1731) · [Food review](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-8123) · [Food editor](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-8593) | I2-US-05–10 |
| After-meal Review | [Review group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-1732) · [Unanswered outcomes](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-10470) · [Ingredient outcomes](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=455-10391) | I2-US-11–14 |
| Recommendations | [Ready card](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-1829) · [Failure](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-3618) | I2-US-15–17 |
| Saved suggestions and tries | [Saved list](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-2659) · [Target confirmation](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-2995) · [Helpfulness](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-3047) | I2-US-18–19 |
| Meal History | [History group](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4687) · [Reviewed meal](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-5363) · [Deletion confirmation](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-5689) | I2-US-20–21 |
| My Page and account | [My Page](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4036) · [Child profile](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4088) · [Profile editing](https://www.figma.com/design/mxsRk3PMmZGuNpJVeAiRi5?node-id=980-4139) | I2-US-22–23 |

The linked PRD pages are the recommendations, Meal History, and My Page sources in 5.1. Their older letter labels differ from the parent PRD; the feature names above identify the intended areas.

### 7.2 Screens, Controls, and Main Actions

Each I2-UI ID identifies a screen family or shared interaction, rather than an additional user story. Field values and validation follow Section 5.

| ID / screen | Required content and controls | Actions, validation, and destination |
| --- | --- | --- |
| **I2-UI-01 · Account and consent** | Caregiver name, email, password, and the personal-information consent explanation/control. | Required consent gates further setup. Keep caregiver-account data separate from the child survey. Photo selection or saving alone starts no AI request. |
| **I2-UI-02 · Child setup and review** | Child nickname and the new-onboarding age choices through 9–10 years; predefined allergies and No known food allergies; single-select Dietary Pattern radio buttons with No specific dietary pattern first and concise helper text; Sensory Traits with texture aspect/value pairs and optional other-sensory text; Refused Foods with required name, optional cooking method, shared reason controls, Add, and removable entries; eight-step progress and five-section profile review with Edit. | Use Account → Consent → Child basics → Allergies → Dietary Pattern → Sensory Traits → Refused Foods → Review. Exclude Safe Foods and other Dietary Restrictions from new onboarding. Sensory answers may be blank; Refused Foods shows Skip for an empty committed list and Continue otherwise. Previous and Continue preserve the last autosaved step under I2-US-04. Preserve unanswered and explicit-none allergy states; selecting a pattern replaces the previous choice. Review shows Child basics, Allergies, Dietary Pattern, Sensory Traits, and Refused Foods. Support account-scoped draft preservation through Sign in to another account. Finish setup saves the profile and enables meal logging; failure retains answers with Retry. Finish setup and Retry show progress and block duplicate submissions. Keep focused sensory/custom-reason text inputs visible above the keyboard by scrolling as needed. Do not launch the excluded tutorial. |
| **I2-UI-03 · Home and ongoing work** | Child context, meal-logging entry, available unfinished-work context, awaiting-review entries, Get a suggestion, and access to saved ideas/history. Empty states describe the absence of records. | Log this meal starts check-in when allowed. An unfinished check-in offers continuation and blocks another new meal until completion or successful deletion. The Ongoing Meal draft card provides an overflow Delete draft action, confirmation, and six-second Undo under I2-US-05; deletion/Undo failures are explicit. Review entry opens the existing meal. Get a suggestion starts the flow in I2-US-16. Saved ideas are not labeled as tries solely because they appear on Home. The Home header displays the date and caregiver greeting and omits the upper-right initials badge. |
| **I2-UI-04 · Meal details** | Back, segmented progress, date with inline picker/Confirm date, single-select Breakfast/Lunch/Dinner/Snack grid, and optional Home/Restaurant/School/Others setting. | Continue to photo opens optional photo input. Apply the local defaults in I2-US-06; prevent future dates. Resuming/changing the date retains the selected meal type. |
| **I2-UI-05 · Before-meal photo** | Camera/gallery/files, supported-images guidance, Skip photo, preview, full view, Replace, and Remove where offered. | Valid selection opens preview, then Add food items proceeds to manual entry. Skip clears any current draft before-photo state and persisted file/URL reference, removes its app-managed local file where applicable after persistence, and opens manual entry while preserving meal details and foods. Reopening must not restore the skipped photo. Replacing after foods exist requires the PRD's clearing warning/confirmation; cancel or invalid replacement retains the current data. |
| **I2-UI-06 · Food list and popup** | Empty-list guidance or food cards, Add food, Edit/Remove, ingredients, cooking method, and additional details. Popup requires only a nonblank name and provides Cancel/Save food. | One card expands at a time. Save food returns to its card; Cancel/Back/close restores popup opening values. Removal follows the food/ingredient context rules and offers Undo for food removal. The cooking-method dropdown offers the ten options in I2-US-08. |
| **I2-UI-07 · Saved suggestion in the food editor** | Link a saved suggestion, a single-select suggestion list, and a linked suggestion with Change and ×. | On a new food, Link suggestion fills empty fields and adds the card immediately. On an existing food, Link suggestion returns to the editor and Save food commits the change. Cancelling preserves the existing link. The card's × unlinks immediately. See I2-US-09. |
| **I2-UI-08 · Check-in save** | Save check-in, enabled only with at least one valid food; Save as Draft & Exit; saving/result status. | Successful check-in makes the same meal available for After-meal Review and records a try for a linked food under I2-US-09. Saving a draft returns Home and allows resumption. Check-in save/retry visual states are shown in Figma; detailed recovery must preserve the draft consistently with Section 6. |
| **I2-UI-09 · After-meal photo** | Optional photo source page, Check your photo with the selected after photo and enlargement, side-by-side Replace photo and Remove photo controls, Replace source sheet, Use this photo, Continue without photo, and Save as Draft & Exit. | Follow I2-US-11 for photo actions and data preservation. Use this photo proceeds directly to manual outcomes. Photo controls and the replacement sheet match Before-meal photo. |
| **I2-UI-10 · Outcomes** | Food Outcomes shows the available meal photos above the food list under I2-US-11. Meal context/count, one outcome row per food, ingredient-selection chips, separate rows for tracked ingredients, Edit, Add a food, and Save & exit. Outcome definitions and a definition-helper control are not displayed. | Eaten / Tasted / Untouched / Unclear are single-select. Selecting the same outcome again keeps it selected; selecting a different outcome replaces it. Outcomes cannot be cleared by selecting them again. Every food and every ingredient selected for separate review requires an explicit outcome before Continue. Unselected ingredients need no answer; ingredient outcomes stay independent of the dish. Save & exit retains an incomplete draft. Edit reuses the food popup and returns here. |
| **I2-UI-11 · Possible reasons** | Difficulty Reasons title, optional label, target name/outcome badges, category/value controls, conditional Texture aspect and required custom text for top-level Other or Other values, Add, removable reason chips, Continue, and Skip. | Use the shared Refused Foods / review mappings in 5.5. Add requires a complete reason; custom text is nonblank and at most 2,000 characters, retains its category/Texture aspect on save and reload, and remains visible above the keyboard by scrolling as needed. Distinct custom reasons may coexist and identical duplicates are prevented; changing category/aspect clears incompatible pending values. Continue retains complete reasons; Skip without reasons leaves an empty list. Back retains outcomes and completed reasons. |
| **I2-UI-12 · Review save/result** | Saving status, meal summary with available photos, draft-retention message, pending Save control, Return back to edit, success/failure states. | Confirmed success offers Home or Saved Suggestions. Failure keeps the unfinished draft available for Retry or editing. Block duplicate saves and prevent late responses overwriting newer edits. |
| **I2-UI-13 · Recommendation stack** | Three cards, position dots, front-card position, What to try, Why this may help, preparation tip and labeled Dismiss / Use now / Save controls. | Browse horizontally, flip by tapping and scroll vertically. Keep decided cards in their slots. Undo applies to the chosen card. Regenerate replaces that slot alone. Top Back returns Home. See I2-US-16–17 for initial failure, per-card retry and Use now recovery. |
| **I2-UI-14 · Saved list and details** | Empty state or newest-save-first list; source date/type and short preview; details with fixed header/footer, scrolling body, Remove, Record a Try/Add a Try, and dated trial chips. | Reopen details without losing list scroll. Remove is allowed with or without confirmed tries and affects only the bookmark, preserving meals/trials/feedback. Tried/date opens the corresponding meal; inaccessible links show the specified error. Close the method menu before closing the underlying sheet. |
| **I2-UI-15 · Record a try and feedback** | Method menu; eligible same-child meal list with Reviewed/Not reviewed; food/tracked-ingredient confirmation; loading/error/empty states; Try recorded and optional Helpful/Not helpful/Not sure. | Existing-record eligibility uses first-save time after suggestion creation. Require one meal and one target. Confirm & Link saves the trial before helpfulness. Change retains the meal but clears target selection. Feedback Save requires one answer; Skip/Back retains the trial. Log a meal opens check-in with Trying this suggestion selected. The server records a try if the saved check-in links the suggestion to a food. |
| **I2-UI-16 · Meal History and details** | Calendar/date selection and count legend, search/scope/result count, Unreviewed logs only, conditional Continue Logging with check-in-draft overflow/delete confirmation and six-second Undo, meal cards, detail photos/responses, linked-suggestion face, overflow/delete confirmation. | Date/query/filter apply together. Selecting a new date updates directly; selecting the same date or Clear restores all-date scope regardless of displayed month. Resume/Continue Review opens the saved stage. Check-in draft deletion and Undo follow I2-US-05, including error states and protection against overwriting a newer draft. Saved-meal deletion remains separate, requires confirmation, and returns to the default calendar on success. Open Meal History with no date selected unless a valid date is supplied. The Food outcome control lets the caregiver find meals by the response recorded for a food. See I2-US-20 for multiple selections, Clear, and switching to meals awaiting review. |
| **I2-UI-17 · My Page and child editing** | Child/account summaries, privacy/Help links, Child Profile, inline name/image/age editing, and separate summaries of Allergies, Dietary Pattern, Sensory Traits, and Refused Foods. Sensory summaries show added pairs/text; Refused Foods shows names and supplied cooking methods with reasons retained in the profile. Safe Foods is not a summary card. | Open each summary's corresponding editor with saved values. Dietary Pattern uses the same single-select options. In a profile-section editor, Continue or the section's Save action commits changes and returns to Child Profile, while Previous discards uncommitted edits. Empty Sensory Traits / Refused Foods summaries show Not entered. Do not require legacy Presentation or Additional details for Refused Foods. These are distinct from first-time onboarding auto-save. |
| **I2-UI-18 · Account changes and privacy** | Caregiver name/current email, Change/new-email entry, Send verification code, six-digit code, Verify, resend/mismatch/success states, privacy-consent-page access, separate logout/deletion actions and confirmations. | Verify is disabled until six digits. Success updates the email summary; mismatch retains correction/resend. Account deletion success returns to initial sign-up; failure explicitly says the account was not deleted. Pending account actions block duplicates. |

### 7.3 Meal Entry and Review Transitions

**Check-in:** a new food can be added directly through Link suggestion. For an existing food, Save food commits the selected link. A successful server save of the linked check-in records the try.

```mermaid
flowchart TD
    D["Meal details"] --> P{"Add before photo?"}
    P -->|Yes| V["Preview photo"]
    P -->|Skip| F["Review food items"]
    V -->|Add foods| F
    F -->|Add or edit food| E["Food editor"]
    E -->|Link a saved suggestion or Change| L["Choose one saved suggestion"]
    L -->|New food: link and add| F
    L -->|Existing food: choose link, or Back| E
    E -->|Save food or cancel| F
    F -->|Save check-in| S["Save request"]
    S -->|Success| A["Awaiting Review"]
    S -->|Failure| R["Draft retained"]
    R -->|Retry| S
    F -->|Save draft and exit| H["Home"]
```

When an unfinished check-in exists, continue it or confirm Delete draft before starting another meal. Successful deletion offers Undo for six seconds under I2-US-05 and must not be reversed by later autosave. Choosing Skip at the before-photo step clears any existing draft photo state and persisted reference while retaining meal details and foods; remove the app-managed local file where applicable after persistence. Save food closes the editor into the food list; it is distinct from Save check-in.

**After-meal Review:** optional photos and reasons do not prevent a valid manually entered review. Every food and every ingredient selected for separate review must have an explicit outcome; unselected ingredients need no answer.

```mermaid
flowchart TD
    E["Start a review for an existing meal"] --> P{"Add after photo?"}
    P -->|Yes| V["Check your photo: after photo only"]
    P -->|Skip| O["Food Outcomes: available before and after photos"]
    V --> O
    O -->|Required outcomes answered| Q["Optional reasons"]
    Q -->|Continue or skip| S["Save review"]
    S -->|Failure| R["Draft retained"]
    R -->|Retry| S
    S -->|Confirmed success| C["Review saved"]
    E2["Reopen a completed After-meal Review"] --> C
    C -->|Saved Suggestions| N["Saved Suggestions"]
    C -->|Home| H["Home"]
```

Outcome editing and reason entry return to the same meal. Reopening a completed review displays its result. Saving a review leaves existing tries unchanged and offers Home or Saved Suggestions. Generating a new suggestion requires a separate action.

### 7.4 Suggestion Actions and Trial Transitions

| Origin / action | Destination and retained state |
| --- | --- |
| Home → Get a suggestion | Request three distinct cards together. Display the complete validated stack or show Retry. Only the first card starts at the front. |
| Card → Use now | Save the front card, then open its check-in. Successful linked save records Tried. Returning without a linked save reverses the new bookmark automatically. If reversal fails, retain the saved card and offer Undo. |
| Card → Save or Dismiss | Apply the decision to the front card. Done commits the selected dismissal reasons and Skip dismisses without reasons. Keep the decided card in place. Regenerate replaces only this slot. |
| Decided card → Undo | Restore that card's front face in place and clear its dismissal reasons or newly created bookmark. Preserve the other cards, pre-existing bookmarks and independent trials. |
| Saved detail → Remove | Allow removal with or without confirmed tries; retain sheet/item while pending. Success closes details and refreshes the list; failure retains them with an error. Meals, trials, and helpfulness are retained. |
| Trial confirmation → Change/Back | Return to meal selection with that meal retained and the previous target cleared. A changed/inaccessible record instead refreshes data and clears invalid selection. |
| Trial feedback → Skip/Back | Return to Saved Suggestions and discard only unsaved feedback; the already-saved trial and prior feedback remain. |
| History detail → Linked Suggestion → Go back to meal | Flip the selected food/ingredient card to its suggestion face and back to its original response face. |

An impression is counted once for each suggestion when its card first reaches the front, subject to the telemetry consent rules. Receiving the initial batch does not count the two cards behind it as seen. Record one generation request for the initial batch and one for each requested regeneration. [Recommendation stack and telemetry](https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/58)

**Recording use:** a new meal records the try on successful check-in save. An existing meal records the try on Confirm & Link Record.

```mermaid
flowchart TD
    D["Saved suggestion details"] --> M{"Record a Try or Add a Try"}
    U["Use now on Home suggestion"] -->|Server saves bookmark| B
    B -->|Return from Use now without a linked save| C["Automatically undo new bookmark"]
    C -->|Success| K["Card returns to its undecided face"]
    C -->|Failure| J["Saved card with error and Undo"]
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

For a three-card batch, test Use now on the middle card, then interrupt the linked check-in save. The other two cards retain their decisions and the check-in draft remains recoverable. If the server already saved the linked meal, retain Tried and avoid duplicate submission. While the server result is unknown, show neither a confirmed try nor a successful reversal.

### 7.5 Shared Interaction and Recovery Rules

| Situation | Required UI behavior |
| --- | --- |
| Required, optional, and unanswered data | Clearly identify required inputs and optional stages. Keep unanswered, explicit none, Unclear, and No record distinct. Show the required missing input rather than assigning an answer automatically. |
| Progress and draft context | Use step text/visual progress for the eight-step onboarding order in I2-US-04 and segmented progress for meal flows. Retain child/meal context. Preserve and restore a switched-out onboarding draft only for its owning account. Check-in draft deletion and its temporary Undo are explicit exceptions to ordinary continuation. |
| Popup or sheet cancellation | Restore opening values where specified. The food popup cancels unsaved food edits; profile-editor Previous discards that editor's uncommitted changes. Do not apply a blanket auto-save rule to every screen. |
| Loading and empty states | Show loading while data is being fetched. Do not show No eligible records before loading finishes. Distinguish no saved meals, no query matches, no saved ideas, and no eligible trial records. |
| Pending mutations and errors | Disable duplicate submissions, preserve the flow's retained data, and show explicit success only after confirmation. Offer the specified Retry/edit route. On uncertain suggestion-operation timeouts, check the original outcome before retrying. |
| Offline requests | Show automatic entry failures inline. For an explicit action, show one alert distinguishing connection failure from a server error. Retain inputs and offer manual Retry. A failed list request never establishes an empty list. Reconnecting does not replay failed requests. |
| Offline suggestions and account changes | Generating or regenerating suggestions, committing a card decision, removing a bookmark, starting Use now, confirming profile changes, and deleting an account require a connection. A cached saved suggestion can be linked to a draft. An uncached list offers Retry and preserves existing links. Only a successful server save of the linked check-in records Tried. Logout works offline; only the owning account can reopen or submit its drafts. |
| Photos and permissions | Keep photo-free entry accessible. Preserve a valid photo on canceled/invalid replacement. Skip photo clears an existing before-photo state and persisted reference in the current draft under I2-US-07, preserving meal details and foods; remove the app-managed local file where applicable after persistence. Where a source is unavailable or permission denied, the alternative-source/manual path shown in the design remains available; source-specific permission copy is design-derived. |
| Allergies and generation | An unanswered allergy question pauses suggestion generation; Conflict/Unknown candidates are withheld. Do not present missing results or an error as a valid recommendation. Loading/failure messaging follows the 60-second server limit and 70-second app limit in I2-US-16. |
| Labels, gestures, and long content | Use visible selection, outcome and status labels. Position dots provide an alternative to swiping through cards. Dismiss, Use now and Save have labeled buttons. Long content scrolls vertically while the front card's actions stay accessible. Distinguish outcome, acceptance, bookmark, trial and helpfulness. |
| Destructive changes | Confirm destructive before-photo replacement, check-in draft deletion, and saved-meal/account deletions. Cancel preserves the current record. Check-in draft deletion has six-second Undo with newer-draft overwrite protection; this does not make saved-meal deletion undoable. Show deletion/restoration errors explicitly. Logout uses a logout confirmation label, avoiding the mockup's misleading Delete label. |
| Missing or deleted links | Retain saved suggestion text/date after source-meal deletion. Opening an unavailable trial-linked meal shows its error without closing the detail sheet. Do not invent an unavailable photo or silently navigate to a different meal. |
