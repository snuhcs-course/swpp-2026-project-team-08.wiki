# NurtureBites Design Documentation

## 1. Document Revision History

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim (row 0.2 only) -->
<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd (row 0.4 only) -->
<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd (row 0.5 only) -->
| Version | Date | Key changes |
| --- | --- | --- |
| 0.0 | 2026-10-09 | Initial draft |
| 0.1 | 2026-10-17 | Server info added |
| 0.2 | 2026-10-23 | AI Design added (suggestion workflow) |
| 0.3 | 2026-10-23 | Updated system architecture diagram, component choices, and implementation status |
| 0.4 | 2026-10-23 | Updated RN mobile app architecture and TanStack Query design |
| 0.5 | 2026-10-23 | Added database tables, exact column names, and key relationships |

## 2. System Design

### 2.1 System Architecture

<!-- AI-generated with GPT-6, 2026-10-23, reviewed by qdrptd -->
NurtureBites aims to help caregivers of autistic children record meals and plan what foods to try next. The React Native mobile app sends authenticated requests through CloudFront to a FastAPI server running on EC2. The server stores account, meal, review, and suggestion data in PostgreSQL. For food suggestions, it runs a LangGraph workflow that calls a language model through OpenRouter.

```mermaid
flowchart LR
  Caregiver <--> RN["RN Mobile App"]
  RN <--> Local["On-device meal drafts"]
  RN <-->|HTTPS| CF["CloudFront"]
  CF <--> API["FastAPI (EC2)"]
  API <--> DB["PostgreSQL (RDS)"]
  API <--> Graph["LangGraph suggestion workflow"]
  Graph <--> Model["LLM via OpenRouter"]
```

| Component | Responsibility | Reason for selection |
| --- | --- | --- |
| RN Mobile App | Presents the app, handles caregiver input, and keeps unfinished meal entries on the device. | One codebase can serve Android and iOS, so caregivers can test the app on either platform. |
| CloudFront | Provides the app’s HTTPS endpoint and forwards API requests to the server. | It gives the mobile app an HTTPS endpoint without requiring the team to manage TLS certificates on EC2. |
| FastAPI (EC2) | Handles authenticated requests, reads and writes application data, and starts suggestion generation. | FastAPI provides request validation and automatic API documentation, while its learning curve is relatively low for the team. |
| PostgreSQL (RDS) | Stores account, meal, review, and suggestion data. | PostgreSQL provides related account, meal, review, and suggestion records consistent with foreign keys and transactions, while using JSONB for structured food snapshots and review results. |
| LangGraph workflow and LLM via OpenRouter | Generates food suggestions and checks the results before saving them. | LangGraph makes the generation, validation, and retry steps explicit. OpenRouter allows the team to change the model through configuration. |

**Not Implemented Yet:** Uploading photo, sending emails. Suggestion generation uses a mock restriction profile, so it should not yet be described as fully personalized to each child’s saved restrictions.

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

So far the server provides sign-up, login, and a "current user" endpoint (`/api/v1/auth/*`); meal logs (`/api/v1/children/{child_id}/meals`: save, list, monthly counts, detail, after-meal review, linked suggestions, delete); and a health check. Recommendation features will follow the same structure.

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
NurtureBites uses PostgreSQL for accounts, child profiles, saved meals, after-meal reviews, and suggestions. The current schema has one child profile per account. The table below lists all columns in the current database models.

| Table | Columns |
| --- | --- |
| `users` | `id` (PK), `email`, `hashed_password`, `full_name`, `pending_email`, `email_change_code_hash`, `email_change_expires_at`, `created_at`, `updated_at` |
| `user_profiles` | `user_id` (PK, FK → `users.id`), `child_name`, `age_group`, `allergy_status`, `restriction_status`, `smell_sensitivity`, `preferred_temperature`, `new_food_response`, `safe_food_status`, `created_at`, `updated_at` |
| `user_profile_choices` | `user_id` (PK, FK → `user_profiles.user_id`), `category` (PK), `position` (PK), `code`, `custom_name` |
| `safe_foods` | `id` (PK), `user_id` (FK → `user_profiles.user_id`), `position`, `name`, `preparation`, `presentation_note`, `created_at`, `updated_at` |
| `user_consents` | `id` (PK), `user_id` (FK → `users.id`), `kind`, `granted`, `document_version`, `recorded_at` |
| `meals` | `id` (PK), `user_id` (FK → `users.id`), `meal_date`, `meal_type`, `setting`, `before_photo_uri`, `after_photo_uri`, `saved_at`, `created_at`, `updated_at` |
| `meal_foods` | `meal_id` (PK, FK → `meals.id`), `id` (PK), `name`, `cooking_method`, `serving_note`, `acceptance`, `created_at`, `updated_at` |
| `ingredients` | `id` (PK), `name`, `created_at`, `updated_at` |
| `meal_food_ingredients` | `meal_id` (PK), `food_id` (PK), `ingredient_id` (PK, FK → `ingredients.id`) |
| `review_food_results` | `meal_id` (PK, FK → `meals.id`), `food_id` (PK), `food_snapshot`, `outcome`, `difficulties` |
| `review_ingredient_results` | `meal_id` (PK), `food_id` (PK), `ingredient_id` (PK), `outcome`, `difficulties` |
| `suggestions` | `id` (PK), `user_id` (FK → `users.id`), `meal_id`, `food_id`, `ingredient_id`, `food_snapshot`, `what_to_try`, `why_this_may_help`, `serving_tip`, `status`, `dismiss_reasons`, `saved_at`, `created_at` |
| `suggestion_meal_links` | `id` (PK), `meal_id`, `suggestion_id` (FK → `suggestions.id`), `food_id`, `ingredient_id` (FK → `ingredients.id`), `feedback`, `created_at`, `updated_at` |

`meal_foods` identifies a food by the pair (`meal_id`, `id`). `meal_food_ingredients` connects that food to the shared `ingredients` catalog through a composite foreign key. `review_ingredient_results` similarly belongs to a `review_food_results` row. A saved suggestion can be connected to a later meal food through `suggestion_meal_links`.

Review results and suggestions store `food_snapshot` as PostgreSQL JSONB, preserving the food details used at that point in time. The `difficulties` and `dismiss_reasons` columns also use JSONB. In `suggestions`, the original `meal_id`, `food_id`, and `ingredient_id` are stored identifiers rather than foreign keys to the original records. Database schema changes are tracked with Alembic migrations.

**Source code:** [database models](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/311740171b1e500f619dd319f2414e86a958e8c6/server/app/models) · [Alembic migrations](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/311740171b1e500f619dd319f2414e86a958e8c6/server/migrations/versions)

### 2.5 AI Design

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim -->
#### 2.5.1 Overview and Key Decisions

The AI component generates **personalized suggestions**: for each food (or ingredient inside a food) the caregiver picks after an after-meal review, it proposes one small next step to try. A suggestion has three parts: `what_to_try`, `why_this_may_help`, and `serving_tip`. The idea is to change a few features of the target (cooking method, texture, temperature, shape, side dishes) a little toward foods the child already eats well, never changing the dish drastically.

The AI runs inside the FastAPI server as part of the `suggestions` feature. The mobile app never talks to a model; it only calls the suggestion endpoint.

```mermaid
flowchart LR
  App["RN Mobile App"] -->|"POST /meals/{id}/suggestions<br/>(selected targets)"| Router
  subgraph Server["FastAPI server: suggestions feature"]
    Router --> Service
    Service -->|"read profile, safe foods,<br/>review history"| DB[("PostgreSQL")]
    Service -->|"foods, restrictions,<br/>child context"| Workflow["LangGraph workflow"]
    Workflow -->|"validated suggestions"| Service
    Service -->|"save as pending"| DB
  end
  Workflow <-->|"chat completion"| LLM["LLM via OpenRouter"]
```

| Item | Choice |
| --- | --- |
| Model | `openai/gpt-6-luna`, called through OpenRouter. The model name is a setting (`SUGGESTION_MODEL`), so it can be changed without code changes. |
| Workflow engine | LangGraph 1.2.16 |
| LLM client | `langchain-openrouter` 0.2.9 (`ChatOpenRouter`) on `langchain-core` 1.6.12 |
| Output parsing | Pydantic 2.14 (structured output), converted to plain dataclasses after parsing |

**Key decisions and rationale**

| Decision | Rationale |
| --- | --- |
| Call the LLM from the server, not from the app | The API key must stay secret, and everything the prompt needs (child profile, safe foods, review history) is already in the server's database. The app stays thin. |
| Use a LangGraph workflow instead of one LLM call | Generation must be followed by a check and, on failure, a retry with feedback. A graph makes this loop explicit (`prepare → compose → validate → compose …`) and gives the team a reusable template for future multi-step AI features. |
| Reach the model through OpenRouter | One API key and endpoint for many models, so the model can be swapped by configuration. |
| Never trust the LLM's answer for safety | An allergy-related mistake is the most harmful failure. The prompt lists the only ingredients that may be used, and a separate pure-function validator re-checks the output against the same catalog and the child's restrictions. A result that still fails after the retries is rejected and never saved. |
| Keep the workflow inside the feature | Only `suggestions` uses an LLM now, so the LLM client and prompts live in `features/suggestions/workflow/`. They move to `core/` only when a second feature needs them. |

<!-- AI-generated with Claude Sonnet 5.5, 2026-10-23, reviewed by Jaemin Kim -->
#### 2.5.2 Suggestion Workflow

The workflow is a LangGraph graph with three nodes. It is compiled once at start-up and reused by every request.

```mermaid
flowchart LR
  START([start]) --> prepare
  prepare --> compose
  compose --> validate
  validate -->|"no problems"| END([end])
  validate -->|"problems and attempts < 3"| compose
  validate -->|"problems and attempts = 3"| END
```

| Node | Kind | Role |
| --- | --- | --- |
| `prepare` | plain function | Builds the first conversation: the system prompt plus a user message with the targets, the child's information, and the list of ingredients the child may use. Resets `results`, `problems`, and `attempts`. |
| `compose` | LLM call | Asks the model for structured suggestions for all targets at once. If the previous round had problems, a retry message that lists them is appended to the conversation. Increments `attempts`. |
| `validate` | pure function | Checks the suggestions against the request and the child's restrictions and stores the list of problems. |

After `validate`, the graph stops if there are no problems or if `compose` has already run three times (the first try plus two retries). Otherwise it goes back to `compose`.

The graph is invoked through a single entry point, `generate_suggestions(foods, restrictions, child)`, so the service never touches the graph directly. The graph returns only `results` and `problems`. If `problems` is not empty, the entry point raises `GenerationRejectedError`, the service turns it into the `GENERATION_FAILED` error (HTTP 502), and nothing is saved.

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
    serving_note
    outcome
    difficulties
    parent_food
  }
  class Difficulty {
    category
    subcategory
    value
  }
  class ChildRestrictions {
    ids : set of RestrictionId
  }
  class ChildContext {
    age_group
    smell_sensitivity
    preferred_temperature
    new_food_response
    difficult_textures
    difficult_tastes
    presentation_preferences
    other_restrictions
    refused_foods
    refused_ingredients
  }
  class SafeFoodInfo {
    name
    preparation
    presentation_note
  }
  class GeneratedSuggestion {
    food_id : str
    what_to_try : str
    why_this_may_help : str
    serving_tip : str
    used_ingredients
  }
  class ValidationProblem {
    kind
    food_id
    field
    ingredient
    restrictions
  }

  FoodInput --> Difficulty
  ChildContext --> SafeFoodInfo
  GeneratedSuggestion ..> FoodInput : food_id refers to id
  ValidationProblem ..> GeneratedSuggestion : describes a flaw in
```

**Inputs.** Each target becomes a `FoodInput`. Its `id` is not a database id but the position of the target in the request (`"0"`, `"1"`, …), because the same food can be requested both as a whole and through one of its ingredients, so database ids are not unique among targets. For an ingredient target, `name` is the ingredient name and `parent_food` is the food it belonged to.

| Workflow input | Built from |
| --- | --- |
| `FoodInput` | The selected targets and the after-meal review: food snapshot (name, ingredients, cooking method, serving note), outcome, and recorded difficulties (e.g. texture – hard). |
| `ChildRestrictions` | The `allergy` and `restriction` choices of the child's profile whose code is a known restriction id. |
| `ChildContext` | The rest of the profile (age group, smell sensitivity, preferred temperature, response to new food, difficult textures and tastes, presentation preferences), the child's safe foods, allergies or restrictions that are not known ids (such as a name the caregiver typed), and the most recent foods and ingredients the child left `untouched` (up to 10 each). |

**Output.** The model returns one structured answer containing a list of suggestions. It is parsed with Pydantic (`SuggestionsDraft`) because it is external data, then converted to `GeneratedSuggestion` dataclasses. Besides the three texts that are stored, each suggestion lists `used_ingredients`, which exists only so the result can be validated. The API response shape (`SuggestionResponse`) is unchanged.

**Storage.** Accepted suggestions are saved in `user_suggestions` with status `pending`, together with the food snapshot of the selected food. The caregiver later saves or dismisses each one.

#### 2.5.4 Prompt and Safety Design

**Prompt.** The system prompt (written in Korean; the model is asked to write the suggestion texts in English) tells the model to:

- change a few features of the target slightly toward the child's safe foods rather than change much at once,
- use only ingredients from the given list and copy their names exactly into `used_ingredients`,
- respect the child's restrictions,
- use gentle wording that never pressures the child to eat,
- write exactly one suggestion per target and reuse the target's `id` as `food_id`.

The user message has sections for the targets (with their features), the child's safe foods, recently untouched foods and ingredients, the child's profile information, and the usable ingredient list.

**Ingredient catalog and restrictions.** Ingredients come from a catalog in which every ingredient has Korean and English names and the restriction ids it falls under (for example, milk falls under `milk`, `lactose-free`, and `casein-free`). Restriction ids are a 20-member enum (14 allergies and 6 dietary restrictions) that must equal the ids the mobile app uses in the profile. The usable list placed in the prompt is the catalog minus every ingredient that shares a restriction id with the child. Names are matched after normalizing case and spaces, and only whole names match. The catalog is currently a mock data file; replacing it only requires changing the function that loads it.

**Two layers of control.** The prompt list makes the first attempt likely to be safe. The validator is the actual guarantee: it is a pure function, independent of the model, that returns a list of problems and never raises.

| Problem kind | Meaning |
| --- | --- |
| `missing_food`, `unexpected_food`, `duplicate_food` | The set of `food_id`s does not match the targets. |
| `blank_field` | One of the three texts is empty. |
| `empty_ingredients` | `used_ingredients` is empty. |
| `unknown_ingredient` | An ingredient is not in the catalog. |
| `restricted_ingredient` | An ingredient falls under a restriction id the child has (the ids are reported). |

Problems are plain data without natural-language text. Only `prompts.py` turns them into a retry instruction, so wording can change without touching the validator.

Restrictions that have no known id are given to the model as text only; they are not checked in code.

#### 2.5.5 Implementation-level Design Decisions

| Decision | Reason |
| --- | --- |
| Data in graph **state**, dependencies in **context** | Targets, restrictions, and child information are the data of one request and live in the state. The LLM client is a dependency passed through the runtime context, so nodes are plain module-level functions, the graph is compiled once, and tests can pass a fake model. |
| Separate `InputState`, `OutputState`, and full `GraphState` | The caller can only pass inputs and receives only results and problems; internal values such as the conversation and the attempt counter stay private. |
| Structured output parsed by Pydantic, then converted to dataclasses | LLM output is external data and needs runtime validation. Inside the workflow everything else is a plain dataclass, as in the rest of the server. |
| Validation as a pure function, not a graph node with its own logic | Safety rules can be unit-tested without the graph or a model. |
| At most three `compose` runs; reject if still invalid | Retries with concrete feedback fix most mistakes, while a hard cap bounds cost and latency. A result that never passed validation is never stored. |
| 60-second timeout around the whole generation, and any failure becomes `GENERATION_FAILED` | The request must not hang on a slow model, and the app needs only one failure signal. |
| The workflow reads no database and opens no session | The service gathers everything first (`queries.py`, `inputs.py`). The workflow stays a deterministic function of its inputs plus the model, which keeps it easy to test. |
| Reading another feature's data through models, not its service | A feature's service never calls another feature's service. The profile data is read directly from the models. |
| No LLM tool in the current workflow | All information the model needs is known before the call, so it is placed in the prompt. A tool would only be added if the model had to look something up during generation. |
| Model name and API key are settings | `SUGGESTION_MODEL` and `OPENROUTER_API_KEY` can be changed per environment without code changes. |

### 2.6 Design Patterns (Iteration 5)
