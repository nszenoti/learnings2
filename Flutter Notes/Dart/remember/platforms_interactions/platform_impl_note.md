
### **TIP 1**

**Conditional imports in factory only.** Don't import all implementations.

```dart
// services/auth/auth_factory.dart
import 'auth_service.dart';
import 'auth_service_web.dart' if (dart.library.html) 'auth_service_web.dart';
import 'auth_service_mobile.dart' if (dart.library.io) 'auth_service_mobile.dart';

AuthService createAuthService() {
  if (kIsWeb) return AuthServiceWeb();
  return AuthServiceMobile();
}
```

This prevents compilation errors (e.g., `dart:html` on mobile) and makes dependencies explicit.