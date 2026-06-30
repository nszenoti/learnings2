
In Flutter/mobile context:

**Build config** — values baked in at compile time per build variant:

```dart
// dart-define at build time
flutter run --dart-define=GOOGLE_MAPS_KEY=AIza...

// accessed in code
const String mapsKey = String.fromEnvironment('GOOGLE_MAPS_KEY');
```

Different value for dev/beta/prod build. Nobody fills it at runtime.

**App config** — values loaded once at app start (before login), often from:

- A remote config endpoint (Firebase Remote Config, LaunchDarkly)
- A bundled `config.json`
- Environment-specific `.env` file

```dart
// fetched at app startup, before any user logs in
final config = await AppConfig.load();
smartBotKey = config.smartBotTenantApiKey;
```

---

**Why SmartBot fits here not in `HCSession`:**

`HCSession` is populated **after login** — you need the user's token, center ID etc. But SmartBot keys are the same regardless of who logs in. Fetching them requires no user identity.

```
App launch
  ↓
Load app config  ← SmartBot URLs/keys live here
  ↓
User logs in
  ↓
Build HCSession  ← org/center/token live here
```

---

For the example app none of this is wired — both are just hardcoded placeholders. That's why the guide flags them separately: "these need different wiring downstream, not just credential substitution."