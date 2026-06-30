
```bash
#!/bin/bash

# Flutter Dependency Health Analyzer
# Flags suspicious packages before upgrade/migration
# Usage: ./flutter_deps_analyzer.sh

set -e

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
CYAN='\033[0;36m'
NC='\033[0m' # No Color

echo -e "${CYAN}╔════════════════════════════════════════════════════╗${NC}"
echo -e "${CYAN}║  Flutter Dependency Health Analyzer               ║${NC}"
echo -e "${CYAN}╚════════════════════════════════════════════════════╝${NC}\n"

# Check if in Flutter project
if [ ! -f "pubspec.yaml" ]; then
    echo -e "${RED}❌ Error: pubspec.yaml not found. Run this in your Flutter project root.${NC}"
    exit 1
fi

# Get Flutter version
FLUTTER_VERSION=$(flutter --version | head -n1)
echo -e "${BLUE}📋 Flutter Version:${NC} $FLUTTER_VERSION\n"

# Create temp files
TEMP_DIR=$(mktemp -d)
OUTDATED_FILE="$TEMP_DIR/outdated.txt"
DEPS_FILE="$TEMP_DIR/deps.txt"
CONFLICTS_FILE="$TEMP_DIR/conflicts.txt"

# Cleanup on exit
trap "rm -rf $TEMP_DIR" EXIT

echo -e "${YELLOW}⏳ Analyzing dependencies...${NC}\n"

# 1. Get outdated packages
echo "Running: flutter pub outdated --no-color"
flutter pub outdated --no-color > "$OUTDATED_FILE" 2>&1 || true

# 2. Get dependency tree
echo "Running: flutter pub deps"
flutter pub deps --style=compact > "$DEPS_FILE" 2>&1 || true

# ============================================
# ANALYSIS SECTION
# ============================================

echo -e "\n${CYAN}════════════════════════════════════════════════════${NC}"
echo -e "${CYAN}🔍 ANALYSIS RESULTS${NC}"
echo -e "${CYAN}════════════════════════════════════════════════════${NC}\n"

# ============================================
# 1. FLAG: Major Version Gaps
# ============================================
echo -e "${RED}🚨 FLAG 1: Packages with Major Version Gaps${NC}"
echo -e "${YELLOW}   (These may break after upgrade)${NC}\n"

awk '
BEGIN { in_table=0; major_count=0 }
/outdated/ { in_table=1; next }
/in date order/ { next }
/^$/ { next }
in_table && NF >= 6 {
    current = $3
    latest = $6
    package = $1
    
    # Extract major versions
    match(current, /^[0-9]+/, c); current_major = substr(current, RSTART, RLENGTH)
    match(latest, /^[0-9]+/, l); latest_major = substr(latest, RSTART, RLENGTH)
    
    # Flag if major version differs
    if (current_major != latest_major && latest_major != "") {
        printf "   📦 %-30s Current: %-10s Latest: %-10s Gap: v%s → v%s\n", 
               package, current, latest, current_major, latest_major
        major_count++
    }
}
END {
    if (major_count == 0) {
        print "   ✅ No major version gaps found\n"
    } else {
        print ""
    }
}
' "$OUTDATED_FILE"

# ============================================
# 2. FLAG: Discontinued Packages
# ============================================
echo -e "${RED}🚨 FLAG 2: Discontinued/Deprecated Packages${NC}\n"

DISCONTINUED_COUNT=0
while read -r line; do
    if echo "$line" | grep -qi "discontinued\|discontinued\|removed"; then
        echo "   ⚠️  $line"
        DISCONTINUED_COUNT=$((DISCONTINUED_COUNT + 1))
    fi
done < "$OUTDATED_FILE"

if [ $DISCONTINUED_COUNT -eq 0 ]; then
    echo -e "   ✅ No discontinued packages found\n"
fi

# ============================================
# 3. FLAG: Packages with Many Transitive Dependencies
# ============================================
echo -e "${RED}🚨 FLAG 3: Heavy Packages (Many Transitive Dependencies)${NC}"
echo -e "${YELLOW}   (These are more likely to cause conflicts)${NC}\n"

awk '
BEGIN { package=""; depth=0; counts=0 }
/^[^ ]/ { 
    if (package != "" && depth > 3) {
        printf "   📦 %-30s Transitive deps: %d+\n", package, depth
        counts++
    }
    package = $1
    depth = 0
    next
}
/^ / { depth++ }
END {
    if (counts == 0) {
        print "   ✅ No heavy packages detected\n"
    } else {
        print ""
    }
}
' "$DEPS_FILE" | head -20

# ============================================
# 4. FLAG: Potential Version Conflicts
# ============================================
echo -e "${RED}🚨 FLAG 4: Potential Version Conflicts${NC}\n"

CONFLICT_KEYWORDS=("conflict" "incompatible" "depends on" "because" "version solving")
CONFLICT_FOUND=0

if grep -qiE "$(IFS="|"; echo "${CONFLICT_KEYWORDS[*]}")" "$OUTDATED_FILE" 2>/dev/null; then
    grep -iE "$(IFS="|"; echo "${CONFLICT_KEYWORDS[*]}")" "$OUTDATED_FILE" | head -5 | while read -r line; do
        echo "   ⚠️  $line"
        CONFLICT_FOUND=1
    done
fi

if [ $CONFLICT_FOUND -eq 0 ]; then
    echo -e "   ✅ No obvious conflicts detected\n"
fi

# ============================================
# 5. FLAG: SDK Constraint Issues
# ============================================
echo -e "${RED}🚨 FLAG 5: SDK Constraint Warnings${NC}\n"

SDK_CONSTRAINTS=$(grep -E "sdk:|environment:" pubspec.yaml -A 5 || true)
if echo "$SDK_CONSTRAINTS" | grep -q "flutter: '>=3"; then
    echo -e "   ⚠️  Project uses Flutter SDK constraint. Check compatibility with target Flutter version.\n"
else
    echo -e "   ℹ️  No explicit Flutter SDK constraint found\n"
fi

# ============================================
# 6. FLAG: Null Safety Status
# ============================================
echo -e "${RED}🚨 FLAG 6: Null Safety Migration Status${NC}\n"

NULL_SAFETY_COUNT=$(grep -c "null safe" "$OUTDATED_FILE" 2>/dev/null || echo "0")
if [ "$NULL_SAFETY_COUNT" -gt 0 ]; then
    echo "   ⚠️  Some packages may not be null-safe:"
    grep "null safe" "$OUTDATED_FILE" | awk '{print "      📦 " $1}' | head -5
    echo ""
else
    echo -e "   ✅ All packages appear to be null-safe (or not reported)\n"
fi

# ============================================
# SUMMARY REPORT
# ============================================
echo -e "${CYAN}════════════════════════════════════════════════════${NC}"
echo -e "${CYAN}📊 SUMMARY REPORT${NC}"
echo -e "${CYAN}════════════════════════════════════════════════════${NC}\n"

# Count flags
MAJOR_GAPS=$(awk '
/outdated/ { in_table=1; next }
in_table && NF >= 6 {
    current = $3; latest = $6
    match(current, /^[0-9]+/, c); cm = substr(current, RSTART, RLENGTH)
    match(latest, /^[0-9]+/, l); lm = substr(latest, RSTART, RLENGTH)
    if (cm != lm && lm != "") count++
}
END { print count+0 }
' "$OUTDATED_FILE")

echo -e "${YELLOW}Package Health Score:${NC}"
echo "   • Major version gaps: ${MAJOR_GAPS} packages"
echo "   • Discontinued packages: ${DISCONTINUED_COUNT} packages"
echo "   • Potential conflicts: ${CONFLICT_FOUND} detected"

# Risk assessment
TOTAL_FLAGS=$((MAJOR_GAPS + DISCONTINUED_COUNT + CONFLICT_FOUND))

if [ $TOTAL_FLAGS -eq 0 ]; then
    echo -e "\n${GREEN}✅ LOW RISK:${NC} Dependencies look healthy!"
elif [ $TOTAL_FLAGS -le 5 ]; then
    echo -e "\n${YELLOW}⚠️  MEDIUM RISK:${NC} Some packages need attention. Review flagged items."
else
    echo -e "\n${RED}🚨 HIGH RISK:${NC} Multiple issues detected. Address flagged packages before upgrading."
fi

echo -e "\n${BLUE}💡 RECOMMENDATIONS:${NC}"
echo "   1. Review major version gaps (Flag 1) - check changelogs for breaking changes"
echo "   2. Replace discontinued packages (Flag 2) with maintained alternatives"
echo "   3. Test heavy packages (Flag 3) thoroughly after upgrade"
echo "   4. Resolve conflicts (Flag 4) using dependency_overrides if necessary"
echo "   5. Verify SDK compatibility (Flag 5) with target Flutter version"

echo -e "\n${CYAN}════════════════════════════════════════════════════${NC}"
echo -e "${GREEN}✅ Analysis complete!${NC}"
echo -e "${YELLOW}   Run 'flutter pub outdated' for detailed view${NC}\n"
```