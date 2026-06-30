
## The Correct Setup for Each Pattern

### **1. Provider (Above MaterialApp)**
```dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        Provider.value(value: AuthService()),
        Provider.value(value: ApiClient()),
      ],
      child: const MyApp(),
    ),
  );
}

// In any widget/repo/bloc:
final authService = context.read<AuthService>(); // Explicit dependency
```

### **2. Riverpod (ProviderScope)**
```dart
void main() {
  runApp(
    ProviderScope(
      child: const MyApp(),
    ),
  );
}

// provider.dart
final authServiceProvider = Provider((ref) => AuthService());

// In widget/repo/bloc:
final authService = ref.watch(authServiceProvider);
```

### **3. GetIt (Global, but inject manually)**
```dart
// locator.dart
final getIt = GetIt.instance;

void setupLocator() {
  getIt.registerSingleton(AuthService());
  getIt.registerSingleton(ApiClient());
}

void main() {
  setupLocator();
  runApp(const MyApp());
}

// In your bloc constructor:
class AuthBloc {
  AuthBloc({AuthService? authService}) 
    : authService = authService ?? getIt<AuthService>();
}
```

---

### **Key Difference: Test Isolation**

```dart
// Provider/Riverpod tests:
testWidgets('...', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [authServiceProvider.overrideWithValue(MockAuthService())],
      child: MyApp(),
    ),
  );
  // Test has its OWN isolated service instance
});

// GetIt tests:
setUp(() => getIt.registerSingleton(MockAuthService()));
tearDown(() => getIt.reset()); // MUST clean up global state!
```

**Verdict**: Provider/Riverpod create **scoped dependency trees**. GetIt creates **global memory state** that leaks across tests.