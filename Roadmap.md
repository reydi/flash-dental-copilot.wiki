# Roadmap — what we'd add, and why not now

The system is **deliberately right-sized for v1**. Everything below is a real upgrade we'd make — but each is **earned by a trigger**, not added up front. The guiding rule:

> **Earn trust first. No infrastructure until it's earned.** Dashboards before chatbots, one operation before the platform. The clock on value is *document access*, not the build.

## The phased shape

| Version | What it is | Adds |
|---|---|---|
| **v1 — now** | Guided-execution grounded copilot, one operation | lexical retrieval · computed KPIs · grounded/abstain · RBAC/PII · PWA |
| **v2 — next** | The measured cockpit | live KPI dashboards & alerts · **embeddings + hybrid retrieval** · entity-resolution dedup · more KPIs |
| **v3 — vision** | Decision layer + platform | **reranking** · **HNSW at scale** · **text-to-SQL** · CRM/Sales/ERP + WhatsApp integrations · multi-tenant productization · proactive recommendations |

## Deferred upgrades and their triggers

| Upgrade | Why not now | Trigger to add it |
|---|---|---|
| **Neural embeddings + hybrid** | lexical already nails IDs/codes; embeddings add a model + vector store to run | users phrase questions in ways keyword match misses (paraphrase-heavy traffic) |
| **HNSW / ANN index** | brute-force cosine is fine for thousands of docs | corpus hits ~100k–1M+ docs and latency creeps |
| **Cross-encoder reranking** | recall is the bottleneck first, not ranking | the right doc is *retrieved* but not landing on top |
| **Dedicated vector DB (Pinecone/Weaviate)** | pgvector keeps data in one Postgres, fewer moving parts | scale/latency outgrows pgvector, or you need managed ANN at huge scale |
| **LLM text-to-SQL** | a fixed set of KPIs is safer as precoded functions | users ask open-ended analytical questions beyond the coded set |
| **Grounded LLM generation** | extractive + cited is enough and cheaper | you need fluent multi-source synthesis, not a single cited passage |
| **Agentic / multi-hop** | single-shot grounded answers cover the questions | questions genuinely need planning across multiple tools/steps |
| **Semantic answer cache** | traffic is low; freshness matters | repeated similar questions dominate and cost/latency matter |
| **WhatsApp / customer portal** | prove internal value first | field + customer adoption is ready |
| **CRM / Sales / ERP integration** | one record per serial internally first | the operation wants one system feeding every record |

## The philosophy to state out loud

- **Right-size, don't over-engineer.** A lean operation on thousands of documents does not need Vector Search + a reranker on day one. The heavy stack is the *destination if it scales*, not the start.
- **Every rung is measurable.** You only climb when the **[[Evaluation|eval numbers]]** (or latency, or cost) say the current rung is the bottleneck — never on hype.
- **The seams already exist.** The code has a clean swap point (`embed_text_as_tfidf_vector`) so moving from lexical → embeddings changes one function, not the architecture.
