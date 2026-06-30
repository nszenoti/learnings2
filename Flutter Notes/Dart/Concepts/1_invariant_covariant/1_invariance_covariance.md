https://chatgpt.com/c/694a8329-5ecc-8320-a680-d92ffdcc8f7d

### **Invariance of generic types** (or **generic type invariance**)

Even if:

```dart
String ⊂ Object
```

if does not mean: 
```dart
Map<String, dynamic> ⊂ Map<Object?, Object?>
```

Example:
```dart
Map<Object?, Object?> raw = {};
Map<String, dynamic> typed = raw; // ❌ not allowed
// or 

final casted = raw as Map<String, dynamic> // ✅ compiles ❌ runtime TypeError 👉 Reason: **generic type invariance**
```

#### Why Dart chose invariance 🧠
Imagine Dart allowed this:
```dart
Map<Object?, Object?> raw = {};
Map<String, dynamic> typed = raw;

typed['x'] = 42;   // valid for Map<String, dynamic>
raw[100] = 'oops'; // also valid for Map<Object?, Object?>
```
Now `typed` contains a non-String key → 💥 type system broken.

| Term           | Meaning                                     |
| -------------- | ------------------------------------------- |
| **Invariance** | `Generic<A>` ≠ `Generic<B>` even if `A ⊂ B` |
| Covariance     | Allows substitution in one direction        |
| Contravariance | Reverse direction                           |
| Reification    | Generics exist at runtime (Dart has this)   |
>Dart collections (`List<T>`, `Map<K, V>`) are **invariant**.

---
#### Why `Map.from()` works then?
Because it **creates a new Map** and checks each entry
This is **conversion**, not casting

#### **One-line mental model** 🧩

>**Casting is lying to the compiler**
>**Conversion is proving it at runtime**

--- 

Shortly:

> **Generic type invariance applies to all generics, but collections (`List`, `Map`, `Set`) are where you hit it most because they are read–write containers.**

Non-collections (like `Iterable<T>`, function returns) may be **covariant**, but **mutable collections stay invariant** for safety.