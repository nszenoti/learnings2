https://www.kimi.com/chat/19b9cf01-5e52-8023-8000-09fe46af2efa

In Flutter/Dart, there are established naming conventions for abstract classes and their implementations. Since Dart uses abstract classes for interfaces (as it doesn't have a separate `interface` keyword), the patterns are slightly different from languages like Java or C#.

## **Core Naming Conventions**

### **1. Abstract Classes (Interfaces/Contracts)**

**Use descriptive, implementation-agnostic names:**
- `auth.dart` or `authentication.dart`
- `api_client.dart` (if it's specifically for API clients)
- `storage.dart`

**Common naming patterns:**
- **Simple noun**: `auth.dart`, `storage.dart`
- **Role-based**: `cache_provider.dart`, `logger_adapter.dart`
- **Function + type**: `http_client.dart`, `message_broker.dart`

### **2. Implementations**

**Suffix with implementation details:**
- `auth_impl.dart` - Generic implementation
- `firebase_auth.dart` - Implementation for Firebase
- `local_storage.dart` - Local storage implementation
- `secure_storage.dart` - Secure storage implementation

**File structure example:**
```
lib/
  services/
    auth.dart                    // Abstract class
    auth_impl.dart               // Default implementation
    firebase_auth.dart           // Firebase-specific
    mock_auth.dart               // For testing
```

## **2. Class Naming Inside Files**

### **Abstract Class:**
```dart
// auth.dart
abstract class Auth {
  Future<User> signIn();
  Future<void> signOut();
}

// OR more specific
abstract class AuthenticationService {
  // ...
}
```

### **Implementation:**
```dart
// firebase_auth.dart
class FirebaseAuth implements Auth {
  // Implementation
}

// secure_storage.dart
class SecureStorage implements Storage {
  // Implementation
}
```

## **3. Recommended Patterns for Your Examples**

### **Authentication:**
```
services/
  auth.dart                    // abstract class Auth
  auth_impl.dart               // class AuthImpl implements Auth
  firebase_auth_service.dart   // class FirebaseAuthService implements Auth
  mock_auth.dart              // class MockAuth implements Auth (for tests)
```

### **API Client:**
```
services/
  api_client.dart              // abstract class ApiClient
  dio_api_client.dart          // class DioApiClient implements ApiClient
  http_api_client.dart         // class HttpApiClient implements ApiClient
```

### **Storage:**
```
services/
  storage.dart                 // abstract class Storage
  local_storage.dart           // class LocalStorage implements Storage
  secure_storage.dart          // class SecureStorage implements Storage
```

## **4. Package-Level Conventions**

Look at popular Flutter packages for real-world examples:

- **`shared_preferences`**: Uses `SharedPreferences` (abstract), `SharedPreferencesAsync`/`SharedPreferencesWithCache` (impl)
- **`dio`**: `Dio` (main class), `DioMixin` (for extension)
- **`get_it`**: Simple, no suffixes - just clear separation

## **Key Takeaways**

1. **Keep abstract classes in base files**: `auth.dart`, `storage.dart`
2. **Use descriptive suffixes** for implementations: `_impl`, `_service`, `_provider`, `_adapter`
3. **Be consistent** within your project - pick one pattern and stick to it
4. **Avoid `I` prefix**: Dart convention avoids Java-style `IAuth` or `AuthInterface`
5. **Group by feature**: Keep related files together rather than separate `interfaces/` and `implementations/` folders

The most common and readable pattern is:
- **Abstract**: `auth.dart` → `abstract class Auth`
- **Impl**: `auth_impl.dart` → `class AuthImpl implements Auth`
- **Specific**: `firebase_auth.dart` → `class FirebaseAuth implements Auth`