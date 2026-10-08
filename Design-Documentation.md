# NurtureBites Design Documentation — Draft

## 1. Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| TBD | TBD | Initial published version |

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

Not yet implemented.

### 2.4 Database Design

Not yet implemented.

### 2.5 AI Design

Not yet implemented.

### 2.6 Design Patterns (Iteration 5)
