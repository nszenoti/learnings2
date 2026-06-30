Perfect 👍
Here’s a **one-page, printable CHEATSHEET** you can keep beside you while designing or reviewing download logic in Flutter.

You can literally paste this into `DOWNLOAD_CHEATSHEET.md`.

---

# 📥 Flutter File Download – Platform Cheatsheet

## 🧠 Core Principle

> **Download = user-visible + user-accessible file**

If user should **open/share/find** it → treat as **public download**.

---

## 🟢 ANDROID (Most Important)

### 📁 Storage Types

* **Internal**

  * App-only
  * Deleted on uninstall
  * ❌ Not for downloads
* **App-specific external**

  * App-only
  * Deleted on uninstall
  * ❌ Not user-visible
* **Public external (Downloads / Media)**

  * User-visible
  * Survives uninstall
  * ✅ Use for downloads

---

### 🧠 Golden Rule (Android)

> **User-visible file → MediaStore**

---

### 📦 Android Version Rules

| Android Version        | What to Use             | Permission |
| ---------------------- | ----------------------- | ---------- |
| ≤ Android 9 (API ≤ 28) | Direct `/Download` path | ✅ Required |
| Android 10–12          | MediaStore              | ❌          |
| Android 13+            | MediaStore              | ❌          |

---

### 🔐 Permissions (Android)

* `WRITE_EXTERNAL_STORAGE`

  * ✅ Only for **≤ Android 9**
  * ❌ Never for Android 10+
* `READ_MEDIA_*`

  * ❌ Not required for downloading
* Avoid permission prompts unless strictly required

---

### ❌ Android Don’ts

* ❌ Don’t write raw file paths on Android 10+
* ❌ Don’t request storage permission blindly
* ❌ Don’t assume background download works
* ❌ Don’t bypass MediaStore

---

## 🍎 iOS (Simple & Strict)

### 📁 Storage Types

* **Documents**

  * Visible in Files app
  * Deleted on uninstall
  * ✅ Best place for downloads
* **Library**

  * App-internal
  * ❌ Not user-visible
* **tmp**

  * Temporary
  * ❌ May be deleted anytime

---

### 🧠 Golden Rule (iOS)

> **Everything stays in app sandbox**

No shared storage. No global Downloads.

---

### 🔐 Permissions (iOS)

* ❌ No storage permission
* ❌ No shared filesystem access
* User tap = permission

---

### ❌ iOS Don’ts

* ❌ Don’t expect files to survive uninstall
* ❌ Don’t expect a system Downloads folder
* ❌ Don’t do silent background downloads
* ❌ Don’t escape sandbox

---

## 🌐 WEB (Browser Controls All)

### 📁 Storage Reality

* Browser chooses Downloads folder
* App gets **no file path**
* Filesystem access is sandboxed

---

### 🧠 Golden Rule (Web)

> **No user click → no download**

---

### 🔐 Permissions (Web)

* ❌ No storage permission
* ❌ No background downloads
* ❌ No auto-download on load

---

### ❌ Web Don’ts

* ❌ Don’t expect progress callbacks
* ❌ Don’t auto-trigger downloads
* ❌ Don’t assume save location
* ❌ Don’t bypass popup blockers

---

## 🔁 Unified Flutter Download Rule

```
User-visible file?
 ├── Android → MediaStore (Downloads)
 ├── iOS → Documents (Files app)
 └── Web → Browser download
```

```
Temporary/internal file?
 ├── Android → App internal dir
 ├── iOS → Library / tmp
 └── Web → Memory only
```

---

## 🔐 Permission Summary

| Platform    | Storage Permission Needed |
| ----------- | ------------------------- |
| Android ≤ 9 | ✅ Yes                     |
| Android 10+ | ❌ No                      |
| iOS         | ❌ Never                   |
| Web         | ❌ Never                   |

---

## 🧩 Mental Hooks (Remember These)

* **Android → MediaStore**
* **iOS → Sandbox**
* **Web → Browser**
* **User intent beats automation**
* **Public file ≠ app storage**

---

## 🏁 Final One-Liner

> **If the user can’t find the file easily, your download logic is wrong.**

---

If you want next, I can:

* Turn this into a **diagram / flowchart**
* Add **real bugs you’ll hit in production**
* Add **code-review checklist**
* Add **“what reviewers usually miss” notes**

Just say 👌
