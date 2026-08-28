# Cross-encoder reranking

Rung 4 of the [[Retrieval]] ladder — usually the single biggest quality jump past [[Hybrid-Search-and-RRF]].

## The problem

Hybrid retrieval gives the right *set*, but the **order within it is often wrong** — the best answer may sit at rank 7. Why? Embeddings squash each text into **one vector, independently, before ever seeing the query** — losing the fine print (negation, conditions, which entity).

## Bi-encoder vs cross-encoder — the heart

|  | **Bi-encoder** (retrieval) | **Cross-encoder** (rerank) |
|---|---|---|
| Input | query & doc encoded **separately** | query + doc read **together** (`[q] [SEP] [doc]`) |
| Sees the interaction? | ❌ one vector each, compared after | ✅ every query word attends to every doc word |
| Speed / scale | fast / millions | slow / tens–hundreds |
| Precompute doc vectors? | ✅ cache offline | ❌ score depends on the query |
| Precision | coarse | high |

A cross-encoder **can't precompute** anything — a doc's score only exists relative to the query — so it must run **fresh per (query, doc) pair**, which is why it can't scan millions.

**Analogy:** bi-encoder = matching résumés by keywords (pre-written, fast, coarse); cross-encoder = the hiring manager reading a résumé *next to* the job description (deep). You can't interview a million people → shortlist by keyword (retrieve), then interview the shortlist (rerank).

## Resolution — retrieve wide, rerank narrow

```
1,000,000 docs → [BM25 + embeddings + RRF] → ~100 candidates → [cross-encoder] → top 5 → LLM
                  cheap bi-encoder, ms                          expensive, reads each pair
```

```ruby
def rerank(query, candidate_docs, cross_encoder, top_k: 5)
  candidate_docs
    .map { |doc| [cross_encoder.score(query, doc), doc] }   # ONE model call per (query, doc)
    .sort_by { |score, _doc| -score }
    .first(top_k).map { |_score, doc| doc }
end

def retrieve_and_rerank(query, bm25, semantic, cross_encoder, k: 5)
  candidates = hybrid_search(query, bm25, semantic, k: 100)  # wide, cheap
  rerank(query, candidates, cross_encoder, top_k: k)         # narrow, precise
end
```
You don't train it — **call** one: Cohere Rerank, HuggingFace `cross-encoder/ms-marco-MiniLM`, BGE-reranker, or Vertex AI ranking (see [[GCP-AI-Stack]]).

**Knob:** rerank ~50–100 candidates (each = a model call) against your latency budget.

Prove each rung actually helped → [[Evaluation]].

**Soundbite:** *"Bi-encoder retrieval is fast but coarse because query and doc are embedded separately. I retrieve ~100 cheaply, then a cross-encoder re-reads each pair together and reorders — that joint attention turns 'roughly relevant' into 'right answer at rank 1.' Biggest precision gain per unit effort."*

---
**←** [[Hybrid-Search-and-RRF]] · **map:** [[Retrieval]] · **→** [[HNSW]]
