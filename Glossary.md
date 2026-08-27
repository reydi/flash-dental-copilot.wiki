# Glossary

**Tokenization** — splitting text into comparable terms: lowercase, drop stop-words, and stem so `fail / fails / failing` collide into one term.

**TF-IDF** — weight a term by how often it appears in a document (**TF**) × how rare it is across all documents (**IDF**). The IDF `log` compresses rarity so a single ultra-rare word can't dominate the score.

**BM25** — TF-IDF done right. Adds **term-frequency saturation** (the 20th mention of a word barely beats the 3rd) and **document-length normalization** (a long document doesn't win just for being long). Two knobs: `k1` (saturation), `b` (length).

**Embedding** — a piece of text represented as a dense vector (e.g. 768 numbers) produced by a trained model, positioned so that **similar meaning → similar direction**.

**Cosine similarity** — the cosine of the angle between two vectors: `1` = same direction (same meaning), `0` = unrelated. `dot(A, B) / (|A|·|B|)`. TF-IDF and embeddings use the **same** cosine — only the source of the vector differs (word counts vs a neural model).

**Hybrid search** — running **both** a lexical retriever (BM25) and a semantic retriever (embeddings), because each catches what the other misses.

**Fusion (RRF)** — Reciprocal Rank Fusion: merge several ranked lists by rank position, `Σ 1 / (k + rank)`, so documents ranked well in *both* lists rise to the top. The step that *combines* a hybrid search.

**Grounding** — an answer must be traceable to retrieved evidence (or a computed number) and **cited** to its source — never invented.

**Abstain** — when no retrieved document clears the similarity threshold, the system returns *"not in our records"* instead of guessing. A confident wrong answer is worse than an honest "I don't know."

**Recall@k / nDCG** — retrieval-quality metrics. *Recall@k*: is the right document in the top-k? *nDCG*: is it near the **top**? (rewards rank).

**Faithfulness** — a *generation* metric: is every claim in the answer supported by the cited evidence? (often scored by an LLM judge).

**Entity resolution / dedup** — collapsing records that refer to the same real thing: deterministic keys → embedding similarity → human review, written via an idempotent **upsert** with provenance.

**Read model vs write model** — the copilot only *reads*; all data hygiene (dedup, provenance, freshness, gating) lives in a separate *write* path (ingestion). This keeps every answer reproducible and auditable.

**Computed, not generated** — numbers (KPIs) are computed by code / SQL over structured tables; the model only ever *explains* a number it did not invent.

---

## AI/ML ecosystem terms

**Model** — a trained function mapping input → output, defined by learned **parameters (weights)**. "Gemini Flash" is a model; an embedding model is a model; an LLM is a (large) model.

**Autoregressive** — generating one token at a time, each conditioned on all previous ones. *A storyteller who commits to each word before choosing the next, never seeing the future* — which is why generation is sequential and cost grows with length.

**Frozen weights** — after training, the parameters never change during use. *A printed textbook: same words for every reader; to update it you print a new edition (retrain).* Why the model has no memory of your chats and a knowledge cutoff.

**Pre-training → fine-tuning → alignment** — pre-train = learn language on a huge corpus (frozen at a cutoff); fine-tune = teach a task/**behaviour** on example pairs (adjusts weights); alignment (RLHF / constitutional) = shape it to be helpful and safe.

**Fine-tuning** — training a pre-trained model further on task examples to bake in a **behaviour/format** (e.g. always emit this JSON), never facts. *(LoRA / PEFT = cheap fine-tuning of a few extra params.)*

**Hallucination** — fluent, plausible text that isn't true — because the model predicts *plausible* tokens, not *true* ones. The reason we ground and compute.

**Dense vs Mixture-of-Experts (MoE)** — **dense** = every parameter runs for every token. **MoE** = many "expert" sub-networks + a router that sends each token to only a few. *A hospital that triages you to 2 specialists instead of every doctor* — huge total capacity, small cost per query.

**Constitutional AI** — Anthropic's alignment method: the model **critiques and rewrites its own answers** against a written set of principles (a "constitution"), instead of humans grading each output. *Teaching values via a code of conduct + self-check.*

**Open-weight** — the model's trained weights are published (Llama, Mistral, Qwen), so you can download, run, inspect, and fine-tune it yourself. *The cake sent home, vs the restaurant-only dish* (closed / API models like GPT, Claude, Gemini).

**Multimodal** — a model that handles multiple **modalities** (data types: text, image, audio, video), not just text. Gemini can read an invoice *image* + a text question together. *(Note: "modal/modality" = a data type; "model" = the trained network — different words.)*

**LLM-as-judge** — using a capable LLM, given a rubric, to grade or compare outputs (e.g. faithfulness). *A scalable examiner* — but validate it against human labels, since judges have biases (they favour longer / their-own-style answers).

**Context window** — how many tokens the model can attend to at once. Bigger ≠ free: cost + latency scale with tokens, and models get **"lost in the middle"** of huge contexts.

**Temperature** — the randomness of generation. `0` = deterministic (always the top token); higher = more varied. Grounded, factual answers use **low temperature**.

**MLOps / LLMOps** — DevOps for AI: CI/CD + versioning + monitoring, **plus** versioning **data and models**, watching for **drift**, and **eval gates**. LLMOps shifts the focus from training weights to versioning **prompts + retrieval**, plus eval, tracing, and cost monitoring.

**Managed vs self-hosted** — managed (Vertex / an API): **pay per use**, no ops, but per-unit cost adds up and data leaves your walls. Self-hosted (open model on your GPUs): **fixed cost**, full data control (residency), but you run the infra. Choose by **volume + residency**.

**SLA / SLO** — an **SLA** is the provider's service guarantee (uptime %); an **SLO** is *your* target for *your* users (e.g. p95 latency < 500ms), which you meet by configuring autoscaling, provisioned throughput, and regional redundancy.
