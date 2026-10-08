# Design Documentation

> **Status:** Working outline for the complete NurtureBites system. The project has three parts: React Native (RN), Server, and AI. Only the RN part is implemented in the current repository snapshot ([`df77d33`](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/df77d33)). Planned responsibilities and interfaces below need team confirmation; they are not claims of completed implementation.

## 1. Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| 0.1 | 2026-10-08 | Initial draft from the RN prototype. |
| 0.2 | 2026-10-08 | Reframed the document around RN, Server, and AI; reduced RN details to its layer structure. |

<!-- Add a row for each major update. -->

## 2. System Design

### 2.1 System Architecture

```mermaid
flowchart LR
  User[Caregiver] --> RN[RN mobile app<br/>Implemented prototype]
  RN -. "Planned interface; contract TBD" .-> Server[Server<br/>Not implemented yet]
  Server -. "Planned interface; contract TBD" .-> AI[AI<br/>Not implemented yet]
```

The diagram shows the **intended three-part system**, not the current runtime data path. The RN prototype currently stores data on the device and uses local placeholder functions for photo recognition and before/after comparison. It has no connected Server or AI implementation. The team should replace the dashed links with confirmed interfaces and data flows as those parts are designed.

| Part | Current status | Design to document |
| --- | --- | --- |
| **RN** | Implemented prototype | Screens and workflow, layer boundaries, device APIs, and how it will call the Server. |
| **Server** | Not implemented in this repository snapshot | Responsibilities, endpoints, authentication, persistence, deployment, and its interface to AI. |
| **AI** | Not implemented in this repository snapshot | Model or algorithm choices, inputs and outputs, inference flow, and failure handling. |

The [project proposal](Project-Proposal) describes intended photo analysis and recommendations. Treat those as plans until the Server and AI teams confirm their designs. **Team input needed:** explain the chosen overall architecture, why these three parts are separated, the direction of each request/response, and why the selected interface style fits the project.

### 2.2 Design Details

#### RN: Current layer structure

```mermaid
flowchart TB
  Route[Routes: src/app] --> Screen[Feature Screens]
  Screen --> Hook[Feature Hooks and Providers]
  Screen --> View[Views and shared UI components]
  Hook --> Rules[Feature and shared rules]
  Hook --> Data[Data access: queries, API adapters, storage, device]
  Data --> Local[Current local storage and photo files]
  Data -. "Future integration" .-> Server[Server API]
```

- **Routes** use Expo Router for navigation and connect to feature screens.
- **Feature screens, hooks, and providers** organize onboarding, meal check-in, after-meal review, home, and recommendation workflows. Hooks and providers own workflow or shared state; Views receive values and callbacks for presentation.
- **Rules** contain validation and other pure application logic.
- **Data access** separates query hooks, API adapters, local storage, and device photo access. TanStack Query currently wraps local reads and writes. The photo-recognition and comparison adapters return placeholder responses rather than model predictions.

These are the RN client's internal layers, **not** the architecture of the entire app. See [`client/docs/architecture.md`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/docs/architecture.md), [`client/src/app/_layout.tsx`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/src/app/_layout.tsx), and [`client/src/data/api`](https://github.com/snuhcs-course/swpp-2026-project-team-08/tree/df77d33/client/src/data/api). The main RN libraries are Expo/React Native, Expo Router, TanStack Query, AsyncStorage, and Expo photo/file modules; versions are in [`client/package.json`](https://github.com/snuhcs-course/swpp-2026-project-team-08/blob/df77d33/client/package.json).

**RN decisions to explain:** Why use Screen / Hook / View and feature folders? Why separate device, storage, API adapters, and query hooks? Which parts will change when the Server interface is connected?

#### Server: To be completed by the Server team

- Major components and their responsibilities: **TBD**
- RN-facing API, request/response format, and error contract: **TBD**
- Persistence design and any database diagram needed to explain it: **TBD**
- Authentication, access control, deployment, and external libraries: **TBD**
- Important choices and rationale, including how Server calls AI: **TBD**

#### AI: To be completed by the AI team

- Scope of each model or algorithm and the reason for its selection: **TBD**
- Inputs, outputs, preprocessing/postprocessing, and versioning: **TBD**
- Server interface, inference location, and failure/fallback behavior: **TBD**
- External libraries, model dependencies, and important design decisions: **TBD**

#### Cross-part integration: To be agreed by all three teams

- End-to-end flows for meal photo analysis, after-meal comparison, and recommendation: **TBD**
- Ownership and lifetime of photos, profile data, and results across RN, Server, and AI: **TBD**
- Interface contracts and error handling between parts: **TBD**

### 2.3 Design Patterns (Iteration 5)

The course requires at least two patterns to be documented in detail in Iteration 5. The RN code offers **Screen / Hook / View separation** and **Context Provider for shared profile state** as possible examples. The team may instead select patterns from Server or AI once those parts are implemented.

For each selected pattern, add:

1. File, class, or module where it is implemented.
2. The problem it solves and why it was chosen over alternatives.
3. The benefit in this project.
4. A short snippet of the core logic.
5. The roles of its key components.

## 3. Information Still Needed

- Confirmed system-level architecture and interface contracts for RN ↔ Server and Server ↔ AI.
- Server and AI component designs, dependencies, implementation choices, and rationale.
- Any database schema or ER diagram **if** the Server uses a database.
- End-to-end data flow, including where photos and results are stored and processed.
- The team's rationale for RN layer boundaries and at least two implemented design patterns for Iteration 5.

<!-- Keep testing plans and results in separate Testing Documentation. Export the Wiki page to PDF for each iteration submission. -->
