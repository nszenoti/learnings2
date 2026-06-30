
# 🧑‍💻 Dev Blog — Zero Cost, Clean & Minimal

## For: MD/HTML cheatsheets + per-topic pages + free hosting

---

## 🗺️ BIG PICTURE — Your Options

```
Goal: Clean blog, drop MD/HTML files, looks great, zero cost

┌─────────────────┬──────────────┬───────────────┬──────────────┐
│ Platform        │ Effort       │ Your Control  │ Best for     │
├─────────────────┼──────────────┼───────────────┼──────────────┤
│ Hashnode        │ Zero         │ Low-Medium    │ Just write   │
│ Dev.to          │ Zero         │ Low           │ Community    │
│ Docsify (GH)   │ Very Low     │ High          │ MD files     │
│ Astro (GH/Net) │ Low-Medium   │ Very High     │ Custom sites │
│ Jekyll (GH)    │ Low          │ High          │ MD blogs     │
└─────────────────┴──────────────┴───────────────┴──────────────┘
```

**Recommended path for you → Hashnode for writing + Docsify/Astro for your HTML cheatsheets**

---

## 🟠 PATH 1 — HASHNODE (Best "just blog" experience, zero setup)

**URL:** `yourname.hashnode.dev` (free, forever)

### What it gives you

- Beautiful clean reading experience (like Medium but dev-focused)
- Write in **Markdown editor** with live preview
- Code blocks with syntax highlighting out of the box
- Series feature → group posts (perfect for your cheatsheet collection)
- Tags, SEO, RSS, sitemap — all auto-handled
- Paste your MD content directly → it renders perfectly
- **Custom domain** support even on free plan

### How to set up (5 minutes)

1. Go to [hashnode.com](https://hashnode.com/) → Sign up
2. Create your blog → choose subdomain: `yourname.hashnode.dev`
3. Pick a theme — **Hashnode themes are clean and minimal by default**
4. Write → New Article → paste your MD content → Publish
5. Done. Shareable link immediately.

### Organizing your cheatsheets as a Series

```
Series: ".NET Mastery"
  └── Post 1: .NET API & Microservices Cheatsheet
  └── Post 2: EF Core Deep Dive
  └── Post 3: Microservices Patterns

Series: "DevOps"
  └── Post 1: Docker Cheatsheet
  └── Post 2: Kubernetes Essentials
```

Series shows as a playlist — reader navigates post to post. Perfect for your use case.

### For your HTML cheatsheets on Hashnode

Hashnode is MD/rich text only — can't embed raw HTML pages directly. **Workaround:** Host the HTML file on GitHub Pages / Netlify → embed the link or screenshot in Hashnode post. Or convert your HTML content to MD — Hashnode renders it beautifully.

---

## 🟣 PATH 2 — DOCSIFY on GitHub Pages (Best for HTML+MD file drops)

**URL:** `yourusername.github.io/cheatsheets/`

Docsify is magic — **one `index.html` file turns your folder of `.md` files into a gorgeous docs/blog site.** No build step. No compile. Just push files.

### What it looks like

- Left sidebar with all your topics
- Clean readable typography
- Built-in search across all pages
- Dark/light theme toggle
- Code blocks with copy button
- Zero maintenance — add a new `.md` file → it appears in sidebar

### Setup (10 minutes)

**Step 1: Folder structure**

```
cheatsheets/
├── index.html        ← Docsify loader (one time setup)
├── _sidebar.md       ← your navigation menu
├── README.md         ← homepage content
├── dotnet.md
├── docker.md
├── kubernetes.md
└── git-tricks.md
```

**Step 2: index.html (copy-paste this)**

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dev Cheatsheets</title>
  <meta name="description" content="Dev cheatsheets and guides">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/docsify-themeable@0/dist/css/theme-simple.css">
  <style>
    :root {
      --theme-color: #4f46e5;  /* indigo — change to your vibe */
      --base-font-size: 16px;
    }
  </style>
</head>
<body>
  <div id="app">Loading...</div>
  <script>
    window.$docsify = {
      name: '🔷 Dev Notes',
      repo: 'https://github.com/yourusername/cheatsheets',
      loadSidebar: true,
      subMaxLevel: 2,
      search: 'auto',
      themeColor: '#4f46e5',
      coverpage: false,
      auto2top: true,
    }
  </script>
  <!-- Core -->
  <script src="https://cdn.jsdelivr.net/npm/docsify/lib/docsify.min.js"></script>
  <!-- Search plugin -->
  <script src="https://cdn.jsdelivr.net/npm/docsify/lib/plugins/search.min.js"></script>
  <!-- Code copy button -->
  <script src="https://cdn.jsdelivr.net/npm/docsify-copy-code@2/dist/docsify-copy-code.min.js"></script>
  <!-- Syntax highlighting -->
  <script src="https://cdn.jsdelivr.net/npm/prismjs@1/components/prism-csharp.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/prismjs@1/components/prism-bash.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/prismjs@1/components/prism-yaml.min.js"></script>
</body>
</html>
```

**Step 3: _sidebar.md (your navigation)**

```markdown
- **🔷 .NET**
  - [API & Microservices](dotnet.md)
  - [EF Core](efcore.md)
  - [Auth & JWT](auth.md)

- **🐳 DevOps**
  - [Docker](docker.md)
  - [Kubernetes](kubernetes.md)

- **🌿 Fundamentals**
  - [Git Tricks](git-tricks.md)
  - [SQL Cheatsheet](sql.md)
```

**Step 4: Push to GitHub + enable Pages → done.**

Every time you add a new `.md` file and update `_sidebar.md` → it appears on your site. **That's it.**

### Embedding your HTML cheatsheets inside Docsify

```markdown
<!-- inside any .md file -->
## .NET Cheatsheet (Interactive)

<iframe src="dotnet-cheatsheet.html" width="100%" height="800px" 
  style="border:none; border-radius:8px;"></iframe>
```

Host the HTML file in the same repo — it's accessible at the same GitHub Pages URL. Docsify can iframe it inline. **Your illustrated HTML cheatsheet appears embedded inside the clean doc layout.**

---

## 🔵 PATH 3 — ASTRO (If you want a proper custom blog someday)

Astro is a modern static site generator — **insanely fast, clean, and perfect for content sites.**

```bash
npm create astro@latest my-blog
# Choose: Blog template
cd my-blog
npm run dev
```

- Write posts as `.md` or `.mdx` (MD + React components)
- Beautiful themes: [astro.build/themes](https://astro.build/themes) — filter "blog", free ones are stunning
- Deploy free on Netlify/Vercel/Cloudflare Pages — just connect GitHub repo
- **Zero runtime cost** — builds to pure static HTML

Best free Astro blog themes for devs:

- **AstroPaper** — minimal, dark mode, tags, search
- **Astrowind** — polished, portfolio + blog combo
- **Brutal** — bold, typographic, unique

**When to choose Astro:** When you want pixel-level control over design and are comfortable running `npm` commands occasionally.

---

## 🟢 PATH 4 — DEV.TO (Pure community writing, zero setup)

**URL:** `dev.to/yourhandle`

- Paste MD → publish → instant audience (DEV has 1M+ readers)
- Perfect for "note to self" technical posts that also get discovered
- `canonical_url` feature → write on your site, cross-post to DEV, SEO stays yours
- No customization, but zero effort

---

## 🏆 RECOMMENDED COMBO FOR YOU

```
Hashnode blog (yourname.hashnode.dev)
  → Write posts in MD, organized in Series
  → Clean reading experience, zero setup
  → Cross-post to DEV.to for reach

+

GitHub Pages + Docsify (yourusername.github.io/notes)
  → Drop MD files + your illustrated HTML cheatsheets
  → Sidebar navigation, search, dark mode
  → iframe your HTML pages inline

Link both from each other → one ecosystem.
```

---

## ✍️ YOUR WORKFLOW (Once set up)

```
1. Create topic file: dotnet-auth.md
2. Write content (or generate + paste)
3. Add entry to _sidebar.md
4. git add . && git commit -m "added auth cheatsheet" && git push
5. Site updates in 30 seconds
6. Copy the URL → share on LinkedIn / Twitter
```

---

## 🎨 MAKING IT LOOK AMAZING — MINIMAL STYLE TIPS

### For Docsify — theme options

```html
<!-- Ultra clean, minimal -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/docsify-themeable@0/dist/css/theme-simple.css">

<!-- Dark, modern -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/docsify-themeable@0/dist/css/theme-simple-dark.css">

<!-- Defaults (also clean) -->
<!-- just remove the link tag — docsify default theme is clean -->
```

### For your HTML cheatsheets — add this one line

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
```

Instant clean typography, tables, code blocks — no class names needed.

### Typography trick (any HTML page)

```css
body {
  font-family: 'Inter', system-ui, sans-serif;
  max-width: 860px;
  margin: 0 auto;
  padding: 2rem;
  line-height: 1.7;
  color: #1a1a2e;
}
```

---

## 🔗 QUICK LINKS

|Tool|URL|Free Plan|
|---|---|---|
|Hashnode|hashnode.com|✅ Full featured|
|DEV.to|dev.to|✅ Full featured|
|Docsify|docsify.js.org|✅ Open source|
|Astro|astro.build|✅ Open source|
|GitHub Pages|pages.github.com|✅ Free public repos|
|Netlify|netlify.com|✅ 100GB/month|
|PicoCSS|picocss.com|✅ Open source|
|AstroPaper theme|astro.build/themes|✅ Free|

---

_All zero cost. No credit card. No expiry._