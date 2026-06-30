
Perfect 👍  
Then let’s **lock this at architecture / mental-model level**, zero code, zero Flutter quirks.

---

## 1️⃣ The single question every folder must answer

> **“What responsibility does this folder own?”**

Not:

- “What classes are here?”
    
- “Is this a service?”
    

But:

- **What kind of change does this folder isolate?**
    

This is the architectural lens.

---

## 2️⃣ Think in _change vectors_ (this removes naming anxiety)

Ask:

> _What reasons can cause this code to change?_

### Typical change vectors in Flutter apps

|Change reason|Example|
|---|---|
|Backend changes|API version, headers, auth|
|Storage changes|SharedPrefs → SecureStorage|
|Platform changes|Web SSO, JS interop|
|Business rule changes|Validation, flows|
|UI changes|Screens, widgets|

**Folders should map to these reasons.**

---

## 3️⃣ Core vs Infra (pure responsibility split)

### 🟢 Core

**“What the app _means_”**

- No IO
    
- No platform
    
- No Flutter
    
- No timing, retries, headers, cookies
    

Core changes when:

- Business rules change
    
- Domain language changes
    

---

### 🔵 Infra

**“How the app _touches reality_”**

- Network
    
- Disk
    
- Browser
    
- Device
    
- OS quirks
    

Infra changes when:

- Backend changes
    
- Platform changes
    
- Library changes
    

📌 This is why **auth SSO, JS interop, API, storage are all infra**

---

## 4️⃣ Inside Infra: don’t think “service”, think “boundary type”

This is the key mindset shift.

### ❌ Wrong question

> Should everything be under `services`?

### ✅ Right question

> What _kind of boundary_ is this?

---

## 5️⃣ The 4 natural infra boundary types

These show up in _every_ serious app.

### 1️⃣ Communication boundary

**Talking to something else**

- REST
    
- GraphQL
    
- WebSockets
    

➡ Folder: `infra/api`

---

### 2️⃣ Persistence boundary

**Remembering things**

- Tokens
    
- Flags
    
- Cache
    

➡ Folder: `infra/storage`

---

### 3️⃣ Platform boundary

**OS / browser quirks**

- JS interop
    
- URL strategy
    
- iOS vs Android differences
    

➡ Folder: `infra/platform`

---

### 4️⃣ Flow / orchestration boundary

**Combining multiple infra pieces**

- Auth flow
    
- SSO
    
- Token refresh
    

➡ Folder: `infra/auth` (or `infra/flows`)

📌 These _are_ services — but not everything should be called one.

---

## 6️⃣ Why “services” as a top folder scales badly

Early stage:

```text
infra/services/
  api_service
  storage_service
  auth_service
```

Late stage:

```text
infra/services/
  api_service
  api_retry_service
  api_cache_service
  auth_service
  token_service
  refresh_service
  web_auth_service
  mobile_auth_service
  js_bridge_service
```

Now ask:

> Which change touches which responsibility?

Answer: unclear 😬

That’s the architectural smell.

---

## 7️⃣ Feature-specific infra: where people overthink

> “Auth is a feature — should infra/auth live in features/auth?”

### Rule of thumb

- **If it touches platform / network / storage → infra**
    
- **If it models business rules → feature/core**
    

Auth _looks_ like a feature  
But **implementation of auth is infrastructure**

So:

```text
infra/auth/      ✅
features/auth/   ❌ (for infra impl)
```

---

## 8️⃣ Naming philosophy (this is subtle but important)

### Folder names → **responsibility**

### Class names → **role**

So:

|Folder|Meaning|
|---|---|
|api|external communication|
|storage|persistence|
|platform|OS/browser|
|auth|security + identity flows|

Inside them:

- Client
    
- Store
    
- Provider
    
- Service
    

Don’t enforce one word globally.

📌 Uniform naming is less important than **semantic clarity**

---

## 9️⃣ What “good” architecture feels like

You should be able to say:

> “If tomorrow we drop web support, I can delete `infra/platform/web`.”

> “If backend auth changes, only `infra/auth` shakes.”

> “Core doesn’t even know what Dio is.”

If those sentences are true → architecture is healthy.

---

## 🔟 Final simplified rule set (bookmark this)

1. **Core defines needs, infra fulfills them**
    
2. **Infra is split by boundary type, not by ‘service’**
    
3. **Folders isolate reasons to change**
    
4. **Not everything is a service**
    
5. **Auth / SSO / JS interop are infra, not features**
    

---

If you want next:

- I can map this to **Clean vs Hexagonal vs Pragmatic Flutter**
    
- Or give a **decision checklist** you can apply to _any new file_
    
- Or review your **current tree purely from architecture lens**
    

Just tell me which one 👌