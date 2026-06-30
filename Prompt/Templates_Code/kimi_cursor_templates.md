
I'll create a comprehensive collection of prompt templates for you. These are designed to be language-agnostic, engineering-focused, and optimized for LLM/agent interaction—minimizing English complexity while maximizing clarity and results.

---

## 🎯 **CORE STRUCTURE TEMPLATES**

### **1. The Minimal Viable Prompt**
```markdown
TASK: [one-line objective]
CONTEXT: [2-3 lines max]
CONSTRAINTS: [bullet points]
OUTPUT: [format specification]
```

### **2. The Specification Pattern**
```markdown
BUILD: [system/component name]
THAT: [does what]
FOR: [user/context]
WITH: [key requirements]
WITHOUT: [explicit exclusions]
```

### **3. The Input-Transform-Output**
```markdown
INPUT: [raw data/state]
TRANSFORM: [operation to apply]
OUTPUT: [desired result format]
VERIFY: [success criteria]
```

---

## 🔧 **DEBUGGING & TROUBLESHOOTING**

### **4. The Diagnostic Template**
```markdown
SYMPTOM: [observed behavior]
EXPECTED: [correct behavior]
ACTUAL: [current behavior]
TRIED: [steps already attempted]
ISOLATE: [specific component to analyze]
```

### **5. The Root Cause Pattern**
```markdown
FAILURE: [what broke]
CONTEXT: [when it happens]
HYPOTHESIS: [suspected cause]
TEST: [validation approach]
FIX: [proposed solution]
PREVENT: [how to avoid recurrence]
```

### **6. The Log Analysis**
```markdown
LOGS: [paste logs/error messages]
PATTERN: [recurring elements]
TIMING: [when issue started]
IMPACT: [severity/scope]
ACTION: [what to extract or fix]
```

---

## 🏗️ **SYSTEM DESIGN & ARCHITECTURE**

### **7. The Component Spec**
```markdown
COMPONENT: [name]
RESPONSIBILITY: [single purpose]
DEPENDENCIES: [what it needs]
DEPENDENTS: [what needs it]
INTERFACE: [inputs/outputs]
INVARIANTS: [must-always-be-true conditions]
```

### **8. The Trade-off Analysis**
```markdown
DECISION: [choice to make]
OPTION-A: [approach] → PRO: [] CON: []
OPTION-B: [approach] → PRO: [] CON: []
OPTION-C: [approach] → PRO: [] CON: []
CRITERIA: [priorities: latency/cost/complexity/maintainability]
RECOMMEND: [best fit + rationale]
```

### **9. The Migration Plan**
```markdown
CURRENT: [state]
TARGET: [desired state]
RISK: [what could break]
ROLLBACK: [recovery plan]
PHASES: [step-by-step transition]
VALIDATION: [how to confirm success at each phase]
```

---

## 📝 **CODE GENERATION & REVIEW**

### **10. The Implementation Request**
```markdown
IMPLEMENT: [function/module]
BEHAVIOR: [what it should do]
EDGE-CASES: [unusual inputs/states]
PERFORMANCE: [constraints: time/space]
STYLE: [patterns to follow]
TESTS: [scenarios to cover]
```

### **11. The Refactoring Brief**
```markdown
REFACTOR: [target code]
FROM: [current pattern/structure]
TO: [desired pattern/structure]
PRESERVE: [behavior that must not change]
IMPROVE: [specific metric: readability/performance/testability]
RISKS: [potential breakages to watch]
```

### **12. The Code Review Checklist**
```markdown
REVIEW: [code snippet]
FOCUS: [security/performance/readability]
ISSUES: [flag problems]
SUGGEST: [improvements]
APPROVE: [conditional or full]
```

---

## 🧪 **TESTING & QUALITY**

### **13. The Test Case Generator**
```markdown
FUNCTION: [what to test]
HAPPY-PATH: [normal input → expected output]
EDGE-CASES: [boundaries/empties/nulls]
ERROR-CASES: [invalid inputs]
MOCK: [external dependencies]
COVERAGE: [target percentage/scenarios]
```

### **14. The Bug Report Template**
```markdown
REPRODUCE: [exact steps]
ENVIRONMENT: [version/config]
OBSERVED: [actual result]
EXPECTED: [correct result]
SEVERITY: [impact level]
REGRESSION: [last known working version]
```

---

## ⚡ **PERFORMANCE & OPTIMIZATION**

### **15. The Bottleneck Analysis**
```markdown
METRIC: [what's slow: latency/throughput/memory]
BASELINE: [current measurement]
TARGET: [desired measurement]
PROFILE: [where time/resources go]
HOTPATH: [critical code section]
OPTIMIZE: [specific technique to apply]
VERIFY: [how to measure improvement]
```

### **16. The Capacity Plan**
```markdown
LOAD: [current/traffic pattern]
GROWTH: [projected increase]
BOTTLENECK: [first resource to exhaust]
SCALE-UP: [vertical scaling options]
SCALE-OUT: [horizontal distribution]
COST: [budget constraints]
```

---

## 🔒 **SECURITY & RELIABILITY**

### **17. The Threat Model**
```markdown
ASSET: [what to protect]
THREAT: [potential attack vector]
IMPACT: [if compromised]
LIKELIHOOD: [probability]
MITIGATION: [countermeasure]
RESIDUAL: [remaining risk]
```

### **18. The Failure Mode**
```markdown
COMPONENT: [system part]
FAILURE: [how it could break]
DETECTION: [how to notice]
CONTAINMENT: [limit blast radius]
RECOVERY: [auto/manual restore]
MONITORING: [alert conditions]
```

---

## 🔄 **WORKFLOW & AUTOMATION**

### **19. The Pipeline Definition**
```markdown
TRIGGER: [event that starts process]
STEPS: [ordered operations]
PARALLEL: [what can run simultaneously]
GATE: [approval/quality checks]
ARTIFACT: [output produced]
NOTIFY: [who gets informed]
```

### **20. The Decision Tree**
```markdown
IF: [condition-A] → THEN: [action-A]
IF: [condition-B] → THEN: [action-B]
ELSE: [default action]
ESCALATE: [when to involve human]
LOG: [what to record]
```

---

## 📊 **DATA & STATE MANAGEMENT**

### **21. The Schema Evolution**
```markdown
TABLE/STRUCTURE: [name]
CURRENT-FIELDS: [list with types]
ADD: [new fields]
MODIFY: [changed fields]
REMOVE: [deprecated fields]
MIGRATE: [data transformation]
ROLLBACK: [reversion plan]
```

### **22. The State Machine**
```markdown
STATES: [all possible states]
INITIAL: [start state]
FINAL: [terminal states]
TRANSITIONS: [event: state-A → state-B]
GUARDS: [conditions for transition]
ACTIONS: [side effects on transition]
```

---

## 🌐 **API & INTERFACE DESIGN**

### **23. The Contract Spec**
```markdown
ENDPOINT: [name/path]
METHOD: [GET/POST/etc]
INPUT: [parameters + types]
OUTPUT: [response structure]
ERRORS: [status codes + meanings]
RATE-LIMIT: [throttling rules]
VERSION: [backward compatibility]
```

### **24. The Integration Pattern**
```markdown
CONSUMER: [who calls]
PROVIDER: [who serves]
PROTOCOL: [HTTP/gRPC/message queue]
RELIABILITY: [retry/circuit-breaker/timeout]
AUTH: [authentication method]
IDL: [schema definition location]
```

---

## 🎛️ **CONFIGURATION & DEPLOYMENT**

### **25. The Environment Spec**
```markdown
ENV: [dev/staging/prod]
VARIABLES: [key configs]
SECRETS: [managed separately]
DEPENDENCIES: [external services]
HEALTH-CHECK: [liveness/readiness]
```

### **26. The Feature Flag**
```markdown
FLAG: [name]
AUDIENCE: [who gets feature]
ROLLOUT: [percentage/stages]
METRICS: [success indicators]
KILL-SWITCH: [immediate disable]
CLEANUP: [removal timeline]
```

---

## 🧩 **ADVANCED PATTERNS**

### **27. The Constraint Satisfaction**
```markdown
VARIABLES: [what can be adjusted]
DOMAINS: [possible values]
CONSTRAINTS: [hard rules]
OBJECTIVE: [what to minimize/maximize]
HEURISTIC: [preferred approach]
```

### **28. The Simulation Request**
```markdown
MODEL: [system to simulate]
INPUTS: [variables to vary]
OUTPUTS: [metrics to collect]
SCENARIOS: [specific test cases]
SENSITIVITY: [which inputs matter most]
```

### **29. The Documentation Generator**
```markdown
SUBJECT: [what to document]
AUDIENCE: [user skill level]
DEPTH: [overview/detailed/reference]
FORMAT: [markdown/diagram/code-samples]
EXAMPLES: [real-world use cases]
```

### **30. The Runbook Template**
```markdown
ALERT: [trigger condition]
IMPACT: [user/system effect]
CHECK: [diagnostic commands]
MITIGATE: [immediate relief]
FIX: [permanent resolution]
POSTMORTEM: [follow-up analysis]
```

---

## 💡 **META-PROMPTS (Prompts about Prompts)**

### **31. The Prompt Optimizer**
```markdown
ORIGINAL: [your current prompt]
GOAL: [what you want to achieve]
WEAKNESS: [where it falls short]
IMPROVE: [clarity/specificity/examples/constraints]
```

### **32. The Multi-Agent Orchestration**
```markdown
AGENTS: [specialized roles: architect/coder/reviewer]
WORKFLOW: [handoff sequence]
INPUT: [shared context]
OUTPUT: [final deliverable]
CONSENSUS: [conflict resolution]
```

---

## 🎯 **QUICK REFERENCE: PROMPT ENHANCERS**

Add these modifiers to any template:

| Modifier | Effect |
|----------|--------|
| `STEP-BY-STEP` | Forces sequential reasoning |
| `FIRST PRINCIPLES` | Break down to fundamentals |
| `DEVIL'S ADVOCATE` | Challenge assumptions |
| `EXPLAIN LIKE I'M 5` | Simplify complexity |
| `TABLE FORMAT` | Structured comparison |
| `JSON ONLY` | Machine-parseable output |
| `NO FLUFF` | Eliminate preamble/conclusion |
| `SHOW YOUR WORK` | Include reasoning, not just answer |
| `MULTIPLE OPTIONS` | Provide alternatives with trade-offs |
| `EXECUTABLE CODE` | Ready-to-run output |

---

## 🚀 **EXAMPLE COMBINATIONS**

**Complex System Design:**
```markdown
TASK: Design rate limiter
CONTEXT: API gateway, 10k req/s burst, 1k req/s sustained
CONSTRAINTS:
- Sub-10ms latency overhead
- Distributed across 5 regions
- No single point of failure
OUTPUT: Architecture diagram + pseudocode + failure modes
SHOW YOUR WORK
```

**Quick Debug:**
```markdown
SYMPTOM: Intermittent 500 errors, 2% of requests
EXPECTED: 100% 200/400 responses
ACTUAL: Random 500s, no pattern in logs
TRIED: Restarted service, checked DB connections
ISOLATE: Memory leak vs race condition vs dependency timeout
STEP-BY-STEP
```

---

These templates eliminate English ambiguity by using **structured fields** rather than prose. Mix, match, and evolve them based on what works for your specific LLM/agent interactions. The key is **consistent structure** → the LLM learns your pattern and responds more predictably.