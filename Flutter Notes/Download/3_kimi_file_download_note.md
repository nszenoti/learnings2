
 ## Android

| Key Point | What to Remember |
|-----------|----------------|
| **Where to save** | `/storage/emulated/0/Download/MyApp/` |
| **Permission** | `WRITE_EXTERNAL_STORAGE` only for API < 29 |
| **User sees it?** | Yes, in Files app → Downloads |
| **Make it appear** | Trigger media scan after download |
| **Always use** | `requestLegacyExternalStorage="true"` in manifest |

---

## iOS

| Key Point | What to Remember |
|-----------|----------------|
| **Where to save** | `Documents/Downloads/` folder |
| **Permission** | None needed |
| **User sees it?** | Yes, if `UIFileSharingEnabled = true` in Info.plist |
| **Access via** | Files app → On My iPhone → Your App |
| **No cleanup** | Files survive app uninstall |

---

## Web

| Key Point | What to Remember |
|-----------|----------------|
| **Where it goes** | Browser decides (Downloads folder) |
| **Permission** | None, but requires user gesture (click) |
| **Can you choose?** | No |
| **Large files** | Risk browser crash, stream if possible |
| **Access later?** | No, can't access filesystem |

---

## Universal Rules

1. **Always download to temp first** → Then move to public location
2. **Always delete temp** → Even on failure
3. **Always show progress** → Users expect feedback
4. **Always handle cancel** → Clean up resources
5. **Never trust file extension** → Verify MIME type