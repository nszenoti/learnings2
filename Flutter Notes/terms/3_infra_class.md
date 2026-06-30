
https://chat.z.ai/c/56633629-d809-4643-b152-92540efc5661

# Understanding "Infra" in Software Architecture

## What is "Infra"?

"Infra" is short for "infrastructure" - in software architecture, it refers to the foundational code that enables your application to function but isn't directly related to business logic.

## Infra vs. Services vs. Models

- **Models**: Represent your data structures and business entities
- **Services**: Typically contain business logic or orchestrate operations
- **Infra**: The underlying technical components that make things work

Think of it like building a house:
- Models = The rooms and their purpose
- Services = How you use the rooms (cooking in kitchen, sleeping in bedroom)
- Infra = The plumbing, electrical wiring, and foundation

## Common Examples of Infra Components

- API clients
- Database connections
- Caching mechanisms
- Logging systems
- Network connectivity handlers
- Authentication token management
- External SDK integrations

## Why Separate Infra?

1. **Clarity**: Makes it clear what's business logic vs. technical implementation
2. **Reusability**: Infra components can often be reused across different parts of your app
3. **Testability**: Easier to mock or replace when testing business logic
4. **Maintenance**: Technical changes don't affect business logic

## Folder Structure Example

```
lib/
├── core/
│   ├── models/          # Data models
│   ├── services/        # Business logic
│   ├── infra/           # Infrastructure components
│   │   ├── api/         # API clients
│   │   ├── cache/       # Caching implementation
│   │   └── storage/     # Local storage
│   └── usecases/        # Business operations
```

## When to Use Infra

Use an infra folder when you have:
- Low-level technical implementations
- Code that interacts with external systems
- Components that might be swapped out (e.g., changing from one API client to another)

In your Flutter app, your `api_client` and the proposed `AuthConfigApi` would fit well in a `core/infra/api/` structure, as they're technical components that enable API communication but don't contain business logic themselves.


### Auth vs Storage Service

Yes, that's a perfect way to think about it:

- **AuthService** (in `services`): Contains the business logic of authentication (e.g., login flow, logout, managing user state). It *uses* other components to do its job.

- **Storage Service** (in `infra`): Is the low-level technical implementation of *how* data is saved/retrieved (e.g., wrapping `SharedPreferences` or `SecureStorage`). It doesn't know *why*, only *how*.

In short: `AuthService` would call the `Storage` (infra) component to save a token.

Think of it this way:

- **Infra Layer**: Generic, reusable technical components (API clients, storage, caching)
- **Services Layer**: Feature-specific business logic (AuthService, PaymentService)

---



You've hit on the exact point that causes confusion! Let's clarify.

Think of it this way:

**Infra is the raw tool. Services are the skilled worker using the tool.**

- **Infra (`core/infra`):** The *how*. The technical details.
    - `SecureStorage`: Knows *how* to save a string securely on iOS/Android.
    - `ApiClient`: Knows *how* to make an HTTP request.
    - `BiometricPrompt`: Knows *how* to show a fingerprint/face ID prompt.

- **Services (`core/services`):** The *what* and *why*. The business logic.
    - `AuthService`: Knows *what* a login flow is and *why* it needs to save a token. It *uses* the tools from infra to get the job done.

**So, for your `AuthService`:**

1.  Its **purpose** is to manage authentication (a business concept).
2.  To do this, it **depends on** infrastructure components:
    - It uses an `ApiClient` (infra) to call the login API.
    - It uses a `SecureStorage` (infra) to save the token.
    - It might use a `BiometricPrompt` (infra) for a login step.

Because `AuthService` is **orchestrating** these infra components to achieve a business goal, it belongs in `core/services`.

**Simple Rule of Thumb:**
- If the class's main job is to **interact with the outside world** (network, disk, platform APIs), it's **Infra**.
- If the class's main job is to **combine these interactions into a meaningful business action**, it's a **Service**.