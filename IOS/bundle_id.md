
## What is Bundle ID

Unique name iOS uses to identify app. Like app's fingerprint. No two apps on App Store can share one.

```
com.zenoti.mpos
     ^     ^
  company  app
```

---

## Where it's set

**One place** → Xcode project → `project.pbxproj`

```
PRODUCT_BUNDLE_IDENTIFIER = com.zenoti.mpos.dev;
```

Everything else (provisioning profile, push certs, Twilio APNs) just **references** this ID.

---

## How this project uses 3

Same codebase, 3 different builds:

```
com.zenoti.mpos       → runs against PROD servers
com.zenoti.mpos.dev   → runs against DEV servers  
com.zenoti.mpos.test  → runs against STAGING servers
```

Different bundle ID = iOS treats them as **3 separate apps**. Can install all 3 on same device.

---

## Why it matters for HyperConnect/VoIP

Apple needs to know which app gets the incoming call push:

```
Bundle ID ──→ Apple Dev Portal (Push enabled)
           ──→ APNs VoIP certificate
           ──→ Twilio Console (credential uploaded)
```

All 3 must match. That chain is already done for `com.zenoti.mpos.dev`.

---

## For your Flutter app

Set `com.zenoti.mpos.dev` in:

```
ios/Runner.xcodeproj → target → General → Bundle Identifier
```

That's it. VoIP push chain already wired.