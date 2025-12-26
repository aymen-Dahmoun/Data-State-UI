# Data–State–UI (DSU) Architecture

## Definition

**Data–State–UI (DSU)** is a React and React Native architecture inspired by **MVVM** principles. It enforces a strict separation of concerns between **data fetching**, **application state management**, and **UI rendering**.

DSU orchestrates the flow of data from external APIs or WebSockets through a **reactive state layer** into the UI, making applications **modular, scalable, maintainable, and easy to debug**.

---

## Core Principles

### 1. Separation of Concerns

**Data Layer**

* Responsible only for fetching, posting, or subscribing to data
* Supports REST, GraphQL, WebSockets, etc.

**State Layer**

* Acts as the reactive orchestrator
* Holds, adapts, and synchronizes data between APIs and the UI

**UI Layer**

* Pure presentation layer
* Handles local UI state only
* Never performs data fetching or business logic

---

### 2. Reactive State

* State changes automatically propagate to the UI
* Can leverage:

  * **React Query** for async data fetching and caching
  * **Redux / Zustand** for global state management

---

### 3. Single Source of Truth

* All business logic, schema adaptation, and API transformations live in the **state layer**
* UI receives **ready-to-render models**, not raw API data

---

### 4. Testable and Maintainable

Each layer can be tested independently:

* **Data Layer** → Integration tests
* **State Layer** → Unit tests
* **UI Layer** → Snapshot / E2E tests

---

### 5. Extensible for Real-World Apps

* Handles token refresh flows
* Manages WebSocket reconnections
* Centralizes error handling and retries
* Scales naturally for ERP-like systems with multiple modules (users, orders, inventory, etc.)

---

## Architecture Overview

```
+-----------------+       +-----------------+       +----------------+
|                 |       |                 |       |                |
|   UI Layer      | <---> |  State Layer    | <---> |  Data Layer    |
|  (Components)   |       | (Stores, Hooks) |       | (API, WS)      |
|                 |       |                 |       |                |
+-----------------+       +-----------------+       +----------------+
```

### Layer Roles

* **UI Layer**: Handles presentation logic, forms, modals, and UI-only state
* **State Layer**: Manages global state, transforms API data, orchestrates side effects and WebSocket events
* **Data Layer**: Defines infrastructure (API services, WebSocket clients, schemas)

---

## Recommended Folder Structure

```
src/
│
├── api/                  # Data layer
│   ├── models/           # API DTOs or schemas
│   ├── services/         # Axios / WebSocket services
│   └── hooks/            # React Query or subscription hooks
│
├── state/                # State / orchestration layer
│   ├── stores/           # Redux / Zustand stores
│   ├── hooks/            # Business logic & reactive orchestration
│   ├── adapters/         # Map API models → UI models
│   └── selectors/        # Derived / computed state
│
├── ui/                   # Presentation layer
│   ├── components/       # Pure UI components
│   ├── screens/          # Pages / screens
│   └── hooks/            # UI-only hooks (local state)
│
└── shared/               # Shared utilities
    ├── types/
    ├── constants/
    └── utils/
```

---

## Responsibilities by Layer

| Layer     | Responsibilities                                                         | Allowed                              | Forbidden                        |
| --------- | ------------------------------------------------------------------------ | ------------------------------------ | -------------------------------- |
| **Data**  | API calls, WebSocket setup, DTOs                                         | Axios, fetch, React Query            | UI logic, state management       |
| **State** | Data transformation, orchestration, caching, side effects, token refresh | Redux/Zustand, React Query, adapters | Direct DOM/UI manipulation       |
| **UI**    | Rendering, local UI state, user interactions                             | React components, hooks              | API calls, global business logic |

---

## Example Scenarios

### Fetching Orders

* **API Layer**: `getOrders()` → returns DTOs
* **State Layer**: `useOrdersState()` → maps DTOs to UI models
* **UI Layer**: `<OrdersList />` → renders from state

---

### WebSocket Event

* **API Layer**: Establishes WebSocket connection and emits raw messages
* **State Layer**: Handles messages and updates the store
* **UI Layer**: Automatically re-renders based on state updates

---

### Token Expiration

* Axios interceptor refreshes REST tokens
* State layer refreshes WebSocket tokens and reconnects
* UI remains completely unaffected

---

### Form POST Request

* **UI Layer**: Validates UX-level input errors
* **State Layer**: Adapts form data to API DTO and submits request
* **UI Layer**: Reacts to success or failure via state

---

## Advantages of DSU

* Modular and scalable architecture
* Predictable and traceable data flow
* Easier debugging and reasoning
* Layer-specific testing strategies
* Well-suited for complex real-world systems (ERP, CRM, dashboards)
* Works seamlessly across **React Web** and **React Native**

---

## One‑Sentence Elevator Pitch

> **DSU** is an MVVM-inspired React architecture where the data layer handles fetching, the state layer orchestrates and adapts data, and the UI layer focuses purely on rendering—enabling scalable, modular, and maintainable applications.
