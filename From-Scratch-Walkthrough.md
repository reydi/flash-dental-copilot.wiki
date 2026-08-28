# From-Scratch Walkthrough — Retrieval & RAG, derived and coded

The **learn-by-deriving** companion to **[[Retrieval]]**. That page is the map; this one
builds every rung from first principles — *problem → intuition → mechanism worked by hand →
the code → the one-line soundbite* — so you can reproduce it on a blank file without AI.

Anchored to the real code (`flash_dental_copilot/retrieval.py`). Related reference pages:
**[[Data-Pipeline]]**, **[[Evaluation]]**, **[[Mental-Model]]**, **[[Glossary]]**.

> Read top to bottom the first time — each rung depends on the last. After that, the
> **Soundbites** and **Mental models** sections near the end are the fast recall.

## The assembled pipeline (hold this in your head)

```
query
  │
  ├──▶ BM25 (lexical)      ─┐
  │                         ├─▶ RRF fuse ─▶ ~100 candidates ─▶ cross-encoder rerank ─▶ top-k ─▶ LLM
  └──▶ embeddings (semantic)┘         (Part 3)                        (Part 4)
        (Part 1 & 2)
```
Retrieve **wide & cheap** (BM25 + embeddings, fused by RRF), then rerank **narrow & precise** (cross-encoder).

---

# Part 0 — Foundations

## 0.1 Tokenization & bag-of-words

**Tokenize** = text → comparable word-units: lowercase → split on non-alphanumerics → drop **stop-words** → **stem** (`fail/fails/failing` → one token). **Bag-of-words** = represent a doc by *which words it contains* (and how often), ignoring order. In the repo, `tokenize_into_terms` also drops interrogatives (`who/why/how`) so question-words don't match documents.

## 0.2 TF-IDF — and *why the log*

Weight of a word in a doc = **TF × IDF**.
- **TF** — how often the word appears in *this* doc.
- **IDF** — how *rare* the word is across *all* docs = **discriminative power**. `the` is everywhere → useless; `hydraulic` is rare → distinguishing. `IDF = log(N / df)`.

**Why the `log`?** Without it, `N/df` explodes for rare words — with 1M docs, a word in 1 doc scores 1,000,000 vs 1,000 for a word in 1,000 docs (a 1000× gap), so one freak-rare token (a typo, a serial) **hijacks the whole score**. The log compresses it:

| word in `df` docs | raw `N/df` | `log(N/df)` |
|---|---|---|
| 1 | 1,000,000 | 13.8 |
| 10 | 100,000 | 11.5 |
| 1,000 | 1,000 | 6.9 |
| 500,000 | 2 | 0.69 |

Rarest is now ~2× the moderately-rare, not 1000×. **Deep idea: the log encodes *diminishing returns on rarity*** — each 10× rarer adds a fixed step (~2.3), not 10×. *(This idea returns in BM25, applied to term frequency.)* The log changes each weight's **value**, not *how many* words you score.

## 0.3 Cosine similarity

Text → a **vector**. **Cosine** = the angle between two vectors: `cos(A,B) = (A·B)/(|A|·|B|)`. `1` = same direction = same meaning; `0` = unrelated. Ignores length, only direction. In the repo, `cosine_similarity` is exactly `dot/(mag·mag)` — and the **same function serves both TF-IDF and neural-embedding vectors**; only the vector source changes (see Part 2 — the "production seam").

## 0.4 Hash sets — why set ops are O(1) (all the way down to RAM)

Set intersection `&` / union `|` aren't nested loops. **A Set is a hash table:**
1. **Hash** the word → a number (`"card"` → `8837261`).
2. **Fold** to an index: `% num_buckets` → e.g. `2`.
3. **Jump** to `buckets[2]` and look only there → **O(1) average.**

Because the location comes from the word's *content* (its hash), **order is irrelevant** — sets are unordered. Intersection = **one pass** over A with O(1) lookups in B → **O(|A|+|B|)**, not O(|A|·|B|).

**Why `buckets[2]` doesn't loop — array random access:** an array is contiguous memory; element `i` lives at `base + i×size`. Reading `buckets[2]` = compute `1000 + 2×8 = 1016` (one multiply+add), then the RAM **decoder** (hardware) activates *exactly* that cell **in parallel** — it never walks 0,1,2. That's what "Random Access Memory" means. Contrast a **linked list**: nodes are scattered, you *must* follow pointers → O(n). Arrays are O(1) because the address is *computed*, not *searched*.

```
RAM decoder: address → one cell, one step        (O(1), hardware)
Array:       element i = base + i×size, one jump  (O(1) random access)
Hash set:    hash word → index → array jump       (O(1) lookup, avg)
Jaccard:     A & B = one pass + O(1) lookups       (O(m), not O(m²))
```
*(Average O(1); two words can collide into one bucket → a tiny scan there. Rare with a good hash.)*

---

# Part 1 — BM25 ("TF-IDF, fixed")

Plain TF-IDF gets two things wrong: (1) **term frequency is linear** — 20 mentions score 20× one (should *saturate*), and (2) **no length normalization** — long docs match more just by being long. BM25 fixes both:

```
score = Σ over query terms   IDF(term) × [ tf × (k1+1) ] / [ tf + k1 × (1 − b + b·|d|/avgdl) ]
                             └ rarity ┘  └───── saturating, length-normalized TF ─────┘
```
- **`k1`** (~1.2–2.0) = how fast TF **saturates** (ceiling `k1+1`). **`b`** (~0.75) = how hard to **penalize length**.

**Saturation, concrete** (`k1=1.5`): tf 1→1.00, 2→1.43, 3→1.67, 10→2.17, 20→2.33, ∞→2.50. The 20th mention barely moves it — vs TF-IDF's flat 20×.

### Code — one term's score

```ruby
def bm25_term_score(tf, df, n, doc_len, avg_len, k1: 1.5, b: 0.75)
  idf         = Math.log(1 + (n - df + 0.5) / (df + 0.5))   # log-of-rarity (probabilistic form)
  length_norm = 1 - b + b * (doc_len.to_f / avg_len)        # >1 if longer than avg → shrinks score
  idf * (tf * (k1 + 1)) / (tf + k1 * length_norm)           # saturating TF
end
```
Trap: `+ 0.5` and `.to_f` force float math (Ruby integer division would zero the score).

**Trace** `tf=3, df=10, N=1,000,000, doc_len=200, avgdl=150`: IDF ≈ **11.46** (rare → dominates), length_norm = **1.25** (longer than avg → mild penalty), saturated_tf ≈ **1.54** → **score ≈ 17.6**.

### Code — full retriever

```ruby
class Bm25Retriever
  def initialize(documents)
    @documents       = documents
    @tokenized       = documents.map { |doc| tokenize(doc) }   # arrays WITH duplicates → counts
    @doc_lengths     = @tokenized.map(&:size)
    @average_length  = @doc_lengths.sum.to_f / @tokenized.size
    @document_freq   = document_frequencies(@tokenized)
    @total_documents = documents.size
  end

  def search(query, k: 3)
    query_terms = tokenize(query).uniq
    scored = (0...@documents.size).map { |i| [score_document(i, query_terms), @documents[i]] }
    scored.sort_by { |score, _doc| -score }.first(k).map { |_score, doc| doc }
  end

  private

  def tokenize(text)                     # ARRAY, not Set — BM25 needs the counts
    text.downcase.scan(/[a-z0-9]+/)
  end

  def document_frequencies(tokenized)
    freq = Hash.new(0)
    tokenized.each { |words| words.uniq.each { |word| freq[word] += 1 } }
    freq
  end

  def score_document(doc_index, query_terms)
    counts = @tokenized[doc_index].tally
    query_terms.sum do |term|
      tf = counts[term] || 0
      next 0.0 if tf.zero?
      bm25_term_score(tf, @document_freq[term], @total_documents, @doc_lengths[doc_index], @average_length)
    end
  end

  def bm25_term_score(tf, df, n, doc_len, avg_len, k1: 1.5, b: 0.75)
    idf         = Math.log(1 + (n - df + 0.5) / (df + 0.5))
    length_norm = 1 - b + b * (doc_len.to_f / avg_len)
    idf * (tf * (k1 + 1)) / (tf + k1 * length_norm)
  end
end
```
Difference vs a Jaccard version: `tokenize` keeps **duplicates (array), not a Set** — BM25 needs the **counts**.

---

# Part 2 — Embeddings ("meaning as a vector")

BM25 matches **words**: `"cancel my plan"` vs `"stop a subscription"` share zero words → BM25 ≈ 0. **Embeddings** map text to a **point in space** so *similar meaning → nearby*. Then "similar" = "nearby" = **cosine** (same machinery).

**How a model learns meaning:** *"you shall know a word by the company it keeps."* Words in similar contexts get similar vectors — train a model to predict a word from its neighbors (**word2vec**) and `cat`/`dog` end up close. **Meaning emerges as geometry.** Proof: `king − man + woman ≈ queen` (learned concept *directions*).

**Sparse vs dense** = the production seam:
```
sparse (TF-IDF):  [0, 0, 0.31, 0, 0.72, …]   thousands of dims, mostly 0, matches exact words
dense (embedding):[0.12, -0.44, 0.88, 0.05, …] ~768 dims, all meaningful, matches meaning
```
Both feed the **same cosine**. Swapping `embed_text_as_tfidf_vector` → a **Vertex embedding** call (see **[[GCP-AI-Stack]]**) = lexical → semantic, ranking code unchanged.

---

# Part 3 — Hybrid search + Reciprocal Rank Fusion (RRF)

Two retrievers, opposite strengths (BM25 = exact/rare terms; embeddings = meaning) → run **both**. You can't add the scores (BM25 unbounded vs cosine 0–1 → BM25 dominates). **RRF fuses by RANK:**
```
RRF(d) = Σ over retrievers  1 / (k + rank_r(d))        k ≈ 60
```

**Worked example — `"cancel my subscription"`:**

| Doc | BM25 rank | Semantic rank | RRF |
|---|---|---|---|
| D1 `"how to cancel a subscription"` | 1 | 2 | 1/61+1/62 = **0.03252** ← wins (both agree) |
| D2 `"steps to stop your recurring plan"` | 3 | 1 | 1/63+1/61 = 0.03226 ← rescued by semantic |
| D3 `"cancel your credit card"` | 2 | 4 | 0.03176 |
| D4 `"update your billing address"` | 5 | 5 | 0.03076 |

Consensus rises (D1); each retriever rescues the other's blind spot (D2).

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
Both retrievers must return the **same doc identity** so RRF can line them up. The `k` knob: `60` = forgiving (rewards *consistent* high rank); small `k` → top ranks dominate.

---

# Part 4 — Cross-encoder reranking (the biggest precision jump)

Retrieval ordering is only "roughly right" because embeddings squash each text to **one vector, before seeing the query** — losing negation, conditions, which entity.

| | **Bi-encoder** (retrieval) | **Cross-encoder** (rerank) |
|---|---|---|
| Input | query & doc encoded **separately** | query + doc read **together** (`[q] [SEP] [doc]`) |
| Sees interaction? | ❌ one vector each | ✅ every query word attends to every doc word |
| Speed / scale | fast / millions | slow / tens–hundreds |
| Precompute doc vectors? | ✅ cache offline | ❌ score depends on the query |

Cross-encoder can't precompute (score exists only relative to the query) → run **fresh per pair** → can't scan millions. **Analogy:** bi-encoder = matching résumés by keywords; cross-encoder = the hiring manager reading a résumé *next to* the job description. **Resolution: retrieve wide (~100) cheap, rerank narrow (~10) precise.**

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
Don't train it — **call** one: Cohere Rerank, HuggingFace `cross-encoder/ms-marco-MiniLM`, BGE-reranker, or Vertex AI ranking. Rerank ~50–100 (each = a model call) against your latency budget.

---

# Part 5 — Data pipelining / ingestion (the write side)

See **[[Data-Pipeline]]** for the full reference; the essentials as derived here:

**Read model vs write model (the master principle — see [[Mental-Model]]):** the copilot **only reads**; all hygiene (dedup, provenance, gating, freshness) lives in a **separate, gated write path**. Freshness ≠ learning — it doesn't learn from questions; an **ingestion pipeline** re-runs on new docs.

**Dedup = entity resolution:** at **write time**, keyed to a canonical entity, **upsert not append**.
1. **Deterministic keys** (invoice no, serial, national ID) solve ~90% — a DB primary key; re-ingest same doc → same key → update, no duplicate.
2. **Fuzzy tail:** block → score pairs (trigram / phonetic / **embedding cosine**) → threshold (auto-merge / human-review / new).
3. **Survivorship:** merge to a golden record (most recent / complete / confident) + **provenance**.

**Idempotent write — BigQuery `MERGE`:**
```sql
MERGE canonical.units AS target USING staging.incoming AS incoming
  ON target.canonical_key = incoming.canonical_key           -- dedup happens HERE
WHEN MATCHED AND incoming.confidence >= target.confidence THEN
  UPDATE SET ..., source_uri = incoming.source_uri           -- provenance + survivorship
WHEN NOT MATCHED THEN INSERT (...) VALUES (...);
```
`MERGE` = upsert in one atomic statement → idempotent (run 100× on the same doc → one row). Vertex supplies the AI pieces (Document AI, embeddings, Vector Search, Gemini); keying + survivorship + the upsert are your code + BigQuery — no single "dedup my facts" button.

---

# The upgrade ladder for `find_similar`

```
Jaccard → BM25 → + embeddings → hybrid + RRF → + cross-encoder rerank → + HyDE/query-rewrite → agentic / GraphRAG
                                                  … measured with recall@k / nDCG the whole way (see [[Evaluation]])
```

# Panel soundbites

- **TF-IDF log:** *"The log stops the rarest words from hijacking the ranking — diminishing returns on rarity."*
- **BM25:** *"TF-IDF fixed — TF saturates, and it normalizes for length, with two tunable knobs (k1, b)."*
- **Embeddings:** *"Distance is meaning — paraphrases with no shared words land near each other, scored with the same cosine over dense vectors."*
- **RRF:** *"Fuse by rank, not score, so incompatible scales don't matter and consensus wins — BM25's precision + embeddings' recall."*
- **Reranking:** *"Retrieve ~100 cheaply with a bi-encoder, then a cross-encoder re-reads each pair together and reorders — biggest precision gain per unit effort."*
- **Read/write model:** *"The copilot only reads; all dedup, provenance, and freshness live in a separate gated write path — every number stays reproducible and auditable."*
- **`find_similar` complexity:** *"O(n·m) — scoring each of n messages is O(m) because set intersection is one pass with O(1) hash lookups, not a nested scan."*

# Key mental models

1. **Diminishing returns** — appears twice: the log on IDF (rarity), the saturation curve on BM25 (term frequency).
2. **Hashing = compute a location, don't search** — content → position → O(1) array jump; bottoms out at the RAM decoder + `base + i×size`.
3. **Same cosine, different vector** — sparse word-counts vs dense meaning both feed one cosine; swapping the vector source is the whole TF-IDF→embeddings upgrade.
4. **Retrieve wide, rerank narrow** — cheap+coarse to shortlist, expensive+precise to order.
5. **Read model vs write model** — retrieval reads a derived, disposable index; correctness lives in the controlled write path.

# Next in this walkthrough

- **HNSW / ANN — from scratch:** how semantic search finds nearest neighbors among millions *without* comparing to all of them (a navigable small-world graph, ~O(log n)). The concise version is in **[[Retrieval]] §5**; the derive-it-here version is pending.
- **RAG evaluation — from scratch:** `recall@k`, `MRR`, `nDCG` + faithfulness (RAGAS). Reference: **[[Evaluation]]**.
