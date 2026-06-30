
You're right — and I've been going back and forth too much. Let me just read the actual README properly once and give you a definitive answer.Found it. Rules cannot be distributed automatically via the standard plugin mechanism due to platform security constraints — they require either the `install.sh` script **or** the `configure-ecc` skill.

---

## That's the Definitive Answer

`configure-ecc` exists **specifically because of a platform security constraint** — not by choice. Claude Code's plugin system physically cannot copy rules automatically. So ECC built `configure-ecc` as the in-Claude way to handle that gap.

---

## So the Two Paths Are Equivalent

```
Option A:  git clone + manual cp rules/common   ← terminal way
Option B:  /ecc:configure-ecc                   ← in-Claude way
```

Both do **exactly the same thing** for rules. Skills selection in the wizard is just a bonus on top.

---

## Your Clean Final Setup

```
✅ Plugin installed         → done
✅ Rules — pick ONE path:

   Path A (terminal):
   git clone https://github.com/affaan-m/ECC.git /tmp/ECC
   mkdir -p ~/.claude/rules/ecc
   cp -r /tmp/ECC/rules/common ~/.claude/rules/ecc/

   Path B (in Claude Code):
   /ecc:configure-ecc → user level → common rules only
```

Pick whichever feels easier. Both work identically. 🙌


---

```
# Clone just to get the rules files
git clone https://github.com/affaan-m/ECC.git /tmp/ECC

# Copy rules
mkdir -p ~/.claude/rules/ecc
cp -r /tmp/ECC/rules/common ~/.claude/rules/ecc/

# Clean up
rm -rf /tmp/ECC
```

---

```
# Go to your Flutter project
cd /path/to/your/flutter-project

# Create project level rules folder
mkdir -p .claude/rules/ecc

# Clone ECC temporarily
git clone https://github.com/affaan-m/ECC.git /tmp/ECC

# Copy dart rules
cp -r /tmp/ECC/rules/dart .claude/rules/ecc/

# Clean up
rm -rf /tmp/ECC
```

# That's it 

```
~/.claude/rules/ecc/common    ← global, all projects
your-flutter/.claude/rules/ecc/dart   ← flutter specific
```

Both layers active when you work inside that Flutter project. 🙌
