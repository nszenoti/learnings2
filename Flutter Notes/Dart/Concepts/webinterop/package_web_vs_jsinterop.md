
### 🔑 1. **When to Use Which Package?**

|Scenario|Recommended Approach|Why|
|---|---|---|
|**Access browser APIs**  <br>(`window`, `document`, `localStorage`, etc.)|✅ **`package:web`**  <br>`import 'package:web/web.dart';`  <br>`print(window.location.href);`|Modern, type-safe, Dart-idiomatic bindings. Actively maintained. Replaces `dart:html`.|
|**Call custom JS code**  <br>(your own JS functions/libs)|✅ **New JS Interop (Dart ≥3.0)**  <br>Use `package:js` **with modern patterns**:  <br>`@JS('myFunc') external int callJs(int x);`|Type-safe, no `allowInterop`, better error checking. _Not_ a separate `js_interop` package.|
|**Legacy projects**  <br>(Dart <3.0 or old codebases)|⚠️ Legacy `package:js`  <br>(`@JS()`, `allowInterop`, `js_util`)|Avoid for new code. Only use if migrating old projects.|
|**❌ `package:js_interop`**|**Do not use**|Experimental/unofficial package. Not maintained by Dart team. Confusion risk.|
