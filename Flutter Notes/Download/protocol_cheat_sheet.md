
```
Download =
  Android → MediaStore → fallback legacy (≤ 28)
  iOS → Documents
  Web → Browser
```

```
Permission?
  Android ≤ 28 → Yes
  Android 29+ → No
  iOS → Never
  Web → Never
```

**Android**
- API 29+: `media_store` package → save to Downloads (no permission)
- API ≤28: `path_provider` → `/storage/emulated/0/Download/` (needs storage permission)

**iOS**
- `path_provider` → `getApplicationDocumentsDirectory()` (Files app accessible, no permission)

**Web**
- Browser download via `dart:html`

**Packages might be needed**

- `media_store: ^1.0.0` (Android)
- `path_provider: ^2.1.1`
- `permission_handler: ^11.1.0` (Android ≤28 only)
- `device_info_plus: ^9.1.2` (check API level)

---
```
lib/
 └── download/
     ├── file_download_service.dart      // Public API
     ├── download_request.dart           // Domain model
     ├── download_result.dart
     ├── platform/
     │    ├── android_download.dart      // MediaStore + legacy
     │    ├── ios_download.dart          // Files app (Documents)
     │    └── web_download.dart          // Browser download
     └── internal/
          ├── permission_handler.dart    // Android only
          └── platform_detector.dart
```
