
```dart
void main() async {
  runApp(const MaterialApp(home: AppBootstrapScreen())); // Show splash
  
  try {
    final config = await ConfigApi.fetchOidcConfig();
    final authService = await AuthService.initialize(config);
    GetIt.I.registerSingleton(authService);
  } catch (e) {
    // Handle no-config scenario, maybe run public-only mode
  }
  
  // Transition to real app (no second runApp)
  runApp(MyAppWithRealScreens());
}
```

