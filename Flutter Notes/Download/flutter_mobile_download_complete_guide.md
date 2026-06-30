
# Mobile Download Guide — Flutter (Android & iOS)
> A complete, no-fluff reference for implementing file downloads that land in user-accessible locations. No permissions hunting, no Stack Overflow rabbit holes.

---

## Part 1 — The Mental Model

### Android Philosophy
Android evolved through three distinct storage eras. Most online confusion stems from mixing answers across these eras. The rules changed dramatically between Android 9, 10, and 11. On modern Android (11+), the **Downloads folder is a first-class, publicly accessible location** and writing to it requires **zero permissions** — via the MediaStore API.

### iOS Philosophy
iOS is fully sandboxed. There is no shared filesystem between apps. Every app owns its own container. Files saved to an app's **Documents directory** surface automatically in the **Files app** under the app's name. No permission is needed for this. The only time a permission is needed is when saving to the system **Photo Library**.

### The Golden Rule for Your Use Case
> Regardless of file type (image, PDF, ZIP, DOCX, anything) — use one consistent download path per platform. Don't branch on file type. Keep it simple.

---

## Part 2 — Android Deep Dive

### The 3 Eras of Android Storage

#### Era 1 — API ≤ 28 (Android 9 and below)
- `WRITE_EXTERNAL_STORAGE` permission required — must be requested at **runtime**
- Once granted, write directly to `/storage/emulated/0/Download/`
- Simple file path based access
- **Status:** Nearly extinct in the wild. Handle as a legacy fallback only.

#### Era 2 — API 29 (Android 10)
- Google introduced Scoped Storage but allowed a **one-year opt-out**
- Apps could set `requestLegacyExternalStorage = true` in `AndroidManifest.xml` to bypass Scoped Storage
- This was a **temporary escape hatch**, not a solution
- **Status:** Treat like Era 3 in new apps. Do not rely on the legacy flag.

#### Era 3 — API 30+ (Android 11 and above) ← The only era that matters now
- Scoped Storage is **fully enforced**. No opt-out.
- `WRITE_EXTERNAL_STORAGE` is **silently ignored** even if declared and granted
- The Downloads folder is a **special public collection** exempt from Scoped Storage restrictions
- Write via the **MediaStore API** — no permission required whatsoever
- Works for **any file type** via `MediaStore.Downloads` collection
- **Status:** This is your primary implementation target.

---

### Android Permission Truth Table

| API Level | Android Version | Write to Downloads | Read own downloaded files | Read other apps' files |
|---|---|---|---|---|
| ≤ 28 | 9 and below | `WRITE_EXTERNAL_STORAGE` required | Same permission | Same permission |
| 29 | 10 | Use MediaStore (preferred) | No permission | `READ_EXTERNAL_STORAGE` |
| 30–32 | 11–12 | **No permission needed** | No permission | `READ_EXTERNAL_STORAGE` |
| 33+ | 13+ | **No permission needed** | No permission | Granular: `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, etc. |

> **Key insight:** For the write/download path only — you need **zero permissions** on API 30+.

---

### Android Decision Tree

```
Want to save a file to Downloads?
            │
            ▼
    What is the device API level?
            │
    ┌───────┴────────────┐
    │                    │
  ≤ 28                 29+
    │                    │
Request             Use MediaStore
WRITE_EXTERNAL      Downloads collection
_STORAGE at         (any file type)
runtime                  │
    │               No permission
Granted?            needed ✓
Yes → write
directly to
/Download/
```

---

### How MediaStore Works (Conceptually)

MediaStore is a **system-managed media database**. Think of it as a librarian:

1. You tell the librarian: *"I want to store `invoice.pdf` in the Downloads section"*
2. The librarian creates a record and hands you back a **content URI** (e.g. `content://media/external/downloads/42`)
3. You write your file bytes to that URI via an output stream
4. The file appears in the Downloads folder, visible in any file manager app
5. Your app **owns** that entry — you can read and delete it without any extra permission
6. Other apps can see it (it's a public folder), but only your app can modify or delete it without special permissions

#### Important: Content URI vs File Path
- MediaStore returns a **content URI**, not a file path
- For downloading/saving: this makes no difference
- For later opening or sharing the file: you use the content URI directly (e.g. pass it to an intent or share sheet)
- Never try to convert a content URI back to a file path — it's unreliable and unnecessary

---

### Android Manifest Declarations

```xml
<!-- Required for API ≤ 28 only -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28" />

<!-- Required only if reading OTHER apps' files on API ≤ 32 -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />

<!-- Do NOT add requestLegacyExternalStorage in new apps -->
```

> The `android:maxSdkVersion` attribute is critical — it ensures the permission is not even presented to the user on modern Android where it's irrelevant.

---

## Part 3 — iOS Deep Dive

### iOS Storage Model
- Every app lives in its own **sandbox container** — fully isolated
- The container has standard directories: `Documents`, `Library`, `tmp`, `Caches`
- **Documents directory** is the right place for user-facing files
- Files in Documents automatically appear in the **Files app** under:
  `Files → On My iPhone/iPad → [Your App Name]`
- The user can browse, move, share, or AirDrop files from there
- **No permission needed** to write to your own Documents directory

### iOS Permission Rules

| Goal | Where to save | Permission needed |
|---|---|---|
| Any file type (PDF, ZIP, DOCX, image, etc.) | App Documents directory | **None** |
| Save image/video to system Photo Library | Photo Library | `NSPhotoLibraryAddUsageDescription` |
| Save image/video to app Documents | App Documents directory | **None** |

> **For a unified download flow:** Always save to Documents regardless of file type. Skip the Photo Library path entirely unless the user explicitly requests "Save to Photos."

### iOS Info.plist (only if using Photo Library)
```xml
<key>NSPhotoLibraryAddUsageDescription</key>
<string>To save downloaded images to your photo library.</string>
```

If you're saving everything to Documents, **no Info.plist changes needed**.

---

## Part 4 — Unified Summary

| | Android (API 30+) | Android (API ≤ 28) | iOS |
|---|---|---|---|
| **Target location** | Downloads folder | Downloads folder | App Documents directory |
| **Access method** | MediaStore API | Direct file path | `getApplicationDocumentsDirectory()` |
| **Permission required** | None | `WRITE_EXTERNAL_STORAGE` | None |
| **File reference type** | Content URI | File path | File path |
| **User discovers via** | Files app / Downloads app / any file manager | Same | Files app → On My iPhone → [App] |
| **Supports all file types** | Yes | Yes | Yes |
| **Runtime permission prompt** | Never shown | Shown once | Never shown |

---

## Part 5 — Implementation Checklist

### Android
- [ ] Set `minSdkVersion` and `targetSdkVersion` appropriately in `build.gradle`
- [ ] Add `WRITE_EXTERNAL_STORAGE` with `maxSdkVersion="28"` in manifest
- [ ] Primary code path: MediaStore insert → get content URI → write bytes via output stream
- [ ] Fallback code path (API ≤ 28): check and request `WRITE_EXTERNAL_STORAGE` → write to `/Download/` directly
- [ ] Branch logic on `Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` (API 29+)
- [ ] Do NOT branch on file type — Downloads collection accepts everything
- [ ] Store the returned content URI if you need to open or share the file later

### iOS
- [ ] Use `path_provider` package (or equivalent) to get Documents directory path
- [ ] Construct file path: `documentsDir/filename.ext`
- [ ] Write bytes directly to that path
- [ ] No permission setup needed (unless also saving to Photo Library)
- [ ] If Photo Library needed: add `NSPhotoLibraryAddUsageDescription` to `Info.plist`

---

## Part 6 — Common Pitfalls

| Pitfall | Reality |
|---|---|
| "I'll just request `WRITE_EXTERNAL_STORAGE` for all Android versions" | On API 30+ the OS **silently ignores** this permission. The request is shown, the user grants it, and it does nothing. |
| "I'll use `requestLegacyExternalStorage = true`" | Completely ignored on API 30+. A dead flag. |
| "I need to find the file path from the MediaStore URI" | You don't. The content URI is your file handle. Use it directly. |
| "I need to branch download logic by file type (image vs doc)" | Not necessary. MediaStore `Downloads` collection and iOS Documents both accept any file type. |
| "On iOS, files in Documents are hidden from users" | False. They surface in the Files app automatically. |
| "On iOS, I need permission to save files" | Only for Photo Library. Documents directory needs no permission. |
| "Scoped Storage only applies to media files" | Scoped Storage applies to all external storage. The Downloads folder is a specific public exemption. |

---

## Part 7 — Quick Reference Card

```
ANDROID
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
API 30+   → MediaStore.Downloads  → No permission
API 29    → MediaStore.Downloads  → No permission  
API ≤ 28  → Direct /Download/ path → WRITE_EXTERNAL_STORAGE

All file types → same path, no branching needed
File handle returned = Content URI (not a path)

iOS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
All versions → getApplicationDocumentsDirectory()
All file types → same path, no branching needed
No permission needed (unless saving to Photo Library)
User sees files in: Files app → On My iPhone → [App]
```

---

*This guide covers Flutter download behaviour as of Android API 35 / iOS 18. MediaStore Downloads collection available since API 29. Scoped Storage enforced since API 30.*