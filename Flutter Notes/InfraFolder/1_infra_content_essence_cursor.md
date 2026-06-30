
Infra = "anything touching external systems/dependencies

---

I'll explain the typical role and contents of an **infra** folder in Flutter project architecture based on common practices:

## Infra Folder - Purpose & Organization

### **What "Infra" Represents**
The **infra** (infrastructure) folder contains the **technical implementation details** of how your app interacts with external systems and handles low-level concerns. It's about "how things work" rather than "what the app does."

### **Typical Contents**

**1. Data Sources**
- API clients and HTTP implementations
- Database adapters (SQLite, Hive, etc.)
- Remote data sources (REST, GraphQL clients)
- Local data sources (local storage implementations)

**2. External Service Integrations**
- Third-party SDK wrappers
- Analytics implementations
- Crash reporting setup
- Push notification handlers
- Authentication providers (OAuth, Firebase Auth)

**3. Network Layer**
- HTTP interceptors
- Network connectivity checkers
- Request/response transformers
- API endpoint configurations

**4. Persistence Layer**
- Cache implementations
- Database schemas/migrations
- Storage adapters

**5. Platform-Specific Implementations**
- Platform channels
- Native bridge code
- Platform-specific adapters

### **How It Fits in the Architecture**

```
lib/
├── core/          → Business-agnostic utilities, base classes, constants
├── shared/        → Reusable UI components, widgets, common models
├── infra/         → Technical implementation of data access & external systems
├── domain/        → Business logic, entities, use cases (pure Dart)
└── features/      → Feature modules with their presentations
```

### **Key Principles**

**Separation of Concerns:**
- `domain/` = what (business rules, no dependencies)
- `infra/` = how (implementation details, external dependencies)
- `core/` = foundation (utilities everyone needs)
- `shared/` = reusable pieces (UI components, common types)

**Dependency Direction:**
- Domain should NOT depend on infra
- Infra implements interfaces defined in domain
- This follows Clean Architecture / Hexagonal Architecture patterns

### **Example Structure**

```
infra/
├── api/
│   ├── dio_client.dart          → HTTP client setup
│   └── interceptors/            → Auth, logging interceptors
├── datasources/
│   ├── auth_remote_datasource.dart
│   └── user_local_datasource.dart
├── repositories/                → Concrete repository implementations
│   └── user_repository_impl.dart
├── services/
│   ├── firebase_service.dart
│   └── analytics_service.dart
└── persistence/
    ├── hive_adapter.dart
    └── secure_storage.dart
```

### **When to Use Infra Folder**

Use it when you want to:
- Clearly separate business logic from technical details
- Make it easy to swap implementations (e.g., switch from REST to GraphQL)
- Follow Clean Architecture or similar patterns
- Keep domain layer pure and testable
- Organize external dependencies in one place

**Not all projects need an infra folder** - smaller apps might just use `data/` or `services/` directly. The infra folder is most valuable in medium-to-large projects following layered architecture patterns.

---

## Short Answer:

### What `infra/` holds:

1. **Foundation** → ApiClient, Storage, Database adapters
2. **Services using them** → Config fetcher, Analytics, Auth providers
3. **External integrations** → Third-party SDKs, platform channels

### Why?

**Infra = "anything touching external systems/dependencies"**

- API calls (remote) → infra
- Storage access (local) → infra  
- Third-party services → infra

### Rule of thumb:

- **Does it touch I/O, network, storage, or external APIs?** → `infra/`
- **Pure logic/utilities with no external deps?** → `core/`

So yes, your app-wide config service belongs in `infra/` because it makes HTTP calls (external I/O).

**Infra isn't just primitives, it's the whole "external interaction layer."**

---

## App level infra vs Feature level repo

### The Distinction:

### **App-level `infra/`**
```
infra/
  api/
    api_client.dart  ← Shared HTTP tool
```
→ **Provides the tools** (ApiClient, Storage, etc.)

### **Feature-level `data/`**
```
features/
  home/
    data/
      repositories/
        home_repository.dart  ← Uses ApiClient
      datasources/
        home_remote_datasource.dart
```
→ **Uses the tools** for feature-specific API calls

---

## Why This Works:

**`infra/`** = Shared infrastructure across **ALL features**
- Generic HTTP client
- Storage adapters  
- Platform channels

**`feature/data/`** = Feature-specific data access
- Uses ApiClient from infra
- Makes feature-specific API calls
- Feature stays self-contained

---

## Rule:

✅ **Feature repo uses ApiClient (from infra) to make HTTP calls**  
❌ **Feature repo doesn't create its own HTTP client**

**Your approach is correct!** Feature data layer uses shared infra tools. Perfect architecture. 👌