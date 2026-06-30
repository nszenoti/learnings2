
# Deploying a Resume/Portfolio with Netlify

Netlify is a step up from Surge with a nicer dashboard, form handling, and more. There are a few ways to deploy:

---

## Method 1: Drag & Drop (Fastest — No CLI needed)

1. Go to [netlify.com](https://netlify.com/) and sign up/log in
2. On your dashboard, scroll down to find the **drag & drop zone**
3. Simply drag your entire project folder onto it

Done! Netlify gives you a URL like `random-name-123.netlify.app` instantly.

---

## Method 2: Netlify CLI

Install it globally:

```bash
npm install --global netlify-cli
```

Log in:

```bash
netlify login
```

This opens a browser window to authenticate. Then navigate to your project and deploy:

```bash
cd my-portfolio
netlify deploy
```

It will ask for a **publish directory** — enter `.` if your `index.html` is at the root, or `dist` if you used a build tool.

This first deploy is a **draft preview URL** so you can check it before going live. When you're happy:

```bash
netlify deploy --prod
```

---

## Method 3: Connect to GitHub (Best for ongoing updates)

This is the most powerful workflow — push to GitHub and Netlify auto-deploys.

1. Push your portfolio to a GitHub repo
2. In the Netlify dashboard click **"Add new site" → "Import an existing project"**
3. Connect your GitHub account and select your repo
4. Configure build settings:
    - **Build command** — leave blank if it's plain HTML, or `npm run build` for Vite/Parcel
    - **Publish directory** — `.` for plain HTML, or `dist` for built projects
5. Click **Deploy site**

From now on, every `git push` triggers a new deploy automatically. ✨

---

## Custom Domain

In your site dashboard go to **Site configuration → Domain management → Add domain**. Netlify walks you through adding a DNS record and even provisions a **free SSL certificate** automatically via Let's Encrypt.

---

## Useful CLI Commands

|Command|What it does|
|---|---|
|`netlify deploy`|Draft/preview deploy|
|`netlify deploy --prod`|Deploy to production|
|`netlify open`|Open your site dashboard in browser|
|`netlify status`|Check current linked site info|

---

## Netlify vs Surge — Quick Comparison

|Feature|Surge|Netlify|
|---|---|---|
|Speed of first deploy|⚡ Fastest|Fast|
|Dashboard/UI|None|Full dashboard|
|GitHub auto-deploy|No|Yes|
|Form handling|No|Yes (free tier)|
|Custom domain + HTTPS|Yes|Yes|
|Best for|Quick one-off deploys|Ongoing projects|

---

## Tips

- For a plain HTML resume, **drag & drop is all you need** — it takes under 30 seconds.
- If you use **Vite**, run `npm run build` first, then drag the `dist/` folder or point the CLI at it.
- Netlify gives you **deploy previews** — every push to a branch gets its own preview URL, handy for sharing draft versions.