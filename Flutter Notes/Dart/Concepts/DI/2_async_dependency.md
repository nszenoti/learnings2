
## 1 Register As Async Dependency 

```dart
final getIt = GetIt.instance;

Future<void> setupServiceLocator() async {
  // Register the AuthService as an async singleton
  getIt.registerSingletonAsync<IAuthService>(
    () => AuthService.initialize(),
  );
  
  // Wait for all async singletons to be initialized
  await getIt.allReady();
}
```

## 2 Create a proxy wrapper (ie lazy async getter)

```dart
class AuthServiceProxy {
  Future<AuthService>? _instance;
  
  Future<AuthService> get() async {
    return _instance ??= () async {
      final config = await ConfigApi.fetchOidcConfig();
      return await AuthService.initialize(config);
    }();
  }
}

// Usage:
final authService = await GetIt.I<AuthServiceProxy>().get();
```

