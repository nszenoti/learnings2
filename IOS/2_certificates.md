
Ah got it! Now I understand your exact situation.

---

## Your Situation

```
Company has Apple Developer Account
Your personal email is NOT added to it
So you CANNOT use "Automatically manage signing"

Instead:
Company gives you →  .cer file (certificate)
                  →  .mobileprovision file (provisioning profile)

You manually install them
```

---

## Exact Steps

### Step 1 — Get These Files From Your Company/Team
```
1. Certificate        →  something.cer
2. Provisioning Profile →  something.mobileprovision
3. Private Key (p12)  →  something.p12  ← very important!
```

**The .p12 is the most important!**
Without private key your certificate is useless.

---

### Step 2 — Install Private Key + Certificate
```
Double click .p12 file
→ Keychain asks for password  (get this from your team)
→ It installs into Keychain Access

Then double click .cer file
→ Auto installs into Keychain
```

Verify in Keychain Access:
```
Keychain Access
→ My Certificates
→ You should see certificate with arrow (▶)
   meaning private key is attached ✅

If no arrow →  p12 not installed properly ❌
```

---

### Step 3 — Install Provisioning Profile
```
Double click .mobileprovision file
→ Xcode auto installs it
```

Verify:
```
~/Library/MobileDevice/Provisioning Profiles/
→ your file should be here
```

---

### Step 4 — Link in Xcode
```
Target → Runner → Signing & Capabilities

UNCHECK "Automatically manage signing" ☑ → uncheck this

Then:
Debug   → Provisioning Profile → select Development profile
Release → Provisioning Profile → select your Distribution profile
```

---

### Step 5 — Run!
```
Plug in your iPhone
Select your device at top
Hit Play ▶
```

---

## Common Issue

```
If you see error:
"No certificate found"
→ p12 not installed or wrong password

"Profile doesn't include your device"
→ Your device UDID not registered in company Apple account
→ Ask your team to add your device UDID

"Certificate expired"
→ Ask team for new certificate
```

---

## Ask Your Team For

```
✅ .p12 file + password
✅ .mobileprovision file
✅ Your device UDID added to their Apple account
```

That's all you need!