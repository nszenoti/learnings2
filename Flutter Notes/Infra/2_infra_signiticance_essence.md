
**Significance in one line**: `core` defines _what_ your app needs; `infrastructure` provides _how_ it's done.

> **If a service depends on platform / web / SDK / JS / storage details → infra.** 
> **If it’s pure app orchestration with no platform knowledge → core/services.**

Perfect! Let's go **basic**:

## Infra is concerned with:

**"Talking to things OUTSIDE your Flutter app"**

That's it. Simply:

- **External APIs** → infra
- **Databases** → infra  
- **File system** → infra
- **Local storage** → infra
- **Platform channels** → infra
- **Third-party SDKs** → infra
- **Network calls** → infra

## So Why Auth in Infra?

Because auth **talks to external systems**:
- Calls authentication API ✓
- Stores tokens in secure storage ✓
- Uses platform-specific auth (biometrics) ✓

**Auth SERVICE (interface)** = core/services/ (defines contract)  
**Auth IMPLEMENTATION** = infra/ (actually talks to external auth server)

## Core vs Infra - The Simplest Rule

| Core | Infra |
|------|-------|
| Business rules | External communication |
| What app needs to do | How to talk to outside world |
| Pure Dart code | Uses external packages/APIs |

## Example

```dart
// core/services/ - Pure business logic
abstract class AuthService {
  Future<bool> login(email, password);  // No external dependency
}

// infra/ - Talks to outside world
class AuthRepository implements AuthService {
  final http.Client client;  // External package!
  
  Future<bool> login(email, password) {
    return client.post('https://api.com/login');  // External API!
  }
}
```

**Infra = Gateway to the external world, regardless of feature.**

Clear now?