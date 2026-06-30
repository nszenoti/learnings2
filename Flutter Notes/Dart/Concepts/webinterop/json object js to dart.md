
When a JavaScript object with string keys arrives in Dart as a `JSObject` and you call `dartify()` on it, you get:

**`Map<Object?, Object?>`**

This is the official return type. However, in practice for your object with string keys, it will behave like a **`Map<String, dynamic>`** because:

- The keys remain strings (JavaScript object keys are always strings or Symbols)
- The values become `dynamic` (String, num, bool, etc.)

## Practical Usage

```dart
import 'dart:js_util' as js_util;

// After receiving the JSObject
var dartMap = js_util.dartify(jsObject);

// Safe approach - cast to the expected type:
Map<String, dynamic> tokens = Map<String, dynamic>.from(dartMap as Map);

// Access values:
String idToken = tokens['id_token'];
int expiresAt = tokens['expires_at'];
bool isExpired = tokens['expired'];
```

### Key Points:
1. **`dartify()` returns `Map<Object?, Object?>`** - This is the technically correct type
2. **In practice, it's `Map<String, dynamic>`** for JSON-like objects
3. **Don't rely on implicit casting** - Explicitly cast it to avoid runtime errors
4. For null safety, you may want `Map<String, dynamic>?` or handle potential null values

The newer `package:js` interop with `@JS` annotations might give you more type-safe alternatives, but with `dartify()`, `Map<Object?, Object?>` is what you officially get.