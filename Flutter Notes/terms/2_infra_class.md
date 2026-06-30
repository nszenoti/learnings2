
**Short answer:**

An **infra (infrastructure) class** is a class that deals with **technical implementation details** of your app, like talking to the network, database, file system, or external services.

### Key points:

- Knows **how** to do something, not **why**
    
- Provides a **service to higher layers** (domain/usecases)
    
- Example:
    
    - `OidcConfigApi` → fetches OIDC JSON from server
        
    - `HttpClient` → wraps HTTP requests
        
    - `LocalDatabase` → reads/writes local storage
        

> Think: _“How does my app talk to the outside world or persist data?”_ ✅

---

If you want, I can also give a **mini diagram showing layers: infra → api → usecase → UI**.

---
---
Sure! Here’s a **text-based layer diagram** for your Flutter app:

```
UI Layer (Widgets / Screens)
 └─ interacts with → Usecases / Blocs

Domain Layer (Usecases / Business Logic)
 └─ orchestrates → Repositories / Services

Data / Infra Layer
 ├─ API Classes (e.g., OidcConfigApi, AppConfigApi)
 ├─ HttpClient
 ├─ Local Storage / DB classes
 └─ External Service Wrappers

Flow Example:
[HomeScreen] → [LoginUseCase] → [AuthRepository] → [OidcConfigApi] → [HttpClient] → [Server]
```

### Notes:

- **Infra classes** sit at the bottom (technical details)
    
- **Usecases** never call HTTP directly — they call infra through repositories/services
    
- **UI** never talks to HTTP directly — only to usecases/blocs
    

This is how `OidcConfigApi` fits in **infra layer**, and your app remains testable and clean.

I can also write a **minimal folder structure** showing exactly where each file goes if you want.