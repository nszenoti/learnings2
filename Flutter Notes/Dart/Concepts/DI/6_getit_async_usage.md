
Yes — **exactly that is the _intended_ usage** 👍  
But with **very strict discipline**.

---

## Short answer

✔ **Call `getAsync<T>()` once (or `allReady`)**  
✔ After that, **use `get<T>()` everywhere**

---

## Correct pattern

### Registration

```dart
getIt.registerLazySingletonAsync<AuthService>(() async {
  final api = getIt<ApiClient>();
  final token = await api.fetchToken();
  return AuthService(api, token);
});
```

### Bootstrap (ONE place only)

```dart
await getIt.getAsync<AuthService>();
// or await getIt.allReady();
```

### Usage everywhere else

```dart
final auth = getIt<AuthService>(); // safe now
```

---

## Important constraints (don’t skip)

### 🚨 1. You MUST await before any `get<T>()`

If someone does:

```dart
getIt<AuthService>(); // before getAsync finished
```

👉 runtime exception.

So:

- Do this in `main()` / app bootstrap
    
- Never inside widgets randomly
    

---

### 🚨 2. Don’t mix implicit readiness

Bad:

```dart
if (getIt.isRegistered<AuthService>()) ...
```

Good:

```dart
await getIt.allReady();
runApp(MyApp());
```

---

### 🚨 3. This is for **app-wide bootstrap only**

Good use cases:

- App config
    
- Feature flags
    
- Environment
    
- Static auth (machine auth)
    

Bad use cases:

- User login
    
- Token refresh
    
- Per-session data
    

(Your **SSO/user auth** usually falls in ❌)

---

## Clean-architecture lens (important for you)

Lazy async singleton = **global state at startup**

User auth = **runtime state**, not DI concern.

So prefer:

```text
DI → AuthService (sync)
AuthService → login() async
Bloc/Cubit → observes auth state
```

---

## Final guidance (memorize this)

> **`getAsync()` is a bootstrap API, not a runtime API**

If you’re calling `getAsync()` after app start → you’re misusing GetIt.

---

If you want next:

- I can show **exact `main()` bootstrap order**
    
- Or show **why Riverpod avoids this entire problem**