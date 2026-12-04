<!-- AI-generated with OpenAI Codex, 2026-12-04, human review pending -->
<!-- Changed: Sync the Wiki design with current client, API, DB, and AI workflow -->
# NurtureBites Design Documentation

## 1. Document Revision History

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim (row 0.2 only) -->
<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd (row 0.4 only) -->
<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd (row 0.5 only) -->
<!-- AI-generated with Claude Sonnet 5.5, 2026-11-06, reviewed by Jaemin Kim (row 0.6 only) -->
<!-- AI-generated with Claude Sonnet 5.5, 2026-11-20, reviewed by Jaemin Kim (row 0.7 only) -->
| Version | Date | Key changes |
| --- | --- | --- |
| 0.0 | 2026-10-09 | Initial draft |
| 0.1 | 2026-10-17 | Server info added |
| 0.2 | 2026-10-23 | AI Design added (suggestion workflow) |
| 0.3 | 2026-10-23 | Updated system architecture diagram, component choices, and implementation status |
| 0.4 | 2026-10-23 | Updated RN mobile app architecture and TanStack Query design |
| 0.5 | 2026-10-23 | Added database tables, exact column names, and key relationships |
| 0.6 | 2026-11-06 | Redesigned database schema: rewrote 2.4 (ER diagram, columns, enumerated values, design decisions) and updated the parts of 2.1 (PostgreSQL), 2.3 (API summary by feature), and 2.5 (inputs, usable-ingredient catalog from the database, `food_recommendations` storage) that depend on it |
| 0.7 | 2026-11-20 | Added the guardrail node to the suggestion workflow (a judge model estimates the risk that a suggestion violates the child's restrictions) and updated 2.1 and 2.5 (overview, workflow, data structures, prompt and safety design, implementation decisions) accordingly |
| 0.8 | 2026-12-04 | Aligned the mobile, API, database, and suggestion design with `main` (`ccd6cc9`). |

## 2. System Design

### 2.1 System Architecture

<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd -->
NurtureBites aims to help caregivers of autistic children record meals and plan what foods to try next. The React Native mobile app sends authenticated requests through CloudFront to a FastAPI server running on EC2. The server stores account, meal, review, and suggestion data in PostgreSQL. For food suggestions, it runs a LangGraph workflow that calls a language model through OpenRouter and, when the child has recorded restrictions, asks a separate judge model to estimate violation risk.

![NurtureBites system architecture: caregiver device, AWS backend, and external AI](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/nurturebites-system-architecture.png)

| Component | Responsibility | Reason for selection |
| --- | --- | --- |
| RN Mobile App | Presents the app, handles caregiver input, and stores unfinished meal entries and an account-scoped profile snapshot on the device. | One codebase can serve Android and iOS, so caregivers can test the app on either platform. |
| CloudFront | Provides the app’s HTTPS endpoint and forwards API requests to the server. | It gives the mobile app an HTTPS endpoint without requiring the team to manage TLS certificates on EC2. |
| FastAPI (EC2) | Handles authenticated requests, reads and writes application data, and starts suggestion generation. | FastAPI provides request validation and automatic API documentation, while its learning curve is relatively low for the team. |
| PostgreSQL (RDS) | Stores account, child profile, meal, review, and suggestion data, and the ingredient catalog with its restriction judgements (see [2.4](#24-database-design)). | The data is highly relational (an account owns a profile and meals, a meal has foods, a recommendation can be linked to a food when tried), so foreign keys with cascading deletes and transactions keep the records consistent. Short lists such as restrictions and difficulty reasons are stored in JSON columns. |
| LangGraph workflow, LLM, and judge model via OpenRouter | Generates food suggestions and checks the results (rule-based validation, then a judge model's risk estimate) before saving them. | LangGraph makes the generation, validation, guardrail, and retry steps explicit. OpenRouter allows the team to change the models through configuration. |

### 2.2 RN Mobile App Design

<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd -->
The React Native app uses Expo Router for navigation. Route files in `src/app/` open feature screens; the screens connect workflow hooks to views and handle navigation. Feature hooks manage user input and actions, while `src/data/` contains server requests, device access, local storage, and TanStack Query hooks.

#### 2.2.1 Layered Architecture

The diagram uses meal check-in as an example. Each box represents a module or responsibility, not a TypeScript class.

```mermaid
flowchart TB
  Route["MealCheckinEntry<br/>src/app/meal-checkin.tsx"] --> Screen["MealCheckinScreen"]
  Screen --> View["MealCheckinView<br/>and step views"]
  Screen --> Hook["useMealCheckin"]
  Hook --> Rules["Meal check-in rules"]
  Hook --> Draft["mealStorage<br/>on-device draft"]
  Hook --> Picker["mealPhotoPicker<br/>camera, gallery, files"]
  Hook --> Query["useSaveMeal<br/>TanStack Query"]
  Query --> API["mealWriteApi"]
  API --> Client["apiClient"]
  Client --> Server["FastAPI server"]
  Query --> Draft
```

The route checks the selected child’s profile and opens `MealCheckinScreen`. The screen connects `useMealCheckin` to the views and handles navigation. The hook manages the meal draft, step changes, food editing, and saving. Rules validate and convert the draft into a meal. The draft is saved on the device so an unfinished entry can be resumed.

The caregiver can select a photo from the camera, gallery, or files, and the app keeps the selected image locally. The caregiver confirms the foods. When a saved suggestion is linked during check-in, the app can prefill the food and its ingredients. `useSaveMeal` submits the meal to FastAPI and refreshes the relevant queries after the server responds. Saving the on-device copy is best effort: failure to write that copy does not undo a successful server save or ask the caregiver to submit it again.

#### 2.2.2 TanStack Query

TanStack Query manages asynchronous reads, mutations, loading and error states, and cache updates. Query hooks live in `src/data/queries/`; they call functions in `src/data/api/` or `src/data/storage/`. For example, meal detail queries read from the server, while the unfinished meal draft is read from on-device storage. After a meal is saved or changed, the relevant cached results are refreshed.

`AuthProvider` restores the session and `ProfileProvider` loads the account's single child profile. `QueryScopeBoundary` clears the query cache on account changes and removes queries scoped to the previous child when the child scope changes. Meal drafts and their current step are kept separately in the feature hook and on-device storage.

**Offline behavior.** If the server cannot be reached, an existing session can use its own cached profile. Caregivers can continue an on-device meal draft. A failed submission leaves the draft available for manual retry; the app does not queue writes for background synchronization. If the server returns an existing matching meal, the app shows that it was already saved. Sign-in, server-backed data not already available, and new AI suggestions require a connection.

### 2.3 FastAPI Design

The backend lives in the `server/` directory of the main repository. It is a FastAPI application backed by PostgreSQL, using async SQLAlchemy for data access and Alembic for schema migrations. Code is organized by feature: each feature has its own router and service, and all database tables are defined in one place. The full rationale and coding rules are kept next to the code in [`server/docs/architecture.md`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/server/docs/architecture.md).

Protected endpoints scope data to the logged-in account. No application URL carries a child id: an account has at most one child profile (see [2.4](#24-database-design)). The server provides:

| Feature | Endpoints under `/api/v1` |
| --- | --- |
| Account (`auth`) | `POST /auth/signup`, `POST /auth/login`, `POST /auth/refresh`, `GET`/`PATCH`/`DELETE /auth/me`, `POST /auth/email-change`, `POST /auth/email-change/confirm` |
| Onboarding (child profile) | `GET /onboarding`, `PUT /onboarding` |
| Meals | `PUT /meals`, `GET /meals`, `GET`/`DELETE /meals/{meal_id}`, `PUT /meals/{meal_id}/foods`, `PUT /meals/{meal_id}/review` |
| Suggestions | `GET /suggestions` (saved/tried list), `POST /suggestions` (one), `POST /suggestions/batch` (three), `PUT`/`DELETE /suggestions/{suggestion_id}/decision` (set/undo a decision), `DELETE /suggestions/{suggestion_id}/saved` (remove from the list) |

`PUT /meals` returns the saved meal and indicates whether the server found a matching meal. The unauthenticated `GET /health` endpoint is outside `/api/v1`.

#### 2.3.1 Layered Architecture

The following diagram uses sign-up as a representative example. Each box denotes a module or responsibility, rather than a Python class.

```mermaid
classDiagram
  direction TB

  class SignUpEndpoint {
    <<Router>>
  }
  class SignUpRequest {
    <<DTO>>
  }
  class UserResponse {
    <<DTO>>
  }
  class ErrorDeclaration {
    <<ErrorSpec>>
  }
  class AuthService {
    <<Service>>
  }
  class AuthSecurity {
    <<SecurityTools>>
  }
  class User {
    <<Model>>
  }
  class Database {
    <<PostgreSQL>>
  }

  SignUpEndpoint --> SignUpRequest
  SignUpEndpoint --> UserResponse
  SignUpEndpoint --> ErrorDeclaration
  SignUpEndpoint --> AuthService
  AuthService --> AuthSecurity
  AuthService --> User
  User --> Database
```

The router defines the endpoint. It receives the request through a DTO (a class that defines the shape of the JSON exchanged with the app), calls the service, and returns the result as a response DTO. The service holds the business logic, such as rejecting an e-mail address that is already registered, and reads or writes through SQLAlchemy. The request-scoped session commits on success and rolls back on exceptions. The model defines a database table. Security tools (password hashing and token handling) are kept inside the authentication feature, because only that feature uses them.

| Area | Responsibility |
| --- | --- |
| `features/<feature>/` | One folder per feature. `router.py` defines endpoints and error mappings; DTOs live there or in separate DTO modules. `service.py` holds business logic and uses models or query helpers. |
| `models/` | Definitions of all database tables. |
| `api/` | HTTP handling shared by all features: error responses and the `/api/v1` route list. |
| `core/` | Technical tools used across features: settings, database session, and time. |

A feature's service never calls another feature's service. When logic must be shared, it is moved into a plain function module that both services import. This keeps it clear which feature changes which data.

#### 2.3.2 Error Handling

Every error response has the same JSON shape, so the RN app needs only one way to read errors. The HTTP status code carries the status; the body carries an error code and a `details` object, which may be empty.

```json
{"error_code": "EMAIL_ALREADY_EXISTS", "details": {"email": "a@b.com"}}
```

Services and request validators only raise error classes. The router then declares, for each endpoint, which status code, error code, and details each error class becomes. This declaration is also used to generate the error responses shown in the API documentation (`/docs`). The app uses `error_code` to decide what to show the caregiver, so user-facing messages are chosen by the app.

#### 2.3.3 Authentication

Login returns a short-lived access token and a longer-lived refresh token (JWT). Endpoints that require login receive the current user through a shared dependency, `CurrentUser`. The dependency checks the token in the `Authorization: Bearer` header and responds with `401 UNAUTHENTICATED` if it is missing, invalid, expired, or a refresh token. Services never handle tokens; they receive the user object.

#### 2.3.4 API Versioning

Application endpoints are served under `/api/v1`. The team's versioning policy is to keep a released version backward compatible and use a new prefix (for example, `/api/v2`) for incompatible changes. This is a policy, not an implemented v2 API.

### 2.4 Database Design

<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd -->
<!-- AI-generated with Claude Sonnet 5.5, 2026-11-06, reviewed by Jaemin Kim -->
NurtureBites stores its data in PostgreSQL. The server reads and writes it through async SQLAlchemy models, and the schema changes only through Alembic migrations (the migration head at the reviewed revision is `0035_optional_origin_food`). The application schema has 14 tables (excluding Alembic's version table). Each account owns at most one child profile; meals, recommendations, and consent records are account-scoped. The ingredient catalog is shared.

The diagram shows every table, its relationships, and its key columns. Every table also has `created_at` and `updated_at`, except `user_consents`, which has `recorded_at`; they are omitted from the diagram. All foreign keys use `ON DELETE CASCADE`.

```mermaid
erDiagram
  users ||--o| user_profiles : "has one"
  users ||--o| user_email_change_attempts : "pending change"
  users ||--o{ user_consents : records
  users ||--o{ meals : logs
  users ||--o{ food_recommendations : receives
  user_profiles ||--o{ user_profile_refused_foods : lists
  meals ||--o{ meal_foods : contains
  meal_foods ||--o{ meal_food_ingredients : "made of"
  meal_foods |o--o{ food_recommendations : "optional legacy origin"
  meal_foods ||--o| food_recommendation_retries : "legacy retry"
  food_recommendations ||--o| food_recommendation_retries : "dismissed suggestion"
  food_recommendations |o--o| food_recommendation_retries : "replacement suggestion"
  food_recommendations ||--o{ food_recommendation_tries : "tried as"
  meal_foods ||--o{ food_recommendation_tries : "tried food"
  ingredients ||--o{ ingredient_restrictions : "judged by"

  users {
    bigint id PK
    string email UK
    string hashed_password
    string full_name
  }
  user_email_change_attempts {
    bigint user_id PK, FK
    string new_email
    string code_hash
    datetime expires_at
  }
  user_consents {
    bigint id PK
    bigint user_id FK
    string kind
    boolean granted
    string document_version
  }
  user_profiles {
    bigint user_id PK, FK
    string child_name
    string age_group
    json restrictions
    string dietary_pattern "nullable"
    json sensory_textures "nullable"
    string sensory_note "nullable"
  }
  user_profile_refused_foods {
    bigint id PK
    bigint user_id FK
    string client_id
    int position
    string name
    string cooking_method "nullable"
    json reasons
  }
  meals {
    bigint id PK
    bigint user_id FK
    date meal_date
    string meal_type
    string setting "nullable"
    text before_photo_uri "nullable"
    text after_photo_uri "nullable"
    datetime saved_at
  }
  meal_foods {
    bigint id PK
    bigint meal_id FK
    string name
    string cooking_method "nullable"
    text serving_note "nullable"
    smallint acceptance "nullable"
    string outcome "NULL = not reviewed"
    json difficulty_reasons
  }
  meal_food_ingredients {
    bigint id PK
    bigint meal_food_id FK
    string name
    string outcome "NULL = not reviewed"
    json difficulty_reasons
  }
  food_recommendations {
    bigint id PK
    bigint user_id FK
    bigint origin_food_id FK "nullable"
    text what_to_try
    text why_this_may_help
    text serving_tip "nullable"
    json ingredients
    string cooking_method
    text causes
    string status
    json dismiss_reasons
    datetime saved_at "nullable"
    datetime removed_from_saved_at "nullable"
  }
  food_recommendation_tries {
    bigint id PK
    bigint food_recommendation_id FK
    bigint food_id FK
    string feedback "nullable"
  }
  food_recommendation_retries {
    bigint food_id PK, FK
    bigint dismissed_id FK, UK
    bigint replacement_id FK, UK "nullable"
  }
  ingredient_catalog_state {
    int id PK
    string content_hash
  }
  ingredients {
    bigint id PK
    string korean_name UK
    string english_name
  }
  ingredient_restrictions {
    bigint id PK
    bigint ingredient_id FK
    string restriction_type
    string degree
  }
```

| Table | Purpose | Columns |
| --- | --- | --- |
| `users` | Caregiver accounts. | `id` (PK), `email` (unique), `hashed_password`, `full_name`, `created_at`, `updated_at` |
| `user_email_change_attempts` | The one pending e-mail change of an account. | `user_id` (PK, FK → `users.id`), `new_email`, `code_hash`, `expires_at`, `created_at`, `updated_at` |
| `user_consents` | Consent history; a new row is added when an answer or the consent text version changes. | `id` (PK), `user_id` (FK → `users.id`), `kind`, `granted`, `document_version`, `recorded_at` |
| `user_profiles` | The child profile of an account. | `user_id` (PK, FK → `users.id`), `child_name`, `age_group`, `restrictions`, `dietary_pattern`, `sensory_textures`, `sensory_note`, `created_at`, `updated_at` |
| `user_profile_refused_foods` | Caregiver-reported foods the child refuses, in display order. Unique per (`user_id`, `client_id`). | `id` (PK), `user_id` (FK → `user_profiles.user_id`), `client_id`, `position`, `name`, `cooking_method`, `reasons`, `created_at`, `updated_at` |
| `meals` | One saved meal. | `id` (PK), `user_id` (FK → `users.id`), `meal_date`, `meal_type`, `setting`, `before_photo_uri`, `after_photo_uri`, `saved_at`, `created_at`, `updated_at` |
| `meal_foods` | A food in a meal, with its after-meal review result. | `id` (PK), `meal_id` (FK → `meals.id`), `name`, `cooking_method`, `serving_note`, `acceptance`, `outcome`, `difficulty_reasons`, `created_at`, `updated_at` |
| `meal_food_ingredients` | An ingredient the caregiver entered for a food, with its own review result. | `id` (PK), `meal_food_id` (FK → `meal_foods.id`), `name`, `outcome`, `difficulty_reasons`, `created_at`, `updated_at` |
| `food_recommendations` | An account-level suggestion. A legacy food-specific suggestion may have an origin food. | `id` (PK), `user_id` (FK → `users.id`), `origin_food_id` (nullable FK → `meal_foods.id`), `what_to_try`, `why_this_may_help`, `serving_tip`, `ingredients`, `cooking_method`, `causes`, `status`, `dismiss_reasons`, `saved_at`, `removed_from_saved_at`, `created_at`, `updated_at` |
| `food_recommendation_tries` | Records that a suggestion was tried on a later meal food, with optional feedback. Unique per (`food_recommendation_id`, `food_id`). | `id` (PK), `food_recommendation_id` (FK → `food_recommendations.id`), `food_id` (FK → `meal_foods.id`), `feedback`, `created_at`, `updated_at` |
| `food_recommendation_retries` | Legacy links from a meal food and its dismissed suggestion to an optional replacement. The current generation endpoints do not use this table. | `food_id` (PK, FK → `meal_foods.id`), `dismissed_id` (unique FK → `food_recommendations.id`), `replacement_id` (nullable unique FK → `food_recommendations.id`), `created_at`, `updated_at` |
| `ingredient_catalog_state` | Tracks the loaded ingredient catalog by content hash. | `id` (integer PK), `content_hash`, `created_at`, `updated_at` |
| `ingredients` | Shared ingredient catalog used only to generate suggestions. At least one of the two names is required. | `id` (PK), `korean_name` (unique), `english_name`, `created_at`, `updated_at` |
| `ingredient_restrictions` | How an ingredient relates to a restriction. Unique per (`ingredient_id`, `restriction_type`). | `id` (PK), `ingredient_id` (FK → `ingredients.id`), `restriction_type`, `degree`, `created_at`, `updated_at` |

Enumerated columns are stored as uppercase strings. The values are defined once in the server code (`StrEnum` classes in `server/app/models/`), and the API validates them. The database has no native enum types or `CHECK` constraints for them.

| Column | Allowed values |
| --- | --- |
| `user_profiles.age_group` | `UNDER_2`, `AGE_2_3`, `AGE_4_5`, `AGE_6_8`, `AGE_9_12`, `AGE_13_PLUS` |
| `user_profiles.sensory_textures` | Optional texture choices validated against the texture reason taxonomy; `sensory_note` is optional free text. |
| `user_profiles.dietary_pattern` | `VEGAN`, `LACTO_VEGETARIAN`, `OVO_VEGETARIAN`, `LACTO_OVO_VEGETARIAN`, `PESCATARIAN`, `FLEXITARIAN`, `NO_SPECIFIC_PATTERN`; `NULL` means not answered |
| `user_profiles.restrictions` (list items) and `ingredient_restrictions.restriction_type` | 20 `RestrictionType` values written as `CATEGORY.VALUE`: `ALLERGY.` + `NONE`, `PEANUTS`, `TREE_NUTS`, `MILK_DAIRY`, `EGGS`, `SOY`, `WHEAT`, `FISH`, `SHELLFISH`, `SESAME`; `VEGETARIAN.` + `DAIRY`, `EGGS`, `SEAFOOD`, `POULTRY`, `RED_MEAT`, `LEGUMES_SOY`, `NUTS_SEEDS`; `DIETARY_APPROACH.` + `GLUTEN_FREE`, `CASEIN_FREE`, `LACTOSE_FREE` |
| `meals.meal_type` | `BREAKFAST`, `LUNCH`, `DINNER`, `SNACK` |
| `meals.setting` | `HOME`, `RESTAURANT`, `SCHOOL`, `OTHERS`; may be `NULL` |
| `meal_foods.cooking_method`, `food_recommendations.cooking_method` | `RAW`, `BOILED`, `STEAMED`, `PAN_FRIED`, `STIR_FRIED`, `BAKED`, `ROASTED`, `MASHED`, `BLENDED`, `OTHER`; `BAKED_ROASTED` and `MASHED_BLENDED` remain for legacy values |
| `meal_foods.outcome`, `meal_food_ingredients.outcome` | `EATEN`, `TASTED`, `UNTOUCHED`, `UNCLEAR`; `NULL` means not reviewed yet |
| `meal_foods.difficulty_reasons`, `meal_food_ingredients.difficulty_reasons`, `user_profile_refused_foods.reasons` (list items) | Validated `CUSTOM:` entries with category and note, or 77 predefined `DifficultyReason` values: `CATEGORY.VALUE`, or `TEXTURE.SUBCATEGORY.VALUE` for texture (for example `SMELL.FRUIT`, `TEXTURE.HARDNESS.HARD`). Categories: `SMELL` (13), `TASTE` (5), `ARRANGEMENT` (4), `PIECE_SIZE` (3), `TEMPERATURE` (4), `COLOR` (6), `TEXTURE` (41), `NOT_SURE` (1) |
| `ingredient_restrictions.degree` | `NEVER`, `DEPENDS_ON_PRODUCT`, `ALWAYS` |
| `food_recommendations.status` | `PENDING`, `SAVED`, `DISMISSED`, `TRIED` |
| `food_recommendations.dismiss_reasons` (list items) | `RESTRICTION`, `DISLIKE`, `NOT_FIT`, `TOO_MUCH_PREPARATION`, `INGREDIENT_HARD_TO_GET`, `ALREADY_TRIED` |
| `food_recommendation_tries.feedback` | `HELPFUL`, `NOT_HELPFUL`, `NOT_SURE`; `NULL` means no feedback |
| `user_consents.kind` | `ACCOUNT_PRIVACY`, `PHOTO_ANALYSIS`, `AI_TRAINING` |

**Key database design decisions**

| Decision | Rationale |
| --- | --- |
| One child profile per account, keyed by the account id | The current scope is one child per caregiver, so endpoints need no child id and every query is limited to the logged-in user. |
| All restrictions in one list on the profile | Allergies, vegetarian food groups, and dietary approaches are judged against ingredients in the same way, so one list of `RestrictionType` values serves the profile, the ingredient catalog, and the API. `ALLERGY.NONE` records an explicit "no allergies" answer. The dietary pattern is a separate column because it describes the family's eating style and does not filter ingredients. |
| Review results stored on the food or ingredient they describe | `outcome` and `difficulty_reasons` are columns of `meal_foods` and `meal_food_ingredients`, and a `NULL` outcome means "not reviewed". Reading a meal needs no extra join, saving a review is an update of existing rows, and an ingredient has a result only when the caregiver reviewed that ingredient. |
| Short lists stored as JSON columns | `restrictions`, `difficulty_reasons`, `ingredients`, and `dismiss_reasons` are small lists that are always read and written with their row and never filtered in SQL. A join table would add rows and joins without any benefit. |
| Caregiver-entered ingredients are separate from the catalog | `meal_food_ingredients.name` is free text with one row per food and does not reference `ingredients`. Caregivers are not limited to the catalog, and catalog updates never change saved meals. The catalog only tells the AI which ingredients it may use. |
| A missing judgement means "not usable" | An ingredient is usable for a child only if it has a `NEVER` judgement for every one of the child's restrictions. A missing row, `DEPENDS_ON_PRODUCT`, and `ALWAYS` all exclude it, so incomplete data fails safe. The [ingredient catalog CLI](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/server/docs/deploy.md) loads the catalog from `server/assets/` and tracks its content hash. |
| Suggestion generation and trying a suggestion are separate | New suggestions have no `origin_food_id`. Linking one to a meal food creates a `food_recommendation_tries` row and sets the status to `TRIED`. Removing it from the saved list sets `removed_from_saved_at` without deleting the suggestion or its try history. |
| Database-generated ids and cascading deletes | Public entity ids are server-generated `bigint` identity values and are sent to the app as strings. The app can use temporary draft ids without choosing database ids. Every foreign key cascades, so deleting an account, a meal, or a food leaves no orphan rows. |

**Source code:** [database models](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/server/app/models) · [Alembic migrations](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/server/migrations/versions)

### 2.5 AI Design

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim -->
<!-- AI-generated with Claude Sonnet 5.5, 2026-11-20, reviewed by Jaemin Kim (guardrail, prompt) -->
#### 2.5.1 Overview and Key Decisions

The app requests three distinct suggestions at once through `POST /api/v1/suggestions/batch`. The caregiver does not need to select a food from a meal review. The server uses the child’s age group, recent meal reviews, caregiver-reported refused foods, recent recommendation history, and the usable ingredient catalog. It uses those records to suggest foods and preparation methods that reduce traits associated with difficulty, without treating the caregiver's observations as diagnoses or permanent dislikes. With no meal or refusal history, it can still generate suggestions from the profile and catalog.

The recommendation workflow runs inside FastAPI; the app never calls the models directly. See [System Architecture](#21-system-architecture) for where the components run and [Suggestion Workflow](#252-suggestion-workflow) for how a batch is generated, checked, and saved or rejected.

| Item | Choice |
| --- | --- |
| Model | `openai/gpt-6-luna` by default, called through OpenRouter. The model name is a setting (`SUGGESTION_MODEL`), so it can be changed without code changes. |
| Workflow engine | LangGraph (see `server/uv.lock` for the resolved version) |
| LLM client | `ChatOpenRouter` from `langchain-openrouter` |
| Output parsing | Pydantic (structured output), converted to plain dataclasses after parsing |
| Judge model | `typesafe/jev-1.14` (Jev), called through OpenRouter's Decisions API (`POST /api/alpha/decisions`, an alpha API) with `httpx`. The model name is a setting (`GUARDRAIL_MODEL`). |
| Judge threshold | A question whose risk probability is at least `GUARDRAIL_RISK_THRESHOLD` (default `0.4`) counts as a problem. See 2.5.4 for how it was chosen. |
| Tracing | LangSmith (`@traceable` on the judge call), configured through the tracing environment (see 2.5.5). |

**Key decisions and rationale**

| Decision | Rationale |
| --- | --- |
| Call the LLM from the server, not from the app | The API key must stay secret, and everything the prompt needs (child profile, meal reviews, and recommendation history) is already in the server's database. The app stays thin. |
| Use a LangGraph workflow instead of one LLM call | Generation must be followed by a check and, on failure, a retry with feedback. A graph makes this loop explicit (`prepare → compose → validate → guardrail → compose …`) and gives the team a reusable template for future multi-step AI features. |
| Reach the model through OpenRouter | One API key and endpoint for many models, so the model can be swapped by configuration. |
| Never trust the LLM's answer for safety | An allergy-related mistake is the most harmful failure. The prompt lists the only ingredients that may be used (those with a `NEVER` judgement for every one of the child's restrictions, see [2.4](#24-database-design)), and a separate pure-function validator re-checks the output against the same list. Because the catalog filter cannot read sentences, a judge model then estimates how likely each suggestion is to violate the child's restrictions, and a likely violation triggers regeneration. A result that still fails after the retries is rejected and never saved. |
| Judge with a decision model, not a second chat LLM | The judge only has to answer yes/no questions with a probability. Jev returns the probability of "yes" for each question, so the threshold is explicit and testable, whereas a chat model's free-text verdict is not. Jev is not reachable through `/chat/completions`, so the team calls the Decisions API with `httpx` instead of LangChain; the call is traced with LangSmith's `@traceable`. |
| Keep the workflow inside the feature | Only `suggestions` uses an LLM now, so the LLM client and prompts live in `features/suggestions/workflow/`. They move to `core/` only when a second feature needs them. |

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim -->
#### 2.5.2 Suggestion Workflow

The service loads the inputs in [2.5.3](#253-data-structures) and calls `generate_suggestions` in `generator.py`. Before entering LangGraph, the generator extracts trait evidence from available review and refusal records and computes avoidance scores. The figure starts at the LangGraph stage, after that preprocessing.

![NurtureBites batch suggestion workflow: generate, validate, retry, and save or reject](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/nurturebites-suggestion-workflow.png)

| Node | Role |
| --- | --- |
| `prepare` | Builds the English recommendation prompt from the collected inputs and scores; initializes messages, results, problems, and attempts. |
| `compose` | Asks for the requested number of structured suggestions (three for the app's batch request, one for the single endpoint). It keeps earlier drafts and appends concrete feedback before a retry. |
| `validate` | Checks count, text fields, food-name duplicates or repeats from recent recommendations, and ingredient membership. |
| `guardrail` | Sends questions about ingredients and suggestion text to the judge if restrictions exist. A probability at or above the threshold adds a `restriction_risk` problem. |

Validation and guardrail share a limit of three `compose` calls (one initial attempt and two retries). The compiled graph returns `results` and `problems` to the generator. The generator returns only accepted results to the service, or raises `GenerationRejectedError` if problems remain. Generation exceptions, including failed model calls and the 60-second generation timeout, map to `502 GENERATION_FAILED`. The batch is persisted as one transaction only after the whole result passes; on success the endpoint returns `201`.

#### 2.5.3 Data Structures

Both generation endpoints require an authenticated account with a child profile. Neither requires a meal id or a reviewed target food. The service builds plain values from database rows; no ORM object enters the workflow.

```mermaid
classDiagram
  direction LR
  class InputState {
    count
    age_group
    difficult_foods
    familiar
    scores
    history
    catalog
    restrictions
  }
  class DifficultFood {
    name
    outcome
    ingredients
    cooking_method
    difficulty_reasons
    ingredient_results
  }
  class IngredientResult {
    name
    outcome
    difficulty_reasons
  }
  class FamiliarFoods {
    eaten_foods
    refused_foods
  }
  class FamiliarEatenFood {
    name
    cooking_method
    ingredients
  }
  class RefusedFood {
    name
    cooking_method
    reasons
  }
  class PastRecommendation {
    what_to_try
    status
    dismiss_reasons
  }
  class Catalog {
    names
  }
  class FeatureScore
  class OutputState {
    results
    problems
  }
  class GeneratedSuggestion {
    what_to_try
    why_this_may_help
    ingredients
    preparation_method
  }
  class ValidationProblem {
    kind
    position
    field
    ingredient
    risk
    count
  }

  InputState --> DifficultFood
  InputState --> FamiliarFoods
  InputState --> PastRecommendation
  InputState --> FeatureScore
  InputState --> Catalog
  DifficultFood --> IngredientResult
  FamiliarFoods --> FamiliarEatenFood
  FamiliarFoods --> RefusedFood
  OutputState --> GeneratedSuggestion
  OutputState --> ValidationProblem
  ValidationProblem ..> GeneratedSuggestion : position in draft
```

| Workflow input | Source and purpose |
| --- | --- |
| `count` and `age_group` | Endpoint determines the number of suggestions; the profile provides the age group. |
| `difficult_foods` | Up to 20 recent foods rated `TASTED` or `UNTOUCHED`, including separately reviewed ingredients, outcomes, and the caregiver's difficulty reasons. These are context, not one output target per food. |
| `familiar` | Up to 20 past foods rated `EATEN` and up to 30 refused foods from onboarding. The latter are observations about a specific food or preparation, not dietary restrictions. |
| `scores` | Trait scores computed from evidence extracted from recent reviewed meals and onboarding refusals. The prompt treats these as hypotheses. |
| `history` | Up to 30 recent recommendations with status and dismissal reasons. The validator checks new names against this window. |
| `catalog` and `restrictions` | Usable catalog names and short descriptions of the child's restrictions, excluding `ALLERGY.NONE`. The descriptions are used by the judge. |

**Output and storage.** Pydantic parses the model response into `SuggestionsDraft`, then converts it to `GeneratedSuggestion` values. These contain a food name, rationale, ingredients, and preparation instructions. There is no `food_id` in the model output; validation problems refer to draft positions or the batch as a whole. New recommendations are saved as `PENDING` with a null `origin_food_id`. The API's `preparation_method` maps to the database's `serving_tip`; `cooking_method` and `causes` are retained legacy columns populated with placeholders for new rows. Trying a suggestion links it to a meal food separately (see [2.4](#24-database-design)).

#### 2.5.4 Prompt and Safety Design

**Prompt.** The classification prompts, recommendation system prompt, and output schema descriptions are written in English. The recommendation prompt combines the child's age group, difficult foods, past eaten foods, caregiver-reported refused foods, avoidance scores, and recent recommendations. Empty context sections are omitted; usable ingredient names appear last. Codes such as cooking methods and difficulty reasons are rendered as descriptions in the recommendation prompt. Food and ingredient names remain as recorded or as listed in the catalog, rather than being translated by the model.

The model returns the requested number of distinct foods, prioritizing traits with positive avoidance scores while using previously eaten foods as context. It must not invent personalized evidence when the account has no relevant history. Each item has a name, a reason, a complete ingredient list using the catalog names, and preparation guidance. See the [recommendation policy](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/server/docs/recommendation-policy.md).

**Ingredient filtering.** The catalog uses English names when available, otherwise Korean names. When restrictions exist, a usable ingredient must have a `NEVER` judgement for every applicable restriction. Missing, `DEPENDS_ON_PRODUCT`, or `ALWAYS` judgements exclude it. The validator compares complete names after normalizing case and whitespace. This enforces membership in the catalog, not an independent guarantee of real-world safety.

| Problem kind | Meaning |
| --- | --- |
| `wrong_count` | The returned number of suggestions differs from the requested count. |
| `duplicate_food` / `repeated_food` | A normalized food name repeats in the batch or appears in the loaded recommendation history. |
| `blank_field` | `what_to_try`, `why_this_may_help`, or `preparation_method` is blank. |
| `empty_ingredients` | The list is empty or has blank entries. |
| `unavailable_ingredient` | An ingredient is not in the usable catalog. |
| `restriction_risk` | The judge rates an ingredient or the suggestion text at or above the configured risk threshold. |

**Guardrail.** With restrictions present, Jev receives one question per listed ingredient and one question about the proposal's wording (`what_to_try`, `why_this_may_help`, and `preparation_method`). The wording check ignores ingredients listed separately and language explicitly ruling out a food. Risk findings trigger a retry within the shared attempt limit. A failed judge call or a missing answer rejects generation rather than skipping the check. With no applicable restrictions, the graph skips the call.

**Threshold.** The default remains `0.4`. The team's frozen evaluation had 38 cases and 115 questions; after excluding five product-dependent questions already covered by catalog filtering, safe questions scored at most 0.28 and risky questions at least 0.54. This is a calibration result from a small evaluation set, not a general safety guarantee. The real-model evaluator is `server/scripts/evaluate_guardrail.py`, separate from unit tests.

#### 2.5.5 Implementation-level Design Decisions

| Decision | Reason |
| --- | --- |
| Data in graph **state**, dependencies in **context** | The requested count, age, food and recommendation context, scores, catalog, and restrictions live in state. The LLM client, the judge client, and the risk threshold are dependencies passed through the runtime context (`SuggestionContext`), so nodes are plain module-level functions, the graph is compiled once, and tests can pass a fake model and a fake judge. |
| Separate `InputState`, `OutputState`, and full `GraphState` | The caller can only pass inputs and receives only results and problems; internal values such as the conversation and the attempt counter stay private. |
| Structured output parsed by Pydantic, then converted to dataclasses | LLM output is external data and needs runtime validation. Inside the workflow everything else is a plain dataclass, as in the rest of the server. |
| Validation as a pure function, not a graph node with its own logic | Safety rules can be unit-tested without the graph or a model. |
| The judge behind a small interface (`RiskJudge`) and the risk rule in a pure function | The guardrail node only builds questions, calls the judge, and applies `find_risks`. The judge client (`jev.py`) holds all HTTP details and never puts a response body in an error message, so the rule and the node are tested with a scripted judge and no network. |
| The judge model is evaluated by a script with a frozen ground-truth set | Its answers are probabilistic and vary slightly per call, so a unit test cannot assert them. The cases are not edited after the run, and a threshold change is recorded beside the original value. |
| At most three `compose` runs; reject if still invalid | Retries with concrete feedback fix most mistakes, while a hard cap bounds cost and latency. The cap is shared by `validate` and `guardrail`. A result that never passed both checks is never stored. |
| `compose` keeps its drafts and the feedback in the conversation | The conversation holds the model's earlier drafts and every feedback message, so a retry can address errors that were already pointed out. |
| 60-second timeout around trait analysis and graph execution; generation exceptions become `GENERATION_FAILED` | The request must not hang on a slow model or judge, and the app needs only one failure signal. The judge call also has its own 15-second timeout. |
| The workflow reads no database and opens no session | The service gathers profile, meal, catalog, and recommendation data before invoking the generator. Graph tests can supply input values and fake models without a database or network. |
| Reading another feature's data through models, not its service | A feature's service never calls another feature's service. The profile data is read directly from the models. |
| No LLM tool in the current workflow | All information the model needs is known before the call, so it is placed in the prompt. A tool would only be added if the model had to look something up during generation. |
| Model names, threshold, and API key are settings | `SUGGESTION_MODEL`, `GUARDRAIL_MODEL`, `GUARDRAIL_RISK_THRESHOLD`, and `OPENROUTER_API_KEY` can be changed per environment without code changes. |
| LangSmith tracing is switched on by the environment, not by code | At startup `core/tracing.py` exports tracing settings (`LANGSMITH_*` and `LANGCHAIN_*`) from `.env` without overwriting existing environment values. |

### 2.6 Design Patterns (Iteration 5)

| Pattern | Where it is used | Why |
| --- | --- | --- |
| Adapter | Client DTO functions translate wire-format meal and suggestion responses into app types. Server DTOs and serializers keep HTTP responses separate from SQLAlchemy rows. | A change to a wire field does not require screens to handle both representations. |
| Dependency injection | FastAPI supplies the current account and request-scoped session. LangGraph supplies the generation and judge clients through `SuggestionContext`. | Business logic does not have to construct infrastructure; tests can supply controlled dependencies. |
| State machine | LangGraph routes preparation, composition, validation, and judging, with explicit transitions for retries and rejection. | The success condition and shared retry limit are explicit. |
