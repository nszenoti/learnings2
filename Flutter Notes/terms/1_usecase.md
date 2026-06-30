
**Short, clear, sound answer:**

> ✅ **Yes — use-cases are allowed (and intended) for _application orchestration_, not only business rules.**

---

### Key clarification (this is the confusion)

Use-case ≠ heavy business logic.

A **use-case** represents:

- _an intention_
    
- _an application action_
    
- _a workflow boundary_
    

Even if it:

- just calls an API
    
- has no calculations
    
- has no UI
    
- has no “rules”
    

…it is still valid.

---

### Why this is sound

- Separates **intent** from **infrastructure**
    
- Keeps `ApiClient` dumb
    
- Avoids “API helper dumping grounds”
    
- Makes future evolution safe (logic can grow later)
    

---

### Mental model (important)

- **ApiClient** → _How HTTP works_
    
- **UseCase** → _Why the app is doing this call_
    
- **Feature** → _User-facing behavior_
    

---

### When NOT to use a use-case

Only skip a use-case when:

- the call is 100% internal plumbing
    
- never referenced by app flow
    
- hidden behind another abstraction
    

App-init, auth bootstrap, config fetch → **use-case is correct**.

---

### TL;DR

- Use-cases are **not only for business rules**
    
- They are for **application intent**
    
- What you’re describing is a **perfect use-case**
    

Your architectural instinct here is correct.