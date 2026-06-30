
### What “infra” means in a Flutter (or any) code‑base  

| Term | Typical purpose | What you’ll usually find inside |
|------|-----------------|--------------------------------|
| **infra** (short for *infrastructure*) | Holds the low‑level, platform‑specific or external‑system plumbing that the rest of the app depends on. It is the bridge between **domain / business logic** and the outside world. | • API clients (Retrofit, Dio, http wrappers)  <br>• Database / persistence helpers (sqflite, Hive, Drift, Moor, shared_preferences)  <br>• Dependency‑injection containers (GetIt, Riverpod providers, injectable)  <br>• Platform channels (MethodChannel, EventChannel)  <br>• Logging, analytics, crash‑reporting SDKs  <br>• Authentication SDK wrappers (FirebaseAuth, OAuth, etc.) |
| **core** (or **services**) | Usually a collection of **pure, reusable utilities** that are not tied to a concrete external system. They are often *domain‑agnostic* helpers. | • Constants, enums, extensions, generic utilities (string/date formatters, validators)  <br>• Base classes / mixins (e.g., `BaseViewModel`, `BaseRepository`)  <br>• Simple abstractions that can be swapped (e.g., an abstract `AuthRepository` interface) |
| **src** (or **features**) | The “business” part of the app – UI, state‑management, feature‑specific code. | • Screens / pages, widgets  <br>• Feature‑specific state (Bloc, Riverpod, Provider, etc.)  <br>• Feature‑specific repositories that *use* infra implementations |

#### Why you often see an **infra** folder

1. **Separation of concerns** –  
   Keeping all external‑system code in one place makes it obvious what parts of the app are *hard‑to‑test* or *environment‑specific*.  

2. **Testability** –  
   When the rest of the app depends only on **abstractions** (interfaces) defined elsewhere (often in `core/domain`), the concrete infra implementations can be swapped out with fakes/mocks in unit tests.

3. **Replaceability / Portability** –  
   If you later decide to change the HTTP client, switch from SQLite to Hive, or move from Firebase to another backend, you only need to touch the infra layer; the higher layers stay untouched.

4. **Clear ownership** –  
   Developers know that anything that talks to the network, disk, or native platform lives under `infra`. This reduces accidental coupling (e.g., a UI widget directly calling `http.get`).

#### How it differs from **core/services**

| Aspect | `core / services` | `infra` |
|--------|-------------------|---------|
| **Coupling** | Ideally **platform‑agnostic**; pure Dart utilities, generic abstractions, or domain‑level services that can be reused across projects. | **Platform‑specific**; concrete implementations that depend on third‑party packages, native code, or external APIs. |
| **Testability** | Usually easy to unit‑test because they contain no side‑effects. | Requires integration tests or mocks because they perform I/O. |
| **Responsibility** | “What the app *needs* to do” (e.g., `AuthService` interface, `CacheManager` generic API). | “How the app *does* it” (e.g., `FirebaseAuthService`, `DioApiClient`). |
| **Location in the dependency graph** | Upper‑layer (or middle‑layer) – consumed by **features** and sometimes by **infra** (when infra implements an abstract service). | Bottom‑layer – implements the contracts defined elsewhere (often in `core/domain` or `core/services`). |

A common pattern is:

```
core/
 └─ domain/
      ├─ repositories/
      │     └─ abstract_user_repository.dart   <-- interface
      └─ services/
            └─ abstract_auth_service.dart      <-- interface

infra/
 └─ data/
      ├─ repositories/
      │     └─ user_repository_impl.dart      <-- implements abstract_user_repository
      └─ services/
            └─ firebase_auth_service.dart     <-- implements abstract_auth_service
```

The **features** (or `src`) layer then depends only on the *abstract* contracts from `core`, while the concrete implementations live under `infra` and are wired together (via DI) at the app’s composition root (often in `main.dart` or a dedicated `di/` folder).

---

### TL;DR

* **Infra = concrete plumbing** (network, DB, native channels, third‑party SDKs).  
* **Core/services = reusable, platform‑agnostic abstractions** (interfaces, generic helpers).  
* Keeping them separate improves testability, replaceability, and makes the overall architecture easier to reason about.

Feel free to ask where a particular piece of code (e.g., a Dio client, a Riverpod provider, a shared‑preferences helper) should live, and we can map it to the right folder in a “good‑practice” layout.