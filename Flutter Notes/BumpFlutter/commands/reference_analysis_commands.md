
```
# Full analysis
flutter pub outdated && flutter pub upgrade --dry-run

# Dependency tree
flutter pub deps --style=compact

# Check for conflicts
flutter pub get 2>&1 | grep -i "conflict\|solving failed"

# Find SDK pinned packages
flutter pub get 2>&1 | grep "pinned"

# Test upgrade without changes
flutter pub upgrade --dry-run

# Check for git dependencies
grep -A 3 "git:" pubspec.yaml

# Find overrides
grep -A 20 "dependency_overrides:" pubspec.yaml
```