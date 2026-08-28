# Flash Dental Copilot — Documentation

A **grounded, computed decision copilot** over a messy, document-scattered after-sales operation. It turns years of scattered records — scanned invoices, service logs, spreadsheets — into answers a manager, technician, or C-level can ask for in plain language, on their phone.

The guiding principle:

> **Compute what we can prove, retrieve-and-cite what we can't, and abstain rather than invent.**

## Pages

**Start here**
- **[[Architecture]]** — how a raw document becomes an answer on screen (the two phases, the two engines).
- **[[FAQ]]** — the technical decisions and trade-offs, answered head-on (retrieval · data · production · strategy).
- **[[Deep-Dive-Questions]]** — the hardest conceptual AI/ML probes a reviewer fires, with model answers.

**Deep dives**
- **[[Retrieval]]** — the retrieval ladder: BM25 → embeddings → hybrid + RRF → reranking → HNSW.
- **[[Evaluation]]** — how we *prove* it works: labeled sets, recall@k / nDCG, threshold calibration.
- **[[Data-Pipeline]]** — ingestion & entity resolution: OCR → two outputs, dedup, provenance.
- **[[Production-and-Scale]]** — latency, cost, scaling, multi-tenancy, security, data residency.

**Landscape & future**
- **[[Roadmap]]** — what we'd add as it scales, and *why not now* (each upgrade behind a trigger).
- **[[Roads-Not-Taken]]** — AI/LLM tech deliberately *not* here (fine-tuning, GraphRAG, agents, long-context…) and why it doesn't fit.

**AI/ML ecosystem (background)**
- **[[Mental-Model]]** ⭐ — *read this first.* The helicopter view: AI engineering = building reliable systems around unreliable models (model · data · app · platform).
- **[[LLM-Fundamentals]]** — how LLMs actually work: tokens, attention, next-token prediction, prompting, tool use.
- **[[Model-Landscape]]** — closed vs open models, and how to *select* for a client's constraints.
- **[[GCP-AI-Stack]]** — which Google Cloud service does what (Vertex · Document AI · Gemini · Vector Search · BigQuery).
- **[[MLOps-and-LLMOps]]** — running AI systems in production: the lifecycle, evals, drift, observability.

**Reference**
- **[[Glossary]]** — every concept in one place.

## At a glance

- **Two phases** — an offline **ingest / build** path, and an online **serve** path.
- **Two engines at serve time** — deterministic **compute** over structured tables (numbers / KPIs), and **hybrid retrieval** over a semantic index (fuzzy text).
- **Grounded or silent** — every answer is cited to a source, or the system abstains: *"not in our records."*
- **Measured** — retrieval quality is tracked with a labeled eval set (recall@k, nDCG), so every change is provably better, not vibes.
- **Read model** — the copilot only ever *reads*; all data hygiene lives in a separate, gated write path, so every number stays reproducible and auditable.
