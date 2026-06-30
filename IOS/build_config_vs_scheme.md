
## Build Configuration

Controls **how** code is compiled.

```
Debug   → debuggable, no optimization, hot reload works
Release → optimized, minified, no debug symbols
Profile → like release but with performance profiling enabled
```

Every Xcode project has these 3 by default. Flutter uses them directly.

---

## Scheme

A **named runnable target** that specifies:

- Which build configuration to use (Debug/Release)
- Which bundle ID / signing to use
- Pre/post build actions
- Which device/simulator to run on

```
Scheme "ZenotiPOS Dev"
├── Build config: Debug
├── Bundle ID: com.zenoti.mpos.dev
└── Profile: dev provisioning profile

Scheme "ZenotiPOS Beta"  
├── Build config: Release
├── Bundle ID: com.zenoti.mposbeta
└── Profile: distribution profile
```

---

## Analogy

|Android|iOS|
|---|---|
|buildType (debug/release)|Build Configuration (Debug/Release)|
|productFlavor (dev/qa/beta)|Scheme (Dev/Beta/Live)|
|Build variant = flavor + buildType|Scheme = config + bundle ID + profile|

---

**Standalone Flutter app:** has build configurations (Debug/Release) but no custom schemes. Single bundle ID across all configs.