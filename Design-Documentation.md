# NurtureBites Design Documentation — Draft

## 1. Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| 0.0 | 2026-10-09 | Initial draft |
| 0.1 | 2026-10-17 | Server info added |

## 2. System Design

### 2.1 System Architecture

NurtureBites aims to help caregivers of autistic children record meals, understand eating patterns through photo analysis, and plan what foods to try next using personalized suggestions.

```mermaid
flowchart LR
  Caregiver <--> RN["RN Mobile App"]
  RN <--> FastAPI
  FastAPI <--> DB
  FastAPI <--> AI
```

| Component | Responsibility | Reason for selection |
| --- | --- | --- |
| RN Mobile App | Presents the app and handles caregiver input. | React Native supports Android and iOS from one codebase, allowing us to recruit testers using either platform and develop both apps more easily. |
| FastAPI | Handles app requests and coordinates data and AI operations. | Its learning curve is relatively low for the team. |
| DB | Stores application data. | Not yet decided. |
| AI | Produces meal analysis and recommendation results. | Not yet decided. |

### 2.2 RN Mobile App Design

#### 2.2.1 Layered Architecture

The following diagram uses meal check-in as a representative example. Each box denotes a module or responsibility, rather than a TypeScript class. It shows how the RN layers collaborate without listing every screen and file.

```mermaid
classDiagram
  direction TB

  class MealCheckinEntry {
    <<Route>>
  }
  class MealCheckinScreen {
    <<Screen>>
  }
  class MealCheckinView {
    <<View>>
  }
  class useMealCheckin {
    <<FeatureHook>>
  }
  class mealRules {
    <<Rules>>
  }
  class mealQueries {
    <<QueryHooks>>
  }
  class mealStorage {
    <<Storage>>
  }
  class mealPhotoPicker {
    <<DeviceAccess>>
  }
  class recognitionApi {
    <<AnalysisAdapter>>
  }

  MealCheckinEntry --> MealCheckinScreen
  MealCheckinScreen --> useMealCheckin
  MealCheckinScreen --> MealCheckinView
  useMealCheckin --> mealRules
  useMealCheckin --> mealQueries
  useMealCheckin --> mealStorage
  useMealCheckin --> mealPhotoPicker
  mealQueries --> mealStorage
  mealQueries --> recognitionApi
```

The route opens the feature screen. The screen connects the workflow hook to the View and handles navigation. The hook owns the meal draft and user actions; it calls rules and data-access functions. The View receives values and callbacks for presentation. Query hooks manage reads and mutations, while device access, storage, and analysis adapters have separate responsibilities.

#### 2.2.2 TanStack Query

TanStack Query is the RN app’s standard approach to asynchronous data and request state. Feature code uses query hooks for loading, errors, mutations, and refreshing data after changes. This keeps data access separate from screen and form state. The same approach will be applied to all features as development continues.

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

Not yet implemented.

### 2.5 AI Design

Not yet implemented.

### 2.6 Design Patterns (Iteration 5)
