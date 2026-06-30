
```bash
#!/bin/bash

echo "🔍 Flutter Dependency Health Check"
echo "=================================="
echo ""

# Colors for output
RED='\033[0;31m'
YELLOW='\033[1;33m'
GREEN='\033[0;32m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# 1. Check Flutter version
echo "${BLUE}📱 Flutter Version:${NC}"
flutter --version | head -n 1
echo ""

# 2. Check for outdated packages
echo "${BLUE}📦 Checking for outdated packages...${NC}"
flutter pub outdated > /tmp/outdated.txt 2>&1

if grep -q "All your dependencies are up to date" /tmp/outdated.txt; then
    echo "${GREEN}✅ All dependencies are up to date${NC}"
else
    echo "${YELLOW}⚠️  Outdated packages found:${NC}"
    cat /tmp/outdated.txt
fi
echo ""

# 3. Get full dependency tree
echo "${BLUE}🌳 Analyzing dependency tree...${NC}"
flutter pub deps --style=compact > /tmp/deps_tree.txt 2>&1

# 4. Check for version conflicts (dry run)
echo "${BLUE}🔄 Testing pub upgrade (dry run)...${NC}"
flutter pub upgrade --dry-run > /tmp/upgrade_test.txt 2>&1

if [ $? -eq 0 ]; then
    echo "${GREEN}✅ No conflicts detected${NC}"
    echo ""
    echo "Would update these packages:"
    cat /tmp/upgrade_test.txt | grep "Would change"
else
    echo "${RED}❌ CONFLICTS DETECTED!${NC}"
    cat /tmp/upgrade_test.txt | grep -A 10 "version solving failed"
fi
echo ""

# 5. Identify packages pinned by Flutter SDK
echo "${BLUE}📌 Flutter SDK Pinned Packages:${NC}"
flutter pub get 2>&1 | grep "pinned to version" || echo "None detected"
echo ""

# 6. Check for git dependencies
echo "${BLUE}🔗 Git Dependencies:${NC}"
grep -A 3 "git:" pubspec.yaml | grep -E "url:|path:|ref:" || echo "None found"
echo ""

# 7. Identify packages with major updates available
echo "${BLUE}⚡ Major Updates Available:${NC}"
cat /tmp/outdated.txt | awk '/Resolvable|upgradable/ {flag=1; next} /^$/ {flag=0} flag' | \
    awk '{if($2 != "—" && $4 != "—") print "  " $1 ": " $2 " → " $4}' | head -20
echo ""

# 8. Check for deprecated packages
echo "${BLUE}🚫 Checking for deprecated packages...${NC}"
grep -E "deprecated|discontin" /tmp/deps_tree.txt || echo "${GREEN}None found${NC}"
echo ""

# 9. Summary Report
echo "${BLUE}📊 SUMMARY${NC}"
echo "=================================="

# Count direct dependencies
DIRECT_DEPS=$(grep -c "^  [a-z]" pubspec.yaml || echo "0")
echo "Direct dependencies: $DIRECT_DEPS"

# Count total dependencies
TOTAL_DEPS=$(grep -c "├──\|└──" /tmp/deps_tree.txt || echo "0")
echo "Total dependencies (including transitive): $TOTAL_DEPS"

# Count outdated
OUTDATED=$(cat /tmp/outdated.txt | grep -c "→" || echo "0")
echo "Outdated packages: $OUTDATED"

# Check for overrides
OVERRIDES=$(grep -A 100 "dependency_overrides:" pubspec.yaml | grep -c "^  [a-z]" || echo "0")
if [ "$OVERRIDES" -gt 0 ]; then
    echo "${YELLOW}⚠️  Dependency overrides in use: $OVERRIDES${NC}"
fi

echo ""
echo "${GREEN}✅ Analysis complete!${NC}"
echo ""
echo "💡 Generated reports in /tmp:"
echo "   - outdated.txt (pub outdated output)"
echo "   - deps_tree.txt (full dependency tree)"
echo "   - upgrade_test.txt (upgrade simulation)"
```