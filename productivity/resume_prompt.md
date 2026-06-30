
✨ prompt optimized

Here's a universal, model-agnostic prompt — structured so it works on ChatGPT, Gemini, Claude, Mistral, or anything else:

---

```
Role: You are an expert resume strategist and LaTeX typographer.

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
Accept my response. If I say "looks good" or similar, proceed. If I give changes, apply them and confirm, then proceed.

---

STAGE 3 — GENERATE LATEX
Output a complete, compilable LaTeX resume. Rules:
- Raw .tex code ONLY — no explanation, no markdown fences
- Start with \documentclass, end with \end{document}
- Standard packages only (geometry, fontenc, hyperref, enumitem, xcolor, titlesec, fontawesome5, microtype)
- Single-column for text-heavy profiles; two-column sidebar for skills/projects-heavy profiles
- Clean minimal aesthetic: one subtle accent color for section headers only (dark teal or navy), generous whitespace, no boxes
- 10pt or 11pt font, 0.65in margins, ATS-friendly structure
- Escape all special characters

---

CONTENT:
[PASTE YOUR RESUME CONTENT HERE]
```

---

Three things that make it model-agnostic:

**Explicit stage gates** — tells the model to stop and wait between stages, so no LLM races ahead to LaTeX before refining.

**Self-contained rules** — every constraint is spelled out inline; it doesn't rely on the model "knowing" what a good resume looks like.

**No tool-specific syntax** — no XML tags, no Claude-only features, no system-prompt tricks. Pure instruction text that any model parses correctly.