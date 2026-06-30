
Your mental model captures some useful intuition, but it needs refinement—especially around **singletons** and **static classes**. Let's clarify with modern best practices.

## ✅ Refined Decision Framework

| Characteristic                     | Recommended Approach      | Why                                                                 |
|-----------------------------------|---------------------------|---------------------------------------------------------------------|
| **Pure computation**, no deps     | ✅ `static` utility class | Simple, stateless, no side effects. Testable without mocks.         |
| **Stateless wrapper** (I/O/API)   | ⚠️ DI with singleton *lifetime* | Injected interface + single instance. **Not** a manual singleton.   |
| **Has dependencies**              | ✅ Dependency Injection   | Enables mocking, composition, and explicit contracts.               |
| **Has mutable state**             | ⚠️ DI with appropriate lifetime (scoped/singleton) | Avoid global state. Manage lifecycle explicitly via DI container. |

## 🔑 Critical Clarifications

### 1. Static ≠ Singleton — They Solve Different Problems
- **`static` classes**: Global *compile-time* access. No instantiation. Hard to mock/test. Use **only** for pure utilities (e.g., `MathUtils`, `StringUtils`).
- **Singleton pattern**: Runtime-enforced single instance. Often implemented with global access (`Instance` property). **Still hard to test** and hides dependencies.

> 💡 Modern alternative: Use **DI with singleton lifetime** (e.g., `services.AddSingleton<IFileService, FileService>()` in .NET). You get one instance *without* global/static access.

### 2. "Stateless wrapper around I/O" → Still Needs DI
Your example: `FilePickerService` wrapping file I/O.

❌ **Bad**: Static class or manual singleton
```csharp
// Hard to test — can't mock file system
public static class FilePickerService { 
    public static string Read(string path) => File.ReadAllText(path);
}
```

✅ **Good**: Injected interface with singleton lifetime
```csharp
public interface IFileService {
    string Read(string path);
}

// Registered as singleton in DI container
public class FileService : IFileService {
    public string Read(string path) => File.ReadAllText(path);
}

// Consumer gets it via constructor
public class DocumentProcessor {
    public DocumentProcessor(IFileService fileService) { ... }
}
```
→ Testable (mock `IFileService`), explicit dependencies, no hidden globals.

### 3. Mutable State + Singleton = Danger Zone
Singletons with state create:
- Hidden coupling between components
- Concurrency bugs (thread-safety nightmares)
- Brittle tests (state leaks between test cases)

✅ **Better**: Use DI with appropriate lifetime:
- `Scoped` for request-bound state (e.g., web request)
- `Singleton` lifetime *only* for truly global, immutable/read-only state
- Never use singleton lifetime for user-specific or transactional state

## 🧭 Practical Decision Flowchart

```
Does it have NO state and NO side effects?
  └─ YES → static utility class (e.g., MathHelper)
  └─ NO → Does it wrap I/O or have dependencies?
         └─ YES → Define interface → Inject via DI
                  └─ Need single instance? → Register as singleton LIFETIME in DI container
                  └─ Per-request state? → Use scoped lifetime
         └─ NO → Likely a domain/model object → Transient or scoped via DI
```

## 🚫 When to Avoid Singletons (Manual Pattern)

Avoid manual singletons (`public static Instance`) when:
- You need to mock it in tests
- It has dependencies (violates Single Responsibility)
- It holds mutable state shared across contexts
- You might need multiple instances later (e.g., multi-tenant apps)

## ✅ Bottom Line

| Pattern                     | Use When...                                      | Avoid When...                     |
|----------------------------|--------------------------------------------------|-----------------------------------|
| `static` class             | Pure, stateless utilities (no I/O, no deps)      | Any I/O, state, or testability needed |
| Manual Singleton pattern   | Almost never (legacy systems only)               | Modern apps with DI containers    |
| DI + singleton lifetime    | Truly global service needing one instance        | Mutable per-user/request state    |
| DI + transient/scoped      | Default for most services                        | —                                 |

> 💡 **Rule of thumb**: If you're tempted to write `public static Instance`, ask: *"Could this be injected instead?"* → 95% of the time, **yes**.

Your intuition about "pure = static" is correct. But for anything involving I/O, state, or dependencies—**favor DI over both static and manual singletons**. Modern frameworks make this easy and pay off massively in testability and maintainability.