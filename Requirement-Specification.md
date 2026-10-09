# Requirements and Specifications: Iteration 1

## 1. Document Control

<aside>

**Project:** NurtureBites — Track and Plan Sustainable Meals for Autistic Children
**Team:** Team 8 (AZT)
**Version:** 1.0 · **Updated:** 9 October 2026 · **Status:** Iteration 1 version

</aside>

### 1.1 Revision History

| Version / date   | Changes                                                                                                                                                                            |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.0 · 2026-10-04 | Initial PRD-aligned specification: 24 user stories, acceptance checks, quality targets, UI flows, UAT candidates, and open decisions.                                              |
| 1.0 · 2026-10-05 | Editorial review: shortened repeated explanations, grouped rules by action, clarified terms and thresholds, and reorganized acceptance checks. Requirement IDs and scope retained. |

For a scope or behavior change, increment the version and list the affected requirement IDs.

## 2. Project Overview

### 2.1 Project Abstract

NurtureBites helps parents and caregivers of autistic children record meals and decide what to offer next. The child profile stores allergies, required dietary restrictions, family food preferences, sensory tendencies, and familiar foods. Caregivers enter served foods manually or review suggestions from optional meal photos. After eating, they confirm each food's outcome and can record ingredient outcomes or possible reasons for difficulty.

The app uses these records to suggest one ingredient, preparation, or presentation change per selected food. Every suggestion must pass the child's required restriction checks. Caregivers can save an idea and later record when they used it. The Exposure Tracker records goals, observed actions, and caregiver-confirmed comfortable steps for each food form. Meal History and Weekly Insights show recorded responses and insights drawn from the aggregate records. Caregivers make the final food choices.

### 2.2 Core User Flow

1. **Set up the child profile.** Create an account, give consent, and enter allergies, dietary restrictions, sensory preferences, and familiar foods.
2. **Record what was served.** Enter foods manually or use an optional meal photo, then review and correct AI-suggested foods and ingredients.
3. **Record what happened.** Confirm each food as Eaten, Tasted, Untouched, or Unclear, with optional before/after photo comparison. Add ingredient outcomes and possible reasons for difficulty when useful.
4. **Choose what to try next.** Review personalized ingredient, preparation, or presentation changes checked against required restrictions. Save useful ideas or dismiss them with optional feedback.
5. **Try and track.** Record when a suggestion was used. For a learning food, choose an optional goal and record actions such as looking, smelling, or touching separately from eating. Exposure attempts can also be logged without a meal.
6. **Review history and weekly insights.** Browse past meals, food responses, and exposure attempts. Once a completed week has enough reviewed meals, view a summary and one menu idea for the following week.

### 2.3 Shared Terms

| Term                  | Meaning                                                                                                                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Food item             | One food or dish as served, with one food-level eating outcome. Example: vegetable stir-fry.                                                                                                    |
| Ingredient            | A component under a served food. Example: bell pepper in the stir-fry. It may have its own outcome.                                                                                             |
| Food form             | The food with its relevant preparation, cut, presentation, brand, packaging, and parent dish. Steamed carrot and carrot puree keep separate histories.                                          |
| Safe Food             | A food in a form the caregiver says the child reliably accepts. Required restriction checks still apply.                                                                                        |
| Suggested / Confirmed | Suggested means awaiting caregiver review. Confirmed means the caregiver edited or confirmed the value through its stated action. An AI-origin value keeps its source label after confirmation. |
| Learning food         | A food form saved in the Exposure Tracker, with separate fields for its comfortable step, goal, and dated attempts.                                                                             |
| Trial                 | A saved record confirming use of a particular suggestion version in a reviewed meal or qualifying exposure attempt. The child need not eat the food or complete an exposure step.               |
| Menu                  | One complete meal idea, optionally with a familiar side. Weekly Insights offers one menu.                                                                                                       |

### 2.4 Record States

| Record / state                          | What it means                                                                                                                 |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Meal · Draft                            | Unfinished entry. Excluded from saved-meal and outcome totals.                                                                |
| Meal · Awaiting after-meal review       | Served foods saved; outcomes not yet recorded.                                                                                |
| Meal · Reviewed                         | All food items have confirmed outcomes and Save review succeeded. An after-only entry can go directly from Draft to Reviewed. |
| Suggestion · Saved / Not for us / Tried | Bookmarked / dismissed / confirmed as used. These actions have separate histories; a tried suggestion can stay bookmarked.    |
| Learning food · Active / Archived       | Active entries can supply current goals. Archived entries retain history and existing links.                                  |
| Weekly report · In progress             | Current week: counts and direct observations only.                                                                            |
| Weekly report · More records needed     | Completed week below the three-meal, two-date threshold (US-22).                                                              |
| Weekly report · Ready                   | Eligible completed week. Preparing / Updating appear while its report is generated.                                           |

## 3. Customer

Parents and caregivers of autistic children with sensory sensitivities, strong food preferences, or dietary restrictions. The caregiver enters and confirms the child's records.

| Caregiver situation                                                                        | Task the app supports                                                                           |
| ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| The child accepts few foods.                                                               | Record accepted food forms and consider one small change.                                       |
| The child has required restrictions, that must be taken into account when preparing meals. | Enter allergies and restrictions in the onboarding step or in the Child Profile edit in mypage. |
| Meal logging is hard to fit into the day.                                                  | Enter foods without photos, skip optional details, and resume a draft.                          |
| The child explores a food without eating it.                                               | Record looking, smelling, touching, or tasting separately from the eating outcome.              |
| The caregiver wants to review several day’s meal data.                                     | Find meals, inspect food-form responses, and open the records behind a summary.                 |

## 4. Competitive Landscape

### 4.1 Customer Need

NurtureBites focuses on a daily caregiver task: remember which foods and preparations worked, record what was difficult, and choose what to offer next. It connects meal photos, confirmed responses, and food-specific suggestions to support that task.

### 4.2 Comparison with Existing Products

| Product             | Documented feature / overlap                                                                                                                                                                                                                                                                           | NurtureBites adds to this workflow                                                                                                                                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Playful Eats**    | For families with children aged 0–8: parent lessons, food games, guided food-exploration activities, recipes, and a Food Tracker for progress with target foods. [Official site](https://www.playfuleats.org/) · [App Store](https://apps.apple.com/us/app/playful-eats-fix-picky-eating/id6504419753) | For caregivers of autistic children, connect optional photo-assisted logging, confirmed food/ingredient outcomes, and sensory reasons to personalized changes checked against required restrictions. Link suggestions to later meal or exposure trials. |
| **MyFitnessPal**    | Meal Scan suggests foods from a photo. Users review foods, adjust servings, and add missed items. [Official documentation](https://support.myfitnesspal.com/hc/en-us/articles/360045761612-How-to-use-the-Meal-Scanner)                                                                                | Record each food's eating outcome and possible difficulty; use that food form's history to suggest an ingredient, preparation, or presentation change.                                                                                                  |
| **See How You Eat** | Photo diary with reminders, notes, and food-log sharing, without calorie counting. [Official product site](https://seehowyoueat.com/)                                                                                                                                                                  | Combine the child's restrictions, sensory preferences, and confirmed responses with exposure tracking and one weekly menu idea.                                                                                                                         |

### 4.3 Planned Differences

- **Child-specific inputs:** allergies, required restrictions, family food choices, sensory tendencies, and familiar Safe Foods.
- **Responses for each food:** Eaten, Tasted, Untouched, or Unclear, with separate ingredient outcomes and optional reasons such as texture or foods touching.
- **One change at a time:** a suggested ingredient, preparation, or presentation change, with an explanation tied to the child's records and required restriction checks.
- **Exposure records:** a planned goal, dated actions, and a caregiver-confirmed comfortable step for each food form.
- **Follow-through:** save a suggestion, record when it was used, and review outcomes through Meal History and Weekly Insights.

## 5. Functional Requirements

Each story is a required product capability. Its acceptance checks define expected results; they are not test results. Shared rules in Sections 2 and 7 also apply.

> - US : User Story
> - AC : Acceptance Condition

### 5.1 Onboarding and Profile

#### US-01 — Create an account and give consent

**Story:** As a caregiver, I want to review data use before setup and photo analysis, so that I can choose whether to proceed.

- **Account:** collect full name, email, and password separately from the child survey. Require personal-information consent before continuing setup.
- **Photos:** explain storage and external processing before the relevant action. Selecting or saving a photo does not start analysis; the caregiver must request it and give the applicable consent.
- **Pending decision:** final consent wording and photo retention are OD-01.
- Acceptance checks · AC-01.1 – AC-01.2
  - **AC-01.1**
    **Given** account information is entered but required consent is absent
    **When** the caregiver attempts to continue onboarding
    **Then** the app stays on the consent step and identifies the missing consent.
  - **AC-01.2**
    **Given** a photo has been selected or explicitly saved
    **When** the caregiver has not requested analysis
    **Then** no image-analysis request is started; selecting Analyze photo requires the applicable consent before processing.

#### US-02 — Record allergies and required restrictions

**Story:** As a caregiver, I want to enter allergies and required restrictions, so that food suggestions are checked against them.

**PRD:** A.2–4; A, Onboarding Interaction Requirements; D.2 and D.4.

- **Child details:** collect nickname and age range; age bands remain OD-02. Require an explicit answer to both the allergy and restriction questions, including their None options.
- **Allergies:** Peanuts, Tree Nuts, Milk / Dairy, Eggs, Soy, Wheat, Fish, Shellfish, Sesame, and Other allergy. Other searches a reviewed catalog: show up to five matches in exact-name, prefix, then substring order, with category context; prevent duplicate selections.
- **Restrictions:** Gluten-free, Casein-free, Lactose-free, multiple Other entries, or exclusive None. Mark an unsupported required entry Needs review and pause automatic suggestions until it can be checked. Logging remains available.
- **Family preferences:** Dairy, Eggs, Seafood, Poultry, Red meat, Legumes / soy, Nuts / seeds, and Other. Apply required restrictions first; disclose any family preference a displayed suggestion does not follow.
- Acceptance checks · AC-02.1–AC-02.3
  - **AC-02.1**
    **Given** one allergy is selected
    **When** No known food allergies is selected
    **Then** the other allergy selections are cleared and disabled while None is active; this explicit answer is distinct from an unanswered question.
  - **AC-02.2**
    **Given** an allergy or restriction question is unanswered, or an Other required restriction cannot be reliably applied
    **When** suggestions are requested
    **Then** automatic food suggestions pause and the app identifies what needs completion or review; meal recording remains available.
  - **AC-02.3**
    **Given** a child has both milk allergy and a lactose-free requirement
    **When** a candidate is labeled lactose-free but fails the milk-allergy check
    **Then** the candidate is withheld.

#### US-03 — Update sensory preferences and Safe Foods

**Story:** As a caregiver, I want to update sensory preferences and familiar foods, so that suggestions reflect my child's current records.

**PRD:** A.7–8; A, How to use profile data; B.5–6.

- **Sensory questions:** texture, smell, taste, presentation, temperature, and familiarity with new foods, using A.7's choices. Keep Not answered, None, Not sure, and selected values distinct.
- **Safe Foods:** add or remove foods individually, with optional preparation/presentation notes. No Safe Foods Yet saves an explicit empty answer on Continue. Reversing that choice before Continue restores temporarily entered foods.
- **Using the profile:** use preferences when food-specific evidence is limited. Recent confirmed observations for the same food form take priority. Only a caregiver edit or confirmation changes the profile.
- **After an edit:** apply the new profile to future suggestions and recheck saved suggestions before new use. Keep historical meals, observations, and saved goal text unchanged.
- Acceptance checks · AC-03.1–AC-03.3
  - **AC-03.1**
    **Given** the profile prefers warm food
    **When** a new meal is created
    **Then** that meal's actual serving temperature stays unanswered until supplied; the preference does not become an observed trait.
  - **AC-03.2**
    **Given** carrot puree and roasted carrot have different confirmed responses
    **When** a suggestion uses roasted-carrot history
    **Then** it does not claim puree was accepted.
  - **AC-03.3**
    **Given** a newly saved restriction conflicts with a Safe Food or learning target
    **When** the profile update completes
    **Then** the history remains available and suggestions involving that target pause with the conflicting restriction and Review profile action.

#### US-04 — Resume setup and view the tutorial

**Story:** As a caregiver, I want to resume setup and skip or replay the tutorial, so that I can start logging without repeating answers.

**PRD:** A, Review the child profile, Tutorial After Onboarding, and Onboarding Interaction Requirements.

- **Setup:** autosave meaningful edits. Provide Previous, Continue, Save & exit, progress text/indicator, and Skip for optional questions. Review profile offers Edit for each section and preserves other answers.
- **Finish setup:** save the profile, then offer three tutorial screens: Record what was served; Record what happened; Choose a small next step. Label examples Example and create no real records.
- **Tutorial controls:** Back, Next, Skip tutorial, Log first meal, and Go to Home. Restore interrupted progress, remember completion/skipping, and offer View tutorial in Help.
- Acceptance checks · AC-04.1–AC-04.3
  - **AC-04.1**
    **Given** several setup steps were saved before the app closed
    **When** the caregiver reopens onboarding
    **Then** the latest saved answers and step are restored.
  - **AC-04.2**
    **Given** setup is complete
    **When** the caregiver skips the tutorial
    **Then** Home opens with the profile intact, meal logging available, and no sample meals, learning foods, or attempts.
  - **AC-04.3**
    **Given** profile saving fails
    **When** Finish setup returns an error
    **Then** the review screen retains its answers and provides Retry without claiming setup succeeded.

### 5.2 Meal Check-in

#### US-05 — Start a meal with or without photos

**Story:** As a caregiver, I want to enter foods manually or use photos, so that I can log a meal either way.

**PRD:** B.1–2; B.9; C.1.

- **Meal details:** child, date/timezone, and meal type are required. Allow today or an earlier date. Leave optional setting unanswered. The MVP has no separate meal-time field.
- **Initial meal type:** use local time when the draft starts: Breakfast 05:00–10:59; Lunch 11:00–14:59; Snack 15:00–16:59 and 22:00–04:59; Dinner 17:00–21:59. Resuming or changing the date keeps the selected type.
- **Photo options:** camera, gallery, files, preview, replace, and remove. Keep manual entry visible. Denied camera permission leaves the other routes available.
- **Drafts:** starting another meal preserves existing drafts. For an already finished meal, offer the after-only shortcut.
- Acceptance checks · AC-05.1–AC-05.3
  - **AC-05.1**
    **Given** a draft is created at 12:00 local time
    **When** Meal details opens
    **Then** its date defaults to today and type to Lunch while setting stays unanswered; resuming it at 19:00 keeps Lunch.
  - **AC-05.2**
    **Given** camera permission is denied
    **When** the caregiver continues logging
    **Then** gallery, files, and manual entry remain available and entered meal details are preserved.
  - **AC-05.3**
    **Given** a meal has at least one named food
    **When** the caregiver skips photos
    **Then** check-in can be completed and after-meal outcomes can be entered manually.

#### US-06 — Review AI food suggestions

**Story:** As a caregiver, I want to correct AI-suggested food details, so that the meal records what I can confirm.

**PRD:** B.2–5.

- **Analysis:** Analyze photo returns editable food names and details. Label ingredients Visible in photo or Possible ingredient. Actual smell, taste intensity, and temperature require caregiver input.
- **Confirmation:** editing confirms that value. Confirm food items confirms displayed card fields, including ingredient names and up to two visible traits. Traits hidden behind +N stay unconfirmed. Save food and Save traits confirm their displayed populated fields; opening or scrolling confirms nothing.
- **Source labels:** a confirmed AI value retains its AI origin. Show source and confirmation state separately.
- **Recovery:** failure offers Retry and manual entry; empty results offer Add a food; uncertain recognition shows Check this food. Ignore late results after cancellation or changes to the draft, photo, or relevant food data.
- Acceptance checks · AC-06.1–AC-06.3
  - **AC-06.1**
    **Given** two trait chips are visible and three additional AI traits are hidden behind +3
    **When** Confirm food items is selected
    **Then** only the shown fields become confirmed and all AI-origin fields retain their source label.
  - **AC-06.2**
    **Given** analysis is running
    **When** the caregiver cancels it and manually edits a food
    **Then** a later response from that analysis leaves the current entry unchanged.
  - **AC-06.3**
    **Given** image recognition fails or returns no food
    **When** the recovery screen appears
    **Then** the existing draft remains and manual food entry is available.

#### US-07 — Edit foods, ingredients, and traits

**Story:** As a caregiver, I want to edit a dish and track selected ingredients, so that different responses within one dish can be recorded.

**PRD:** B.3–5.

- **Food popup:** require a nonblank food name. Provide ingredients, preparation/presentation, serving notes, optional traits, food history, and separate exposure-goal controls.
- **Ingredients:** keep each component under its served food. Track separately after the meal adds a later ingredient-outcome row; it records no outcome at check-in.
- **Traits:** texture, taste with per-taste intensity, smell, temperature, color, shape/size, ingredient visibility, and food groups. Show at most two summary traits, selected by profile relevance, confirmation state, then B's category order. Keep food groups in details.
- **Remove:** removing a food also removes its ingredients and meal-specific goal/suggestion links; offer Undo. Removing one ingredient keeps the dish and other ingredients. Preserve original suggestions, independent Tracker entries, and earlier meals.
- Acceptance checks · AC-07.1–AC-07.3
  - **AC-07.1**
    **Given** stir-fry contains bell pepper
    **When** Track separately after the meal is enabled for bell pepper
    **Then** After-meal Review shows a separate ingredient row and no outcome is inferred from the dish.
  - **AC-07.2**
    **Given** a food popup contains edited traits
    **When** Cancel is selected
    **Then** its opening state is restored; Save food with a blank name remains unavailable.
  - **AC-07.3**
    **Given** a food with ingredients and a draft goal link is removed
    **When** Undo is selected
    **Then** the food, ingredients, and their selections are restored without creating another food entry.

#### US-08 — Match food history and choose a meal goal

**Story:** As a caregiver, I want to use the correct food-form history and choose an optional goal, so that this meal links to the right records.

**PRD:** B.6–7; E.3–4.

- **Match:** use the same child, supported food identity or curated alias, preparation, and verified form conditions. Keep known conflicting forms separate. Missing details or multiple matches open Check match with Use this match / Keep separate; name similarity alone does not link records.
- **History:** Usually accepted requires the caregiver's report; Tried before uses an earlier offering/exposure record; New requires confirmed first offering. Use Not sure for explicit uncertainty and Not enough history for missing evidence. One Eaten outcome does not establish Usually accepted.
- **Meal goal:** default to none; allow one focus goal. Save its target, version, step, and exact text with the meal. Choosing a goal creates no attempt.
- **Past meals:** default to no goal and ask whether a selected goal applied on that date. Later reports cannot establish earlier familiarity. Required restriction conflicts pause practice suggestions; recording stays available.
- Acceptance checks · AC-08.1–AC-08.3
  - **AC-08.1**
    **Given** steamed broccoli and broccoli puree have different known forms
    **When** history or Tracker matching runs
    **Then** their histories remain separate; a missing relevant form detail instead opens Check match.
  - **AC-08.2**
    **Given** two candidate goals are available
    **When** a second goal is selected
    **Then** it replaces the first draft focus; saving creates no observed action or completed step.
  - **AC-08.3**
    **Given** a goal changed from Look on Monday to Touch on Friday
    **When** Monday's meal is entered later
    **Then** Friday's goal is not attached automatically; the caregiver confirms the goal used or leaves it empty.

#### US-09 — Save or resume a check-in

**Story:** As a caregiver, I want to resume and retry a check-in, so that an interruption does not lose the meal.

**PRD:** B.8–10.

- **Save check-in:** require child, valid date/timezone, meal type, and at least one food; every retained food card needs a name. Photos, ingredients, traits, history, setting, and goals are optional.
- **Save result:** Confirm food items and goal selection edit the draft. Only a successful Save check-in sets Awaiting after-meal review and offers Add after-meal review / Back to Home for that same meal.
- **Resume:** Save & exit keeps the draft and screen. Failed sync shows Saved on this device and Retry. Confirm before discarding. If a local photo is unavailable, keep text and offer reselection or continuation without it.
- **Saved suggestion:** attach it to an actual served target after checking date and current restrictions. The attachment stays untried until use is confirmed in a saved review.
- Acceptance checks · AC-09.1–AC-09.3
  - **AC-09.1**
    **Given** a named-food draft has no photo
    **When** Save check-in succeeds
    **Then** one Awaiting after-meal review record is saved and its Add after-meal review action opens that same meal.
  - **AC-09.2**
    **Given** a save or upload fails
    **When** the caregiver retries or taps Save repeatedly
    **Then** inputs remain and eventual success saves one meal; a completed state appears only after server confirmation.
  - **AC-09.3**
    **Given** a saved suggestion is attached to a food in check-in
    **When** the check-in is saved without a completed review
    **Then** that suggestion remains untried.

### 5.3 After-meal Review

#### US-10 — Confirm each food's outcome

**Story:** As a caregiver, I want to record what happened to each food, so that the meal distinguishes eating, tasting, no tasting, and uncertainty.

**PRD:** C.1–4 and C.8.

- **Outcomes:** Eaten = some swallowed; Tasted = licked/tasted without confirmed swallowing; Untouched = neither tasted nor eaten; Unclear = caregiver cannot determine. An unanswered field remains empty.
- **Two photos:** Compare with AI may suggest Eaten, Untouched, or Unclear for existing served foods. Tasted is caregiver-entered. Manual entry is always available.
- **After-only photo:** identify visible foods, then match, add, or ignore them. Keep served foods that are no longer visible. The photo supplies no eating outcome.
- **Save review:** require an outcome for every food item. Direct selection confirms a value; Save review confirms populated food outcomes displayed in the list. All-explicit-Unclear reviews are valid. Rerunning AI leaves confirmed outcomes unchanged.
- Acceptance checks · AC-10.1–AC-10.4
  - **AC-10.1**
    **Given** a child licked a food without confirmed swallowing
    **When** the caregiver selects Tasted
    **Then** the review saves that outcome even though AI comparison does not predict Tasted.
  - **AC-10.2**
    **Given** an after-only photo shows carrots but an entered rice dish is no longer visible
    **When** visible foods are identified
    **Then** the rice dish remains in the served list and neither food receives an inferred outcome.
  - **AC-10.3**
    **Given** one food has no outcome
    **When** Save review is selected
    **Then** the app keeps the draft and identifies the affected food; choosing explicit Unclear satisfies that requirement.
  - **AC-10.4**
    **Given** confirmed outcomes already exist
    **When** comparison is rerun
    **Then** successful results replace only unconfirmed AI outcomes and leave caregiver-confirmed outcomes unchanged.

#### US-11 — Record ingredient outcomes and possible reasons

**Story:** As a caregiver, I want to record an ingredient's response and possible reasons for difficulty, so that suggestions use the details I observed.

**PRD:** C.4–5; B.4–5.

- **Ingredient outcomes:** show optional rows under their dish. Confirm by direct selection or Confirm shown ingredient outcomes. Saving the whole review leaves other ingredient suggestions unconfirmed.
- **Possible reasons:** on a separate optional screen for Tasted/Untouched targets, offer texture, taste type/intensity, smell, color, shape/size, ingredient visibility, temperature, foods touching, mixed ingredients, unfamiliarity, Not sure, and Other, using C.5's values and notes.
- **Reason edits:** Not sure is exclusive. Continue or Skip keeps entered draft reasons; Clear reasons removes them explicitly. Changing the outcome to Eaten/Unclear explains and confirms removal of incompatible reasons.
- **Use:** reasons describe the caregiver's explanation for this meal. They do not automatically change food traits, the sensory profile, or familiarity.
- Acceptance checks · AC-11.1–AC-11.3
  - **AC-11.1**
    **Given** stir-fry is Eaten and bell pepper within it is Untouched
    **When** both are confirmed
    **Then** those separate outcomes are saved and the ingredient does not increase food-item totals.
  - **AC-11.2**
    **Given** an ingredient outcome is still an unconfirmed AI suggestion
    **When** the caregiver saves the review without explicitly confirming that ingredient
    **Then** it remains suggested and is excluded from confirmed outcome counts.
  - **AC-11.3**
    **Given** a food is Untouched
    **When** the caregiver skips possible reasons
    **Then** the review can still be saved; an untouched result alone does not establish unfamiliarity or a sensory cause.

#### US-12 — Record exposure during a meal

**Story:** As a caregiver, I want to record looking, smelling, or touching separately from eating, so that exploration is visible even when food is left uneaten.

**PRD:** C.6; E.5–6.

- **Targets:** show the saved focus goal and other matched learning foods. The shared attempt sheet supports observations for multiple targets, with or without a planned goal.
- **Save boundary:** Use in review stages an observation; Save review saves it. A separately saved learning-food setup remains saved even if the review is unfinished.
- **Consistency:** Untouched + Touch/Smell is valid. For the same target, require correction of Untouched + Taste / Lick or Swallow, and Tasted + Swallow. Eaten alone creates no exposure observation.
- Acceptance checks · AC-12.1–AC-12.3
  - **AC-12.1**
    **Given** a food is Untouched and the caregiver records Touch
    **When** the review is saved
    **Then** both values remain and one shared observation appears in the meal and Tracker.
  - **AC-12.2**
    **Given** a target is Untouched and Swallow is selected
    **When** the caregiver saves
    **Then** the app shows both answers and requires correction before committing the review.
  - **AC-12.3**
    **Given** one focus goal was selected for the meal
    **When** observations are added for two other served targets
    **Then** all valid observations can be saved without adding more focus goals.

#### US-13 — Save the review and confirm suggestion use

**Story:** As a caregiver, I want to save outcomes and confirm which suggestion I used, so that trial history reflects actual use.

**PRD:** C.7–9; D.6.

- **Use review:** a separate screen offers Used it, Did not use it, and Not sure, with target confirmation. Swipes and equivalent buttons stage the answer.
- **Save review:** save food outcomes, explicitly confirmed ingredient outcomes, reasons, staged observations, and valid suggestion-use links together. Only success sets Reviewed and opens Recommendations for this meal.
- **Recovery:** retries reuse the meal and linked observations. An unfinished review keeps the meal's saved status. Recommendation failure leaves the review saved. Helpfulness and comfortable-step prompts after saving are optional.
- Acceptance checks · AC-13.1–AC-13.3
  - **AC-13.1**
    **Given** a suggestion was received before this meal and Used it is confirmed for its served target
    **When** Save review succeeds
    **Then** the suggestion gains a valid trial even if the target is Untouched.
  - **AC-13.2**
    **Given** Used it was selected but review saving fails
    **When** the failure is shown
    **Then** the draft remains and no new completed review or trial is presented as saved.
  - **AC-13.3**
    **Given** a review was saved successfully
    **When** recommendation generation fails
    **Then** the meal remains Reviewed and the recommendation area offers Retry.

### 5.4 Personalized Recommendations

#### US-14 — Receive one practical change per selected food

**Story:** As a caregiver, I want a specific change with a reason tied to my child's records, so that I can decide what to try.

**PRD:** D.1–5; A, Recommendation Priority.

- **Targets:** after a saved review, offer one main ingredient, preparation, or presentation change per eligible selected food or separately reviewed ingredient. There is no fixed card limit.
- **Order:** actionable reported difficulty first; relevant learning/unfamiliarity next; a supported variation on an accepted familiar form last. Break ties by relevant confirmed observations, then meal order.
- **Controls:** Change foods keeps results for unchanged targets. Change focus updates one card and preserves the meal's recorded reasons.
- **Required checks:** check every proposed component before generation and display, including retained foods, sauces, coatings, pairings, and seasonings. Each check returns Pass, Conflict, or Unknown; display only when all pass. Explain preference mismatches.
- **Card:** name the target/form, the change, and the supporting record or profile preference. Describe expected sensory effects as possibilities. An optional goal follows the matching Tracker entry; propose Look if its comfortable step is unknown. Untouched or missing history alone creates no unfamiliarity label or goal.
- Acceptance checks · AC-14.1–AC-14.4
  - **AC-14.1**
    **Given** five selected targets each support a useful eligible change
    **When** recommendations finish
    **Then** five cards are available, each with one main change and its explanation.
  - **AC-14.2**
    **Given** a proposed sauce has unknown information needed for a recorded restriction
    **When** the complete suggestion is checked
    **Then** it is withheld and the app explains the missing information instead of claiming suitability.
  - **AC-14.3**
    **Given** two reasons were recorded for a food
    **When** Change focus selects the second reason
    **Then** only that food's suggestion is updated, its explanation names the focus, and both original reasons remain in the review.
  - **AC-14.4**
    **Given** a food outcome is Unclear with no other concrete supporting evidence
    **When** suggestions are requested
    **Then** the target shows a need-more-information state with Edit review or Skip suggestions.

#### US-15 — Save, dismiss, and revisit suggestions

**Story:** As a caregiver, I want to bookmark useful ideas and dismiss unsuitable ones, so that I can revisit choices and guide future suggestions.

**PRD:** D.1 and D.6.

- **Card actions:** Save bookmarks; Not for us dismisses and offers an optional reason; Skip for now records no feedback. Provide buttons for right/left swipes. Undo reverses the latest action until another card action or leaving the stack.
- **Saved suggestions:** show the current child's bookmarks, newest saved first, with source meal/week and Tried status where applicable. Meal detail retains all generated versions, including unsaved and dismissed cards.
- **Feedback:** apply it to the specific food/form/change. Suppress dismissed duplicates until restored. A reported restriction conflict pauses the suggestion and opens restriction review; profile changes require confirmation.
- Acceptance checks · AC-15.1–AC-15.3
  - **AC-15.1**
    **Given** a suggestion has no trial
    **When** Save is selected
    **Then** it appears in Saved suggestions without creating a plan, trial, eating outcome, or exposure observation.
  - **AC-15.2**
    **Given** a suggestion was dismissed with preparation-effort feedback
    **When** Undo is selected before another card action
    **Then** the dismissal and its associated feedback are reversed.
  - **AC-15.3**
    **Given** a tried suggestion is bookmarked
    **When** Remove from saved is selected
    **Then** it leaves the bookmark list while its source record and trial history remain accessible.

#### US-16 — Record a trial and helpfulness

**Story:** As a caregiver, I want to link a suggestion to where I used it, so that I can distinguish a saved idea from a trial.

**PRD:** D.6; C.7; E.5.

- **Record a try:** offer Link an existing record, Log a meal, and Log an exposure attempt. Confirm child, target/form, version, and use after receiving the suggestion. Reject earlier dates; ask which happened first when the date alone is insufficient.
- **Qualifying use:** a saved meal review with confirmed use qualifies regardless of eating outcome. An exposure attempt qualifies with observed steps or No step observed and confirmed use; Not attempted/Not sure does not.
- **Shared record:** meal and Tracker views of the same use share one connection. Show Tried on the actual date and a link to the record.
- **Helpfulness:** ask once per trial with Helpful / Not helpful / Not sure / Skip; allow later edits. Store it separately from the child's eating and exposure outcomes.
- Acceptance checks · AC-16.1–AC-16.4
  - **AC-16.1**
    **Given** a suggestion was received on Tuesday
    **When** Monday's meal is selected as its trial
    **Then** the app rejects the link and explains the date conflict.
  - **AC-16.2**
    **Given** suggestion use is confirmed in an exposure record
    **When** No step observed is saved
    **Then** a trial is created; saving Not attempted instead creates none.
  - **AC-16.3**
    **Given** one use is visible through both a meal review and its linked exposure attempt
    **When** both views are saved
    **Then** the same use counts once and editing either view updates the shared record.
  - **AC-16.4**
    **Given** a suggestion's target was left uneaten during a valid trial
    **When** the caregiver chooses Helpful
    **Then** that assessment is stored without changing the eating outcome.

#### US-17 — Review outdated suggestions

**Story:** As a caregiver, I want to update a suggestion after its source information changes, so that new choices use current information and past trials keep their context.

**PRD:** D.7; G.5.

- **Reopen:** load the saved result with its source review and profile context. Reuse the current request for the same review version and targets; ignore replaced requests.
- **Update:** source or relevant profile edits show Based on earlier information and Update suggestion. Updating creates a new version; bookmarks, trials, and feedback stay on their original version.
- **Before new use:** recheck current required restrictions. A conflict or missing required data blocks starting a new meal/exposure flow from that card and explains why. Historical linking and editing remain available.
- Acceptance checks · AC-17.1–AC-17.3
  - **AC-17.1**
    **Given** a previously saved suggestion conflicts with a new restriction
    **When** it is reopened for future use
    **Then** it shows the restriction-specific unavailable state and cannot start a new meal or exposure flow from that card.
  - **AC-17.2**
    **Given** a source review changed
    **When** Update suggestion succeeds
    **Then** a new version is shown with no assumed bookmark or trial; the earlier version retains its own links and feedback.
  - **AC-17.3**
    **Given** a prior suggestion exists and regeneration fails
    **When** the error appears
    **Then** the prior result stays visible with its earlier-information label and Retry.

### 5.5 Exposure Tracker

#### US-18 — Set up a learning food and goal

**Story:** As a caregiver, I want a separate comfortable step and practice goal for a food form, so that planning does not record an action that has not happened.

**PRD:** E.1–4; B.6–7.

- **List:** Active and Archived entries show food/form, current comfortable step, goal, and latest attempt or an empty state.
- **Setup:** require a food name; form details and comfortable step are optional. Reuse verified matches, offer Resume learning for archived matches, and confirm uncertain matches. Allow Set a goal later.
- **Steps:** Look, Interact, Smell, Touch, Taste / Lick, Swallow. Keep Current comfortable step, Goal to practice, and Attempt history separate; record actions independently.
- **Goal:** propose Look if no comfortable step is known, otherwise repeat the comfortable step. Allow editing and Clear goal. Updating the comfortable step leaves the goal unchanged. After setup, return to the originating flow.
- Acceptance checks · AC-18.1–AC-18.3
  - **AC-18.1**
    **Given** a new food has no reported comfortable step
    **When** setup opens
    **Then** the step stays unanswered and Look may be proposed as a goal; saving setup records no attempt.
  - **AC-18.2**
    **Given** Touch is the current comfortable step and the goal is Touch
    **When** the caregiver updates only the comfortable step
    **Then** the goal remains Touch until separately edited.
  - **AC-18.3**
    **Given** a verified active entry already matches the food and form
    **When** setup is requested again
    **Then** Use this learning food reuses it instead of creating duplicate history.

#### US-19 — Record and correct exposure attempts

**Story:** As a caregiver, I want to record and correct dated attempts, so that the Tracker shows what I observed.

**PRD:** E.5–6.

- **Attempt:** a meal and photo are optional. Require today/an earlier date, target/form, and selected steps or one exclusive answer: No step observed, Not attempted, Not sure. Comfort, notes, meal links, and suggestion links are optional.
- **Date and goal:** linked attempts use the meal's local date/timezone and saved goal. A past standalone attempt defaults to No goal used; attaching a goal requires confirmation that it applied then. Save only selected steps.
- **After saving:** a comfortable observation may prompt a separate comfortable-step update using a selected observed step. A saved Swallow observation may offer Add to Safe Foods; confirm the food/form before adding.
- **Correction and archive:** confirm attempt deletion and refresh summaries/trials. If changed/deleted evidence supported the comfortable step, require review before using it for goals. Archive keeps history; Resume learning rechecks restrictions.
- Acceptance checks · AC-19.1–AC-19.4
  - **AC-19.1**
    **Given** no step is preselected
    **When** Touch alone is saved
    **Then** only Touch is recorded; Look, Interact, and Smell remain unrecorded and the comfortable step stays unchanged without separate confirmation.
  - **AC-19.2**
    **Given** an attempt supported the current comfortable step
    **When** that attempt is deleted
    **Then** related counts update and Review comfortable step appears before that value is used in suggestions.
  - **AC-19.3**
    **Given** a saved Swallow observation exists
    **When** Add to Safe Foods has not been confirmed
    **Then** Safe Foods remains unchanged.
  - **AC-19.4**
    **Given** a learning food is archived
    **When** a later meal is matched
    **Then** the entry remains in historical links but is excluded from active goal matching until resumed.

### 5.6 Meal History and Patterns

#### US-20 — Find meals and inspect patterns

**Story:** As a caregiver, I want to find meals and open the records behind summaries, so that I can check what was served and observed.

**PRD:** F.1–2 and F.5; G.3.

- **Meal list:** separate Continue logging drafts from saved meals. Group saved meals by recorded local date, newest first. Distinguish awaiting review, reviewed, and unfinished edits.
- **Search and filters:** case-insensitive partial food/ingredient names, date range, meal type, and saved status. Ingredient matches show their parent dish. Back restores tab, search, filters, and scroll position.
- **Meal detail:** overview, optional photos, foods/outcomes, saved focus goal, observations, generated suggestions, and a separate list of suggestions used in this meal.
- **Patterns:** use all meals in the selected date range; Meals-tab search/type/status filters do not narrow it. Show coverage, food-form responses, possible reasons, and confirmed food groups served, with source links and US-23's counting rules.
- Acceptance checks · AC-20.1–AC-20.3
  - **AC-20.1**
    **Given** bell pepper appears inside a stir-fry meal
    **When** the caregiver searches a case-insensitive partial match
    **Then** the meal appears with Dish → matching ingredient context.
  - **AC-20.2**
    **Given** a saved meal has no completed review
    **When** its detail opens
    **Then** it shows Outcome not recorded rather than Untouched or Unclear, and browsing history starts no recommendation generation.
  - **AC-20.3**
    **Given** History has a search, filters, and scroll position
    **When** the caregiver opens a meal and returns
    **Then** those selections and position are restored.

#### US-21 — Edit or delete a meal

**Story:** As a caregiver, I want corrections and deletions to update linked records, so that history and summaries match the saved meal.

**PRD:** F.3–4; B.2; C.3; D.7; E.6; G.5.

- **Edit draft:** keep the saved meal while editing. Save & exit keeps the draft; confirmed Discard changes restores the saved version. Added/changed foods in a reviewed meal require outcome review before saving.
- **Date or food changes:** recheck familiarity, goals, matches, observations, and trial dates. Date changes update linked attempt dates and both affected reporting periods.
- **Photo replacement:** explain the impact first. Replacing the before photo resets the draft food list and mappings after confirmation. Replacing the after photo clears unconfirmed results and retains confirmed responses for review. Cancel or an invalid file changes nothing.
- **Delete:** confirm the affected records. Remove this meal's drafts, foods, outcomes, reasons, meal-linked observations, generated suggestions, their bookmarks, and dependent trials; request photo deletion under OD-01. Keep independent Safe Foods, learning foods, standalone attempts, and other meals. Other suggestions lose only trials linked to this meal.
- Acceptance checks · AC-21.1–AC-21.4
  - **AC-21.1**
    **Given** an edited meal moves from Sunday to Monday
    **When** the update succeeds
    **Then** linked attempts use the corrected date, invalid trial/goal links are reviewed, and both weeks' counts refresh.
  - **AC-21.2**
    **Given** a reviewed meal has unsaved changes
    **When** saving fails
    **Then** its previously saved version stays available and the draft retains edits for Retry.
  - **AC-21.3**
    **Given** a meal has a linked exposure observation and the same learning food has a standalone attempt
    **When** Delete meal succeeds
    **Then** the meal-linked observation is removed while the learning food and standalone attempt remain.
  - **AC-21.4**
    **Given** a food list already exists
    **When** before-photo replacement is canceled or the replacement is invalid
    **Then** the original photo, food list, and mappings remain unchanged.

### 5.7 Weekly Insights

#### US-22 — Open a weekly report

**Story:** As a caregiver, I want to see whether a week has enough records for a full report, so that I know what its summary is based on.

**PRD:** G.1 and G.5.

- **Week:** Monday–Sunday, using each record's saved local date. Retain the report timezone. Open the latest completed week, or This week if no earlier records exist; disable future weeks.
- **Full-report threshold:** the week has ended and contains at least three reviewed meals across at least two dates. Each qualifying meal needs a confirmed Eaten, Tasted, or Untouched food outcome; all-Unclear meals do not qualify.
- **Before eligibility:** show counts and direct observations, without generated pattern narrative or menu. Show progress toward both thresholds, No records where applicable, and Complete reviews for pending meals.
- Acceptance checks · AC-22.1–AC-22.3
  - **AC-22.1**
    **Given** a completed week contains three qualifying reviewed meals across two dates
    **When** it is opened
    **Then** a full report is eligible and its menu is evaluated under the required checks.
  - **AC-22.2**
    **Given** a completed week has two qualifying reviews and a third review containing only Unclear outcomes
    **When** it opens
    **Then** it remains More records needed and no menu is generated.
  - **AC-22.3**
    **Given** the current week already exceeds both thresholds
    **When** it opens before the week has ended
    **Then** it stays In progress with counts and direct observations but no generated menu.

#### US-23 — Count and refresh summaries

**Story:** As a caregiver, I want summaries to count confirmed records correctly, so that repeated or missing entries do not overstate patterns.

**PRD:** G.2–3 and G.5; F.5.

- **Food counts:** count confirmed food-item outcomes separately from ingredient outcomes; show Unclear separately. Pending reviews add to coverage, not avoidance evidence. Group only matching food forms.
- **Pattern thresholds:** a repeated response needs the same response for a matching form in at least three distinct reviewed meals. A recurring reason needs at least two distinct reviewed meals. Multiple foods in one meal still count as one meal; below threshold, show direct counts.
- **Exposure counts:** count an action once per attempt and shared meal/Tracker observations once. Show No step observed, Not attempted, and Not sure separately. Date comfortable-step changes by caregiver confirmation; missing logs establish no change.
- **Suggestion activity:** count each version once per Saved/Not for us category using valid action dates, excluding undone actions. Tried counts distinct versions with valid trials dated that week. Categories may overlap.
- **Refresh:** keep source-record links and rebuild affected weeks after changes. Remove invalidated narrative during rebuilding; return to the limited report if eligibility is lost. AI failure retains available counts and links.
- Acceptance checks · AC-23.1–AC-23.4
  - **AC-23.1**
    **Given** texture difficulty is reported for three foods in one meal
    **When** recurring reasons are summarized
    **Then** this counts as one meal and does not meet the two-meal threshold.
  - **AC-23.2**
    **Given** one Touch observation is shared by After-meal Review and Tracker
    **When** the weekly report is calculated
    **Then** Touch is counted once.
  - **AC-23.3**
    **Given** three reviewed meals report the same response for steamed florets and a separate record reports puree
    **When** a repeated pattern is shown
    **Then** its three-meal claim refers only to the matching floret form and links to those records.
  - **AC-23.4**
    **Given** deletion reduces a completed week to two qualifying meals
    **When** its report refreshes
    **Then** it returns to More records needed and the invalidated narrative and menu leave the report; independently retained suggestion history follows its version rules.

#### US-24 — Review one weekly menu and record its use

**Story:** As a caregiver, I want one explained menu idea from the completed week, so that I can choose a next meal and record whether I used it.

**PRD:** G.4–5; D.6–7.

- **Menu:** keep a familiar food form as the base and propose one main ingredient, preparation, or learning-food change. Check all components, seasonings, and accompaniments against current required restrictions.
- **Card and details:** show menu name, one thing to try, explanation, View menu, Save, and Not for us. Details include all ingredients, short preparation steps, serving details, source week/date, optional specific exposure target, and trial actions.
- **Actions:** use the shared bookmark, dismissal, trial, and helpfulness rules. Dismissal does not generate another menu. When source information changes, Update suggestion explicitly creates a new version.
- **Unavailable menu:** keep the report and show the limiting reason or Retry menu. Saved menus retain their source week and are rechecked before future use.
- Acceptance checks · AC-24.1–AC-24.4
  - **AC-24.1**
    **Given** an eligible week and a menu whose every component passes the required checks
    **When** generation succeeds
    **Then** one menu appears with its supporting explanation and ingredient/preparation details.
  - **AC-24.2**
    **Given** a menu card is saved but has not been used
    **When** Saved suggestions is opened
    **Then** the card appears with its source week and no Tried status.
  - **AC-24.3**
    **Given** a weekly menu is linked to an exposure trial
    **When** the trial is confirmed
    **Then** it identifies the specific learning food and form rather than treating the whole menu as an exposure target.
  - **AC-24.4**
    **Given** no menu can pass all required checks
    **When** the report opens
    **Then** its observations remain available and the menu area explains why no suitable menu is shown.

## 6. Non-functional Requirements

**PRD requirement** means existing product behavior expressed as a check. **Proposed target** means a number or release condition the team must approve under OD-01/OD-07. None of the targets below is a measured result.

| ID / quality                         | Requirement or target                                                                                                                                                                                                                                                                                     | How to check                                                                                                                                                                                                                |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFR-01 · Data integrity              | **PRD requirement:** repeated saves/retries create one meal, one shared observation per meal-target, and one connection per suggestion use. Failed edits preserve the last saved version.                                                                                                                 | Repeat submissions, interrupt saves, and retry after timeouts in check-in, review, Tracker, and History. Compare stored records and visible counts.                                                                         |
| NFR-02 · Evidence and AI limits      | **PRD requirement:** every displayed suggestion passes all applicable required checks in the test cases; withhold Unknown results. Child-specific claims use a relevant record or labeled profile preference. Unconfirmed values contribute no confirmed outcomes or pattern evidence.                    | Test allowed/blocked candidates, mixed ingredients, missing data, dismissed duplicates, old profile data, and contradictory records. This checks app behavior; it does not establish real-world allergy safety.             |
| NFR-03 · Recovery                    | **PRD requirement:** manual logging works during AI failure. Restore every change already shown as saved locally. Failed sync keeps the draft and Retry.                                                                                                                                                  | Interrupt setup, check-in, review, and attempt entry at each save boundary; reopen and compare inputs.                                                                                                                      |
| NFR-04 · Responsiveness              | **Proposed target:** show tap feedback within 300 ms. At least 95% of non-AI list, detail, and save operations finish within 2 s.                                                                                                                                                                         | Measure at least 100 operations on the agreed Android device, stable Wi-Fi, 10 concurrent active users, and 1,000 meals per child. Report cold starts and photo/AI tasks separately. Exact device/profile: OD-07.           |
| NFR-05 · AI waiting                  | **Proposed target:** at least 95% of each request type finishes within 30 s: single-photo recognition, paired-photo comparison, per-target suggestion. **PRD requirement:** keep navigation available; image tasks offer cancel/manual entry, including while still waiting at 30 s.                      | Measure at least 30 requests per type under the agreed image/network conditions. Report latency and failures separately.                                                                                                    |
| NFR-06 · Model quality               | **Proposed target:** food-name precision and recall each ≥ 0.80 on ≥ 100 held-out meal images. Outcome macro-F1 ≥ 0.80 on ≥ 120 held-out food-item cases across Eaten, Untouched, and Unclear. Tasted stays manual.                                                                                       | Use caregiver-observed outcome labels and varied dishes, forms, and lighting; report per-class results and sample counts. These metrics refine the proposal's 80% ambition; approve the dataset and thresholds under OD-07. |
| NFR-07 · Usability and accessibility | **Proposed target:** at least 4 of 5 caregiver testers complete a three-food manual check-in and review, including one ingredient correction, independently within 3 minutes; exclude child-observation time. **PRD requirement:** buttons accompany swipes; text identifies statuses and missing inputs. | Observe completion, time, errors, and label comprehension. Check that color alone is never needed to identify a state or required field.                                                                                    |
| NFR-08 · Security and privacy        | **Proposed release baseline:** cross-account requests expose zero other-caregiver records/photos; passwords are not stored or logged as readable text; personal data uses encrypted transport. **PRD requirement:** photo analysis requires applicable consent and an explicit request.                   | Test account isolation, storage/logs, transport, and requests before consent. Encryption at rest, provider access, retention, deletion, and backup policy remain OD-01.                                                     |
| NFR-09 · Summary correctness         | **PRD requirement:** totals match the confirmed test records exactly, including food/ingredient separation, unique attempts, action dates, and local weeks. Edits, deletion, and backdating refresh every affected period.                                                                                | Compare expected and displayed counts before/after date-boundary edits, duplicate links, all-Unclear reviews, and eligibility loss (US-20–24).                                                                              |
| NFR-10 · Clear labels                | **PRD requirement:** use the defined outcome labels. Label goals, observations, comfortable steps, bookmarks, trials, and helpfulness separately. Tutorial examples create zero real records.                                                                                                             | Inspect core screens and test the tutorial, missing-input, and no-history states.                                                                                                                                           |

## 7. User Interface Requirements

### 7.1 Wireframe and Design References

The existing wireframe groups the main flows into eight screen families. The ten UI requirements below separate their pages, popups, and save actions.

- Onboarding
  ![Frame 12.png](Requirements%20and%20Specifications%20Iteration%201/Frame_12.png)
- Meal Check-in / After-Meal Review
  ![Group 1.png](Requirements%20and%20Specifications%20Iteration%201/Group_1.png)
- Recommendations - Exposure Tracker - Meal History - Weekly Insight page
  ![image.png](Requirements%20and%20Specifications%20Iteration%201/image.png)

### 7.2 Screens and Main Actions

| Screen                                | Required content                                                                                                                                       | Actions / result                                                                                                                                                                                                         |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| UI-01 · Account and profile           | Account/consent, child nickname/age range, allergy/restriction answers, optional preferences/sensory answers/Safe Foods, progress, section Edit links. | Previous / Continue / Save & exit. Finish setup → optional tutorial → Home or empty Meal Check-in. Required consent blocks continuation; None choices are exclusive.                                                     |
| UI-02 · Home                          | Log this meal, Exposure Tracker, Meal History, Saved suggestions, Weekly insights, and Continue draft with draft context.                              | Continue draft restores its screen. Start a new meal keeps other drafts. Show an empty state without sample records.                                                                                                     |
| UI-03 · Meal details and before photo | Date/type, optional setting; camera/gallery/files; preview with Replace, Remove, and full view; separate Add food items page.                          | Photo → Use this photo → Analyze photo or manual entry → Review food items. Offer skip-photo and after-only routes. Reject future dates; explain unsupported file/size once OD-02 sets the limits.                       |
| UI-04 · Food review                   | Cards: name, ingredients, presentation/note, ≤ 2 traits, history, separate exposure status, Edit/Remove. Food popup with nested traits popup.          | Save traits → food popup; Save food → card. Confirm food items → optional goal → final Save check-in. Require nonblank names; show field source/confirmation and Undo for removal.                                       |
| UI-05 · After photo                   | Optional after photo, labeled before/after comparison, analysis progress/recovery, photo-free and after-only routes.                                   | Compare with AI or enter manually → outcomes. After-only Identify visible foods → match/add/ignore → manual outcomes. Comparison requires both images.                                                                   |
| UI-06 · Review and follow-up          | Food outcomes with definitions; ingredient rows under each dish; separate optional reasons, exposure, and saved-suggestion-use screens.                | Continue/Skip stage answers. Edit info returns to the food group. Save review → confirmation → recommendations. Identify missing food outcomes and exposure conflicts; confirm ingredient outcomes explicitly.           |
| UI-07 · Suggestions                   | Target selection; one card at a time with position counter; change/explanation, optional focus selector; details with source/date/status and trials.   | Save / Not for us / Skip / Undo; Change foods/focus; View details; Record a try; Start learning this food. Missing restrictions → Complete food restrictions; insufficient evidence → explanation and Edit review.       |
| UI-08 · Exposure Tracker              | Active/Archived lists; distinct comfortable step, goal, dated attempts; setup and attempt sheets.                                                      | Save setup returns to origin. Record attempt; edit comfortable step or goal; Clear goal; Archive/Resume. Require food name and attempt answer. Uncertain forms open Check match; conflicting answers require correction. |
| UI-09 · Meal History                  | Date range, Meals/Patterns tabs, search, type/status filters, drafts, saved meal cards; meal detail with photos, foods, exposure, and suggestions.     | Resume; Add/Edit review; Edit served foods; Delete meal from overflow; open source records, Weekly insights, or Saved suggestions. Keep saved data while editing; Back restores list context.                            |
| UI-10 · Weekly Insights               | Child and week selector, status, coverage, food responses, reasons, exposure, suggestion activity, and one eligible menu.                              | Previous/next week; This week; View meals / Complete reviews; source links; View menu / Save / Not for us / Record a try. Disable future weeks; retry summary/menu independently.                                        |

### 7.3 Core Meal Flows

**Check-in:** all routes edit the same draft. Confirm food items and goal selection precede the final save.

```mermaid
flowchart TD
    M["Meal details"] --> P{"Use a photo?"}
    P -->|Yes| A["Preview and Analyze photo"]
    P -->|No| F["Review food items"]
    A -->|Results| F
    A -->|Failure or cancel| X["Retry or manual entry"]
    X -->|Retry| A
    X -->|Manual| F
    F -->|Confirm food items| G["Choose or skip one goal"]
    G --> S["Save check-in"]
    S -->|Success| W["Awaiting after-meal review"]
    S -->|Failure| R["Draft retained with Retry"]
    R --> S
```

**After-meal review:** optional follow-up pages stage inputs. Only Save review saves the completed review and trial links.

```mermaid
flowchart TD
    W["Saved check-in"] --> R["Optional photo \n and food outcomes"]
    A["After-only entry"] --> F["Confirm all served foods"]
    F --> R
    R --> O["Optional reasons, exposure,\n suggestion use"]
    O --> S["Save review"]
    S -->|Missing or \n conflicting answer| R
    S -->|Save failure| E["Draft retained with Retry"]
    E --> S
    S -->|Success| D["Reviewed meal"]
    D --> N["Recommendations"]
    N -->|Generation failure| X["Review stays saved;\n Retry suggestions"]
```

### 7.4 Shared Screens and Return Paths

- **After-meal pages:** optional after-meal photo → AI-driven or manual comparison entry → food outcomes (`eaten`, `tasted`, `untouched` , `unclear`) → optional logging of reasons for each outcome → optional exposure goal progress check → check whether any saved suggestions were tried in the meal → Save review.
- **After-meal only:** reuse the draft, confirm all served foods, and enter outcomes manually. Save directly as Reviewed without creating a second meal.
- **Suggestion → Tracker:** Start learning this food → setup → Suggestion details. Record a try → Log an exposure attempt → setup if needed → attempt sheet. Cancel returns to the origin unchanged.
- **Review → attempt sheet:** Record what happened → shared sheet → Use in review stages the observation. Save review saves it; Tracker and meal views then edit the same record.
- **History/report → source:** open the relevant meal section or standalone attempt. Back restores filters/week and position. Use existing details for evidence access; the separate G.2 supporting-records sheet remains deferred.

### 7.5 Shared Interaction and Recovery Rules

| Situation                         | Required behavior                                                                                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Back / close / Cancel             | Return to the stated origin. Cancel restores the sheet's opening values. Navigation within the flow preserves the meal draft.                                |
| Optional input skipped            | Leave unanswered fields empty. Preserve previously entered optional data unless the caregiver explicitly clears it.                                          |
| Analysis pending                  | Show progress; keep cancellation/manual entry for image tasks. Prevent duplicate requests and ignore replaced or canceled results.                           |
| Restriction conflicts             | Allow accurate meal and observation recording. Pause the affected food/practice suggestion and name the restriction or missing data.                         |
| Load or save failure              | Retain available data, draft input, and navigation context; offer Retry. Show save success only after confirmation.                                          |
| Delete or destructive replacement | Explain the affected records before confirmation. Cancel preserves them; failed deletion keeps the existing record and Retry. Food removal also offers Undo. |
| Outdated suggestion               | Show Based on earlier information and Update suggestion. Recheck restrictions before new use.                                                                |
| Gesture or status                 | Provide buttons for swipes and text for source, confirmation, selection, and error states.                                                                   |
