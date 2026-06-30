Cursor 

Ah! **Perfect example** - this is EXACTLY what infra is for!

## Platform-Specific Auth Example

```
core/services/
  └── auth_service.dart          # Abstract interface

infra/auth/                       # Auth implementations in infra!
  ├── auth_service_web.dart      # Web implementation
  ├── auth_service_mobile.dart   # Mobile implementation
  └── auth_service_factory.dart  # Factory to pick platform
```

## Why Auth Implementation Goes in Infra

**Infra = "How we connect to the outside world"**

Auth implementations live in infra because they:
- ✅ Call external APIs (web: OAuth redirect, mobile: biometrics)
- ✅ Use platform-specific packages (`flutter_secure_storage`, `js` interop)
- ✅ Handle platform channels
- ✅ Deal with different token storage mechanisms

## Think of It This Way

| Layer | Auth Concern |
|-------|--------------|
| **core/services/** | "App needs to login/logout users" (WHAT) |
| **infra/auth/** | "Web uses OIDC redirect, Mobile uses in-app browser" (HOW) |

## Real Example

```dart
// core/services/auth_service.dart
abstract class AuthService {
  Future<User> login();  // Business contract
}

// infra/auth/auth_service_web.dart
class AuthServiceWeb implements AuthService {
  @override
  Future<User> login() {
    // Web-specific: redirect to OAuth provider
    window.location.href = oauthUrl;
  }
}

// infra/auth/auth_service_mobile.dart
class AuthServiceMobile implements AuthService {
  @override
  Future<User> login() {
    // Mobile-specific: launch in-app browser
    return FlutterWebAuth.authenticate(...);
  }
}
```

**TL;DR:** Infra isn't just "basic utilities" - it's **any implementation that touches external systems or platform-specific code**, including auth, user management, payments, etc. Core only has the abstract contracts.