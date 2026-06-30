
 I understand your issue with `envied`. When you change `useConstantCase` from `false` to `true`, you need to properly clean and rebuild. Here's the proper way to handle this:

## Proper Clean Build Process

```bash
# 1. Clean all generated files
dart run build_runner clean

# 2. Delete the .g.dart files manually (if clean doesn't catch them)
find . -name "*.env.g.dart" -type f -delete

# 3. Build with delete-conflicting-outputs
dart run build_runner build --delete-conflicting-outputs
```

## One-Liner Solution

```bash
dart run build_runner clean && dart run build_runner build --delete-conflicting-outputs
```

## If Issues Persist

Check if there are cached build artifacts:

```bash
# Remove .dart_tool completely
rm -rf .dart_tool/

# Also check example folder if it has its own
rm -rf example/.dart_tool/

# Then rebuild
dart run build_runner build --delete-conflicting-outputs
```

## Pro Tip: Use a Script

Create a `rebuild.sh` (or `rebuild.bat` for Windows):

```bash
#!/bin/bash
echo "Cleaning envied builds..."
dart run build_runner clean
find . -name "*.env.g.dart" -delete 2>/dev/null
echo "Rebuilding with constant case..."
dart run build_runner build --delete-conflicting-outputs
echo "Done!"
```

---

**Why this happens**: `build_runner` caches build outputs based on input file hashes. When you only change the annotation option (`useConstantCase: true/false`), it doesn't always detect that as a "change" requiring regeneration. The `clean` command forces a fresh build.