
## **When to Use `JSAny?` vs `JSObject?`**

| Declaration | JS Can Return | When to Use |
|-------------|---------------|-------------|
| **`JSAny?`** | `string \| number \| boolean \| object \| null \| undefined` | **Unknown/dynamic type** from JS |
| **`JSObject?`** | `{} \| [] \| function \| null \| undefined` | **Always an object** (dictionary, array, etc.) |
| **`JSString?`** | `string \| null \| undefined` | **Always a string** |
| **`JSArray<T>?`** | `Array<T> \| null \| undefined` | **Always an array** |

---

## **For Dictionary-Like Objects: Use `JSObject`**

```dart
// ✅ Correct: You know it's an object
@JS()
external JSObject getDictionary(); // Returns {key: "value"}

// ✅ Correct: Could be null
@JS()
external JSObject? getConfig(); // Returns {theme: "dark"} or null

// ❌ Wrong: Too vague
@JS()
external JSAny? getDictionary(); // Allows primitives like "hello"
```

---

## **Why It Matters for `dartify()`**

```dart
// With JSObject - you're guaranteed an object
JSObject obj = await getDictionary().toDart;
Map<Object?, Object?> map = obj.dartify() as Map<Object?, Object?>;

// With JSAny? - must check first
JSAny? maybeObj = await getSomething().toDart;
if (maybeObj.isA<JSObject>()) {
  JSObject obj = maybeObj as JSObject;
  Map<Object?, Object?> map = obj.dartify() as Map<Object?, Object?>;
} else if (maybeObj.isA<JSString>()) {
  String str = maybeObj.toDart;
}
```

**Key point**: `dartify()` is only available on `JSAny?` (and thus on `JSObject` through inheritance), but **using `JSObject` in your declaration makes your intent clear and prevents accidentally receiving a primitive**.

---

ref: https://chat.z.ai/c/99bc94ac-abd4-440e-9a49-b09bff7ccd69

| If the JavaScript function returns... | Use this Dart type... | Why? |
| :--- | :--- | :--- |
| **An object `{}` or an array `[]`** | **`JSObject`** | You are being specific and type-safe. |
| **A string, number, boolean, `null`, or `undefined`** | **`JSAny`** (or `JSString`, `JSNumber`) | These are primitives, not objects. |
| **A mix of types** (e.g., sometimes a string, sometimes an object) | **`JSAny`** | It's the only type that can hold anything. |

