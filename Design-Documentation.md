# Design Documentation

> **Status:** Draft based on the mobile client at commit [`df77d33`](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/df77d33). Update this page as the implementation changes. Items marked **Team input needed** require a team decision or implementation evidence.

## 1. Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial architecture, data model, and design-pattern template based on the current React Native prototype. |

<!-- Add one row for each major update; omit typo-only changes. -->

## 2. System Design

### 2.1 System Architecture

```mermaid
flowchart LR
  Caregiver[Caregiver] --> UI[Expo Router screens and Views]
  UI --> Hook[Feature hooks and providers]
  Hook --> Rules[Pure feature and shared rules]
  Hook --> Query[TanStack Query hooks]
  Query --> Store[AsyncStorage records and drafts]
  Hook --> Picker[Expo image and document pickers]
  Picker --> Files[Device photo files]
  Query --> Prototype[Prototype photo-recognition and comparison adapters]
```

The current implementation is an Expo/React Native client. Expo Router connects routes to feature screens. Feature hooks manage workflow and drafts; Views render UI through props. TanStack Query wraps local storage reads and mutations. AsyncStorage persists the profile, drafts, meals, after-meal reviews, home summaries, and saved suggestions. On native platforms, selected photos are copied into the app's document directory and records store their URIs.

The recognition and comparison adapters currently return fixed prototype suggestions after a delay. They do **not** analyze image pixels. No server, database, or deployed AI model is connected in this client snapshot.

**Main data flow:** profile setup → meal draft and before photo → editable food list → saved meal → after photo and confirmed outcomes → rule-based next-step candidate → saved suggestion. The caregiver can choose manual entry and correct suggestions.

**Main libraries:** Expo SDK 57, React Native 0.86, Expo Router, TanStack Query, AsyncStorage, Expo Image Picker, Expo Document Picker, Expo File System. See [`client/package.json`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/package.json) for the full dependency list and versions.

**Current implementation decisions (rationale to confirm with the team):**

| Decision visible in code | Current effect | Team input needed |
| --- | --- | --- |
| Feature folders plus Screen / Hook / View separation | Keeps workflow state and data access outside reusable UI components. | Why this structure was chosen over alternatives. |
| AsyncStorage as the current record store | The prototype runs without a backend connection. | Intended backend migration, synchronization, and data ownership. |
| Query hooks around storage functions | Centralizes loading, mutation, and cache invalidation. | Whether this abstraction will remain when server APIs arrive. |
| Per-record promise queues for writes | Serializes overlapping saves for the same child or draft. | Expected concurrency and conflict policy across devices. |

### 2.2 Design Details

#### Key modules and interfaces

| Module | Responsibility |
| --- | --- |
| `src/app` | Routes and navigation via Expo Router. |
| `src/features/*` | Onboarding, meal check-in, after-meal review, home, and personalized-recommendation workflows. |
| `src/data/device` | Camera, gallery, document picker, and local photo copies. |
| `src/data/api` | Current prototype recognition and photo-comparison adapters. |
| `src/data/storage` | AsyncStorage keys, validation, and serialization. |
| `src/data/queries` | TanStack Query keys, reads, mutations, and cache invalidation. |
| `src/rules` and feature `rules.ts` | Pure validation, transformation, and recommendation rules. |
| `src/types` | Shared TypeScript data models. |

#### Local data model

```mermaid
classDiagram
  class ChildProfile {
    id
    childName
    caregiverName
    allergies[]
    restrictions[]
    safeFoods[]
    updatedAt
  }
  class Meal {
    id
    childId
    mealDate
    mealType
    setting
    photo
    foods[]
    exposureFoodId
  }
  class FoodItem {
    id
    name
    ingredients[]
    preparation
    traits
    source
  }
  class AfterMealReview {
    mealId
    childId
    afterPhoto
    outcomes[]
    difficulties
    goalFeedback
    savedAt
  }
  class SavedSuggestion {
    id
    childId
    recommendation
    ingredients[]
    safetyVerifiedForProfileAt
  }
  ChildProfile "1" --> "many" Meal : childId
  Meal "1" *-- "many" FoodItem : foods
  Meal "1" --> "0..1" AfterMealReview : mealId
  AfterMealReview "1" --> "many" SavedSuggestion : evidence
```

This is a logical model of local records, **not** a relational database schema. A `MealDraft` and `AfterMealReviewDraft` hold in-progress steps separately from saved results. `HomeRecords` keeps meal summaries, exposure summaries, and saved suggestions. See [`meal.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/types/meal.ts), [`afterMealReview.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/types/afterMealReview.ts), [`profile.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/types/profile.ts), and [`home.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/types/home.ts).

#### App-specific rules

- Meal recognition returns one sample food regardless of the photo. The caregiver can edit or enter foods manually. [`recognitionApi.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/data/api/recognitionApi.ts)
- Before/after comparison currently marks all food and ingredient suggestions `unclear`; the caregiver confirms outcomes. [`afterMealComparisonApi.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/data/api/afterMealComparisonApi.ts)
- The next-step recommendation rule accepts only matching profile/meal/review records with confirmed `tasted` or `untouched` outcomes and a known food form. It currently requires explicit `none` values for both allergies and restrictions; otherwise it returns a safety status without candidates. Saved suggestions are rechecked against current records. [`rules.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/features/personalized-recommendation/rules.ts), [`recommendationSafety.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/rules/recommendationSafety.ts)
- Promise queues serialize local writes for a child or review draft. Query mutations refresh affected cached records after saving. [`mealStorage.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/data/storage/mealStorage.ts), [`mealQueries.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/data/queries/mealQueries.ts)

**Team input needed:** Document the intended server API contracts, deployed model or algorithm details, backend/database schema, and the final error, synchronization, and privacy decisions when those are decided or implemented.

### 2.3 Design Patterns (Iteration 5)

> Expand this section for Iteration 5. The examples below identify two patterns visible in the current code. The team should confirm the motivation and alternatives before submission.

#### Pattern A: Container / Presentational separation

- **Location:** `src/features/meal-checkin/screens/MealCheckinScreen.tsx`, `MealCheckinView.tsx`, and `src/features/meal-checkin/hooks/useMealCheckin.ts`.
- **Situation and choice:** A multi-step flow has navigation, persistence, and photo requests alongside UI. The screen connects a workflow hook to a prop-driven View. **Team input needed:** explain why this was preferred to a single screen component or another state architecture.
- **Benefit:** Workflow changes can stay in the hook while the View focuses on rendering and user events.
- **Roles:** Screen = connector; hook = workflow/state owner; View = presentation.

```tsx
const model = useMealCheckin(childId, startAfterMealId);
// Later in the same screen:
<MealCheckinView
  draft={model.draft}
  language={language}
  saveStatus={model.saveStatus}
  // Other props omitted.
/>;
```

The snippet shows the current connection with unrelated props omitted.

#### Pattern B: Provider / Context for shared profile state

- **Location:** `src/providers/ProfileProvider.tsx` and `src/app/_layout.tsx`.
- **Situation and choice:** Multiple flows read the committed child profile and language. A root provider loads them once and exposes `commitProfile` and `changeLanguage`. **Team input needed:** explain why Context was chosen over prop drilling or a separate global-state library.
- **Benefit:** Screens access a consistent committed profile, and storage writes complete before state is updated.
- **Roles:** Provider = shared-state owner; Context = interface; `useProfile` = consumer access.

```tsx
const commitProfile = useCallback(async (value: ChildProfile) => {
  await saveProfile(value);
  setProfile(value);
}, []);
```

### 2.4 Open Design Questions

- What are the target backend architecture, deployment topology, API endpoints, authentication method, and database schema?
- Which vision model or service will replace the prototype adapters, and what inputs, outputs, confidence values, and failure behavior will it have?
- What evidence and safety policy should the recommendation engine use when allergies or restrictions exist?
- How will photos and records be backed up, deleted, secured, and synchronized across devices?
- Which planned features (for example, weekly insights and exposure tracking) are in the committed scope, and what is their design?
- What were the team's reasons for the major architecture and pattern choices above?

<!-- Keep testing plans and results in the separate Testing Documentation. Export the current Wiki page to PDF for each iteration submission. -->
