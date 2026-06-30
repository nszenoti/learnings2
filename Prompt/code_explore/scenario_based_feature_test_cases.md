
Behavior documentation format — use when explaining feature scenarios:


**Scenario N: [User action / situation]**

[state before] → [user does X] → [expected outcome]

Package API: `methodName()` — one-line what it does
**[Consumer calls this / Package automatic.]** [When exactly.]
[Optional: caveat or limitation in one line.]
Rules:

State the user action in plain words, not technical terms
Show concrete values in the example (badge shows 12, not badge shows N)
Say explicitly: consumer calls OR package automatic — never vague
One caveat max, only if it affects consumer behavior
No explanation of internals unless consumer must know
Save this as a feedback/pattern memory. Label: scenario-doc-format.