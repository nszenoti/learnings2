
Here's a concise engineering note on these architectural patterns:

## Static vs DI + Interface (Singleton)

| **Static** | **DI + Interface Singleton** |
|------------|------------------------------|
| Pure computation (math, string utils, formatting) | Has state (config, cache, auth tokens) |
| No side effects, deterministic output | Interacts with external systems (DB, network, file system) |
| Never needs mocking/testing isolation | Needs test doubles (mock API, fake DB) |
| Stateless helpers | May evolve to different implementations |

**Rule of thumb:** If you can't easily unit test a class that uses it without hitting real infrastructure, use DI + interface.

---

## ApiService vs Repository

| **ApiService** | **Repository** |
|----------------|----------------|
| Thin wrapper around HTTP calls (Retrofit/Axios) | Data manager coordinating multiple sources |
| Maps JSON ↔ DTOs | Decides: remote vs local vs cache |
| No business logic | Handles sync strategies, offline-first, data freshness |
| Single responsibility: network I/O | Single responsibility: data availability |

**When to use ApiService:** Simple apps, no offline needs, single data source

**When to use Repository:** 
- Multiple sources (REST + local DB + cache)
- Complex sync logic (refresh policies, conflict resolution)
- Need to hide data source details from ViewModels/Presenters

---

## Decision Framework

```
Does it touch the outside world?
├── No → Static (pure function)
└── Yes → Will you ever need to mock/test/fake it?
    ├── No → Singleton concrete class OK
    └── Yes → DI + Interface
        └── Multiple data sources or complex data logic?
            ├── No → ApiService injected
            └── Yes → Repository pattern
```

---

## Quick Examples

```kotlin
// Static - pure computation
object DateFormatter {
    fun format(timestamp: Long): String { ... }
}

// DI + Interface - needs mock for tests
interface UserApi {
    suspend fun getUser(id: String): User
}

// Repository - coordinates sources
class UserRepository(
    private val api: UserApi,
    private val db: UserDao,
    private val cache: Cache
) {
    fun getUser(id: String) = 
        cache.get(id) ?: db.get(id) ?: api.fetch(id).also { cache.put(it) }
}
```

**Core principle:** *Depend on abstractions, not concretions* — but don't over-abstract pure functions.