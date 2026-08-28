# Entity resolution — collapsing duplicates at write time

Ten documents say `FD-1042`, `unit 1042`, `Flash-Dental #1042`. They're **one** machine. Resolving that — **at write time, never at query time** — is what stops a count of units from triple-counting. The richest stage on **[[Data-Pipeline]]**.

## The three-tier cascade

1. **Deterministic keys** — invoice number, unit serial, national ID. Exact key match → same entity. Handles ~90% and costs nothing.
2. **Fuzzy / semantic** — for dirty or missing keys: **block** to plausible candidates, then score by string similarity (trigram, phonetic) *or* **embedding cosine** — the *same* `cosine_similarity` as retrieval (`retrieval.py:101`). Threshold into **match / review / new**.
3. **Human review** — only the ambiguous middle band reaches a person. Cheap, because tiers 1–2 already cleared the bulk.

```
key match?  ──yes──►  same entity
   │ no
cosine ≥ 0.92? ──yes──►  same entity
   │ 0.75–0.92
   └──────────────────►  human review queue
   │ < 0.75
   └──────────────────►  new entity
```

## Blocking — why tier 2 doesn't blow up to O(N²)

A new record could duplicate *any* existing one, so comparing it to all N is O(N) per record — **O(N²) for a batch**, fatal at scale. **Blocking** first buckets records by a cheap coarse key (first few characters, a phonetic code, or the **ANN nearest-neighbors via embeddings** — [[HNSW]]), then runs the expensive fuzzy scoring **only within each small bucket**. It's the *same* **retrieve-wide-then-score-narrow** shape as [[Reranking]]: a cheap filter proposes a handful of candidates; an expensive scorer decides among them.

## Idempotent upsert — re-ingest can't duplicate

Write with a **MERGE** on the canonical key, so running the same document twice **overwrites, never appends**:

```sql
MERGE units AS target
USING incoming AS source
  ON target.serial = source.serial       -- the canonical key
WHEN MATCHED THEN
  UPDATE SET ...                          -- survivorship rules decide which value wins
WHEN NOT MATCHED THEN
  INSERT (...) VALUES (...)
```

**Idempotent** = re-running yields the same table (**[[Glossary]]**). This is exactly why *"freshness = re-run ingestion"* (**[[Data-Pipeline]]**) is safe — no duplicates pile up.

## Survivorship & provenance

- **Survivorship** — when two sources disagree on a field, a rule picks the winner (most-recent / most-complete).
- **Provenance** — record *which* source contributed *each* field, so every value is traceable — the write-path half of *"every answer is cited."*

> There's no single "dedup my facts" button. Vertex supplies the AI parts (embeddings, vector search, Gemini-as-judge); the keys, the cascade, the MERGE, and the review gate are **your** pipeline — you compose them.

---
**map:** [[Data-Pipeline]]
