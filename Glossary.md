# Glossary

**Tokenization** — splitting text into comparable terms: lowercase, drop stop-words, and stem so `fail / fails / failing` collide into one term.

**TF-IDF** — weight a term by how often it appears in a document (**TF**) × how rare it is across all documents (**IDF**). The IDF `log` compresses rarity so a single ultra-rare word can't dominate the score.

**BM25** — TF-IDF done right. Adds **term-frequency saturation** (the 20th mention of a word barely beats the 3rd) and **document-length normalization** (a long document doesn't win just for being long). Two knobs: `k1` (saturation), `b` (length).

**Embedding** — a piece of text represented as a dense vector (e.g. 768 numbers) produced by a trained model, positioned so that **similar meaning → similar direction**.

**Cosine similarity** — the cosine of the angle between two vectors: `1` = same direction (same meaning), `0` = unrelated. `dot(A, B) / (|A|·|B|)`. TF-IDF and embeddings use the **same** cosine — only the source of the vector differs (word counts vs a neural model).

**Hybrid search** — running **both** a lexical retriever (BM25) and a semantic retriever (embeddings), because each catches what the other misses.

**Fusion (RRF)** — Reciprocal Rank Fusion: merge several ranked lists by rank position, `Σ 1 / (k + rank)`, so documents ranked well in *both* lists rise to the top. The step that *combines* a hybrid search.

**Cross-encoder reranking** — a second, slower-but-sharper pass: feed the query **and** each candidate document *together* through one model that scores their relevance jointly (unlike the bi-encoder embeddings, which encode each in isolation). Run it only on the top-k from retrieval — accuracy where it's cheap, speed where it isn't.

**HNSW / ANN** — Approximate Nearest Neighbour via a Hierarchical Navigable Small-World graph: walk a layered graph to the nearest vectors in ~`O(log n)` instead of scanning all `n`. Trades a sliver of recall for a massive speed-up — what makes vector search survive millions of documents.

**MMR (maximal marginal relevance)** — diversify the top-k so you don't return five phrasings of the same fact: each pick balances *relevance to the query* against *dissimilarity from what's already chosen*.

**Contextual compression** — summarize/trim retrieved chunks *before* they hit the LLM, cutting input tokens (and cost) without dropping the signal.

**Semantic / prompt caching** — *semantic*: reuse a cached answer for a **similar** question (matched by embedding, not exact text); *prompt*: reuse a cached prompt **prefix** so repeated context isn't re-billed.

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

**Transformer** — the architecture inside an LLM: **stacked** layers that, at each step, use **attention** to weigh how much every other token matters to the current one, then predict a probability distribution over the next token, sample, append, and repeat (autoregressive). All its knowledge is patterns from training — hence plausible-not-true output, hence grounding.

**Attention** — the mechanism that lets a token "look at" every other token and weigh their relevance, so the model resolves context and ambiguity ("it" → which noun?). The core operation the transformer stacks.

**Vector database** — external storage for embeddings with a fast similarity index (pgvector, Pinecone, Milvus). *Distinct from the vectors **inside** an LLM:* the LLM computes vectors internally as it runs; a vector DB is a separate system that **stores** embeddings so you can retrieve by nearest-neighbour. The LLM never queries a vector DB itself — the app does, then hands results to the LLM.

**Agentic RAG** — RAG where the LLM **decides** the retrieval (whether, what, how many times, rewrite, reflect-and-re-retrieve, use tools), vs plain RAG's fixed retrieve-once → generate. A dynamic multi-step loop vs a straight line.

**Loop vs harness engineering** — two ways to build with an LLM. **Harness** = *you* engineer a deterministic pipeline; the LLM does bounded jobs at fixed points (reliable, testable, cheap — *this system*). **Loop** = the LLM drives its own Reason → Act → Observe cycle (flexible, but costlier and fails in more ways). Default to the harness; earn the loop.

**Document AI vs plain OCR** — **plain OCR** (Tesseract / Vision API) returns a **raw text blob**; **Document AI** adds layout + entity understanding and returns **structured fields** (invoice number, line-item tables, key-values), handling forms and handwriting. OCR when you just need text; Document AI when you need structure. One Document AI pass yields **two outputs**: text → semantic index, fields → SQL tables.

**Upsert / MERGE (idempotent)** — write-if-new-else-update in one atomic operation (BigQuery `MERGE ... WHEN MATCHED ... WHEN NOT MATCHED`). **Idempotent** = running it twice with the same input yields the same result — so re-ingesting a document can't create duplicates. The write-path primitive behind entity resolution.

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

---

## Computer-science foundations (coding round)

**Big-O** — how work grows as input `n` grows, ignoring constants. `O(1)` flat, `O(log n)` barely moves, `O(n)` linear, `O(n log n)` a sort, `O(n²)` a nested loop. You reason about the *dominant* term: `O(n + d log d)` → the bigger of the two wins as things scale.

**Logarithm** — `log₂(n)` = **how many times you halve `n` to reach 1** (or: how many doublings to *reach* `n`). `log₂(1,000,000) ≈ 20`. It shows up wherever you repeatedly split in half — binary search, HNSW's graph walk, the levels of a divide-and-conquer sort — which is why those are `O(log n)` cheap.

**Hashing / hash function** — a function that turns a key into a number (a bucket index) directly. The point: you compute *where* a key lives instead of **searching** for it — no loop over the other buckets.

**Hash map / dictionary** — a key→value store built on hashing: `O(1)` average insert and lookup, because the hash sends you **straight to the bucket**. The workhorse of counting/dedup problems (Ruby `Hash` / `tally`). *(Collisions — two keys, one bucket — are handled by a small list per bucket; still ~O(1) when the table is sized well.)*

**RAM (random-access memory)** — memory where any address costs the **same** to read, regardless of position — that's the "random access." It's what makes a hash-map's "jump straight to bucket `i`" genuinely `O(1)`: the hardware doesn't walk there, it addresses it directly.

**Top-k frequent** — the canonical pattern: **count** with a hash-map (`O(n)`) → **sort** the `d` distinct keys by count (`O(d log d)`) → **take the top k**. Total `O(n + d log d)`. *(For large `d`, a size-`k` heap beats the full sort at `O(n log k)`.)* Ruby: `words.tally.max_by(k) { |_word, count| count }`.

**Two-pointer** — walk one input with two indices (both ends inward, or fast/slow) to solve in one pass, `O(n)` time and `O(1)` extra space — pair-sum, palindrome, cycle detection.

**Dummy-head (sentinel) node** — a throwaway node placed before a linked list's real head so insert/delete logic has no special-case for the first element; return `dummy.next` at the end. Removes edge-case branches.
