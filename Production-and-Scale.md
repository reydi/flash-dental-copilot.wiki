# Production & Scale

What it takes to run this for real — latency, cost, scale, isolation, security, and observability.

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

Cost concentrates in three places, each mitigated:

- **OCR** — per page, **once** at ingest (never per query).
- **Embeddings** — per chunk, **once** at ingest; queries only embed the short question.
- **LLM tokens** — per answer. Mitigated by: **computing KPIs in code** (zero tokens), a **swappable LLM seam** (Gemini Flash default; open-weights if volume demands), and **extractive answers** where generation isn't needed.
- **Serving** — **scale-to-zero** (Cloud Run) so idle costs nothing.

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
