
```
Pure computation (no external deps) → Static (FileUtils)
Wraps external I/O/APIs (stateless) → Singleton (FilePickerService)
Has dependencies → DI/Instance
Has state → Singleton/DI
```

```
Does it have NO state and NO side effects?
  └─ YES → static utility class (e.g., MathHelper)
  └─ NO → Does it wrap I/O or have dependencies?
         └─ YES → Define interface → Inject via DI
                  └─ Need single instance? → Register as singleton LIFETIME in DI container
                  └─ Per-request state? → Use scoped lifetime
         └─ NO → Likely a domain/model object → Transient or scoped via DI
```


 I understand the confusion — both patterns handle "no shared state" similarly, but the **intent and usage context** differ. Here's a clear mental model:

---

## Decision Tree

```
Does it wrap an external dependency or I/O?
    ├── YES → Singleton Service (testable, swappable, mockable)
    └── NO → Is it pure computation/logic?
            ├── YES → Static Utility (math, formatting, validation)
            └── NO → Simple helper? → Static or top-level function
```

---

## Concrete Examples

| Static Utility | Singleton Service |
|---------------|-----------------|
| `DateFormatter.format()` | `FilePickerService.pickFile()` |
| `StringUtils.capitalize()` | `ApiClient.get()` |
| `MathUtils.clamp()` | `LocalDatabase.query()` |
| `ColorHex.toRgb()` | `NotificationManager.show()` |

**Key distinction:** Services talk to the **outside world** (filesystem, network, hardware). Utilities are **self-contained logic**.

---

## Why Static Fails for Services (Even Stateless Ones)

```dart
// Static version - testing nightmare
abstract final class FilePickerUtil {
  static Future<File?> pickFile() async {
    final result = await FilePicker.platform.pickFiles(); // hardcoded dependency
    return result;
  }
}

// Test: How do you mock FilePicker.platform? 
// Answer: You can't without global monkey-patching hacks
```

```dart
// Singleton version - testable
class FilePickerService {
  static final FilePickerService _instance = FilePickerService._internal();
  factory FilePickerService() => _instance;
  FilePickerService._internal();

  FilePickerPlatform _platform = FilePicker.platform; // injectable

  void setPlatform(FilePickerPlatform mock) => _platform = mock; // test hook

  Future<File?> pickFile() => _platform.pickFiles();
}

// Test: service.setPlatform(mockPlatform) — clean isolation
```

---

## Quick Reference

| | Static Utility | Singleton Service |
|--|---------------|-------------------|
| **Has state?** | No | No (or minimal) |
| **External deps?** | No | Yes |
| **Needs mocking?** | No | Yes |
| **DI friendly?** | No | Yes |
| **Can have config later?** | Painful refactor | Just add fields |

---

## Your Case

Your file picker wrapper = **Service** (wraps `file_picker` package)

→ Use **Singleton** even with zero state today

The static option would paint you into a corner when you need to:
- Mock for widget tests
- Add `maxFileSize` config later
- Swap implementations (mobile vs web vs desktop)