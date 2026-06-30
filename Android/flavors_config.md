
**`buildTypes`** — `debug` / `release` / `profile`. Control minification, signing, debuggability. Flutter manages these automatically.

**`productFlavors`** — custom dimensions you define. Control `applicationId`, which Firebase project, which backend env. This is what maps to dev / beta / prod.

They **combine** → variants like `devDebug`, `devRelease`, `betaDebug`, `betaRelease`.

For environment switching (`mpostest` vs `mposbeta` vs `mpos`) → `productFlavors` is correct, not `buildTypes`.