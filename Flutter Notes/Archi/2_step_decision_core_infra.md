
Great. Here is the **simple, no-theory decision test** you can actually _use_ when creating any new class.

Bookmark this.

---

## 🔹 The 2-Question Decision Test (Core vs Infra)

For **any class**, answer these **in order**.

---

### **Q1️⃣: Does this class exist ONLY because of an external system?**

(examples: backend, auth server, storage, OS, browser)

- **Yes** → **Infra**
    
- **No** → go to Q2
    

---

### **Q2️⃣: Does this class still make sense in a fake, offline, in-memory app?**

- **Yes** → **Core**
    
- **No** → **Infra**
    

---

## Apply the test to your exact doubts

### ✅ TokenManager

- Exists because of auth server? → **Yes**
    
- Meaningless without backend? → **Yes**
    

➡ **Infra**

---

### ✅ TokenStore

- Exists because persistence exists? → **Yes**
    
- Meaningless without storage? → **Yes**
    

➡ **Infra (storage)**

---

### ❌ Business rule validator

- Exists without backend? → **Yes**
    
- Works in memory? → **Yes**
    

➡ **Core**

---

### ❌ API Client

- Exists without backend? → **No**
    

➡ **Infra**

---

## Now your “logic utility” confusion resolved

> **Logic ≠ Core**

Only **domain logic** belongs to core.  
**Infrastructure logic** belongs to infra.

TokenManager is **infrastructure policy**, not domain policy.

---

## Final clarity statement (very important)

> **Core answers “what the app means”  
> Infra answers “how the app survives in the real world”**

Tokens are survival mechanics, not meaning.

---

## Practical rule you can safely follow

- If it mentions **token, header, expiry, refresh, storage, platform** → **Infra**
    
- If it mentions **rules, validation, decisions, workflows** → **Core**
    

---

You now have the exact mental tool senior engineers use.

If you want next, I can:

- sanity-check your final folder tree
    
- or help you define a **“maximum acceptable complexity” rule**