
# 🚀 Zero-Cost Static Hosting Guide

## GitHub Pages + Netlify — For MD, HTML, Cheatsheets & Portfolios

---

## 🧠 Core Concept First

**Static site** = just files (HTML, CSS, JS, images). No server needed.  
GitHub/Netlify just serves those files from their CDN. Free. Forever.

Your URL ends up as:

- GitHub Pages → `https://yourusername.github.io/repo-name/`
- Netlify → `https://your-chosen-name.netlify.app/`

---

## 📁 RECOMMENDED FOLDER STRUCTURE

```
my-cheatsheets/
├── index.html              ← landing/home page (required!)
├── dotnet-cheatsheet.html  ← your illustrated HTML cheatsheet
├── assets/
│   ├── style.css
│   └── images/
├── notes/
│   ├── docker.md           ← markdown notes (auto-rendered on GitHub)
│   └── kubernetes.md
└── README.md               ← shows on GitHub repo page
```

> **Key rule:** Always have an `index.html` at root. That's what gets served at `/`.

---

## 🟣 PATH 1 — GITHUB PAGES (Most natural if files are on GitHub)

### Step 1: Create a Repo

```bash
git init my-cheatsheets
cd my-cheatsheets

# Create your index.html (minimum viable)
echo "<h1>My Cheatsheets</h1>" > index.html

git add .
git commit -m "initial"
```

### Step 2: Push to GitHub

```bash
# Create repo on github.com first (no README, no .gitignore)
git remote add origin https://github.com/yourusername/my-cheatsheets.git
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repo on GitHub
2. **Settings** → **Pages** (left sidebar)
3. Source: **Deploy from a branch**
4. Branch: `main` → folder: `/ (root)`
5. Click **Save**

⏳ Wait 1-2 minutes → your site is live at:  
`https://yourusername.github.io/my-cheatsheets/`

### Step 4: Every update after that

```bash
git add .
git commit -m "added kubernetes cheatsheet"
git push
# GitHub auto-redeploys in ~30 seconds
```

---

### 🔖 SPECIAL CASE: Your Personal Site (no /repo-name in URL)

Create a repo named exactly: **`yourusername.github.io`**  
→ Serves at `https://yourusername.github.io/` (clean root URL)  
→ Perfect for a portfolio homepage

---

### ⚙️ GitHub Pages + Markdown = Auto Rendered?

**Partially.** GitHub renders `.md` files nicely in the repo view, but Pages serves them as raw text unless you use Jekyll.

**Two options:**

#### Option A — Convert MD to HTML yourself (recommended, full control)

Use a tool to convert once:

```bash
# Install pandoc (free tool)
pandoc docker.md -o docker.html --standalone --css style.css
```

Commit the `.html` file → Pages serves it beautifully.

#### Option B — Let Jekyll do it (GitHub Pages has Jekyll built-in)

- Rename files to `.md`, add frontmatter:

```markdown
---
layout: default
title: Docker Cheatsheet
---

# Docker Cheatsheet
...your content...
```

- Add `_config.yml` at root:

```yaml
theme: minima       # free built-in theme
title: My Dev Notes
description: Cheatsheets and guides
```

- GitHub Pages auto-builds Jekyll → clean blog-style site. Zero extra tools.
- Built-in themes: `minima`, `cayman`, `slate`, `midnight`, `hacker`

> 💡 **Jekyll is the easiest way to turn a folder of `.md` files into a proper-looking blog on GitHub Pages — zero cost, zero build step on your end.**

---

## 🟦 PATH 2 — NETLIFY (Easiest overall, drag & drop)

### Method A — Drag & Drop (no CLI, no git needed)

1. Go to [netlify.com](https://netlify.com/) → Sign up free
2. Dashboard → **"Add new site"** → **"Deploy manually"**
3. Drag your entire project folder onto the page
4. Done. Live URL in 10 seconds.

To update: drag again. New deploy overwrites old one.

### Method B — Connect to GitHub (auto-deploy on push)

1. Netlify → **Add new site** → **Import from Git**
2. Choose GitHub → select your repo
3. Build command: _(leave blank for pure HTML)_  
    Publish directory: `.` (root) or `public/` if you use one
4. **Deploy site**

Every `git push` → Netlify auto-redeploys. Zero config.

### Netlify Extras (all free tier)

- **Forms** — add `netlify` attribute to any HTML form → submissions captured, no backend
- **Redirects** — `_redirects` file at root: `/* /index.html 200` (SPA routing)
- **Branch previews** — push to a branch → get a preview URL automatically
- **Custom domain** — point your own domain, free SSL auto-provisioned

---

## 🌐 CUSTOM DOMAIN (Free, on both platforms)

If you own a domain (bought from Namecheap/GoDaddy etc.):

**GitHub Pages:**

1. Settings → Pages → Custom domain → enter `yoursite.com`
2. In your DNS: add `CNAME record` pointing to `yourusername.github.io`
3. Enable "Enforce HTTPS" → free SSL via Let's Encrypt

**Netlify:**

1. Site settings → Domain management → Add custom domain
2. Netlify walks you through DNS changes step by step
3. SSL auto-provisioned

---

## 💡 MAKING YOUR HTML CHEATSHEET LOOK GREAT

If you have a standalone illustrated HTML cheatsheet, just make sure the links work relatively:

```html
<!-- index.html — your home/landing page -->
<!DOCTYPE html>
<html>
<head>
  <title>My Dev Cheatsheets</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <h1>🔷 Dev Cheatsheets</h1>
  <ul>
    <li><a href="dotnet-cheatsheet.html">🔷 .NET API & Microservices</a></li>
    <li><a href="docker-cheatsheet.html">🐳 Docker & Kubernetes</a></li>
    <li><a href="notes/git.html">🌿 Git Tricks</a></li>
  </ul>
</body>
</html>
```

Simple. Clean. Works on all platforms.

---

## 🎨 WANT IT TO LOOK PROFESSIONAL WITHOUT EFFORT?

Drop this into your HTML `<head>` — instant clean typography, zero setup:

```html
<!-- Pico CSS — classless, just looks good -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<main class="container"> ... your content ... </main>
```

Or for Markdown-rendered pages, use **Docsify**:

```html
<!-- index.html — Docsify turns a folder of .md into a docs site -->
<!DOCTYPE html>
<html>
<body>
  <div id="app"></div>
  <script>
    window.$docsify = { name: 'My Notes', loadSidebar: true }
  </script>
  <script src="https://cdn.jsdelivr.net/npm/docsify/lib/docsify.min.js"></script>
</body>
</html>
```

Point it at your GitHub Pages URL. Your `.md` files become a beautiful docs site — auto sidebar, search, themes. **Zero build step.**

---

## 🛣️ DECISION: WHICH PATH FOR YOU?

```
Got HTML files already?
  └─ Just push to GitHub + enable Pages → done in 5 min

Got mostly .md files, want blog style?
  └─ Use Jekyll theme on GitHub Pages → _config.yml + frontmatter

Want zero git hassle, just share a file?
  └─ Netlify drag & drop → live in 10 seconds

Want auto-deploy on every git push + more features?
  └─ Netlify connected to GitHub repo

Want a nice docs-style site from .md files?
  └─ Docsify (works on GitHub Pages, zero build)
```

---

## ✅ QUICK CHECKLIST

- [ ] `index.html` exists at root
- [ ] All links are **relative** (`./page.html` not `C:\Users\...`)
- [ ] All assets (CSS, images) referenced with relative paths
- [ ] No server-side code (no PHP, no Node — static only)
- [ ] Repo is **public** (GitHub Pages free tier requires public repo)
- [ ] GitHub Pages enabled in repo Settings → Pages

---

## 🔗 SHARE YOUR LINK

Once live, share as:

- Direct URL in LinkedIn bio / Twitter
- Pin the repo on your GitHub profile
- Add it to your resume as "Technical Writing / Portfolio"
- Share specific page links e.g. `yourusername.github.io/my-notes/dotnet`

---

_All platforms mentioned: GitHub Pages, Netlify, Vercel, Cloudflare Pages — all have generous free tiers, no credit card required._