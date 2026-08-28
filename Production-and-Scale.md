# Production & Scale

What it takes to run this for real — latency, cost, scale, isolation, security, and observability.

> 📓 **This page is the map.** Three concerns get a *derive-it-and-code-it* page — worked examples + the *why*:
> **[[Cost-Model]]** → **[[Latency-and-Scale]]** → **[[Security-and-Isolation]]**.

## Latency budget (sub-second)

All heavy work is **offline** in the ingest path (OCR, embedding, indexing). At serve time:

| Step | Cost |
|---|---|
| Router (classify) | ~ms |
| Compute path | one **SQL aggregate** |
| Retrieve path | **ANN lookup** (not a full scan) + cheap rerank |
| Render | viz + response |

Nothing at request time is O(corpus), which is what keeps it sub-second.

## Cost model

Cost splits into **two buckets**:

**① Ingestion — one-time, scales with how much DATA you have**
- **OCR** — billed **per page**; every page of the client's historical documents runs through once. The big **onboarding** hit.
- **Embeddings** — billed **per chunk (per token)**; the whole corpus is embedded once. *(Queries only embed the short question — negligible.)*

**② Serving — per query, scales with TRAFFIC**
- **LLM tokens** — **per answer**; the recurring biggie.
- **Compute + Cloud Run** — **scales to zero** when idle.

**Levers:** the *onboarding* hit (OCR + embeddings) is lowered with **cheaper/open models** and by **not re-embedding unchanged data**; the *recurring* hit (tokens) is driven toward zero with **compute KPIs in code**, a **cheaper model** (Gemini Flash), **fewer retrieved chunks**, and **caching**.

> *Ingestion cost scales with your **data** (OCR per page + embeddings per chunk, paid once); serving cost scales with **traffic** (LLM tokens per answer). The onboarding hit is the corpus; the recurring hit is tokens — driven to zero with compute-by-code and caching.*

## Self-host vs managed (per component)

You don't have to *buy* every AI service — self-hosting cuts per-unit cost and keeps **data in-country** (residency). Difficulty differs sharply by component:

| Component | Self-host option | Managed | Reach for self-host when |
|---|---|---|---|
| **Embeddings** | **easy** — open models (BGE · E5 · Sentence-Transformers) run cheaply on your own CPU/GPU; competitive on MTEB | Vertex / OpenAI embeddings (per token) | **default it** — small, cheap, residency-friendly |
| **OCR** | possible — Tesseract · PaddleOCR · docTR (fine on clean docs) | **Document AI** — stronger on messy forms/handwriting | docs are clean, volume huge, or residency strict |
| **LLM** | hardest — open-weight (Llama/Qwen) on your own GPUs | Gemini / GPT / Claude API | cost or residency forces it |

**The framework:** self-hosting converts **per-unit variable cost → fixed infra cost** and keeps data in-country — but you run the ops and (for OCR/LLM) may trade some accuracy. **Decide by volume + residency + document quality.** For a residency-constrained BFSI client: **self-host embeddings**, **benchmark OCR** (Document AI if messy), **self-host the LLM only if forced.**

## Scaling to millions of documents

- **HNSW** (approximate nearest neighbour) — walk a navigable graph to the nearest vectors in ~O(log n) instead of scanning all n.
- **Inverted index** (BM25) — score only documents that share a query term.
- **Sharding + metadata pre-filter** — restrict by tenant / region / date before scoring.

## Multi-tenancy

Every row and vector carries a **tenant id**; retrieval and SQL are **always filtered by tenant at the data layer**, never left to the prompt. Isolation ranges from shared tables with row-level security → per-tenant schemas/indexes for stricter separation. A caller can only ever read within their tenant **and** role (**RBAC**).

## Security

- **Computed, not generated** — a prompt can't fake a KPI (numbers come from code).
- **Grounded + abstain** — answers are constrained to cited evidence, or refused.
- **Read model** — the LLM has no tools and no write access; text-to-SQL is **allow-listed + read-only**.
- **PII** — de-identified at ingest (Cloud DLP); refused at answer time; role-scoped.

Prompt injection's worst case is an ungrounded phrasing — which the citation/abstain gate catches.

## Data residency (BFSI / Jakarta)

Runs in **GCP `asia-southeast2` (Jakarta)** with **data-residency controls** — data and processing stay in-country, an audit trail on every access. *(Lead with "data-residency controls," not "every model runs in Jakarta" — not all models are regional.)*

## Observability

Monitor: **answer rate** (grounded vs abstained), **latency** (p50/p95), **rolling retrieval metrics**, **abstain reasons** (= the data-gap backlog), **cost per answer**, and **extraction confidence** (how much is quarantined for humans). The abstain log *is* the product roadmap.
