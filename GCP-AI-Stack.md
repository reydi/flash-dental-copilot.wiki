# GCP AI Stack

Searce is a Google Cloud + AI consultancy, so fluency in **which GCP service does what** matters. This is the stack this system maps onto.

## The services, by role in the pipeline

| Service | What it does | Where it fits here |
|---|---|---|
| **Document AI** | OCR + **structured extraction** from documents (invoices, forms, handwriting) | **Ingestion** — turns scans into fields |
| **Cloud DLP** | detect + de-identify **PII** | ingestion guard (PII tagging) |
| **Vertex AI** | the umbrella ML platform — **Model Garden** (Gemini + open models), training, endpoints, pipelines, evaluation, feature store | hosts/serves the models |
| **Gemini** | Google's frontier **multimodal LLM** (via Vertex or API) | generation, extraction, LLM-judge |
| **Vertex AI Vector Search** | managed **ANN** vector search at scale (Matching Engine) | the **semantic index** at millions of vectors |
| **BigQuery / BigQuery ML** | serverless data warehouse; **BQML** runs ML + LLM inference in SQL | the **structured tables** / KPI store |
| **Vertex AI Search & Agent Builder** | managed **RAG + search + agents** out of the box | a faster path to a RAG app / agents |
| **Cloud Run** | serverless container deploy, **scales to zero** | serves the copilot API |
| **pgvector on Cloud SQL** | vectors inside Postgres | v1 vector store (before Vector Search) |

## The "which would you use" story

- **v1, lean:** Document AI (ingest) → **pgvector on Cloud SQL** (index) + **BigQuery** (tables) → **Gemini Flash** on Vertex (generation) → **Cloud Run** (serve). Cheap, scales to zero, all in **`asia-southeast2` (Jakarta)**.
- **At scale:** swap pgvector → **Vertex AI Vector Search** (managed ANN), add **Agent Builder** if it goes agentic. Same shape, heavier managed services **earned by volume**.

## Data residency (the BFSI angle)

Everything runs in **`asia-southeast2` (Jakarta)** with **data-residency controls** — data + processing stay in-country, audit trail on access. ⚠️ Lead with *"data-residency controls,"* not *"every model runs in Jakarta"* — not all models are regional; you pick ones that are, or self-host open-weight on Vertex in-region.

## Soundbite

> *"On GCP I'd wire Document AI for ingestion, pgvector or Vertex Vector Search for retrieval, BigQuery for the computed KPIs, Gemini on Vertex for generation, and Cloud Run to serve — all in the Jakarta region for residency. Start lean on Cloud SQL + Cloud Run; graduate to Vector Search and Agent Builder only when volume earns the managed services."*
