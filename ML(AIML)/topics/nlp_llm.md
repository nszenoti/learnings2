
# NLP & LLM — Curriculum Specification for an Intuitive Book

> A complete, ordered spec of every topic an agent should cover to produce a book that helps a reader genuinely _grok_ modern NLP, transformers, and large language models — from first principles to frontier research.

---

## Purpose & Audience

**Goal of the book:** Build deep, transferable intuition — not surface familiarity. A reader who finishes this book should be able to read any modern LLM paper, understand architectural choices, and reason about why things work.

**Target reader:** Someone comfortable with Python and basic calculus, but with no prior ML or NLP experience. Motivated, willing to go slow on hard topics.

**Writing style directive for the agent:**

- Every concept must be explained with a concrete analogy _before_ the formal definition
- No formula should appear without a plain-English sentence saying what it computes and why it exists
- Each chapter ends with a "mental model check" — 3 questions the reader should be able to answer in their own words
- Prefer depth over breadth — it is better to explain attention fully than to name 10 attention variants shallowly
- Code snippets in PyTorch where helpful, kept minimal and annotated line-by-line
- Recurring motif throughout: _"what problem is this solving, and what was broken before it?"_

---

## Book Structure

```
Part I   — Mathematical & ML Foundations        (Chapters 1–8)
Part II  — Language & Meaning Before Transformers (Chapters 9–16)
Part III — The Transformer Architecture          (Chapters 17–26)
Part IV  — Large Language Models                 (Chapters 27–36)
Part V   — Frontier & Advanced Topics           (Chapters 37–42)
Appendix — Resources, Papers, Glossary
```

---

## Part I — Mathematical & ML Foundations

_Framing for the agent:_ This part should feel like building tools, not doing homework. Every topic should be introduced with the question it answers later in the book.

### Chapter 1 — Linear Algebra for ML

- Scalars, vectors, matrices — notation and intuition
- Dot product: what it measures geometrically (similarity, projection)
- Matrix multiplication as a transformation of space
- Transpose, inverse, identity — when and why they matter
- Eigenvalues and eigenvectors — the directions a matrix doesn't rotate
- **Why this matters for LLMs:** attention scores are dot products; embeddings are vectors in high-dimensional space

### Chapter 2 — Probability & Statistics

- Probability distributions — discrete vs continuous
- Expectation, variance, standard deviation
- Conditional probability and Bayes' theorem
- Entropy: measuring uncertainty (Shannon entropy, intuition first)
- Cross-entropy: comparing two distributions — the foundation of every loss function
- KL-divergence: how far apart two distributions are
- **Why this matters:** language modeling is probability estimation; loss functions are cross-entropy

### Chapter 3 — Information Theory

- Information content of an event: -log(p)
- Entropy as expected information — "how surprised will I be on average?"
- Cross-entropy loss derived from first principles — not handed down as a formula
- Perplexity as exponentiated cross-entropy — what it means intuitively
- Mutual information — relevance to attention
- **Why this matters:** perplexity is the main LM evaluation metric; understanding it requires this chapter

### Chapter 4 — Calculus for Machine Learning

- Functions, limits, derivatives — the rate of change framing
- Partial derivatives and gradients — the direction of steepest ascent
- The chain rule — composition of functions, step by step
- Computational graphs — what they are and how they encode a forward pass
- Autograd intuition — how PyTorch tracks operations to compute gradients automatically
- **Why this matters:** backpropagation is just the chain rule applied to a computational graph

### Chapter 5 — Neural Networks from Scratch

- A single neuron: weighted sum + activation function
- Why activation functions exist — introducing non-linearity
- Common activations: ReLU, GELU, SiLU — behavior and use cases
- Multi-layer networks (MLPs): stacking layers, forward pass
- Weight initialization — why random weights, why scale matters
- Forward pass traced step by step in code

### Chapter 6 — Backpropagation

- The problem: how do we know which weights to change?
- Gradient descent: moving in the opposite direction of the gradient
- Backprop as reverse-mode autodiff through the chain rule
- Worked example: backprop through a 2-layer MLP by hand
- Why backprop is efficient: shared computation, not redundant

### Chapter 7 — Regularization & Generalization

- Overfitting: the gap between training and generalization
- Dropout: randomly zeroing activations, intuition and math
- Weight decay (L2 regularization): penalizing large weights
- Batch normalization: stabilizing activations during training
- Early stopping: when to stop training
- **Key insight:** regularization is encoding a prior belief that simpler models generalize better

### Chapter 8 — Optimizers

- Stochastic gradient descent (SGD): the baseline
- Momentum: accumulating gradient history to smooth updates
- RMSProp: adapting learning rate per-parameter
- Adam: combining momentum and adaptive rates — the default LLM optimizer
- Learning rate schedules: warmup, cosine decay, why they matter
- **Gotcha:** Adam's memory cost scales with model size — important at LLM scale

---

## Part II — Language & Meaning Before Transformers

_Framing for the agent:_ Show what was hard before transformers. Each chapter should leave the reader feeling the limitation that the next technique addresses.

### Chapter 9 — Tokenization

- Why characters alone are insufficient — vocabulary explosion
- Why words alone fail — morphology, OOV, language diversity
- Byte Pair Encoding (BPE): the algorithm, step by step, with a worked example
- WordPiece and SentencePiece — how they differ from BPE
- Byte-level BPE (GPT-2 onwards) — why operating on raw bytes is elegant
- Vocabulary size tradeoffs: large vocab vs small vocab effects on model behavior
- **Worked example:** tokenize the same sentence with different tokenizers, compare outputs
- **Key gotcha:** tokenization choices silently affect arithmetic, coding, and non-English performance

### Chapter 10 — Word Embeddings

- The core idea: words as points in a geometric space
- One-hot encoding and its problems (orthogonal, no similarity)
- Word2Vec: skip-gram and CBOW objectives
- The distributional hypothesis: words that appear in similar contexts have similar meanings
- GloVe: leveraging global co-occurrence statistics
- FastText: subword embeddings, handling morphology
- Visualizing embedding space: PCA, t-SNE, analogies ("king - man + woman = queen")
- **Limitation:** static embeddings — one vector per word regardless of context

### Chapter 11 — Language Modeling

- The language modeling objective: P(next token | previous tokens)
- N-gram models: counting, smoothing, limitations
- Why language modeling is a powerful pre-training objective
- Perplexity revisited: a concrete LM evaluation metric
- **Bridge:** everything from here forward is a better way to estimate this probability

### Chapter 12 — Recurrent Neural Networks

- Sequential processing: why order matters for language
- The RNN cell: hidden state as memory
- Unrolling in time — how the forward pass works
- Backpropagation through time (BPTT)
- The vanishing gradient problem: why long-range dependencies break RNNs
- Exploding gradients and gradient clipping

### Chapter 13 — LSTMs & GRUs

- LSTM: gates as learned memory management (forget, input, output)
- Why gates solve the vanishing gradient problem
- GRU: simplified gating, fewer parameters
- Bidirectional RNNs: reading a sequence forward and backward
- **Limitation that motivates transformers:** still sequential, can't parallelize, still struggles at very long range

### Chapter 14 — Encoder–Decoder Architecture

- The seq2seq framework: map input sequence to output sequence
- Machine translation as the motivating problem
- Encoder: compressing a sequence into a fixed-size context vector
- Decoder: generating output tokens autoregressively
- The bottleneck problem: one vector must encode everything
- **This limitation directly motivates attention**

### Chapter 15 — Attention (Bahdanau, Pre-Transformer)

- The key insight: let the decoder look at all encoder states, not just the last one
- Alignment scores: how relevant is encoder state j to decoder step i?
- Soft attention: a weighted average over encoder states
- How attention solves the bottleneck problem
- Visualizing attention weights: what does the model "look at" during translation?
- **Bridge:** this mechanism will become the core of the transformer

### Chapter 16 — NLP Tasks & Evaluation Metrics

- Text classification: intent detection, sentiment, NLI
- Named entity recognition (NER): span detection, IOB tagging
- Evaluation metrics: accuracy, F1, BLEU, ROUGE
- Why BLEU and ROUGE are flawed but still standard
- The shift from task-specific models to pretrain-then-finetune

---

## Part III — The Transformer Architecture

_Framing for the agent:_ This is the heart of the book. Go slow. Every subsection deserves diagrams described in prose. Build the full picture component by component, then show how they fit together.

### Chapter 17 — The Transformer: Big Picture

- "Attention Is All You Need" — Vaswani et al. 2017, the paper and its context
- What problem it solved: parallelism + long-range dependencies simultaneously
- High-level architecture: encoder stack, decoder stack, encoder-decoder attention
- The three transformer families: encoder-only (BERT), decoder-only (GPT), encoder-decoder (T5)
- Why decoder-only won for language modeling

### Chapter 18 — Scaled Dot-Product Attention

- The three matrices: Query (Q), Key (K), Value (V) — concrete intuitions for each
    - Query: "what am I looking for?"
    - Key: "what do I contain?"
    - Value: "what do I return if matched?"
- Computing attention scores: Q · Kᵀ
- Why scale by 1/√dk — the softmax saturation problem
- Softmax over scores → attention weights
- Weighted sum over Values → output
- Full formula and walkthrough with small concrete numbers

### Chapter 19 — Multi-Head Attention

- Why one attention head is insufficient
- Splitting Q, K, V into h heads — each head attends to a different representation subspace
- What different heads learn in practice (syntactic vs semantic patterns)
- Concatenating head outputs and projecting
- Computational cost: O(n²·d) — the quadratic attention problem introduced here
- **Key intuition:** multiple heads = multiple ways of looking at relationships simultaneously

### Chapter 20 — Masked & Causal Attention

- Why masking is necessary for autoregressive generation
- Causal mask: the upper-triangular matrix that prevents attending to future tokens
- Padding mask: handling variable-length sequences in batches
- Cross-attention in encoder-decoder models: decoder queries attend to encoder keys/values
- Implementation detail: setting masked positions to -∞ before softmax

### Chapter 21 — Positional Encoding

- The problem: attention is permutation-invariant by default
- Sinusoidal positional encoding: the original approach, why sinusoids, what the pattern encodes
- Learned positional embeddings: just train them, simpler but less generalizable
- Relative positional encoding: encoding distance rather than absolute position
- RoPE (Rotary Position Embedding): rotating Q and K in complex space — the modern standard
- ALiBi: adding a linear bias to attention scores — extrapolates to longer sequences
- **Why this matters:** positional encoding choice affects context window extrapolation

### Chapter 22 — Feed-Forward Layers

- The FFN sublayer: two linear transforms with a non-linearity between them
- Role in the transformer: where "thinking" happens between attention steps
- Standard FFN: Linear → ReLU → Linear
- Gated FFN variants: SwiGLU (Llama), GeGLU — why they outperform standard ReLU
- The FFN as a key-value memory (Geva et al.) — an illuminating way to think about it
- FFN dimension is typically 4× the model dimension — the standard ratio and why

### Chapter 23 — Layer Normalization & Residual Connections

- Why deep networks are hard to train without normalization
- Batch normalization vs layer normalization — why LayerNorm won for transformers
- RMSNorm: simplified layer norm, used in LLaMA — just rescale, no centering
- Residual connections: the skip that lets gradients flow through depth
- Pre-norm vs post-norm: placing LayerNorm before vs after the sublayer — pre-norm is more stable
- Why both together (norm + residual) are non-negotiable for deep transformers

### Chapter 24 — KV Cache

- The problem: at inference time, recomputing keys and values for every new token is wasteful
- KV cache: storing past K and V matrices, only computing for the new token
- Memory implications: KV cache grows with sequence length and batch size
- Why KV cache is why inference is expensive at long context
- Grouped-query attention (GQA): sharing KV heads across query heads — Llama 2/3 uses this
- Multi-query attention (MQA): extreme version, one KV head for all query heads

### Chapter 25 — Full Transformer Walkthrough

- End-to-end forward pass: from input tokens to output logits
- Embedding layer: token embeddings + positional encodings
- Each transformer block: LayerNorm → Self-Attention → Residual → LayerNorm → FFN → Residual
- Final projection to vocabulary size (unembedding layer / lm_head)
- Worked example: trace a 5-token input through a 2-layer transformer with small dimensions

### Chapter 26 — Scaling Laws

- The Kaplan et al. (2020) scaling laws: loss as a function of compute, model size, data
- The Chinchilla paper (2022): model size and training tokens should scale together
- What Chinchilla showed the field was doing wrong (undertrained large models)
- The compute-optimal frontier: for a given compute budget, optimal N and D
- Emergent capabilities: behaviors that appear unpredictably at scale
- Why scaling laws matter for anyone building or evaluating LLMs

---

## Part IV — Large Language Models

_Framing for the agent:_ Transition from "how the architecture works" to "how modern LLMs are actually built." Be candid about what the field knows and what remains empirically mysterious.

### Chapter 27 — Pre-Training

- The pre-training objective: next-token prediction on a large corpus
- Why this simple objective produces capable models (the implicit learning argument)
- Data curation: web crawl → filtering → deduplication → quality signals
- Why data quality matters as much as quantity (FineWeb, Dolma, RedPajama analyses)
- The training loop at scale: gradient accumulation, mixed precision (BF16), gradient checkpointing
- Compute budgets: FLOPs per token, how to estimate training cost

### Chapter 28 — Tokenizer Training

- BPE training algorithm in detail: starting from characters, merging frequent pairs
- How vocabulary size is chosen
- Special tokens: [BOS], [EOS], [PAD], [SEP] — what they do
- Tokenizer encoding of numbers and code — why LLMs struggle with arithmetic
- Sentencepiece vs tiktoken vs HuggingFace tokenizers

### Chapter 29 — Supervised Fine-Tuning (SFT)

- The alignment problem: base models predict text, they don't follow instructions
- Instruction datasets: FLAN, Alpaca, ShareGPT, Open Hermes
- The SFT training loop: fine-tune on (instruction, response) pairs
- Format matters: system prompt, user turn, assistant turn structure
- Overfitting on small instruction datasets — why it's easy to ruin a base model
- Chat templates: how input is formatted for instruction-tuned models

### Chapter 30 — RLHF (Reinforcement Learning from Human Feedback)

- Why SFT alone is insufficient: models can still be unhelpful, harmful, or dishonest
- Step 1: Collect human preference data — rank model outputs
- Step 2: Train a reward model to predict human preferences
- Step 3: PPO (Proximal Policy Optimization) — use the reward model to fine-tune the LLM
- KL penalty: preventing the policy from drifting too far from the SFT baseline
- The InstructGPT paper (Ouyang et al. 2022) — what it showed and why it mattered
- Limitations of RLHF: reward hacking, cost of human annotation, PPO instability

### Chapter 31 — Direct Preference Optimization (DPO)

- Why DPO replaced PPO in most modern pipelines
- The key insight: the reward model is implicit in the policy itself
- DPO objective: directly optimize on preference pairs without a separate reward model
- Comparison to RLHF: simpler, more stable, cheaper, but potentially less powerful
- Variants: IPO, KTO, ORPO — brief overview
- **This is now the dominant alignment technique** — essential to understand

### Chapter 32 — Parameter-Efficient Fine-Tuning

- Why full fine-tuning is expensive: all parameters need gradients and optimizer states
- LoRA (Low-Rank Adaptation): factorize weight updates into two small matrices
- Why low-rank works: weight updates during fine-tuning are empirically low-rank
- QLoRA: quantize the base model to 4-bit, fine-tune only LoRA adapters in 16-bit
- Adapter layers, prefix tuning, prompt tuning — brief comparison
- When to use LoRA vs full fine-tuning vs prompting

### Chapter 33 — Inference & Sampling

- Greedy decoding: always pick the highest probability token
- Temperature: scaling logits before softmax — flattens or sharpens the distribution
- Top-k sampling: only sample from the k most probable tokens
- Top-p (nucleus) sampling: sample from the smallest set whose cumulative prob ≥ p
- Beam search: maintain multiple hypotheses — useful for structured output
- Repetition penalty, presence penalty
- Why sampling randomness matters: temperature 0 ≈ deterministic, temperature 1 = model's learned distribution

### Chapter 34 — RAG (Retrieval-Augmented Generation)

- The problem RAG solves: static knowledge, hallucination on factual queries
- Architecture: retriever + reader (the LLM)
- Dense retrieval: embedding both query and documents, nearest-neighbor search
- Vector databases: FAISS, Pinecone, Chroma — what they store and how they search
- Chunking strategies: how to split documents for retrieval
- RAG vs fine-tuning: when to use each
- Limitations: retrieval quality ceiling, context window constraints

### Chapter 35 — Evaluation

- The eval problem: what does it mean for an LLM to be "good"?
- Perplexity: necessary but not sufficient
- MMLU, HellaSwag, ARC, BIG-Bench: what they test and their limitations
- LLM-as-judge: using a frontier model to evaluate another model's outputs
- Human evaluation: gold standard, expensive, slow
- Contamination: the risk that eval sets are in training data
- Hallucination benchmarks: TruthfulQA, FActScore
- Why the field struggles to agree on metrics

### Chapter 36 — Hallucination

- What hallucination is: fluent, confident, factually wrong output
- Types: intrinsic (contradicts context), extrinsic (contradicts world knowledge)
- Why hallucination is a fundamental property of next-token prediction
- Mitigation strategies: RLHF with factuality reward, RAG, citation grounding
- Calibration: models that know what they don't know
- The open research problem: solving hallucination without crippling fluency

---

## Part V — Frontier & Advanced Topics

_Framing for the agent:_ These chapters should read like guided tours of active research, not settled knowledge. Acknowledge uncertainty. Point to papers.

### Chapter 37 — Mixture of Experts (MoE)

- Dense vs sparse models: not all parameters need to activate for every token
- The MoE layer: replace FFN with N expert FFNs + a router
- Load balancing: ensuring experts are used evenly (auxiliary loss)
- Mixtral 8x7B as a worked case study
- Memory vs compute tradeoffs: more parameters, same active compute
- Routing collapse: a key failure mode

### Chapter 38 — Efficient Attention

- The quadratic problem: O(n²) attention cost limits context length
- Flash Attention: reordering computation to minimize HBM I/O — the key insight
- Flash Attention 2 & 3: parallelism improvements
- Sliding window attention (Mistral): each token attends only to its local window
- Why efficient attention is what enabled 128k+ context windows

### Chapter 39 — Chain-of-Thought & Reasoning

- The CoT finding: asking models to "think step by step" dramatically improves reasoning
- Zero-shot CoT vs few-shot CoT
- Process reward models vs outcome reward models
- o1/o3-style reasoning: extended thinking, test-time compute scaling
- The emerging picture: reasoning as a separate axis from knowledge
- Scratchpads, internal monologue, and the debate about whether models "reason"

### Chapter 40 — Multimodal Models

- Vision-language models: how images are tokenized (patch embeddings, ViT)
- CLIP: aligning image and text representations in a shared space
- LLaVA, GPT-4V, Gemini: how visual tokens are fed into a language model
- Audio and speech: Whisper architecture, speech tokenization
- Interleaved multimodal generation: generating images and text together

### Chapter 41 — Agents & Tool Use

- What makes an LLM an agent: perception → reasoning → action loop
- ReAct: reasoning and acting interleaved
- Function calling: structured outputs that invoke tools
- The Model Context Protocol (MCP): standardizing tool APIs for agents
- Memory: in-context, external (databases), in-weights
- Multi-agent systems: orchestrators and subagents
- Failure modes: compounding errors, irreversible actions, prompt injection

### Chapter 42 — Safety, Alignment & Constitutional AI

- The alignment problem: capable but not aligned to human values
- Constitutional AI (CAI): using principles and self-critique to steer behavior
- RLAIF: using AI feedback instead of human feedback for scalability
- Red-teaming: adversarial probing for harmful behaviors
- Mechanistic interpretability: understanding what's happening inside models (circuits, features)
- Synthetic data: training on model-generated data, risks and benefits
- Open problems: the field's honest assessment of what isn't solved

---

## Appendix

### A — Essential Papers (in reading order)

1. Vaswani et al. (2017) — Attention Is All You Need
2. Devlin et al. (2018) — BERT
3. Radford et al. (2019) — GPT-2
4. Brown et al. (2020) — GPT-3 / few-shot learners
5. Kaplan et al. (2020) — Scaling Laws for Neural Language Models
6. Wei et al. (2022) — Chain-of-Thought Prompting
7. Hoffmann et al. (2022) — Chinchilla / Training Compute-Optimal LLMs
8. Ouyang et al. (2022) — InstructGPT / RLHF
9. Hu et al. (2021) — LoRA
10. Rafailov et al. (2023) — Direct Preference Optimization
11. Dao et al. (2022) — Flash Attention
12. Jiang et al. (2024) — Mixtral 8x7B

### B — Recommended Learning Resources

- Andrej Karpathy — _Neural Networks: Zero to Hero_ (video series, builds GPT-2 from scratch)
- Jay Alammar — _The Illustrated Transformer_ (best visual intuition)
- The Annotated Transformer (Harvard NLP) — paper + code side by side
- Sebastian Ruder's NLP blog — deep technical dives
- HuggingFace course — practical implementation throughout
- Lilian Weng's blog — thorough, accurate deep dives on any topic in this book

### C — Glossary

Every bolded term in the book should be collected here with a one-sentence definition and the chapter where it's introduced.

---

## Notes for the Agent Writing the Book

- **Do not assume prior ML knowledge.** Chapter 1 starts from scratch.
- **Every abstract concept needs a concrete analogy first.** Formal treatment comes second.
- **Show the progression of ideas.** Each part should feel like it solves a problem introduced by the previous part.
- **Mental model checks at the end of each chapter** — 3 questions the reader should answer in their own words, without looking back.
- **Code is optional but welcome** — short, annotated PyTorch snippets at key moments. Never more than 20 lines without explanation.
- **Be honest about what is unknown.** In Part V especially, clearly distinguish "this is how it works" from "this is our current best hypothesis."
- **Papers are signposts, not required reading.** Reference them, summarize the key finding, don't require the reader to have read them.
- **Tone:** rigorous but conversational. Think "brilliant friend who is a researcher" rather than "textbook author."

---

_Spec version: 1.0 · Curated June 2026 · 42 chapters across 5 parts_

