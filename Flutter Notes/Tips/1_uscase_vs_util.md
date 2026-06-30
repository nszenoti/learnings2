

**If it knows URLs → API**  
**If it knows “what to do” → Usecase**  
**If it knows neither → probably a util**

---

Perfect — now the confusion is **100% clear** 👍  
You’re asking a _conceptual naming / responsibility_ question, not a layering one.

Let me settle this cleanly.

---

## Short, decisive answer

> ❌ **Usecase is NOT a better alternative to a static/helper API class**  
> ✅ **A small API class is still the correct abstraction**  
> ❌ Using a usecase _just to avoid a “single-method API class”_ is the wrong reason

Even if both _end up making one HTTP call_, they **mean different things**.

---

## Why they _feel_ the same (but aren’t)

From a distance:

```dart
class FetchOidcConfigUseCase {
  Future<OidcConfig> call()
}
```

vs

```dart
class OidcConfigApi {
  Future<OidcConfig> fetch()
}
```

Yes — **both call HTTP and return config**.

But architecture is not about _what happens_, it’s about **what the class represents**.

---

## What a usecase semantically means

A **usecase** says:

> “This is an **action** the system performs  
> with **business intent**.”

Examples:

- `LoginUser`
    
- `RefreshSession`
    
- `InitializeAuthFlow`
    

A usecase:

- Owns _flow_
    
- Owns _decision making_
    
- Hides infrastructure behind repositories
    
- Is stable even if protocol changes
    

---

## What `OidcConfigApi` semantically means

An **API class** says:

> “This is a **remote contract** with an external system.”

It:

- Knows endpoint structure
    
- Knows protocol details
    
- Knows JSON shape
    
- Has **zero business intent**
    

OIDC discovery is a **protocol requirement**, not a business action.

---

## The crucial distinction (this is the mental unlock 🔓)

> **Usecases answer “WHAT should happen”**  
> **APIs answer “HOW to talk to X”**

OIDC config:

- ❌ Not “what should happen”
    
- ✅ “How do I talk to the OIDC issuer?”
    

Therefore → **API**

---

## Why using a usecase here is subtly wrong

If you create:

```dart
FetchOidcConfigUseCase
```

You are implicitly claiming:

- This is a business-level action
    
- UI / app flow depends on it
    
- It’s part of domain logic
    

But in reality:

- It’s a technical bootstrap step
    
- UI doesn’t care _how_
    
- Domain shouldn’t know OIDC exists
    

That’s a **leak of infrastructure into domain**.

---

## About static helper vs API vs usecase (final clarity)

|Option|Why it’s right / wrong|
|---|---|
|Static helper|❌ No DI, no mocking, global|
|Usecase|❌ Semantically incorrect responsibility|
|API class|✅ Correct boundary, correct meaning|

Even with **one method**.

---

## Naming is NOT the problem — meaning is

You’re right that:

> “At the end, it’s just a class making an API call”

But architecture is about:

> **What layer is allowed to know what**

- Domain layer should NOT know OIDC
    
- Usecases live in domain
    
- APIs live in data/infrastructure
    

That alone decides it.

---

## The rule that resolves all future doubts 🧠

Memorize this:

> **If tomorrow you switch from OIDC → something else,  
> would this class still exist?**

- `FetchOidcConfigUseCase` → ❌ probably deleted
    
- `OidcConfigApi` → ❌ replaced (correct)
    
- `InitializeAuthFlowUseCase` → ✅ stays
    

That’s the difference.

---

## Final verdict (no hedging)

- ❌ Don’t use a usecase as a replacement for an API class
    
- ❌ Don’t justify usecases by method count
    
- ✅ Keep `OidcConfigApi` as a small infra class
    
- ✅ Use usecases only when _business flow_ starts
    

You’re thinking like an architect already — this question proves it 👌  
If you want next, I can:

- show **exact dependency arrows**
    
- give a **one-page rulebook**
    
- or map this to **DDD terminology**
    

Just tell me.