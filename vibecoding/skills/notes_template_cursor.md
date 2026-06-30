
Based on your excellent gist, here's a reusable template + prompt:

---

## 📋 **Feature Gist Template**

```markdown
# [Feature Name] - High-Level Overview

## 🎯 Goal
[One sentence: What does this feature do?]
- **[Key capability 1]**
- **[Key capability 2]**
- **[Key capability 3]**

---

## 🔄 Core Process/Flow
[If multi-step, break it down. If single-step, describe the main operation]

### **Step 1: [Action Name]**
- [What happens]
- [Technical detail]
- [Output/Result]

### **Step 2: [Action Name]**
- [What happens]
- [Why this way]
- [Output/Result]

[Repeat as needed]

---

## 🏗️ Architecture Flow

```
[Draw ASCII flow from user action → services → backend]
User action
    ↓
[Component 1] ← What it does
    ↓
[Component 2] ← What it does
    ↓
External System/Database
```

---

## 🔑 Key Design Decisions

1. **[Decision Name]**
   - [What was chosen]
   - *Why:* [Reasoning - performance/UX/scalability/simplicity]

2. **[Decision Name]**
   - [What was chosen]
   - *Why:* [Reasoning]
   - *Note:* [Any caveats/trade-offs]

[Continue for 4-6 key decisions]

---

## 📊 State Management
[If applicable]

**[Component] tracks:**
- [Data point 1]
- [Data point 2]
- [Data point 3]

**User can:**
- [Action 1]
- [Action 2]
- [Action 3]

---

## 🚦 Constraints/Configuration
[Limits, rules, flags]

- [Constraint 1]: [Value] (configurable/fixed)
- [Constraint 2]: [Value] (configurable/fixed)

*[Current status]* - [Any notes about enabled/disabled features]

---

**That's the essence.** [One-line summary of the feature's value]
```

---

## 🤖 **Prompt to Generate Feature Gist**

```
I need a high-level feature gist document. Please create a concise, 
scannable overview following this structure:

FEATURE: [Feature name and brief description]

REQUIREMENTS:
- [List 3-5 key requirements/capabilities]

TECHNICAL APPROACH:
- [Describe the main technical flow/process - is it multi-step? 
  Does it involve external systems?]

Include these sections:

1. **🎯 Goal** - One sentence + bullet points of key capabilities

2. **🔄 Core Process** - Break down the main flow into steps 
   (like: request → process → response)

3. **🏗️ Architecture Flow** - ASCII diagram showing component flow 
   from user action to backend/database

4. **🔑 Key Design Decisions** (4-6 decisions) - For each:
   - What was chosen
   - *Why:* The reasoning (performance/UX/simplicity/scale)
   - *Note:* Any trade-offs (optional)

5. **📊 State Management** (if applicable) - What data is tracked 
   and what user actions are supported

6. **🚦 Constraints/Configuration** - Limits, rules, flags 
   (note if configurable or fixed)

End with: "That's the essence." + one-line value statement

STYLE:
- Use emojis for section headers (scannable)
- Keep it concise (under 120 lines)
- Focus on WHY decisions were made, not just WHAT
- Balance technical detail with high-level understanding
- Use markdown formatting (bold, code blocks, bullets)

Generate the gist now.
```

---

## 💡 **Quick-Fill Version** (For You)

When starting a new feature, answer these and feed to the prompt:

```
FEATURE: [Name]

KEY CAPABILITIES:
1. 
2. 
3. 

MAIN PROCESS STEPS:
1. 
2. 
3. 

COMPONENTS INVOLVED:
- 
- 
- 

DESIGN CHOICES I MADE & WHY:
1. 
2. 
3. 

WHAT GETS TRACKED:
- 
- 

LIMITS/RULES:
- 
- 
```

This structure keeps your docs consistent, scannable, and focused on **decision rationale** - the most valuable part for future you (or teammates)! 🎯