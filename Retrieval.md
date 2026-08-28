# Retrieval — the ladder

How the fuzzy-text engine finds the right document, from the simplest baseline to the production shape. Each rung fixes a weakness of the one below.

> 📓 **This page is the map.** Each rung has a *derive-it-and-code-it* page — worked examples + Ruby + the *why*:
> **[[Foundations]]** → **[[BM25]]** → **[[Embeddings]]** → **[[Hybrid-Search-and-RRF]]** → **[[Reranking]]** → **[[HNSW]]**.

## 1. Lexical — match the words

**TF-IDF** weights a term by frequency in a document (**TF**) × rarity across the corpus (**IDF**, log-compressed so ultra-rare words don't explode). Rank documents by **cosine similarity** to the question vector.

**BM25** is TF-IDF done right, and the real production lexical retriever. It adds:
- **Term-frequency saturation** (`k1`) — the 20th mention of a word barely beats the 3rd (diminishing returns).
- **Document-length normalization** (`b`) — a long document doesn't win just for containing more words.

**Strength:** exact tokens — serial numbers, invoice IDs, names. **Weakness:** blind to paraphrase (`car` ≠ `automobile`).

## 2. Semantic — match the meaning

An **embedding** model maps text to a dense vector (e.g. 768 numbers) so that *similar meaning → similar direction*. Retrieve by **cosine similarity** to the query's embedding — the *same* cosine as TF-IDF, just a different vector source.

**Strength:** paraphrase, synonyms, intent. **Weakness:** smears exact IDs (`FD-1042` ≈ `FD-1043`), needs a model + a vector store.

## 3. Hybrid — run both, then fuse

Because lexical and semantic catch *different* things, run both and merge. Their scores aren't comparable (BM25 scores vs cosine), so you fuse by **rank**, not score:

**Reciprocal Rank Fusion (RRF):** `score(doc) = Σ 1 / (k + rank_in_list)`, `k ≈ 60`. Documents ranked well in *both* lists rise to the top; no score normalization needed.

## 4. Rerank — re-read the top results together

Hybrid retrieves the right *set* but may not order it perfectly. A **cross-encoder** reranker reads each **query + document pair jointly** and scores relevance directly.

- **Bi-encoder** (retrieval): embeds query and docs *separately* → fast, coarse.
- **Cross-encoder** (rerank): reads them *together* → slow, precise.

So: **retrieve wide (~100) cheaply, rerank narrow (~10) precisely.** Usually the single biggest quality jump past hybrid.

## 5. Scale — indexes, not scans

Brute-force cosine is O(n) per query — fine for thousands, fatal at millions.

- **ANN / HNSW** — a navigable small-world graph you *walk* toward the nearest neighbours in ~O(log n), instead of comparing to every vector. → **[[HNSW]]** derives it from scratch.
- **Inverted index** (for BM25) — word → list of documents containing it, so you only score documents that share a query term.
- **Metadata filtering** — restrict to a tenant / date / region before scoring.

## The ladder, at a glance

| Rung | Adds | Reach for it when |
|---|---|---|
| BM25 | exact-term precision | you have IDs, codes, names |
| Embeddings | meaning / paraphrase | users phrase things their own way |
| Hybrid + RRF | both, fused | you want the best of both (usually) |
| Cross-encoder rerank | ranking accuracy | the right doc is retrieved but not on top |
| HNSW / inverted index | scale | millions of documents, sub-second |

The system today is at the **lexical** rung with a clean seam to swap in embeddings — see the `embed_text_as_tfidf_vector` production seam in the code.
