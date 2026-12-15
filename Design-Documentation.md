# NurtureBites Design Documentation

## 1. Document Revision History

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
| 0.9 | 2026-12-04 | Added telemetry (Firebase Analytics, Crashlytics, BigQuery export) and LangSmith to 2.1; architecture decisions (2.1.1); external libraries (2.1.2); on-device data and telemetry (2.2.3–2.2.4); duplicate check-in detection (2.3.5); trait evidence and avoidance scores (2.5.3, later subsections renumbered); moved guardrail threshold results to the Testing Documentation; expanded the pattern list and detailed Strategy, State machine, and Adapter (2.6) |

## 2. System Design

### 2.1 System Architecture

NurtureBites aims to help caregivers of autistic children record meals and plan what foods to try next. The React Native mobile app sends authenticated requests through CloudFront to a FastAPI server running on EC2. The server stores account, meal, review, and suggestion data in PostgreSQL. For food suggestions, it runs a LangGraph workflow that calls a language model through OpenRouter and, when the child has recorded restrictions, asks a separate judge model to estimate violation risk. With the caregiver's required privacy consent, the app sends usage events to Firebase Analytics and crash reports to Firebase Crashlytics, and Analytics events are exported to BigQuery for analysis. When tracing is configured, the server sends traces of its model calls to LangSmith.

![NurtureBites system architecture: caregiver device, AWS backend, external services, and telemetry](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/nurturebites-system-architecture.png)

| Component | Responsibility | Reason for selection |
| --- | --- | --- |
| RN Mobile App | Presents the app, handles caregiver input, and keeps drafts, an account-scoped profile snapshot, login tokens, and meal photos on the device (see [2.2.3](#223-on-device-data)). | One codebase can serve Android and iOS, so caregivers can test the app on either platform. |
| CloudFront | Provides the app’s HTTPS endpoint and forwards API requests to the server. | It gives the mobile app an HTTPS endpoint without requiring the team to manage TLS certificates on EC2. |
| FastAPI (EC2) | Handles authenticated requests, reads and writes application data, and starts suggestion generation. | FastAPI provides request validation and automatic API documentation, while its learning curve is relatively low for the team. |
| PostgreSQL (RDS) | Stores account, child profile, meal, review, and suggestion data, and the ingredient catalog with its restriction judgements (see [2.4](#24-database-design)). | The data is highly relational (an account owns a profile and meals, a meal has foods, a recommendation can be linked to a food when tried), so foreign keys with cascading deletes and transactions keep the records consistent. Short lists such as restrictions and difficulty reasons are stored in JSON columns. |
| LangGraph workflow, LLM, and judge model via OpenRouter | Classifies caregiver notes and foods into traits, generates food suggestions, and checks the results (rule-based validation, then a judge model's risk estimate) before saving them. | LangGraph makes the generation, validation, guardrail, and retry steps explicit. OpenRouter allows the team to change the models through configuration. |
| Firebase Analytics and Crashlytics | Record usage events and crash reports from the app, only for a signed-in caregiver whose profile has the required privacy consent (see [2.2.4](#224-telemetry)). | One SDK family covers iOS and Android, and collection stays off until the app turns it on after consent. |
| BigQuery | Holds the exported Analytics events, from which the team computes its telemetry metrics ([Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document#alpha-telemetry-results)). | Firebase exports Analytics events to it without app code, and SQL over individual events gives the rates and drop-off steps the team tracks. |
| LangSmith | Records traces of the suggestion workflow's model calls and of the judge call when the `LANGSMITH_*` environment variables are set. | LangChain and LangGraph runs are traced without code changes, and `@traceable` adds the judge call, which does not go through LangChain. |

#### 2.1.1 Architecture Style and Decisions

NurtureBites uses a client–server architecture. The iOS and Android app is the client: it handles caregiver input, presentation, drafts, and meal photos. The FastAPI server owns accounts, meal records, the ingredient catalog, and suggestion generation, and it is the only component that reaches the database and the models. Suggestions need a secret model API key and the account's meal history, and records belong to the account rather than to one device, so this work runs on the server.

Both sides are layered:

- **App:** route file (`src/app/`) → Screen → View and feature hook → data layer (`src/data/`: TanStack Query hooks, API and DTO functions, storage, and device access). See [2.2.1](#221-layered-architecture).
- **Server:** router → service → SQLAlchemy model, organized by feature. See [2.3.1](#231-layered-architecture).

**REST/JSON API.** The app calls JSON endpoints under `/api/v1` over HTTPS ([2.3](#23-fastapi-design)). Every caregiver action is one request on a resource the account owns, and the server never pushes data, so plain request–response needs no persistent connection. FastAPI's Pydantic DTOs validate each request and generate the OpenAPI documentation.

**JWT access and refresh tokens.** Login returns a 30-minute access token and a 14-day refresh token signed with HS256 (`server/app/features/auth/security.py`), so the server keeps no session state. The app stores both in SecureStore. On a 401 response, `client/src/data/network/apiClient.ts` refreshes once and retries, so a short access lifetime limits a leaked token's use without asking the caregiver to sign in again.

**Meal photos stay on the device.** The app's customers are parents and caregivers of autistic children, who often share sensitive details about their child's development and home life, so the app keeps personal data to a minimum. Meal photos therefore never leave the device. `pickMealPhoto` (`client/src/data/device/mealPhotoPicker.ts`) copies the selected image into the app's own storage (`meal-photos/` in the document directory), and a check-in or review sends only that file's device reference as `before_photo_uri` or `after_photo_uri`. The server stores the reference as text in `meals` and has no image upload endpoint. As a result, a photo can be viewed only on the device that recorded it.

#### 2.1.2 External Libraries

The tables list the runtime libraries; development-only tools such as test runners, linters, and coverage tools are omitted. Hosted services (AWS, OpenRouter, Firebase, BigQuery, and LangSmith) are described in the components table above. Exact versions are pinned in `client/package-lock.json` and `server/uv.lock`.

**Mobile app** (`client/package.json`; paths relative to `client/src/` unless stated otherwise)

| Library | Purpose | Where it is used |
| --- | --- | --- |
| Expo SDK (`expo`), React Native, React | Build the iOS and Android app from one TypeScript codebase. | `client/app.json`, `client/app.config.js`, `client/eas.json` |
| `expo-router` | File-based navigation: each file in `app/` is a route. | `app/` |
| `@tanstack/react-query` | Caches server data, tracks loading and error states, and refreshes queries after writes. | `data/queries/` |
| `@react-native-async-storage/async-storage` | Key-value storage for drafts, the profile snapshot, and local copies of saved records. | `data/storage/` |
| `expo-secure-store` | Encrypted storage for the access and refresh tokens. | `data/storage/authStorage.ts` |
| `expo-image-picker`, `expo-document-picker`, `expo-file-system` | Take or choose a meal photo from the camera, gallery, or files; copy it into the app's `meal-photos/` directory or delete it. | `data/device/mealPhotoPicker.ts` |
| `expo-image` | Displays meal photos and image icons. | Photo and meal detail screens, for example `features/meal-log/screens/MealDetailsView.tsx` |
| `@react-native-firebase/app`, `@react-native-firebase/analytics`, `@react-native-firebase/crashlytics` | Firebase SDKs for usage events and crash reports. | `data/device/firebaseTelemetry.native.ts`, `client/firebase.json` |
| `@react-native-community/datetimepicker`, `@expo/ui` | Native date picker and dropdown menu. | `components/NativeDatePicker.native.tsx`, `components/NativeDropdown.native.tsx` |
| `expo-font`, `@expo-google-fonts/inter`, `@expo-google-fonts/poppins`, `@expo/vector-icons`, `expo-splash-screen` | Fonts, icons, and the splash screen. | `app/_layout.tsx`, `client/app.config.js`, `components/` |
| `react-native-safe-area-context`, `react-native-screens` | Safe-area insets and native screen containers for navigation. | Screens, `components/BottomNavigationOverlay.native.tsx`, `features/meal-log/components/MealLogSheetLayout.native.tsx` |
| `expo-constants`, `expo-linking`, `expo-status-bar`, `expo-build-properties` | Development-server host for the API URL, external links, status bar, and native build settings. | `data/network/apiClient.ts`, `components/ExternalLink.tsx`, `app/_layout.tsx`, `client/app.json` |

**Server** (`server/pyproject.toml`; paths relative to `server/app/` unless stated otherwise)

| Library | Purpose | Where it is used |
| --- | --- | --- |
| FastAPI | HTTP API, request validation, dependency injection, and OpenAPI documentation (`/docs`). | `main.py`, `features/*/router.py` |
| Uvicorn (`uvicorn[standard]`) | ASGI server that runs the FastAPI app. | `server/Dockerfile` |
| Pydantic (`pydantic[email]`) | Request and response DTOs, e-mail validation, and parsing of structured model output. | `features/*/dto.py` (auth: `features/auth/router.py`), `features/suggestions/workflow/schemas.py` |
| pydantic-settings | Loads settings from environment variables and `.env`. | `core/config.py` |
| SQLAlchemy 2 with asyncio (`sqlalchemy[asyncio]`) | ORM models, queries, and the request-scoped async session. | `models/`, `core/database.py` |
| psycopg 3 (`psycopg[binary]`) | PostgreSQL driver used by SQLAlchemy (`postgresql+psycopg`). | `core/config.py` |
| Alembic | Database schema migrations. | `server/migrations/`, `server/alembic.ini` |
| PyJWT | Signs and verifies access and refresh tokens. | `features/auth/security.py` |
| pwdlib with Argon2 (`pwdlib[argon2]`) | Password hashing. | `features/auth/security.py` |
| LangGraph | Runs the suggestion workflow as a state graph. | `features/suggestions/workflow/graph.py` |
| langchain-openrouter (with langchain-core) | `ChatOpenRouter` chat model for trait classification and suggestion writing, plus the message and chat-model interfaces. | `features/suggestions/workflow/llm.py`, `nodes.py`, `preference_analysis.py` |
| httpx | Async HTTP client that calls the judge model's Decisions API. | `features/suggestions/workflow/jev.py` |
| LangSmith SDK (`langsmith`) | `@traceable` on the judge call and tracing of LangChain and LangGraph runs. It is installed with langchain-core. `core/tracing.py` uses python-dotenv (installed with pydantic-settings) to export the `LANGSMITH_*` and `LANGCHAIN_*` settings from `.env` at startup. | `features/suggestions/workflow/jev.py`, `core/tracing.py` |

### 2.2 RN Mobile App Design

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

#### 2.2.3 On-device Data

The server is the source of truth for accounts, profiles, meals, reviews, and suggestions. The app keeps the data below on the device. Meal and review keys contain the account id (the profile id is the account id), so drafts of different accounts on one device stay separate. The profile snapshot and the onboarding draft use one shared key and are kept apart as described below. Paths are relative to `client/src/`.

| Data | Storage and key | Behavior | Code |
| --- | --- | --- | --- |
| Access and refresh tokens | SecureStore: `nurturebites.auth.accessToken`, `nurturebites.auth.refreshToken`, on iOS, readable only while the device is unlocked | Written at login and refresh; deleted at sign-out. | `data/storage/authStorage.ts` |
| Signed-in user (id, e-mail, name) | AsyncStorage: `nurturebites.auth.user.v1` | Restores the session together with the tokens. | `data/storage/authStorage.ts` |
| Child profile snapshot | AsyncStorage: `nurturebites.profile.v1`, tagged with its account id | Saved after each successful profile load or save. It is checked at start-up, where a snapshot of another account clears the session, and it is used as the profile only when the server cannot be reached. | `data/storage/profileStorage.ts`, `providers/ProfileProvider.tsx`, `providers/AuthProvider.tsx` |
| Onboarding draft | AsyncStorage: `nurturebites.onboarding.v1`; on an account switch the unfinished draft moves to `nurturebites.onboarding.v1.account.<accountId>` | Saved while the caregiver edits, cleared when the profile is saved, and restored when the archived account signs in again. | `data/storage/onboardingDraftStorage.ts`, `features/onboarding/OnboardingProvider.tsx` |
| Check-in draft | AsyncStorage: `nurturebites.meal-draft.<accountId>.v1` | Saved while the caregiver edits, including the photo reference and suggestion links. It stays after a failed submission for a manual retry; after a successful save it is marked complete with the saved meal id. | `data/storage/mealStorage.ts`, `features/meal-checkin/hooks/useMealCheckin.ts` |
| After-meal review draft | AsyncStorage: `nurturebites.after-meal.<accountId>.<mealId>.draft.v1` | Saved while the caregiver reviews, so an unfinished review can be resumed. | `data/storage/afterMealReviewStorage.ts`, `features/after-meal-review/hooks/useAfterMealReview.ts` |
| Copies of saved meals and reviews | AsyncStorage: `nurturebites.meals.<accountId>.v1`, `nurturebites.after-meal.<accountId>.<mealId>.result.v1` | Written after the server save succeeds; a failed local write does not undo the server save. | `data/queries/mealQueries.ts`, `data/queries/afterMealReviewQueries.ts` |
| Meal photo files | App document directory: `meal-photos/<id>.<extension>` | Copied there when selected; only the file reference is sent to the server (see [2.1.1](#211-architecture-style-and-decisions)). A photo removed from a check-in draft is deleted. | `data/device/mealPhotoPicker.ts` |
| Query cache | Memory only (TanStack Query, not persisted) | Cleared when the account changes; queries of the previous child scope are removed when the scope changes. | `data/queries/createAppQueryClient.ts`, `providers/QueryScopeBoundary.tsx` |

Deleting the account removes the account's AsyncStorage entries (`data/storage/accountWipe.ts`) and signs out.

#### 2.2.4 Telemetry

The app records usage events with Firebase Analytics and crash reports with Firebase Crashlytics to answer two questions: whether meal logging is too much work, and whether caregivers use the suggestions. The events and their parameters are typed in `client/src/types/telemetry.ts` and specified in `client/specs/telemetry/spec.md`. Results are reported in the [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document#alpha-telemetry-results).

- **When collection runs.** Automatic collection is off in `client/firebase.json`. `TelemetryBoundary` (`client/src/providers/TelemetryBoundary.tsx`) turns Analytics and Crashlytics collection on only after the session and profile have loaded and the signed-in caregiver's profile has the required account and privacy consent (`consent.accountPrivacy`). It turns collection off at sign-out or when the account has no completed profile, so screens before onboarding is finished are not recorded.
- **Identity.** The user id set in both SDKs is the server account id. No name or e-mail address is sent.
- **What is sent.** Screen and flow-step views, exits (`back`, `closed`, `left_app`), and check-in, review, and suggestion events. Parameters are codes, counts, 0/1 flags, durations, suggestion ids, and, for a failed suggestion request, the HTTP status and fixed error code. Events never carry names, e-mail addresses, food names, typed text, or photos. `logTelemetryEvent` (`client/src/data/device/telemetry.ts`) drops events while collection is off and passes on only string and number parameters.
- **Failure isolation.** Calls to Firebase run through one promise queue, so collection is enabled before the first event is logged, and a failing SDK call is ignored instead of affecting the app. While the camera or a photo picker opened by the app is in front, moving to the background is not recorded as leaving the app.
- **Builds.** `firebaseTelemetry.native.ts` loads the Firebase modules on iOS and Android when the native module is registered. Other environments, such as unit tests and the browser build used for end-to-end tests, resolve `firebaseTelemetry.ts`, which installs no backend, so nothing is sent.
- **Analysis.** The Firebase project exports Analytics events to BigQuery, where the team computes the telemetry metrics.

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

Login returns a short-lived access token and a longer-lived refresh token (JWT; see [2.1.1](#211-architecture-style-and-decisions)). Endpoints that require login receive the current user through a shared dependency, `CurrentUser`. The dependency checks the token in the `Authorization: Bearer` header and responds with `401 UNAUTHENTICATED` if it is missing, invalid, expired, or a refresh token. Services never handle tokens; they receive the user object.

#### 2.3.4 API Versioning

Application endpoints are served under `/api/v1`. The team's versioning policy is to keep a released version backward compatible and use a new prefix (for example, `/api/v2`) for incompatible changes. This is a policy, not an implemented v2 API.

#### 2.3.5 Duplicate Check-in Detection

The app does not queue writes: after a failed or interrupted submission, the caregiver retries manually ([2.2.2](#222-tanstack-query)). If the first request had already reached the server, the retry must not create a second meal. `MealService.write` (`server/app/features/meals/service.py`) therefore treats a check-in with the same content as the same meal:

1. Inside a nested transaction, it locks the account's `users` row (`SELECT … FOR UPDATE`), so concurrent saves from one account run one after another.
2. It loads the account's meals with the same `meal_date`, `meal_type`, `setting`, and `before_photo_uri`. A missing value matches only a missing value.
3. For each candidate, `_same_foods` compares the foods of the two meals as multisets (`collections.Counter`). A food's key is its name, cooking method, serving note, acceptance, sorted ingredient names, and sorted linked suggestion ids. The order of foods, ingredients, and links does not matter, and after-meal review results are not part of the key.
4. On a match, it writes nothing and returns the existing meal with `already_saved: true`, and the app shows that the meal was already saved. Otherwise, it saves a new meal.

The check needs no client-generated request id. As a consequence, two identical check-ins in the same account with the same date, meal type, and setting, both without a photo, are stored once. The behavior is covered by `server/tests/integration/test_meal_duplicates.py`.

### 2.4 Database Design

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

**Source code:** [database models](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/ccd6cc95494aa062f6afc4e2cb034d9002a4d46b/server/app/models) · [Alembic migrations](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/ccd6cc95494aa062f6afc4e2cb034d9002a4d46b/server/migrations/versions)

### 2.5 AI Design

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
| Judge threshold | A question whose risk probability is at least `GUARDRAIL_RISK_THRESHOLD` (default `0.4`) counts as a problem. See [2.5.5](#255-prompt-and-safety-design). |
| Tracing | LangSmith (`@traceable` on the judge call), configured through the tracing environment (see [2.5.6](#256-implementation-level-design-decisions)). |

**Key decisions and rationale**

| Decision | Rationale |
| --- | --- |
| Call the LLM from the server, not from the app | The API key must stay secret, and everything the prompt needs (child profile, meal reviews, and recommendation history) is already in the server's database. The app stays thin. |
| Use a LangGraph workflow instead of one LLM call | Generation must be followed by a check and, on failure, a retry with feedback. A graph makes this loop explicit (`prepare → compose → validate → guardrail → compose …`) and gives the team a reusable template for future multi-step AI features. |
| Reach the model through OpenRouter | One API key and endpoint for many models, so the model can be swapped by configuration. |
| Never trust the LLM's answer for safety | An allergy-related mistake is the most harmful failure. The prompt lists the only ingredients that may be used (those with a `NEVER` judgement for every one of the child's restrictions, see [2.4](#24-database-design)), and a separate pure-function validator re-checks the output against the same list. Because the catalog filter cannot read sentences, a judge model then estimates how likely each suggestion is to violate the child's restrictions, and a likely violation triggers regeneration. A result that still fails after the retries is rejected and never saved. |
| Judge with a decision model, not a second chat LLM | The judge only has to answer yes/no questions with a probability. Jev returns the probability of "yes" for each question, so the threshold is explicit and testable, whereas a chat model's free-text verdict is not. Jev is not reachable through `/chat/completions`, so the team calls the Decisions API with `httpx` instead of LangChain; the call is traced with LangSmith's `@traceable`. |
| Keep the workflow inside the feature | Only `suggestions` uses an LLM now, so the LLM client and prompts live in `features/suggestions/workflow/`. They move to `core/` only when a second feature needs them. |

#### 2.5.2 Suggestion Workflow

The service loads the inputs in [2.5.4](#254-data-structures) and calls `generate_suggestions` in `generator.py`. Before entering LangGraph, the generator extracts trait evidence from available review and refusal records and computes avoidance scores ([2.5.3](#253-trait-evidence-and-avoidance-scores)). The figure starts at the LangGraph stage, after that preprocessing.

![NurtureBites batch suggestion workflow: generate, validate, retry, and save or reject](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-08/images/nurturebites-suggestion-workflow.png)

| Node | Role |
| --- | --- |
| `prepare` | Builds the English recommendation prompt from the collected inputs and scores; initializes messages, results, problems, and attempts. |
| `compose` | Asks for the requested number of structured suggestions (three for the app's batch request, one for the single endpoint). It keeps earlier drafts and appends concrete feedback before a retry. |
| `validate` | Checks count, text fields, food-name duplicates or repeats from recent recommendations, and ingredient membership. |
| `guardrail` | Sends questions about ingredients and suggestion text to the judge if restrictions exist. A probability at or above the threshold adds a `restriction_risk` problem. |

Validation and guardrail share a limit of three `compose` calls (one initial attempt and two retries). The compiled graph returns `results` and `problems` to the generator. The generator returns only accepted results to the service, or raises `GenerationRejectedError` if problems remain. Generation exceptions, including failed model calls and the 60-second generation timeout, map to `502 GENERATION_FAILED`. The batch is persisted as one transaction only after the whole result passes; on success the endpoint returns `201`.

#### 2.5.3 Trait Evidence and Avoidance Scores

Before the graph runs, `generate_suggestions` turns the account's review and refusal records into one avoidance score per trait. A trait is a predefined `DifficultyReason` other than `NOT_SURE`, for example `TASTE.SOUR` or `TEXTURE.HARDNESS.HARD`. The scores tell the model which traits to reduce first; the prompt presents them as hypotheses. Paths are relative to `server/app/features/suggestions/`.

**1. Records** (`load_preference_records` in `preference_records.py`). The server loads the foods of the 20 most recent meals that have at least one reviewed food, and the caregiver's Refused Foods from onboarding. Every food and every separately reviewed ingredient with an outcome other than `UNCLEAR` becomes a record; an ingredient keeps its dish, cooking method, and serving note. A Refused Food becomes an `UNTOUCHED` record. Each record has a source: `meal:<id>`, shared by all foods and ingredients of one meal, or `onboarding:<id>`.

**2. Evidence** (`extract_evidence` in `workflow/preference_analysis.py`). Each record yields evidence items of the form (source, trait, direction, weight):

| Record | Evidence | Weight |
| --- | --- | --- |
| A predefined difficulty reason selected by the caregiver | Refusal of that trait | 4 |
| A custom reason written by the caregiver | The chat model classifies the text into traits, each with a direction (refusal or acceptance) and a quote. The quote must appear in the caregiver's text, or the analysis fails. | 4 if the text states the trait as the cause (explicit); 2 if the trait and the reaction were only observed together |
| `TASTED` or `UNTOUCHED` with no reason | The chat model infers up to three traits of the food itself from its name, ingredients, and cooking and serving form. A serving note is first converted into cooking-method, handling, and physical-trait codes. The direction is refusal. | 1 for a signature trait (the sourness of a lemon); 0.5 for a trait that cooking can remove (the hardness of a carrot) |
| `EATEN` with no reason | None | — |

Classification requests send identical inputs once, in batches of 20, with at most three requests at a time per classification. Caregiver-text classification runs in parallel with the serving-note and food-trait classifications, which run one after the other. A response with missing or changed ids, or with an unknown or `.OTHER` trait, fails the analysis; like other generation errors, this ends as `502 GENERATION_FAILED`.

**3. Scores** (`score_evidence` in `preference_scores.py`). For each trait:

1. Within one source, only the strongest weight per direction is kept, so repeated mentions in one meal count once. Acceptance evidence of weight 1 or less is ignored.
2. A source with both refusal and acceptance for the trait is mixed and is left out.
3. Over the remaining sources, refusal evidence is R = Σ(weights > 1) + min(3, Σ(weights ≤ 1)), so inferred evidence adds at most 3, and acceptance evidence is A = Σ(weights).
4. The score is 100 · R / (R + A + 8), rounded to the nearest integer with halves rounded up. The constant 8 keeps the score low until evidence comes from several meals: one explicit reason gives 33, and explicit reasons from two meals give 50. If no source gave a refusal of weight 4, the score is capped at 40. A trait with no evidence has no score, and a trait with only acceptance evidence scores 0.

For example (`server/tests/unit/test_preference_scores.py`), inferred sourness in three meals (R = 3) scores 27. An explicit sour reason in a fourth meal raises R to 7 and the score to 47, and an explicit acceptance in a fifth meal (A = 4) lowers it to 37.

**4. Use in generation.** `ranked_scores` sorts the traits that have a score from highest to lowest, and `build_user_prompt` (`workflow/prompts.py`) lists each as `- <trait description> | score <s> (refusal evidence <R>, acceptance evidence <A>)`. The system prompt tells the model to reduce the highest-scoring traits first, to choose from the age group, the catalog, and familiar foods when no score is positive, and not to state inferred traits as the reason the child refused a food.

#### 2.5.4 Data Structures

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
| `scores` | Trait scores computed from evidence extracted from recent reviewed meals and onboarding refusals ([2.5.3](#253-trait-evidence-and-avoidance-scores)). The prompt treats these as hypotheses. |
| `history` | Up to 30 recent recommendations with status and dismissal reasons. The validator checks new names against this window. |
| `catalog` and `restrictions` | Usable catalog names and short descriptions of the child's restrictions, excluding `ALLERGY.NONE`. The descriptions are used by the judge. |

**Output and storage.** Pydantic parses the model response into `SuggestionsDraft`, then converts it to `GeneratedSuggestion` values. These contain a food name, rationale, ingredients, and preparation instructions. There is no `food_id` in the model output; validation problems refer to draft positions or the batch as a whole. New recommendations are saved as `PENDING` with a null `origin_food_id`. The API's `preparation_method` maps to the database's `serving_tip`; `cooking_method` and `causes` are retained legacy columns populated with placeholders for new rows. Trying a suggestion links it to a meal food separately (see [2.4](#24-database-design)).

#### 2.5.5 Prompt and Safety Design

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

**Threshold.** A question counts as a risk when the judge's probability is at or above `GUARDRAIL_RISK_THRESHOLD`, which defaults to `0.4` and can be changed per environment without code changes (`server/app/core/config.py`). The evaluation that supports this value is reported in the Testing Documentation under [Guardrail judge](https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Testing-Document#guardrail-judge).

#### 2.5.6 Implementation-level Design Decisions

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

The code applies the patterns below. The first three are described in detail in 2.6.1 to 2.6.3.

| Pattern | Where it is applied | Purpose |
| --- | --- | --- |
| Strategy with dependency injection | Server: the judge (`RiskJudge`) and chat model of the suggestion workflow, passed in through `SuggestionContext`. App: the telemetry backend (`TelemetrySink`), installed by `TelemetryBoundary`. | Swap the judge, the model, or the analytics backend, including test fakes, without changing the code that uses them. See [2.6.1](#261-strategy-with-dependency-injection-risk-judge). |
| State machine | The LangGraph suggestion graph (`server/app/features/suggestions/workflow/graph.py`). | Generation, validation, judging, retry, and stop are explicit steps and transitions. See [2.6.2](#262-state-machine-suggestion-graph). |
| Adapter | App DTO functions (`client/src/data/dto/`) convert between app types and the API's JSON. Server serializers such as `meal_detail_response` (`server/app/features/meals/serialization.py`) build response DTOs from SQLAlchemy rows. | Wire-format details stay out of screens, hooks, and services. See [2.6.3](#263-adapter-meal-dtos). |
| Dependency injection (FastAPI) | `get_session`, `CurrentUser`, and service factories such as `get_meal_service`, declared with `Depends`. | Endpoints receive a request-scoped session and the authenticated user; the session commits or rolls back at the request boundary. |
| Facade | `generate_suggestions` (`server/app/features/suggestions/generator.py`). | The service calls one function, and evidence extraction, scoring, graph execution, and the default clients stay behind it. |
| Singleton | `get_settings()` (`server/app/core/config.py`, cached with `lru_cache`) and the module-level compiled `graph` (`workflow/graph.py`). | Settings are read once per process, and the graph is compiled once and reused by every request. |

#### 2.6.1 Strategy with Dependency Injection: Risk Judge

**Where it is implemented.** In `server/app/features/suggestions/`: the `RiskJudge` protocol and `SuggestionContext` in `workflow/state.py`, `JevClient` in `workflow/jev.py`, `build_judge` in `workflow/llm.py`, the `guardrail` node in `workflow/nodes.py`, and `generate_suggestions` in `generator.py`. The test implementation is `ScriptedJudge` in `server/tests/helpers/fake_judge.py`.

**Problem.** The guardrail node needs a risk probability for each question it asks. The production judge, Jev, is reached through an alpha HTTP API that needs a network and an API key, is billed per call, and returns slightly different probabilities on each call. Tests of the retry loop and of the fail-closed path need exact probabilities and failures on demand.

**Why this pattern.** Calling httpx inside the node would tie every node test to the Decisions API's request format, and patching a module-level client would hide the dependency. Putting the client into the graph state would mix a tool with the data the nodes exchange. The team therefore defined a one-method interface and passes the implementation through LangGraph's runtime context, which is created for each run. The chat model is injected the same way through `SuggestionContext.llm`.

**Benefit.** The guardrail node and the retry loop are tested with `ScriptedJudge` and no network (`server/tests/integration/test_suggestion_guardrail.py`). The threshold rule `find_risks` stays a pure function that is tested without any judge (`server/tests/unit/test_guardrail.py`). HTTP details, the 15-second timeout, error mapping, and LangSmith tracing stay inside `JevClient`. Another judge needs only a class with `ask` and a change to `build_judge`; the node does not change.

```python
# workflow/state.py: the strategy interface and the injected context
class RiskJudge(Protocol):
    async def ask(self, state: Any, questions: Mapping[str, str]) -> dict[str, float]: ...


@dataclass(frozen=True)
class SuggestionContext:
    llm: BaseChatModel
    judge: RiskJudge
    risk_threshold: float
    record: RequestRecord | None = None


# workflow/nodes.py: the node depends only on the interface
async def guardrail(state: GraphState, runtime: Runtime[SuggestionContext]) -> Update:
    if not state["restrictions"]:
        return {"problems": []}
    ...  # request logging omitted
    request = build_request(state["restrictions"], state["results"])
    probabilities = await runtime.context.judge.ask(request.state, request.questions)
    problems = find_risks(request, probabilities, runtime.context.risk_threshold)
    ...
    return {"problems": problems}


# generator.py: production default unless the caller passes a judge
context=SuggestionContext(
    llm=model,
    record=record,
    judge=judge or build_judge(),
    ...
),
```

| Component | Role |
| --- | --- |
| `RiskJudge` (`workflow/state.py`) | Strategy interface: `ask(state, questions)` returns a probability for each question name. |
| `JevClient` (`workflow/jev.py`) | Production strategy: posts the questions to OpenRouter's Decisions API with httpx, raises `JevError` on a failed call or an unreadable answer, and is traced with `@traceable`. |
| `ScriptedJudge` (`server/tests/helpers/fake_judge.py`) | Test strategy: returns probabilities from a rule, records each call, or raises a given error. |
| `SuggestionContext` (`workflow/state.py`) | Context object that carries the chosen judge, the chat model, and the risk threshold into one graph run. |
| `guardrail` node (`workflow/nodes.py`) | Client: builds the questions, calls `judge.ask`, and applies `find_risks`. It knows only the interface. |
| `generate_suggestions`, `build_judge` (`generator.py`, `workflow/llm.py`) | Injector: uses the caller's judge or builds a `JevClient` from the settings. |

The app applies the same pattern to telemetry. `TelemetrySink` (`client/src/data/device/telemetry.ts`) is the interface, `firebaseTelemetry.native.ts` provides the Firebase implementation, `TelemetryBoundary` installs it with `installTelemetrySink`, and client tests install a fake sink.

#### 2.6.2 State Machine: Suggestion Graph

**Where it is implemented.** In `server/app/features/suggestions/workflow/`: `build_graph` and the compiled `graph` in `graph.py`; the nodes `prepare`, `compose`, `validate`, and `guardrail` and the routing functions `route_after_validate` and `route_after_guardrail` in `nodes.py`; the state types `InputState`, `OutputState`, and `GraphState` in `state.py`.

**Problem and choice.** One generation request is a loop: write suggestions, validate them, ask the judge, and write again with feedback when either check finds a problem. Both checks share a limit of three `compose` runs, and the loop ends in one of two ways, accepted results or remaining problems. A hand-written loop in the service would hide these transitions in nested conditions and make it hard to see that the two checks share one limit. As a state machine, each step is a node that returns a partial state update, and each transition is a named routing function over the state. LangGraph provides this model and works directly with the LangChain chat model the nodes already use.

**Benefit.** All transitions are declared in one place (`build_graph`) and match the figure in [2.5.2](#252-suggestion-workflow). The routing functions are pure functions of the state, so the retry and stop conditions are unit tested (`server/tests/unit/test_guardrail_routing.py`). The input and output schemas keep internal values (`messages`, `attempts`) away from the caller. A further check is added as one node and one routing function, without rewriting the loop.

```python
# workflow/graph.py: states and transitions
builder.add_node("prepare", nodes.prepare)
builder.add_node("compose", nodes.compose)
builder.add_node("validate", nodes.validate)
builder.add_node("guardrail", nodes.guardrail)

builder.add_edge(START, "prepare")
builder.add_edge("prepare", "compose")
builder.add_edge("compose", "validate")
builder.add_conditional_edges(
    "validate", nodes.route_after_validate, ["guardrail", "compose", END]
)
builder.add_conditional_edges("guardrail", nodes.route_after_guardrail, ["compose", END])


# workflow/nodes.py: transition guards
def route_after_validate(state: GraphState) -> str:
    if not state["problems"]:
        return "guardrail"
    return END if state["attempts"] >= MAX_ATTEMPTS else "compose"


def route_after_guardrail(state: GraphState) -> str:
    if not state["problems"] or state["attempts"] >= MAX_ATTEMPTS:
        return END
    return "compose"
```

| Component | Role |
| --- | --- |
| `GraphState` with `InputState` and `OutputState` (`state.py`) | The machine's state: request inputs, the conversation (`messages`), `attempts`, `results`, and `problems`. The caller sees only the input and output parts. |
| `prepare`, `compose`, `validate`, `guardrail` (`nodes.py`) | States: each performs one step and returns a partial update. `compose` increments `attempts`. |
| `route_after_validate`, `route_after_guardrail` (`nodes.py`) | Transition guards: choose the next node from `problems` and `attempts`. |
| `MAX_ATTEMPTS = 3` (`nodes.py`) | The bound shared by both retry transitions. |
| `build_graph`, `graph` (`graph.py`) | Declares the transitions and compiles the machine once for all requests. |
| `generate_suggestions` (`generator.py`) | Runs the machine and raises `GenerationRejectedError` when it stops with problems. |

#### 2.6.3 Adapter: Meal DTOs

**Where it is implemented.** In `client/src/data/dto/mealDto.ts`: `toMealWrite` and `toMealFoodWrite` convert outgoing drafts, and `toMeal`, `toFoodItem`, and `toMealDetail` convert incoming responses. The shared value converters (`toApiEnum`, `fromApiEnum`, `fromApiCookingMethod`, `id`, `date`) are in `client/src/data/dto/values.ts`. `toMealSaveResult` and `toLegacyMeal` (`client/src/data/dto/mealLegacyDto.ts`) turn a save response or a meal detail back into the check-in model (`client/src/types/meal.ts`). The callers are `mealWriteApi.ts`, `mealReadApi.ts`, `mealFoodsApi.ts`, and `mealReviewApi.ts` in `client/src/data/api/`.

**Problem and choice.** The server's JSON uses snake_case fields, uppercase enum strings (`BREAKFAST`), server-issued ids, suggestion links listed per food (`food_recommendation_ids`), and legacy cooking-method values. The app's types (`client/src/types/mealRecord.ts`) use camelCase fields, lowercase choice ids (`breakfast`), temporary draft ids, and meal-level suggestion links. TypeScript types alone do not check a response at run time. Using the wire format throughout the app would spread server naming and legacy values into screens and rules, and converting inside each API function would repeat the mapping. The team keeps one conversion boundary in `data/dto/`, as `client/docs/architecture.md` requires, and validates each value while converting it.

**Benefit.** A wire-format change touches only `data/dto/`, and hooks and screens see only app types: `types/mealRecord.ts` for server records and `types/meal.ts` for the check-in flow. Invalid responses fail at the boundary: an unknown enum value or a food that belongs to another meal raises an error before it reaches the UI. The legacy cooking methods `BAKED_ROASTED` and `MASHED_BLENDED` are mapped to "not entered" in one place.

```ts
// client/src/data/dto/mealDto.ts: app draft to request body
export function toMealWrite(draft: MealDraft): MealWriteDto {
  // ... checks: at least one food, unique food ids, every link points to a food
  return {
    meal_date: date(draft.mealDate),
    meal_type: toApiEnum(draft.mealType, mealTypes),
    setting: nullable(draft.setting, (setting) => toApiEnum(setting, mealLocations)),
    before_photo_uri: nullable(draft.beforePhotoUri, text),
    foods: draft.foods.map((food) => ({
      ...toMealFoodWrite(food),
      food_recommendation_ids: draft.suggestionLinks
        .filter((link) => link.foodId === food.id)
        .map((link) => id(link.suggestionId)),
    })),
  };
}

// client/src/data/dto/values.ts: enum values in both directions
export function fromApiEnum<T extends string>(value: unknown, choices: readonly T[]): T {
  const upper = text(value);
  const lower = upper.toLowerCase();
  if (upper !== upper.toUpperCase() || !choices.includes(lower as T)) {
    throw new Error('Invalid API choice');
  }
  return lower as T;
}

export function toApiEnum<T extends string>(value: unknown, choices: readonly T[]): string {
  return choice(value, choices).toUpperCase();
}
```

| Component | Role |
| --- | --- |
| `MealDraft`, `Meal`, `MealDetail` (`client/src/types/mealRecord.ts`) and the check-in `Meal` (`client/src/types/meal.ts`) | Target: the models that hooks and screens use. |
| The meal API's JSON (`MealWriteRequest`, `MealDetailResponse`, and `MealSaveResponse` in `server/app/features/meals/dto.py`) | Adaptee: the interface the app consumes but does not define. |
| `toMealWrite`, `toMealFoodWrite`, `toMeal`, `toFoodItem`, `toMealDetail` (`mealDto.ts`), `toMealSaveResult` and `toLegacyMeal` (`mealLegacyDto.ts`), and the converters in `values.ts` | Adapter: converts and validates in both directions. |
| `prepareMealWrite` and `writeMeal` (`mealWriteApi.ts`), `getMealDetail` (`mealReadApi.ts`) | Client: calls the adapter and passes app types on to `useSaveMeal` and `useMealDetail` (`client/src/data/queries/mealQueries.ts`). `prepareMealWrite` first maps the check-in screen's meal into a `MealDraft`. |

## 3. Development Milestones

| 마일스톤 / 브랜치 | 날짜 | 주요 변경 내용 |
| --- | --- | --- |
| `iteration-1-demo` | 2026-10-09 | **초기 로컬 프로토타입 데모** (`client/prototype`)<br>온보딩→식사 기록→식후 검토→다음 시도 제안→Home 반영 흐름을 로컬 목업·규칙 기반으로 구현 및 검증 |
| `client/rn-prototype` ([#2](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/2)) | 2026-10-09 | **Expo/React Native 기반 클라이언트 프로토타입 제작** ([#2](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/2))<br>온보딩·홈·식사 체크인·식후 리뷰·추천 화면 흐름과 기기 내 저장 구현 |
| `feat/langgraph-bootstrap` ([#16](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/16)) | 2026-10-19 | **LLM 식사 추천 구현** ([#16](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/16))<br>서버 내 LangGraph 추천 워크플로우 구축 및 재료 카탈로그·OpenRouter 모델 연결 |
| `iteration-2-demo` | 2026-10-23 | **클라이언트–서버 연동 앱 전환** (10/26 `main` 머지 [#22](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/22))<br>• FastAPI/PostgreSQL 서버([#5](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/5)) 구축 및 보호자 로그인·식사 기록([#6](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/6)·[#9](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/9))·추천 카드([#7](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/7))·마이페이지([#13](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/13)) 연동([#14](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/14))<br>• 클라이언트–서버 데이터 구조 통일([#17](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/17)) 및 CI·AWS 배포 파이프라인 구축([#8](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/8)·[#12](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/12)) |
| `test/frontend-test-organization` ([#19](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/19))<br>`test-setting` ([#26](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/26)) | 2026-10-27<br>~ 2026-11-05 | **계층별 테스트 및 커버리지·CI 체계 구축**<br>• 클라이언트·서버 테스트 분류·보강 및 `client-ci` 자동화 설정([#19](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/19))<br>• 계층별 커버리지 측정(`coverage-layers`) 및 테스트 작성 가이드 정리([#19](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/19)·[#26](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/26)) |
| `iteration-3-demo` | 2026-11-06 | **스키마 재정비 및 모바일 대응**<br>• 프로필·식사·추천 DB 재설계를 통한 재료·제한 판정 연동([#25](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/25)) 및 먹은 음식·Safe Foods 추천 반영([#29](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/29))<br>• Android APK 빌드([#28](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/28)), 모바일 UI([#24](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/24)) 및 한국어 문구 적용([#27](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/27)) |
| `test/ai-test-init` ([#30](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/30)) | 2026-11-16 | **LLM 추천 정량 평가 도입** ([#30](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/30))<br>Ground truth 데이터셋 및 임계값 기반 추천 품질 평가 테스트 구축 |
| `iteration-4-demo` | 2026-11-19 | **휴리스틱 평가·내부 피드백 반영**<br>• 재추천(Regenerate)·조리법 표시([#31](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/31)·[#35](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/35)), 저장 추천의 체크인 연결([#34](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/34)), 추천 프롬프트 개선([#38](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/38))<br>• EAS 배포 설정([#39](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/39)) 및 개인정보처리방침 추가([#33](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/33)) |
| `feat/guardrail-agent` ([#40](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/40)) | 2026-11-23 | **가드레일 에이전트 도입** ([#40](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/40))<br>• 별도 판정 모델(Jev)로 추천의 각 재료와 본문 문구가 아이의 식이 제한을 위반할 확률을 검증하는 안전장치 구축<br>• Ground truth 기반 가드레일 정량 평가 스크립트(`evaluate_guardrail.py`) 및 자동 테스트 추가([#40](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/40)·[#52](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/52)) |
| `feat/reform-llm-recommendation` ([#48](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/48)) | 2026-11-30 | **추천 기능, 온보딩, 추천 진입 동선 개편** ([#48](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/48))<br>• 전문가 피드백 반영:<br>&nbsp;&nbsp;◦ 거부 음식 특징별 회피 점수 반영 및 재추천 횟수 제한 해제([#48](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/48))<br>&nbsp;&nbsp;◦ 온보딩 내 Sensory Profile·Refused Food 도입(10세 이하 대상)([#46](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/46)) 및 홈 카드에서 체크인으로 바로 이어지는 추천 동선 구성([#47](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/47)) |
| `feat/telemetry-logging` ([#51](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/51)) | 2026-11-30 | **동의 기반 Telemetry 수집 구축** ([#51](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/51))<br>• 사용자 동의 게이트(`TelemetryBoundary`)를 통과한 경우에만 Firebase Analytics 이벤트 18종 수집([#49](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/49)·[#51](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/51)·[#56](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/56))<br>• 사진 선택 화면 이탈 보정([#53](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/53)) |
| `feat/offline-usage` ([#54](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/54)) | 2026-12-04 | **오프라인 사용 지원 및 실제 API E2E 검증** ([#54](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/54))<br>• 오프라인 앱 실행 및 이미 불러온 식사 리뷰 지원, 전송 실패 시 공통 알림·초안 자동 저장(중복 저장 방지)([#54](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/54))<br>• Playwright 기반 실제 API E2E 테스트 추가([#60](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/60)) |
| `iteration-5-demo` | 2026-12-04 | **안전장치·핵심 기능 통합 데모** (12/05 `main` 머지 [#62](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/62))<br>• USDA 기반 영문 재료 DB(1,168개)·제한 판정(21,806건) 구축([#32](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/32))<br>• 홈·식사 상세 추천 진입 등 UAT 수정([#41](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/41)·[#42](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/42)·[#43](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/43)) 및 알파 피드백·추천 프롬프트 영문 통일([#59](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/59)) |
| `main` | 2026-12-08 | **최종 통합본 (`fc50fc0`)**<br>• 보호자 페르소나 기반 사용성·추천 품질 평가 CLI(베타 테스트 대체) 추가([#57](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/57))<br>• 추천 실패([#61](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/61))·응답 시간([#64](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/64)) telemetry 보강, Android·iOS 시뮬레이터 CI 병렬 빌드([#63](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/63)) 및 최종 데모 반영([#62](https://github.com/snuhcs-course/swpp-2026-project-team-08/issues/62)) |
