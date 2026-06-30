
**`core/services`** = Internal utilities your app **provides to itself** (navigation, local storage, logging)

**`infra/services`** = External clients that **talk to the outside world** (API client, Firebase SDK)

**`infra/repositories`** = Uses `infra/services` to fetch data and **map it** to core models

**The boundary**: `infra` deals with **unstable external contracts**; `core` deals with **stable internal tools**.