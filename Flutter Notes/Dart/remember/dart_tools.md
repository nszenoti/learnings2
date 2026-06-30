
 The `.dart_tool/` folder contains build caches and generated files. Here's how to properly handle it with `envied`:

## Clean `.dart_tool` Properly

```bash
# 1. Clean build_runner cache
dart run build_runner clean

# 2. Remove .dart_tool (root only, avoid example/)
rm -rf .dart_tool/build/

# 3. Rebuild
dart run build_runner build --delete-conflicting-outputs
```

## Targeted Clean (Avoids Example Folder)

Since you want to avoid the `example/` folder, don't delete root `.dart_tool` blindly. Instead:

```bash
# Only clean build cache, not entire .dart_tool
dart run build_runner clean

# Or manually delete specific cache folders
rm -rf .dart_tool/build/ .dart_tool/pub/bin/build_runner/

# Then rebuild
dart run build_runner build --delete-conflicting-outputs
```

## One-Liner (Safe)

```bash
dart run build_runner clean && rm -rf .dart_tool/build && dart run build_runner build --delete-conflicting-outputs
```

## What `.dart_tool` Contains

| Folder | Safe to Delete? | Purpose |
|--------|---------------|---------|
| `.dart_tool/build/` | ✅ Yes | Build cache (your issue) |
| `.dart_tool/pub/` | ⚠️ Partially | Pub cache & executables |
| `.dart_tool/package_config.json` | ❌ No | Package resolution |

## Nuclear Option (If Nothing Works)

```bash
# Delete only build-related caches
find . -path ./example -prune -o -name ".dart_tool" -type d -exec rm -rf {}/build \; 2>/dev/null

# Rebuild
dart run build_runner build --delete-conflicting-outputs
```

This finds all `.dart_tool` folders **except** in `example/` and deletes only the `build` subfolder.

---

**Bottom line**: `dart run build_runner clean` should handle `.dart_tool/build/` automatically, but if `envied` is stubborn, manual deletion of `.dart_tool/build/` is safe and effective.