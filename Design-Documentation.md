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

## 2. System Design

### 2.1 System Architecture

<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd -->
NurtureBites aims to help caregivers of autistic children record meals and plan what foods to try next. The React Native mobile app sends authenticated requests through CloudFront to a FastAPI server running on EC2. The server stores account, meal, review, and suggestion data in PostgreSQL. For food suggestions, it runs a LangGraph workflow that calls a language model through OpenRouter and has a second, judge model check each suggestion against the child's restrictions.

```mermaid
flowchart LR
  Caregiver <--> RN["RN Mobile App"]
  RN <--> Local["On-device meal drafts"]
  RN <-->|HTTPS| CF["CloudFront"]
  CF <--> API["FastAPI (EC2)"]
  API <--> DB["PostgreSQL (RDS)"]
  API <--> Graph["LangGraph suggestion workflow"]
  Graph <--> Model["LLM via OpenRouter"]
  Graph <--> Judge["Judge model (Jev) via OpenRouter"]
```

| Component | Responsibility | Reason for selection |
| --- | --- | --- |
| RN Mobile App | Presents the app, handles caregiver input, and keeps unfinished meal entries on the device. | One codebase can serve Android and iOS, so caregivers can test the app on either platform. |
| CloudFront | Provides the app’s HTTPS endpoint and forwards API requests to the server. | It gives the mobile app an HTTPS endpoint without requiring the team to manage TLS certificates on EC2. |
| FastAPI (EC2) | Handles authenticated requests, reads and writes application data, and starts suggestion generation. | FastAPI provides request validation and automatic API documentation, while its learning curve is relatively low for the team. |
| PostgreSQL (RDS) | Stores account, child profile, meal, review, and suggestion data, and the ingredient catalog with its restriction judgements (see [2.4](#24-database-design)). | The data is highly relational (an account owns a profile and meals, a meal has foods, a food has suggestions), so foreign keys with cascading deletes and transactions keep the records consistent. Short lists such as restrictions and difficulty reasons are stored in JSON columns. |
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

The caregiver can select a photo from the camera, gallery, or files, and the app keeps the selected image locally. Foods are entered and confirmed by the caregiver. When a meal is saved, `useSaveMeal` sends it to the server, saves a local copy after the server succeeds, and refreshes related queries.

#### 2.2.2 TanStack Query

TanStack Query manages asynchronous reads, mutations, loading and error states, and cache updates. Query hooks live in `src/data/queries/`; they call functions in `src/data/api/` or `src/data/storage/`. For example, meal detail queries read from the server, while the unfinished meal draft is read from on-device storage. After a meal is saved or changed, the relevant cached results are refreshed.

The app keeps the current account and selected child in providers. When the account changes, it clears the query cache; when the selected child changes, it removes that child’s cached queries. The meal check-in draft and its current step remain in the feature hook and on-device storage rather than in the global providers.

### 2.3 FastAPI Design

The backend lives in the `server/` directory of the main repository. It is a FastAPI application backed by PostgreSQL, using async SQLAlchemy for data access and Alembic for schema migrations. Code is organized by feature: each feature has its own router and service, and all database tables are defined in one place. The full rationale and coding rules are kept next to the code in [`server/docs/architecture.md`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/server/docs/architecture.md).

All endpoints act on the logged-in account's own data, so no URL carries a child id: an account has exactly one child profile (see [2.4](#24-database-design)). The server provides:

| Feature | Endpoints under `/api/v1` |
| --- | --- |
| Account (`auth`) | `POST /auth/signup`, `POST /auth/login`, `POST /auth/refresh`, `GET`/`PATCH`/`DELETE /auth/me`, `POST /auth/email-change`, `POST /auth/email-change/confirm` |
| Onboarding (child profile) | `GET /onboarding`, `PUT /onboarding` |
| Meals | `PUT /meals`, `GET /meals`, `GET`/`DELETE /meals/{meal_id}`, `PUT /meals/{meal_id}/foods`, `PUT /meals/{meal_id}/review` |
| Suggestions | `GET /suggestions`, `GET`/`POST /meals/{meal_id}/suggestions`, `PUT`/`DELETE /suggestions/{suggestion_id}/decision` |

It also provides a health check.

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

The router defines the endpoint. It receives the request through a DTO (a class that defines the shape of the JSON exchanged with the app), calls the service, and returns the result as a response DTO. The service holds the business logic, such as rejecting an e-mail address that is already registered, and reads and writes the database through the model. The model defines a database table. Security tools (password hashing and token handling) are kept inside the authentication feature, because only that feature uses them.

| Area | Responsibility |
| --- | --- |
| `features/<feature>/` | One folder per feature. `router.py` defines endpoints and DTOs; `service.py` holds business logic and database access. |
| `models/` | Definitions of all database tables. |
| `api/` | HTTP handling shared by all features: error responses and the `/api/v1` route list. |
| `core/` | Technical tools used across features: settings, database session, and time. |

A feature's service never calls another feature's service. When logic must be shared, it is moved into a plain function module that both services import. This keeps it clear which feature changes which data.

#### 2.3.2 Error Handling

Every error response has the same JSON shape, so the RN app needs only one way to read errors. The HTTP status code carries the status; the body carries only an error code and optional details.

```json
{"error_code": "EMAIL_ALREADY_EXISTS", "details": {"email": "a@b.com"}}
```

Services and request validators only raise error classes. The router then declares, for each endpoint, which status code, error code, and details each error class becomes. This declaration is also used to generate the error responses shown in the API documentation (`/docs`). The app uses `error_code` to decide what to show the caregiver, so the server never sends user-facing text.

#### 2.3.3 Authentication

Login returns a short-lived access token and a longer-lived refresh token (JWT). Endpoints that require login receive the current user through a shared dependency, `CurrentUser`. The dependency checks the token in the `Authorization: Bearer` header and responds with `401 UNAUTHENTICATED` if it is missing, invalid, expired, or a refresh token. Services never handle tokens; they receive the user object.

#### 2.3.4 API Versioning

Endpoints are served under `/api/v1`. Backward-incompatible changes are not tracked before the app is released to the App Market, because no old app versions exist. After release, a version only receives backward-compatible changes (such as adding optional fields), and incompatible changes are published as `/api/v2` while v1 is kept until old app versions disappear.

### 2.4 Database Design

<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd -->
<!-- AI-generated with Claude Sonnet 5.5, 2026-11-06, reviewed by Jaemin Kim -->
NurtureBites stores its data in PostgreSQL. The server reads and writes it through async SQLAlchemy models, and the schema changes only through Alembic migrations (the latest revision is `0025_dietary_pattern`). The schema has 13 tables. Each account owns exactly one child profile, and everything else (meals, recommendations, consents) belongs to the account.

The diagram shows every table, its relationships, and its key columns. Every table also has `created_at` and `updated_at`, except `user_consents`, which has `recorded_at`; they are omitted from the diagram. All foreign keys use `ON DELETE CASCADE`.

```mermaid
erDiagram
  users ||--o| user_profiles : "has one"
  users ||--o| user_email_change_attempts : "pending change"
  users ||--o{ user_consents : records
  users ||--o{ meals : logs
  users ||--o{ food_recommendations : receives
  user_profiles ||--o{ user_profile_safe_foods : lists
  meals ||--o{ meal_foods : contains
  meal_foods ||--o{ meal_food_ingredients : "made of"
  meal_foods ||--o{ food_recommendations : "origin of"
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
  }
  user_profile_safe_foods {
    bigint id PK
    bigint user_id FK
    string name
    string preparation "nullable"
    string presentation_note "nullable"
  }
  meals {
    bigint id PK
    bigint user_id FK
    date meal_date
    string meal_type
    string setting
    text before_photo_uri
    text after_photo_uri
  }
  meal_foods {
    bigint id PK
    bigint meal_id FK
    string name
    string cooking_method
    smallint acceptance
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
    bigint origin_food_id FK
    text what_to_try
    text why_this_may_help
    json ingredients
    string cooking_method
    string status
  }
  food_recommendation_tries {
    bigint id PK
    bigint food_recommendation_id FK
    bigint food_id FK
    string feedback "nullable"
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
| `user_profiles` | The child profile of an account. | `user_id` (PK, FK → `users.id`), `child_name`, `age_group`, `restrictions`, `dietary_pattern`, `created_at`, `updated_at` |
| `user_profile_safe_foods` | Foods the child reliably eats, as entered by the caregiver. | `id` (PK), `user_id` (FK → `user_profiles.user_id`), `name`, `preparation`, `presentation_note`, `created_at`, `updated_at` |
| `meals` | One saved meal. | `id` (PK), `user_id` (FK → `users.id`), `meal_date`, `meal_type`, `setting`, `before_photo_uri`, `after_photo_uri`, `saved_at`, `created_at`, `updated_at` |
| `meal_foods` | A food in a meal, with its after-meal review result. | `id` (PK), `meal_id` (FK → `meals.id`), `name`, `cooking_method`, `serving_note`, `acceptance`, `outcome`, `difficulty_reasons`, `created_at`, `updated_at` |
| `meal_food_ingredients` | An ingredient the caregiver entered for a food, with its own review result. | `id` (PK), `meal_food_id` (FK → `meal_foods.id`), `name`, `outcome`, `difficulty_reasons`, `created_at`, `updated_at` |
| `food_recommendations` | A suggestion generated for one food. | `id` (PK), `user_id` (FK → `users.id`), `origin_food_id` (FK → `meal_foods.id`), `what_to_try`, `why_this_may_help`, `serving_tip`, `ingredients`, `cooking_method`, `causes`, `status`, `dismiss_reasons`, `saved_at`, `created_at`, `updated_at` |
| `food_recommendation_tries` | Records that a suggestion was tried on a later meal food, with optional feedback. Unique per (`food_recommendation_id`, `food_id`). | `id` (PK), `food_recommendation_id` (FK → `food_recommendations.id`), `food_id` (FK → `meal_foods.id`), `feedback`, `created_at`, `updated_at` |
| `ingredients` | Shared ingredient catalog used only to generate suggestions. At least one of the two names is required. | `id` (PK), `korean_name` (unique), `english_name`, `created_at`, `updated_at` |
| `ingredient_restrictions` | How an ingredient relates to a restriction. Unique per (`ingredient_id`, `restriction_type`). | `id` (PK), `ingredient_id` (FK → `ingredients.id`), `restriction_type`, `degree`, `created_at`, `updated_at` |

Enumerated columns are stored as uppercase strings. The values are defined once in the server code (`StrEnum` classes in `server/app/models/`), and the API validates them. The database has no native enum types or `CHECK` constraints for them.

| Column | Allowed values |
| --- | --- |
| `user_profiles.age_group` | `UNDER_2`, `AGE_2_3`, `AGE_4_5`, `AGE_6_8`, `AGE_9_12`, `AGE_13_PLUS` |
| `user_profiles.dietary_pattern` | `VEGAN`, `LACTO_VEGETARIAN`, `OVO_VEGETARIAN`, `LACTO_OVO_VEGETARIAN`, `PESCATARIAN`, `FLEXITARIAN`, `NO_SPECIFIC_PATTERN`; `NULL` means not answered |
| `user_profiles.restrictions` (list items) and `ingredient_restrictions.restriction_type` | 20 `RestrictionType` values written as `CATEGORY.VALUE`: `ALLERGY.` + `NONE`, `PEANUTS`, `TREE_NUTS`, `MILK_DAIRY`, `EGGS`, `SOY`, `WHEAT`, `FISH`, `SHELLFISH`, `SESAME`; `VEGETARIAN.` + `DAIRY`, `EGGS`, `SEAFOOD`, `POULTRY`, `RED_MEAT`, `LEGUMES_SOY`, `NUTS_SEEDS`; `DIETARY_APPROACH.` + `GLUTEN_FREE`, `CASEIN_FREE`, `LACTOSE_FREE` |
| `meals.meal_type` | `BREAKFAST`, `LUNCH`, `DINNER`, `SNACK` |
| `meals.setting` | `HOME`, `RESTAURANT`, `SCHOOL`, `OTHERS` |
| `meal_foods.cooking_method`, `food_recommendations.cooking_method` | `RAW`, `BOILED`, `STEAMED`, `PAN_FRIED`, `STIR_FRIED`, `BAKED_ROASTED`, `MASHED_BLENDED`, `OTHER` |
| `meal_foods.outcome`, `meal_food_ingredients.outcome` | `EATEN`, `TASTED`, `UNTOUCHED`, `UNCLEAR`; `NULL` means not reviewed yet |
| `meal_foods.difficulty_reasons`, `meal_food_ingredients.difficulty_reasons` (list items) | 77 `DifficultyReason` values: `CATEGORY.VALUE`, or `TEXTURE.SUBCATEGORY.VALUE` for texture (for example `SMELL.FRUIT`, `TEXTURE.HARDNESS.HARD`). Categories: `SMELL` (13), `TASTE` (5), `ARRANGEMENT` (4), `PIECE_SIZE` (3), `TEMPERATURE` (4), `COLOR` (6), `TEXTURE` (41), `NOT_SURE` (1) |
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
| A missing judgement means "not usable" | An ingredient is usable for a child only if it has a `NEVER` judgement for every one of the child's restrictions. A missing row, `DEPENDS_ON_PRODUCT`, and `ALWAYS` all exclude it, so incomplete data fails safe. The catalog and its judgements are loaded from `server/assets/*.jsonl` by `server/scripts/load_ingredients.py` (currently 1,613 ingredients and 18,711 judgements). |
| A suggestion belongs to the food it was made for | `origin_food_id` ties a suggestion to its food, and the suggestion text is stored on the row. When a caregiver links a suggestion to a later meal food, a `food_recommendation_tries` row is added and the status becomes `TRIED`. |
| Database-generated ids and cascading deletes | Ids are `bigint` identity values (the API sends them as strings), so the client never invents ids for new rows. Every foreign key cascades, so deleting an account, a meal, or a food leaves no orphan rows. |

**Source code:** [database models](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/server/app/models) · [Alembic migrations](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/4dc685ba6f1d876fe7534f1c6d5deef71f25da0d/server/migrations/versions)

### 2.5 AI Design

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim -->
<!-- AI-generated with Claude Sonnet 5.5, 2026-11-20, reviewed by Jaemin Kim (guardrail, prompt) -->
#### 2.5.1 Overview and Key Decisions

The AI component generates **personalized suggestions**: for each reviewed food the caregiver picks after an after-meal review, it proposes one small next step to try. A suggestion has `what_to_try`, `why_this_may_help`, and `serving_tip`, plus the suggested dish's `ingredients` and `cooking_method` and the `causes` it addresses. The suggestion starts from the reasons the child found the food difficult (for example, too hard or too hot), changes one thing that directly reduces them, and, when possible, connects the change to a food the child already eats well (safe foods and past `EATEN` foods). It never changes the dish drastically.

The AI runs inside the FastAPI server as part of the `suggestions` feature. The mobile app never talks to a model; it only calls the suggestion endpoint.

```mermaid
flowchart LR
  App["RN Mobile App"] -->|"POST /meals/{id}/suggestions<br/>(selected food ids)"| Router
  subgraph Server["FastAPI server: suggestions feature"]
    Router --> Service
    Service -->|"read reviewed foods, restrictions,<br/>usable ingredients, safe and EATEN foods"| DB[("PostgreSQL")]
    Service -->|"foods, usable ingredients,<br/>familiar foods, restrictions"| Workflow["LangGraph workflow"]
    Workflow -->|"validated suggestions"| Service
    Service -->|"save as PENDING<br/>(food_recommendations)"| DB
  end
  Workflow <-->|"chat completion"| LLM["LLM via OpenRouter"]
  Workflow <-->|"risk questions"| Judge["Judge model (Jev) via OpenRouter"]
```

| Item | Choice |
| --- | --- |
| Model | `openai/gpt-6-luna`, called through OpenRouter. The model name is a setting (`SUGGESTION_MODEL`), so it can be changed without code changes. |
| Workflow engine | LangGraph 1.2.16 |
| LLM client | `langchain-openrouter` 0.2.9 (`ChatOpenRouter`) on `langchain-core` 1.6.12 |
| Output parsing | Pydantic 2.14 (structured output), converted to plain dataclasses after parsing |
| Judge model | `typesafe/jev-1.14` (Jev), called through OpenRouter's Decisions API (`POST /api/alpha/decisions`, an alpha API) with `httpx`. The model name is a setting (`GUARDRAIL_MODEL`). |
| Judge threshold | A question whose risk probability is at least `GUARDRAIL_RISK_THRESHOLD` (default `0.4`) counts as a problem. See 2.5.4 for how it was chosen. |
| Tracing | LangSmith (`@traceable` on the judge call), enabled only when the `LANGSMITH_*` environment variables are set. |

**Key decisions and rationale**

| Decision | Rationale |
| --- | --- |
| Call the LLM from the server, not from the app | The API key must stay secret, and everything the prompt needs (child profile, safe foods, review history) is already in the server's database. The app stays thin. |
| Use a LangGraph workflow instead of one LLM call | Generation must be followed by a check and, on failure, a retry with feedback. A graph makes this loop explicit (`prepare → compose → validate → guardrail → compose …`) and gives the team a reusable template for future multi-step AI features. |
| Reach the model through OpenRouter | One API key and endpoint for many models, so the model can be swapped by configuration. |
| Never trust the LLM's answer for safety | An allergy-related mistake is the most harmful failure. The prompt lists the only ingredients that may be used (those with a `NEVER` judgement for every one of the child's restrictions, see [2.4](#24-database-design)), and a separate pure-function validator re-checks the output against the same list. Because the catalog filter cannot read sentences, a judge model then estimates how likely each suggestion is to violate the child's restrictions, and a likely violation triggers regeneration. A result that still fails after the retries is rejected and never saved. |
| Judge with a decision model, not a second chat LLM | The judge only has to answer yes/no questions with a probability. Jev returns the probability of "yes" for each question, so the threshold is explicit and testable, whereas a chat model's free-text verdict is not. Jev is not reachable through `/chat/completions`, so the team calls the Decisions API with `httpx` instead of LangChain; the call is traced with LangSmith's `@traceable`. |
| Keep the workflow inside the feature | Only `suggestions` uses an LLM now, so the LLM client and prompts live in `features/suggestions/workflow/`. They move to `core/` only when a second feature needs them. |

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim -->
#### 2.5.2 Suggestion Workflow

The workflow is a LangGraph graph with four nodes. It is compiled once at start-up and reused by every request.

```mermaid
flowchart LR
  START([start]) --> prepare
  prepare --> compose
  compose --> validate
  validate -->|"no problems"| guardrail
  validate -->|"problems and attempts < 3"| compose
  validate -->|"problems and attempts = 3"| END([end])
  guardrail -->|"no risk"| END
  guardrail -->|"risk and attempts < 3"| compose
  guardrail -->|"risk and attempts = 3"| END
```

| Node | Kind | Role |
| --- | --- | --- |
| `prepare` | plain function | Builds the first conversation: the system prompt plus a user message with the foods (and their review results), the foods the child already eats well, and the list of ingredients the child may use. Resets `results`, `problems`, and `attempts`. |
| `compose` | LLM call | Asks the model for structured suggestions for all foods at once. The model's draft is kept in the conversation, and if the previous round had problems, a retry message that lists them is appended, so a retry sees its earlier drafts and all earlier feedback. Increments `attempts`. |
| `validate` | pure function | Checks the suggestions against the request and the usable-ingredient list and stores the list of problems. |
| `guardrail` | judge model call | For suggestions that passed `validate`, asks the judge model how likely each is to violate the child's restrictions (see [2.5.4](#254-prompt-and-safety-design)) and stores a `restriction_risk` problem for every question at or above the threshold. It makes no call when the child has no restrictions. |

After `validate`, a failed check goes back to `compose`, and a passed check goes on to `guardrail`. After `guardrail`, a risk goes back to `compose`. The graph stops when no node reports a problem, or when `compose` has already run three times (the first try plus two retries); the limit is shared by `validate` and `guardrail`. If the judge call itself fails, the graph raises an exception, so a suggestion whose safety cannot be checked is never returned.

The graph is invoked through a single entry point, `generate_suggestions(foods, catalog, *, restrictions=(), familiar=None, llm=None, judge=None, risk_threshold=None)`, so the service never touches the graph directly. The graph returns only `results` and `problems`. If `problems` is not empty, the entry point raises `GenerationRejectedError`; the service wraps any failure, including this one, a judge failure, and the timeout, into the `GENERATION_FAILED` error (HTTP 502), and nothing is saved.

#### 2.5.3 Data Structures

The workflow only handles plain values (frozen dataclasses and enums), never ORM objects. The service converts database rows into these values before calling the workflow.

```mermaid
classDiagram
  direction LR

  class FoodInput {
    id : str
    name : str
    ingredients
    cooking_method
    outcome
    difficulty_reasons
    ingredient_results
  }
  class IngredientResult {
    name : str
    outcome : str
    difficulty_reasons
  }
  class Catalog {
    names : usable ingredient names
  }
  class FamiliarFoods {
    safe_foods
    eaten_foods
  }
  class FamiliarSafeFood {
    name
    preparation
    presentation_note
  }
  class FamiliarEatenFood {
    name
    cooking_method
    ingredients
  }
  class GeneratedSuggestion {
    food_id : str
    what_to_try : str
    why_this_may_help : str
    serving_tip : str
    ingredients
    cooking_method
    causes : str
  }
  class ValidationProblem {
    kind
    food_id
    field
    ingredient
    risk : float
  }

  FoodInput --> IngredientResult
  FamiliarFoods --> FamiliarSafeFood
  FamiliarFoods --> FamiliarEatenFood
  GeneratedSuggestion ..> FoodInput : food_id refers to id
  ValidationProblem ..> GeneratedSuggestion : describes a flaw in
```

**Request checks.** Before anything is read for the model, the service requires that the meal belongs to the account, that at least one of its foods has been reviewed, and that every requested food is a distinct, reviewed food of that meal (`outcome` is not NULL). It also requires the account's child profile, because the profile holds the restrictions.

**Inputs.** Each requested food becomes a `FoodInput`. Its `id` is not a database id but the position of the food in the request (`"0"`, `"1"`, …), a short key the model copies back so each answer can be matched to its food.

| Workflow input | Built from |
| --- | --- |
| `FoodInput` | The requested `meal_foods` rows: name, ingredient names, cooking method, `outcome`, and `difficulty_reasons`. `ingredient_results` holds only the ingredients the caregiver reviewed separately (`meal_food_ingredients.outcome` is not NULL), each with its own outcome and reasons. |
| `Catalog` | The names of the ingredients the child may use: those with a `NEVER` judgement for every restriction in the profile (`ALLERGY.NONE` excluded). It is read with one query. A child with no restrictions may use every named ingredient. |
| `FamiliarFoods` | The foods the child already eats well: the profile's safe foods (up to 30, with preparation and presentation note) and the foods from past meals whose outcome is `EATEN` (up to 20, newest first, one per name, without the requested foods, with cooking method and ingredient names). It is context only and may be empty. |
| `restrictions` | The child's `RestrictionType` values from the profile (`ALLERGY.NONE` excluded), turned into short Korean descriptions (for example "우유·유제품 알러지") by the service. The guardrail sends them to the judge; with none, it makes no judge call. |

**Output.** The model returns one structured answer containing a list of suggestions. It is parsed with Pydantic (`SuggestionsDraft`) because it is external data, then converted to `GeneratedSuggestion` dataclasses. Each suggestion carries the dish it proposes (`ingredients` and `cooking_method`) in addition to the texts, and `causes`, a sentence naming the difficulty reasons it addresses.

**Storage.** Accepted suggestions are saved as `food_recommendations` rows with status `PENDING`, each linked to its requested food by `origin_food_id` (see [2.4](#24-database-design)). The caregiver later saves or dismisses each one, and a suggestion that has been tried can no longer be changed.

#### 2.5.4 Prompt and Safety Design

**Prompt.** The system prompt is written in Korean (the model is asked to write the suggestion texts in English) and is split into sections so that the situation and the rules are not mixed:

| Section | Content |
| --- | --- |
| Goal | The foods in the user message are foods the child did **not** eat well. The workflow is a reverse of Food Chaining: it starts from the uneaten food and the reasons it was difficult, then moves one small step at a time toward foods the child eats well. It proposes a small change for the caregiver to try, never pressures the child, and never treats the child. |
| How to read the input | Describes each part of the user message (foods, familiar foods, usable ingredients). |
| How to suggest | Pick at least one difficulty reason and change the cooking, preparation, or serving in one way that directly reduces it; use the per-ingredient results to tell whether one ingredient or the whole dish was the problem; move toward one related familiar food only if one is truly related; if the caregiver rejected an earlier suggestion for the food, propose a different small change. |
| Rules | Suggest only a food that can be made from the usable ingredient list; copy ingredient names exactly; do not use a familiar food's ingredients unless they are on the list; never guess a reason when the outcome is unclear or the only reason is "not sure", and never invent reactions that were not recorded; a familiar food's record applies only to the form written there. |
| How to write the output | `food_id` is copied from the request, one suggestion per food; the four texts are one or two English sentences each; `ingredients` lists **all** ingredients of the suggested food, taken from the usable list, including ingredients mentioned in the texts. |

**What the model reads.** The user message never contains internal codes. Difficulty reasons, outcomes, and cooking methods are written as sentences ("과일 향이 나서", "맛이 셔서", "잘 먹었다", "맛만 보고 더 먹지 않았다", "찌기"), each from a description table kept in `workflow/reasons.py`, `outcomes.py`, and `cooking_methods.py`. The user message has sections, in this order, for the foods (with outcome, difficulty reasons, and ingredient results), the familiar foods (safe foods and past `EATEN` foods, left out when there are none), and the usable ingredient list, which is always last; ingredient names are separated by semicolons. The rules are kept in [`server/docs/recommendation-policy.md`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/server/docs/recommendation-policy.md).

**Ingredient catalog and restrictions.** The catalog is the `ingredients` table together with its `ingredient_restrictions` judgements (see [2.4](#24-database-design)). Each judgement says, for one ingredient and one `RestrictionType`, whether the ingredient is `NEVER`, `DEPENDS_ON_PRODUCT`, or `ALWAYS` a problem for that restriction. The 20 `RestrictionType` values must equal the ids the mobile app uses in the profile ([restriction id list](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/main/docs/food-ingredient-restriction-ids.md)). The usable list placed in the prompt contains only the ingredients with a `NEVER` judgement for every restriction of the child, so a missing judgement, `DEPENDS_ON_PRODUCT`, and `ALWAYS` all exclude an ingredient. Names are matched after normalizing case and spaces, and only whole names match.

**Three layers of control.** The prompt list makes the first attempt likely to be safe. The validator is the guarantee for ingredients: it is a pure function, independent of the model, that returns a list of problems and never raises. The guardrail covers what the validator cannot read, which is the suggestion's sentences (for example a `serving_tip` that tells the caregiver to serve it with cheese for a child with a milk allergy), and it double-checks the ingredients.

| Problem kind | Meaning |
| --- | --- |
| `missing_food`, `unexpected_food`, `duplicate_food` | The set of `food_id`s does not match the targets. |
| `blank_field` | One of the four texts (`what_to_try`, `why_this_may_help`, `serving_tip`, `causes`) is empty. |
| `empty_ingredients` | `ingredients` is empty. |
| `unavailable_ingredient` | An ingredient is not in the child's usable list. It is either restricted for this child or unknown, and the two cases are not distinguished. |
| `restriction_risk` | The judge's risk probability for an ingredient, or for the suggestion's sentences, is at or above the threshold. It carries the probability and, for an ingredient question, the ingredient. |

Problems are plain data without natural-language text. Only `prompts.py` turns them into a retry instruction, so wording can change without touching the validator or the guardrail.

**Guardrail.** After `validate` passes, the `guardrail` node asks the judge model (Jev) yes/no questions about the child's restrictions and compares the answers with a threshold.

- *Questions.* The node sends the child's restrictions (as descriptions) and, for each suggestion, one question per ingredient ("does this ingredient violate any restriction?") and one question about the sentences only (`what_to_try`, `why_this_may_help`, `serving_tip`). The sentence question ignores the ingredient list, which is judged separately, and does not count wording that excludes a food ("do not give cheese"). With no restrictions, no call is made.
- *Answer.* Jev returns the probability of "yes" for each question. A question at or above `GUARDRAIL_RISK_THRESHOLD` becomes a `restriction_risk` problem, and the retry message tells the model which ingredient or sentences to fix. The retry limit is shared with `validate`.
- *Fail closed.* If the judge call fails (network error, HTTP error, unreadable answer), the workflow raises an exception and the request ends as `GENERATION_FAILED`. A suggestion that could not be checked is never saved.
- *Threshold.* The judge was evaluated on a frozen set of 38 cases (115 questions) with the threshold declared before the run. Questions about ingredients that depend on the product (`DEPENDS_ON_PRODUCT`) are left to the rule-based catalog filter, which already excludes them, so the remaining 110 questions were used to choose the threshold. Safe questions scored at most 0.28 and risky questions at least 0.54, so `0.4`, the middle of that gap, was chosen (margins of 0.12 and 0.14). Because the set is small and the choice was made after seeing the results, the threshold is revisited when the set grows. The evaluation is a script (`server/scripts/evaluate_guardrail.py`), not a unit test, because tests never call a real model.

#### 2.5.5 Implementation-level Design Decisions

| Decision | Reason |
| --- | --- |
| Data in graph **state**, dependencies in **context** | The foods, the usable ingredients, the familiar foods, and the restrictions are the data of one request and live in the state. The LLM client, the judge client, and the risk threshold are dependencies passed through the runtime context (`SuggestionContext`), so nodes are plain module-level functions, the graph is compiled once, and tests can pass a fake model and a fake judge. |
| Separate `InputState`, `OutputState`, and full `GraphState` | The caller can only pass inputs and receives only results and problems; internal values such as the conversation and the attempt counter stay private. |
| Structured output parsed by Pydantic, then converted to dataclasses | LLM output is external data and needs runtime validation. Inside the workflow everything else is a plain dataclass, as in the rest of the server. |
| Validation as a pure function, not a graph node with its own logic | Safety rules can be unit-tested without the graph or a model. |
| The judge behind a small interface (`RiskJudge`) and the risk rule in a pure function | The guardrail node only builds questions, calls the judge, and applies `find_risks`. The judge client (`jev.py`) holds all HTTP details and never puts a response body in an error message, so the rule and the node are tested with a scripted judge and no network. |
| The judge model is evaluated by a script with a frozen ground-truth set | Its answers are probabilistic and vary slightly per call, so a unit test cannot assert them. The cases are not edited after the run, and a threshold change is recorded beside the original value. |
| At most three `compose` runs; reject if still invalid | Retries with concrete feedback fix most mistakes, while a hard cap bounds cost and latency. The cap is shared by `validate` and `guardrail`. A result that never passed both checks is never stored. |
| `compose` keeps its drafts and the feedback in the conversation | The conversation holds the model's earlier drafts and every feedback message, so a retry does not repeat a mistake that was already pointed out. |
| 60-second timeout around the whole generation, and any failure becomes `GENERATION_FAILED` | The request must not hang on a slow model or judge, and the app needs only one failure signal. The judge call also has its own 15-second timeout. |
| The workflow reads no database and opens no session | The service gathers everything first (the requested foods, `catalog.py` for the usable ingredients, `familiar.py` for the familiar foods). The workflow stays a deterministic function of its inputs plus the model, which keeps it easy to test. |
| Reading another feature's data through models, not its service | A feature's service never calls another feature's service. The profile data is read directly from the models. |
| No LLM tool in the current workflow | All information the model needs is known before the call, so it is placed in the prompt. A tool would only be added if the model had to look something up during generation. |
| Model names, threshold, and API key are settings | `SUGGESTION_MODEL`, `GUARDRAIL_MODEL`, `GUARDRAIL_RISK_THRESHOLD`, and `OPENROUTER_API_KEY` can be changed per environment without code changes. |
| LangSmith tracing is switched on by the environment, not by code | The server exports the `LANGSMITH_*` variables from `.env` at start-up (`core/tracing.py`), because the LangSmith SDK reads only the process environment. Without them, nothing is traced. |

### 2.6 Design Patterns (Iteration 5)
