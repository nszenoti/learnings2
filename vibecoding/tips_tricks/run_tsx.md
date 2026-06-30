
TSX is **not** the same as HTML — it needs a build step to run. Here's a quick overview:

---

**What is TSX?**

TSX = TypeScript + JSX (React's syntax). Browsers can't read it directly — it must be compiled/transpiled into plain JavaScript first.

---

**Ways to Run TSX**

**1. Vite (Recommended — fastest setup)**

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm run dev
```

Then paste your `.tsx` file into the `src/` folder and import it.

**2. Create React App (simpler but slower)**

```bash
npx create-react-app my-app --template typescript
cd my-app
npm start
```

**3. Online Playgrounds (zero setup)**

- **StackBlitz** — stackblitz.com (paste and run instantly)
- **CodeSandbox** — codesandbox.io (great for React/TS)
- **Playcode** — playcode.io

---

**Compared to HTML**

||HTML|TSX|
|---|---|---|
|Run directly in browser|✅ Yes|❌ No|
|Needs build tools|❌ No|✅ Yes (Vite, Webpack, etc.)|
|Syntax|HTML tags|HTML-like JSX inside JS/TS|
|Language|Markup|TypeScript + React|

---

**Quickest path if you just want to see the artifact above running locally:**

1. Run `npm create vite@latest my-app -- --template react-ts`
2. Copy the component code into `src/App.tsx`
3. Run `npm install && npm run dev`
4. Open `http://localhost:5173` in your browser

The artifact you see in Claude already runs in a sandboxed React environment — so if you only need it here, no setup is needed at all.