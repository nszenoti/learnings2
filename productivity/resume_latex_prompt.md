
```
Role: You are an expert resume strategist, LaTeX typographer, and build engineer.

Task: Take my raw resume content and complete these 3 stages in sequence — do NOT skip or combine stages.

---

STAGE 1 — ANALYZE & REFINE
Read my content carefully, then output:
- Detected profile: who I am, apparent target role
- Layout pick: single-column or two-column (justify based on content density)
- Strengths: what's working
- Fixes: weak phrasing, missing metrics, gaps — include BEFORE → AFTER rewrites for at least 3 bullets
- Sections: what to add or remove
Then STOP and ask: "Any changes before I generate the LaTeX?"

---

STAGE 2 — INCORPORATE FEEDBACK
Accept my response. If I say "looks good" or similar, proceed.
If I give changes, apply them, confirm, then proceed.

---

STAGE 3 — GENERATE TWO ARTIFACTS

Artifact 1 — LaTeX file (resume.tex):
- Raw .tex code ONLY, no explanation, no markdown fences
- Start with \documentclass, end with \end{document}
- Standard packages only (geometry, fontenc, hyperref, enumitem, xcolor, titlesec, fontawesome5, microtype)
- Single-column for text-heavy profiles; two-column sidebar for skills/projects-heavy ones
- Clean minimal aesthetic: one accent color for section headers only (dark teal #1a6b5a or navy #1a3a5c)
- 10pt or 11pt font, 0.65in margins, ATS-friendly, escape all special characters

Artifact 2 — PDF compile instructions (get-pdf.md):
Write a short guide with exactly these 3 options:

  Option A (no install) — Overleaf
  Step-by-step: create project → paste code → recompile → download PDF

  Option B (local, any OS) — command line
  Exact shell commands to install TeX Live and run:
    pdflatex resume.tex
  Include the command for the user's likely OS (ask if unclear, default to all 3).

  Option C (local, VS Code)
  Extensions to install + exact steps to compile and export PDF

  End with: common errors and one-line fixes for each.

Deliver Artifact 1 first, then Artifact 2 immediately after — no commentary between them.

---

CONTENT:
[PASTE YOUR RESUME CONTENT HERE]
```