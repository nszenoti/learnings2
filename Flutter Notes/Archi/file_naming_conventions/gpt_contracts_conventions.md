
https://chatgpt.com/c/695f7884-0c38-8324-b190-d6ecfa5c34a7

Yes — there **is a widely-accepted convention in Flutter/Dart**, and it’s much simpler than Java-style `impl/contract` splits.

### ✅ Dart / Flutter Convention (Idiomatic)

**1️⃣ Abstract = name the concept itself**

```dart
abstract class AuthService {}
abstract class ApiClient {}
abstract class TokenStorage {}
```

📁 **File names**

```
auth_service.dart
api_client.dart
token_storage.dart
```

👉 **No `interface`, `contract`, or `abstract_` in filenames**  
Dart treats `abstract class` as the interface.

---

**2️⃣ Implementations = suffix with implementation detail**

```dart
class FirebaseAuthService implements AuthService {}
class DioApiClient implements ApiClient {}
class SecureTokenStorage implements TokenStorage {}
class LocalTokenStorage implements TokenStorage {}
```

📁 **Files**

```
firebase_auth_service.dart
dio_api_client.dart
secure_token_storage.dart
local_token_storage.dart
```

---

### 📁 Folder Structure (Recommended)

```text
infra/
 ├─ auth/
 │   ├─ auth_service.dart        // abstract
 │   ├─ firebase_auth_service.dart
 │
 ├─ api/
 │   ├─ api_client.dart          // abstract
 │   ├─ dio_api_client.dart
 │
 ├─ storage/
 │   ├─ token_storage.dart       // abstract
 │   ├─ secure_token_storage.dart
 │   ├─ local_token_storage.dart
```

✅ **No separate `impl/` folder needed**  
Flutter community prefers **feature-based grouping**, not technical grouping.

---

### 🚫 What is NOT idiomatic in Flutter

❌ `auth_contract.dart`  
❌ `api_interface.dart`  
❌ `storage_impl.dart`  
❌ `impl/` folders (Java habit)

---

### 🧠 Why this works well

- Dart already has `abstract class`
    
- Shorter, cleaner imports
    
- Easy DI / mocking
    
- Matches Flutter, Riverpod, Bloc, Clean Architecture examples
    

---

### 🔑 Rule of Thumb

> **Abstract = WHAT**  
> **Implementation = HOW (technology-specific name)**

If you want, next I can:

- map this to **Clean Architecture layers**
    
- show **how to expose only abstract via barrel files**
    
- show **test/mocking naming conventions**