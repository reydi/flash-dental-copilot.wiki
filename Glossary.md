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
