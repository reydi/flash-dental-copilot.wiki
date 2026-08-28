# Hybrid search + Reciprocal Rank Fusion (RRF)

Rung 3 of the [[Retrieval]] ladder. [[BM25]] and [[Embeddings]] catch *different* things (exact terms vs meaning), so run **both** and merge.

## Why you can't just add the scores

BM25 is **unbounded** (0 → 30+); cosine is **0 → 1**. Add them and BM25 obliterates the semantic signal:
```
D1 (great lexical):  BM25 18.0 + cosine 0.40  = 18.40
D2 (great semantic): BM25  2.0 + cosine 0.90  =  2.90   ← best meaning-match, buried
```
Min-max normalizing is fragile (per-query distributions shift; one outlier wrecks the scaling).

## RRF — combine by RANK, not score

```
RRF(d) = Σ over retrievers  1 / (k + rank_r(d))        k ≈ 60
```
Rank ignores the incompatible scales entirely. High rank in *either* list boosts; high in *both* wins.

**Worked example — `"cancel my subscription"`:**

| Doc | BM25 rank | Semantic rank | RRF = 1/(60+r₁)+1/(60+r₂) |
|---|---|---|---|
| D1 `"how to cancel a subscription"` | 1 | 2 | **0.03252** ← wins (both agree) |
| D2 `"steps to stop your recurring plan"` | 3 | 1 | 0.03226 ← rescued by semantic |
| D3 `"cancel your credit card"` | 2 | 4 | 0.03176 |
| D5 `"end your membership today"` | 4 | 3 | 0.03150 |
| D4 `"update your billing address"` | 5 | 5 | 0.03076 |

**Consensus rises (D1); each retriever rescues the other's blind spot (D2, which BM25 nearly missed).** The absolute numbers are close by design — RRF is a rank-based vote; the **order** is the output.

## Code

```ruby
def reciprocal_rank_fusion(ranked_lists, k: 60, top_k: 3)
  scores = Hash.new(0.0)
  ranked_lists.each do |ranked_docs|
    ranked_docs.each_with_index { |doc_id, i| scores[doc_id] += 1.0 / (k + i + 1) }  # i+1 = rank
  end
  scores.sort_by { |_doc, score| -score }.first(top_k).map { |doc, _score| doc }
end

def hybrid_search(query, bm25, semantic, k: 3)
  reciprocal_rank_fusion([bm25.search(query, k: 50), semantic.search(query, k: 50)], top_k: k)
end
```
Requirement: both retrievers must return the **same doc identity** (stable id or exact string) so RRF can line them up.

**The `k` knob:** `60` (the standard) = forgiving — rank 1 vs 2 is a small gap, so it rewards *consistent* high rank. Small `k` → top ranks dominate; large `k` → flatter/democratic.

Retrieves the right *set*, but the order still isn't perfect → [[Reranking]].

**Soundbite:** *"I run lexical and semantic in parallel and fuse with RRF — it combines by rank, not score, so their incompatible scales don't matter, and a doc both retrievers rank highly wins. BM25's precision + embeddings' recall in one list."*

---
**←** [[Embeddings]] · **map:** [[Retrieval]] · **→** [[Reranking]]
