
```
lib/
 ├─ core/
 │   ├─ api/                  # Infra / remote API classes
 │   │   ├─ oidc_config_api.dart
 │   │   ├─ app_config_api.dart
 │   │   └─ http_client.dart
 │   ├─ services/             # App-level services (startup, bootstrap)
 │   │   └─ app_bootstrap_service.dart
 │   └─ models/               # Shared models used across features
 │       ├─ oidc_config.dart
 │       └─ app_config.dart
 │
 ├─ features/
 │   ├─ auth/
 │   │   ├─ data/
 │   │   │   └─ auth_repository.dart
 │   │   ├─ domain/
 │   │   │   └─ login_usecase.dart
 │   │   └─ presentation/
 │   │       └─ login_bloc.dart / login_screen.dart
 │   │
 │   └─ home/
 │       ├─ data/
 │       │   └─ home_repository.dart
 │       ├─ domain/
 │       │   └─ fetch_home_data_usecase.dart
 │       └─ presentation/
 │           └─ home_bloc.dart / home_screen.dart
 │
 └─ main.dart

```

---

Got it — let me clarify clearly.

You have:

```
lib/
 ├─ core/
 ├─ src/
 └─ shared/
```

And you’re wondering where **infra** fits.

---

## 1️⃣ What “infra” really means

**Infra (infrastructure)** = anything that handles **technical details / external systems**, e.g.:

- HTTP / API clients (`HttpClient`, `OidcConfigApi`)
    
- Local storage / DB access
    
- File system access
    
- External SDK wrappers
    

Basically, **how the app talks to the outside world**.

---

## 2️⃣ How it maps to your existing folders

- **core/** → app-wide services, models, configs
    
- **shared/** → UI widgets, constants, helpers
    
- **src/** → features, business logic (data → domain → presentation)
    
- **infra/** → can be inside `core/` or at top level if you prefer
    

So your API classes fit as:

```
lib/core/api/             ← your infra / remote classes
  ├─ http_client.dart
  ├─ oidc_config_api.dart
  └─ app_config_api.dart
```

You **don’t need a separate top-level `infra/` folder** unless you want to clearly separate **infrastructure from core logic**.

> In Flutter, it’s common to put API clients inside `core/api/` — that _is effectively your infra layer_.

---

If you want, I can **redraw your three-folder structure including where API/infra classes go** so it’s crystal clear. Do you want me to do that?