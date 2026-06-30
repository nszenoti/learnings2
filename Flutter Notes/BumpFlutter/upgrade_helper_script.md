
```bash
#!/bin/bash

echo "📦 Checking what pub upgrade would change..."
echo ""

# Save current state
cp pubspec.lock pubspec.lock.backup

# Show what would change
flutter pub upgrade --dry-run

echo ""
echo "💾 Your current pubspec.lock is backed up as pubspec.lock.backup"
echo ""
echo "To proceed: flutter pub upgrade"
echo "To compare after: diff pubspec.lock.backup pubspec.lock"
```

```
chmod +x check_upgrade.sh

./check_upgrade.sh
```

```bash

# Check current situation
flutter pub outdated

# Preview upgrade
flutter pub upgrade --dry-run

# If you already upgraded, check git

git diff pubspec.lock | grep -A1 -B1 "intl"
```