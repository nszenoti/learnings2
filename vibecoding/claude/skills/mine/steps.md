
Done. Here's the full install process:

**1. Download everything** — all 12 `.skill` files + `install.sh` into one folder, e.g. `~/Downloads/muse-suite/`

**2. Run the script**

```bash
cd ~/Downloads/muse-suite
chmod +x install.sh
./install.sh
```

That's it. It auto-detects all `.skill` files in the same folder, unzips each into `~/.claude/skills/`, and lists what was installed.

**3. Verify**

```bash
ls ~/.claude/skills/
```

Should show all 12 folders. The `.skill` files and the script can be deleted after.