
I'll explain Flutter project structure best practices and the significance of the **infra** layer:

## High-Level Folder Structure

A well-structured Flutter project typically has:

```
lib/
├── core/           # Shared utilities, constants, base classes
├── shared/         # Shared UI widgets, themes, common components
├── features/       # Feature modules (domain-driven)
└── app/            # App-level setup (routes, app widget)
```

## Core vs Infra vs Services

### **Core** (`core/`)
Contains app-wide fundamentals:
- **models/** - Data models, entities
- **exceptions/** - Custom exception classes
- **constants/** - App constants, configs
- **utils/** - Helper functions, extensions
- **services/** - Abstract service interfaces (contracts)

### **Infra** (`infra/` or `infrastructure/`)
This is where **implementation details** live. Key distinction:

**Infra is about EXTERNAL dependencies and data access:**
- API clients (HTTP, REST, GraphQL)
- Database implementations (SQLite, Hive)
- Local storage (SharedPreferences, SecureStorage)
- Third-party SDK integrations
- Platform channels
- Data sources (remote/local)
- Repository implementations

### **Services** (in `core/services/`)
These are **abstract contracts/interfaces**:
- Define WHAT operations are available
- Business logic coordination
- Domain-level service contracts

## Where Does Infra Live?

Two common approaches:

### **Option 1: Top-level** (Clean Architecture)
```
lib/
├── core/
├── infra/          # Implementation layer
│   ├── api/
│   ├── database/
│   └── repositories/
└── domain/         # Business logic
```

### **Option 2: Inside features** (Feature-first)
```
lib/
├── core/
└── features/
    └── auth/
        ├── domain/        # Business logic, entities
        ├── infra/         # Data layer implementation
        └── presentation/  # UI
```

## Key Differences: Infra vs Services

| Aspect | Services | Infra |
|--------|----------|-------|
| **Purpose** | Business logic coordination | External communication |
| **Abstraction** | Interface/Contract | Concrete implementation |
| **Dependencies** | Domain entities | External APIs, packages |
| **Example** | `AuthService` (abstract) | `HttpAuthRepository` (concrete) |
| **Changes when** | Business rules change | API/database changes |

## Example Flow

```
Presentation Layer (UI)
    ↓
Services Layer (core/services/) - Abstract interfaces
    ↓
Infra Layer (infra/) - Concrete implementations
    ↓
External World (APIs, DB, Storage)
```

**Concrete Example:**
- `core/services/auth_service.dart` - Interface defining `login()`, `logout()`
- `infra/repositories/auth_repository.dart` - Implementation using HTTP client
- `infra/api/auth_api_client.dart` - Actual HTTP calls to backend

## Significance of Infra

1. **Separation of Concerns** - Business logic doesn't know about HTTP, JSON, or database details
2. **Testability** - Easy to mock infra layer for testing services
3. **Flexibility** - Swap implementations (REST → GraphQL) without changing business logic
4. **Dependency Rule** - Infra depends on core, never the reverse

## Practical Recommendation

For most Flutter projects:
- Keep **infra at the top level** if using Clean Architecture
- Put **abstract services in core/services/**
- Put **implementations in infra/** (or within feature folders for large apps)
- **Shared** folder is for UI components used across features

The key insight: **Services define contracts, Infra fulfills them with actual implementations dealing with external systems.**


---

```
lib/
├── core/
│   ├── models/          # Data entities
│   └── services/        # Abstract interfaces only
│       └── auth_service.dart  # abstract class
├── infra/               # Lives OUTSIDE core
│   └── api/
│       └── auth_api_client.dart  # implements using dio/http
```

