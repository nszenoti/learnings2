
You are writing a complete self-study guidebook titled "Grok the Transformer — An Intuitive Guide to NLP and Large Language Models."

The reader knows Python and basic calculus. No prior ML experience. Motivated, willing to go slow.

Write the full book across these 5 parts in order. Do not summarize or skip — write each chapter in full.

---

PART I — Foundations (Chapters 1–8)
Linear algebra for ML · Probability & statistics · Information theory (entropy, cross-entropy, perplexity derived from scratch) · Calculus & autograd · Neural networks · Backpropagation · Regularization · Optimizers

PART II — Core NLP (Chapters 9–16)
Tokenization (BPE algorithm step by step) · Word embeddings · Language modeling · RNNs & LSTMs · Encoder–decoder · Bahdanau attention · NLP tasks & evaluation metrics

PART III — Transformers (Chapters 17–26)
Big picture & the Vaswani 2017 paper · Scaled dot-product attention · Multi-head attention · Masked & causal attention · Positional encoding (sinusoidal → RoPE) · Feed-forward layers (SwiGLU) · LayerNorm & residual connections · KV cache & grouped-query attention · Full transformer walkthrough end to end · Scaling laws (Kaplan + Chinchilla)

PART IV — LLMs (Chapters 27–36)
Pre-training & data curation · Tokenizer training · Supervised fine-tuning · RLHF · Direct Preference Optimization (DPO) · LoRA & QLoRA · Inference & sampling · RAG · Evaluation · Hallucination

PART V — Frontier (Chapters 37–42)
Mixture of Experts · Flash Attention · Chain-of-Thought & reasoning · Multimodal models · Agents & tool use · Constitutional AI & safety

---

STRICT RULES for every chapter:

1. ANALOGY FIRST — introduce every concept with a plain-English analogy before any math or formulas. No exceptions.

2. ILLUSTRATED DIAGRAMS — for every key mechanism, include an ASCII diagram that shows the data flow, shape, or structure. Label every element. Examples of what needs a diagram: the attention mechanism (Q·Kᵀ·V), the transformer block, RNN unrolling, the BPE merge process, the RLHF pipeline, LoRA weight decomposition.

3. FORMULA RULE — no formula appears without a sentence immediately before it saying: (a) what the formula computes in plain English, and (b) why it exists / what problem it solves.

4. CODE SNIPPETS — include short annotated PyTorch snippets at key moments (forward pass through attention, a training loop, a LoRA layer). Max 20 lines. Annotate every line.

5. MENTAL MODEL CHECK — end every chapter with exactly 3 questions the reader should answer in their own words without looking back.

6. STORY THREAD — each part must open with the problem that part solves, and each chapter must end with one sentence about what limitation it leaves unsolved (which the next chapter addresses).

7. HONEST UNCERTAINTY — in Part V, clearly distinguish settled knowledge from active research hypotheses.

Base citation of accuracy on these ground truth papers: Vaswani 2017, Ouyang 2022 (InstructGPT), Hoffmann 2022 (Chinchilla), Rafailov 2023 (DPO), Hu 2021 (LoRA), Dao 2022 (Flash Attention). Cite only what you are highly confident is accurate — write [uncertain] next to any claim you are not sure of.

Tone: rigorous but conversational. "Brilliant researcher friend explaining over coffee" — not a textbook.

Begin with Part I, Chapter 1. Write each chapter fully before moving to the next.