
Mostly yes, but a few gaps worth adding:

**Missing from Android side:**
- **Duplicate filename handling** — MediaStore doesn't overwrite; it creates `file(1).pdf`, `file(2).pdf` silently. A coder needs to know this.
- **Download status / pending state** — On API 29+, files should be inserted with `IS_PENDING = 1`, written, then marked `IS_PENDING = 0`. Skipping this can expose a half-written file to other apps mid-download.
- **MIME type matters** — MediaStore uses MIME type to decide final placement. Wrong or null MIME can cause the file to land outside Downloads in some OEM implementations.
- **Large file / chunked download behaviour** — no mention of whether this is a one-shot byte write or a streamed download (relevant for big files).
- **Download Manager API** — Android has a built-in `DownloadManager` system service that handles all of the above automatically (retries, progress, notification, pending state). The guide doesn't mention it at all — for most apps it's actually the *preferred* approach over raw MediaStore.

**Missing from iOS side:**
- **iCloud Drive behaviour** — Documents directory can sync to iCloud if the user has it enabled. For large downloads this is a consideration.
- **Storage quota / insufficient space handling** — not mentioned for either platform.

**Verdict:** It's a solid 80% guide — great for understanding the landscape. But for a truly complete production reference, the `IS_PENDING` flag, MIME type rules, and `DownloadManager` vs MediaStore tradeoff should be added. Want me to update the doc?