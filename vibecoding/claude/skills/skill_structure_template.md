
Here's a clear breakdown of the skill structure and template:

---

## Skill Structure

Every skill lives in its own folder and follows this layout:

```
skill-name/
├── SKILL.md              ← Required
├── evals/
│   └── evals.json        ← Test cases (optional but recommended)
├── scripts/              ← Executable helper scripts (optional)
├── references/           ← Docs loaded into context as needed (optional)
└── assets/               ← Templates, fonts, icons used in output (optional)
```

---

## SKILL.md Template

```markdown
---
name: your-skill-name
description: >
  What this skill does and WHEN to trigger it. Be specific about trigger phrases.
  Include both the capability AND the contexts/keywords that should activate it.
  Make it slightly "pushy" — lean toward triggering rather than not.
  E.g., "Use whenever user mentions X, Y, or Z — even if they don't say it explicitly."
compatibility:
  tools: [bash_tool, create_file]   # optional — only if specific tools are required
---

# Skill Name

One-line summary of what this skill does.

## When to Use
Conditions or user phrases that should trigger this skill.

## Prerequisites / Setup
Any dependencies, environment assumptions, or setup steps.

## Workflow

Step-by-step instructions Claude should follow. Use imperative form ("Read the file", "Generate the report").

### Step 1 — [Name]
Details...

### Step 2 — [Name]
Details...

## Output Format

Define the exact structure of the output:

```

ALWAYS use this template:

# [Title]

## Section 1

## Section 2

```

## Examples

**Example 1:**
Input: ...
Output: ...

## Edge Cases / Notes
- What to do when X is missing
- How to handle Y scenario
```

---

## Key Design Rules

|Rule|Detail|
|---|---|
|**Frontmatter**|`name` + `description` are required; `compatibility` is optional|
|**Description = trigger**|This is the _only_ thing Claude sees to decide whether to load the skill — make it count|
|**SKILL.md length**|Keep under ~500 lines; use reference files for overflow|
|**Progressive disclosure**|Heavy docs go in `references/`, not the main file|
|**Writing style**|Imperative voice ("Do X"), explain _why_ things matter, not just what|
|**Test cases**|Save to `evals/evals.json` with `id`, `prompt`, `expected_output` fields|

---

## Quick Minimal Example

```markdown
---
name: commit-formatter
description: >
  Formats git commit messages using Conventional Commits style.
  Trigger whenever user asks to write, fix, or format a git commit message,
  or when reviewing staged changes and preparing a commit.
---

# Commit Formatter

Produces clean, Conventional Commits-style messages from a diff or description.

## Workflow

1. Read the user's diff or change description
2. Identify the type: feat / fix / chore / docs / refactor / test
3. Extract the scope if obvious from the file paths
4. Write a subject line under 72 chars
5. Add a body if the change needs explanation

## Format

```

<type>(<scope>): <short description>

[optional body — what and why, not how]

```

## Example

Input: "Added JWT validation to the login endpoint"
Output: `feat(auth): add JWT validation to login endpoint`
```

---

Want me to help you build a specific skill? Just tell me what you want it to do.