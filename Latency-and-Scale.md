# Latency & scale — sub-second, at millions

Two questions a reviewer always asks: *why is it fast?* and *does it stay fast when the corpus is 1000× bigger?* Same answer both times: **do the expensive work offline, and never do anything O(corpus) at request time.** Off **[[Production-and-Scale]]**.

## The latency budget

All heavy work — OCR, embedding, indexing — is **offline** in the write path (**[[Data-Pipeline]]**). At serve time the request path (`api.py`) is:

```
route (classify)          ~ms
 ├ compute path  → one SQL aggregate over structured tables
 └ retrieve path → ANN lookup + cheap rerank + ground/abstain (grounding.py)
render viz + response
```

Nothing here scans the whole corpus. Today's demo ranks in-memory by `cosine_similarity` (`retrieval.py`); at scale that one step becomes an index lookup ↓.

## Why brute force dies

Scoring the query against **every** vector is **O(n)** per query — fine for thousands, fatal at millions (n comparisons × every request).

## The three scaling moves

- **ANN / HNSW** — walk a navigable small-world graph toward the nearest vectors in **~O(log n)** instead of O(n). That `log` is the *halving* intuition from **[[Foundations]]**: doubling the corpus adds **one** hop, not double the work. `log₂(1,000,000) ≈ 20` comparisons, not 1,000,000.
- **Inverted index** (for BM25 — **[[BM25]]**) — word → list of docs containing it, so you score only docs that share a query term, not all of them.
- **Metadata pre-filter** — restrict to tenant / date / region (the metadata chunks carry from **[[Chunking]]**) *before* scoring, shrinking n up front.

## The trade-off ANN makes

HNSW is **approximate** — it can miss a true nearest neighbour occasionally. You trade a sliver of **recall** (**[[Retrieval-Metrics]]**) for orders-of-magnitude speed, and tune the graph to hold recall where you need it. Exact search is only worth it when a miss is unacceptable *and* n is small.

**The soundbite:** *it's sub-second because everything expensive is precomputed offline; it stays sub-second at millions because retrieval is O(log n) via an ANN index, never an O(n) scan.*

---
**map:** [[Production-and-Scale]] · **→** [[Security-and-Isolation]]
