
Entitlements (Push Notifications, VoIP) are enabled per **App ID** in Dev Portal. Then provisioning profiles are generated from that App ID.

If `com.zenoti.mpostest` App ID has Push + VoIP enabled → beta profile (tied to that App ID) will have those entitlements.

If `com.zenoti.mpos.dev` App ID doesn't have them enabled → dev profile won't work for incoming calls.

**Confirm with your team:** check Apple Dev Portal → Identifiers → `com.zenoti.mpostest` → verify Push Notifications + VoIP are enabled there.