
# Deploying a Resume/Portfolio with Surge.sh

Surge is one of the simplest ways to deploy a static site — no config files, no dashboards. Here's a quick guide:

---

## Prerequisites

You'll need Node.js installed. Then install Surge globally:

```bash
npm install --global surge
```

---

## Project Structure

Your project just needs an `index.html` at the root. A typical setup looks like:

```
my-portfolio/
├── index.html
├── style.css
└── assets/
    └── profile.jpg
```

---

## Deploying

Navigate into your project folder and run:

```bash
cd my-portfolio
surge
```

On your **first run**, Surge will ask you to create a free account (just email + password, right in the terminal). After that it will ask two things:

**1. Project path** — it defaults to your current directory, just hit Enter.

**2. Domain** — Surge auto-suggests a random subdomain like `lazy-collar.surge.sh`. You can accept it or type your own, e.g.:

```
yourname-resume.surge.sh
```

That's it — your site is live! 🎉

---

## Re-deploying Updates

Just run `surge` again from the same folder. To lock in the same domain every time, use:

```bash
surge --domain yourname-resume.surge.sh
```

Or add a `CNAME` file to your project root containing your domain name so Surge always remembers it:

```
yourname-resume.surge.sh
```

---

## Using a Custom Domain

If you own a domain (e.g. `john.dev`), point it to Surge by adding a `CNAME` DNS record:

```
CNAME → na-west1.surge.sh
```

Then deploy with:

```bash
surge --domain john.dev
```

---

## Useful Commands

|Command|What it does|
|---|---|
|`surge list`|See all your deployed projects|
|`surge teardown yourname-resume.surge.sh`|Take down a deployment|
|`surge --domain yourname.surge.sh`|Deploy to a specific domain|

---

## Tips for a Resume/Portfolio

- Keep everything in **one folder** with `index.html` as the entry point.
- If you're using a builder like **Vite or Parcel**, build first (`npm run build`) and then run `surge` inside the `dist/` folder.
- Surge is **HTTPS by default** on all `.surge.sh` subdomains — great for sharing links professionally.
- The free tier is generous and more than enough for a single-page portfolio.