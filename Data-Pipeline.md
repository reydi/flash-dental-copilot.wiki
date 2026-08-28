# Data Pipeline — ingestion & entity resolution

The **write path**: how messy documents become clean, deduplicated, searchable-and-computable data. This runs offline, on its own schedule — separate from the read-only serving.

> 📓 **This page is the map.** Each stage has a *derive-it-and-code-it* page — worked examples + code + the *why*:
> **[[OCR-and-Extraction]]** → **[[Chunking]]** → **[[Entity-Resolution]]**.

## The ingest flow

```
raw documents  →  OCR + extract  →  ┬── semantic index   (embeddings → vector DB)
(PDF, handwriting,   (Document AI)    ├── structured tables (typed fields → SQL)
 sheets, photos)                      └── archive           (original file → object storage)
```

**One pass, two outputs (+ an archive).** The same scan produces *searchable text* for retrieval **and** *typed columns* for computed KPIs — plus the original, so every answer is traceable to its source. This is the wedge: incumbent BI needs clean columnar data up front; here we manufacture both from the mess.

## Chunking & metadata

Extracted text is split into **chunks** — a service log is one self-contained chunk; a long manual splits on **section / semantic boundaries** with slight **overlap** so a fact isn't cut in half. Each chunk carries **metadata** (source, serial, date, region) for filtered retrieval and citation.

## Entity resolution (dedup)

Different documents describe the same real thing (a unit, a clinic, an invoice). Collapse them at **write time** — never at query time:

1. **Deterministic keys** — invoice number, unit serial, national ID. Handles ~90%. Same key → same entity.
2. **Fuzzy / semantic match** — for dirty or missing keys: block candidates, score by string similarity (trigram, phonetic) or **embedding cosine**, threshold into match / review / new.
3. **Human review** — the ambiguous middle band.

Write with an **idempotent upsert** (`MERGE` on the canonical key): re-ingesting the same document **overwrites, never duplicates**. Keep **survivorship rules** (most recent / most complete wins) and **provenance** (which source contributed each field).

> Vertex supplies the AI parts (Document AI, embeddings, vector search, Gemini-as-judge); the keying, survivorship, upsert, and review gate are your pipeline. There is no single "dedup my facts" button — it's composed.

## Read vs write separation

The copilot only ever **reads**. All hygiene — extraction, dedup, provenance, freshness, gating — lives here in the write path. Consequences:

- **Freshness** = re-running ingestion (new scans → append), *not* the model "learning" from chat.
- **Human-supplied data** goes through a **gated capture path** into the structured store (with provenance + review) — never free-typed into the retrieval corpus (that would be corpus poisoning).
- Every number stays **reproducible and auditable**.
