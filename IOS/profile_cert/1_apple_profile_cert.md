
## Manual Profile & Certificate Download — Step by Step

---

## Step 1 — Download Certificate from Portal

```
developer.apple.com 
→ Certificates, Identifiers & Profiles
→ Certificates
→ Find "Apple Distribution" cert with your name
→ Click Download → saves as .cer file
```

---

## Step 2 — Install Certificate into Keychain

```
Double click the .cer file
        ↓
Keychain Access opens automatically
        ↓
It installs under "My Certificates"
        ↓
Done — Xcode can now see it
```

Yes — **Keychain is where certificates live**. You don't manually sign anything — just installing into Keychain is enough. Xcode reads from Keychain automatically.

---

## Step 3 — Download Provisioning Profile

```
developer.apple.com
→ Profiles
→ Find correct profile (com.zenoti.mposbeta)
→ Click Download → saves as .mobileprovision file
```

---

## Step 4 — Install Provisioning Profile

```
Double click the .mobileprovision file
        ↓
Xcode installs it automatically
        ↓
Stored at:
~/Library/MobileDevice/Provisioning Profiles/
```

---

## Step 5 — Assign in Xcode

```
Xcode → Project → Target → Signing & Capabilities
→ Uncheck "Automatically manage signing"
→ Provisioning Profile → pick from dropdown
        ↓
Should show your downloaded profile
```

---

## The Relationship Simply

```
Keychain          →  holds your Certificate (private key)
Provisioning Profile →  says "this cert is allowed to sign this app"

Both must be present on YOUR Mac for signing to work
```

---

## If Profile Doesn't Show in Dropdown

```
Xcode → Preferences → Accounts → your Apple ID
→ Download Manual Profiles
```

Forces Xcode to re-scan and pick up newly installed profiles.