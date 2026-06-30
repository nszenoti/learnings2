
**`TokenManager` orchestrates a *service* (Storage), not a use case.**

**Location: `core/managers/token_manager.dart`**

**Why not infra:**
- It's **business logic** deciding *how* to manage tokens (memory vs. storage)
- **Use Cases** (`LoginUser`, `GetProfile`) live in `features/domain` and *use* `TokenManager`
- **Services** (Storage, API) live in `infra` and are *used by* `TokenManager`

**Dependency:**
`features` → `core/managers/TokenManager` → `core/abstracts/StorageService` ← `infra/storage/SharedPrefsStorage`

**Rule**: Logic that **orchestrates** belongs in `core`. Only **implementations** belong in `infra`.

---
ANOTHER VIEW

That is an excellent and very sharp observation! You're absolutely right that the `TokenManager` is orchestrating a process—it's coordinating the saving, retrieving, and deleting of a token using a `StorageService`.

This gets to the heart of a subtle but crucial distinction in Clean Architecture. Let's break it down.

### The Key Question: What is being orchestrated?

The difference lies in the **purpose and scope** of the orchestration.

1.  **Use Case Orchestrator (in Core/Features):**
    *   **Purpose:** To fulfill a **user-facing business requirement** or a "user story."
    *   **Scope:** It orchestrates high-level application rules. It answers the question, "What steps does the application take to achieve a business goal?"
    *   **Example:** A `LoginUseCase` orchestrates the process of: "Validate input -> Call API -> If successful, save the token -> Update UI state." It depends on *abstractions* like an `AuthRepository` or `AuthService`.

2.  **Service Orchestrator (in Infra):**
    *   **Purpose:** To fulfill a **technical implementation requirement**.
    *   **Scope:** It orchestrates low-level technical details. It answers the question, "How do we implement a specific piece of technology?"
    *   **Example:** A `TokenManager` orchestrates the process of: "Get token from storage -> Check if expired -> If expired, try to refresh -> If refresh fails, delete token." It depends on a *concrete implementation* like a `StorageService`.

Think of it like building a house:
*   The **Architect** (Use Case) creates the blueprint for the "Kitchen Feature." They decide you need a sink, stove, and refrigerator and how they relate to each other to fulfill the purpose of a kitchen. They don't care about the brand of the plumbing.
*   The **Plumber** (`TokenManager`) reads the architect's plan for the sink and orchestrates the pipes, valves, and faucets to make it work. They are an expert in the *implementation* of plumbing.

The `TokenManager` is the plumber. It's an expert in the *implementation* of token management. The `LoginUseCase` is the architect, deciding that logging in requires the "plumbing" of token management to be activated.