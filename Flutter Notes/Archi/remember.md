
>**DTOs die at the infra boundary.**  
**Core never knows APIs exist.**

>If two classes touch the same external boundary, they belong to the same infra folder — even if their purposes differ.

> **If a folder still fits on one screen and names are clear, it’s not bloated.**

Identify policy vs utility
policy -> infra
utility -> core

>Because a `TokenManager` that uses a `StorageService` is essentially a **"Smart Repository."** In architecture, things that manage the "getting and setting" of data (even if they have some logic like memory caching) are traditionally kept in the Infrastructure/Data layer. This keeps your `Core` folder purely about your app's unique business features.


>If multiple infra implementations exist for something → its abstraction belongs in `core`, even if it’s feature-specific (Auth).

**ApiClient vs DataRepo** 
**Clear Responsibilities:** The API client is a simple, reusable "data fetcher." The repository is a "data mapper" that knows how to turn raw data into business objects.

> Core = dependency-free, stable abstractions that the app relies on

> **Variation lives in infra, stability lives in core — even for features.**

> **Yes, exactly.** Token injection is **infrastructure-level**, not app-state-level.

> **Split infra by _boundary first_, then by _cohesive responsibility_**  
**NOT by feature, NOT by helper.**

> Widespread usage ≠ core responsibility
> Core is about meaning, not frequency of access

> Tokens are an infrastructure concern with auth semantics — not business logic.

The **concept** of a contracts folder is extremely widely used. Whether you call it `contracts`, `interfaces`, or `repositories` matters less than the fact that you have separated the **definition** (Core) from the **implementation** (Infra).


**“Repository” = domain contract + data access**  
**“Manager” = technical helper / wrapper**

> **abstracts data access for a domain concern** → that’s the essence of a repository.

**Rule of Thumb:** (Repo vs Service vs Client)

- If it acts like a **collection of domain objects** (`getUsers`, `findProductById`), it's a **Repository**.
- If it performs a **technical action** (`makeHttpRequest`, `manageToken`), it's a **Service** or **Client**.


**"If it touches the outside world (disk, network, time, randomness), it MUST be abstracted behind an interface and injected.  
If it’s pure math/logic with identical output for identical input? Static is fine."**

- `NO state + NO side effects` → Static utility (safe)
- `I/O or dependencies` → **Interface + DI** (non-negotiable for maintainability)
- `Domain objects` → DI-managed (transient/scoped) because they _hold state_ (static can't represent per-instance data!)


Static singleton: “I am the one and only instance, I decide everything inside.”  
DI singleton: “There is one instance, but someone else decides how it’s constructed.”

**DI is about WHO creates the object, not HOW MANY exist.**

1. **Singleton** = One instance exists (container creates it once)
2. **DI** = Container gives it to you (you don't create it)

TLDR: Service = API wrapper. Repository = Data source abstraction. We only need API wrapper here.

