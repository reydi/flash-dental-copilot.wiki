# Flash Dental Copilot — Documentation

A **grounded, computed decision copilot** over a messy, document-scattered after-sales operation. It turns years of scattered records — scanned invoices, service logs, spreadsheets — into answers a manager, technician, or C-level can ask for in plain language, on their phone.

The guiding principle:

> **Compute what we can prove, retrieve-and-cite what we can't, and abstain rather than invent.**

## 📖 Study path — read in this order

The fastest route from "I built this" to "I can defend every layer of it under fire." Read top-to-bottom; each page assumes the ones above it.

1. **[[Mental-Model]]** ⭐ — the frame: *AI engineering = building reliable systems around unreliable models.* Everything else hangs off this.
2. **[[LLM-Fundamentals]]** — how the model itself works (tokens, attention, next-token prediction) — so you know *what* you're building around.
3. **[[Architecture]]** — how *this* system works end-to-end: two phases, two engines, compute-vs-retrieve.
4. **[[Retrieval]]** — the retrieval ladder (BM25 → embeddings → hybrid + RRF → reranking → HNSW). The mechanical heart.
5. **[[Data-Pipeline]]** — ingestion: OCR → two outputs, entity resolution / dedup, provenance.
6. **[[Evaluation]]** — how you *prove* it works: labeled sets, recall@k / nDCG, faithfulness, abstain-threshold calibration.
7. **[[Production-and-Scale]]** — latency, cost model, scaling, multi-tenancy, security, data residency.
8. **[[FAQ]]** — the drill deck: every decision, trade-off, *and* the deeper AI/ML conceptual probes (RAG-vs-agentic, transformer, evolving models), answered head-on.
9. **[[Model-Landscape]]** · **[[GCP-AI-Stack]]** · **[[MLOps-and-LLMOps]]** — ecosystem context: choosing models, the GCP services, running it in production.
10. **[[Roadmap]]** · **[[Roads-Not-Taken]]** — what you'd add next, and what you deliberately left out (and why).
11. **[[Glossary]]** — reference; dip in whenever a term is fuzzy.

### 🎯 Concepts to be able to explain cold

Tick each off — if you can't say it in two sentences with one example, re-read the linked page. These are the exact things reviewers probed.

- **Retrieval** — BM25 (lexical) vs embeddings (semantic) vs **hybrid**; **RRF** fusion; **cross-encoder reranking**; **HNSW / ANN** (~O(log n)); **MMR** for diversity. → [[Retrieval]]
- **Grounding** — cite-or-**abstain** gate; **compute** numbers by code vs **generate** text; why that kills hallucinated KPIs. → [[Architecture]]
- **LLM internals** — tokens, **attention** (weighs every other token), **autoregressive** next-token prediction, why hallucination happens (plausible ≠ true). → [[LLM-Fundamentals]]
- **What a transformer does** — stacked attention → probability over next token → sample → repeat. → [[FAQ]] (AI/ML fundamentals)
- **RAG vs agentic RAG** = **harness vs loop engineering** — default to the deterministic harness; earn the loop. → [[FAQ]], [[Roads-Not-Taken]]
- **Document AI (vision) vs plain OCR** — text-blob vs structured fields; when each wins; one pass → **two outputs**. → [[FAQ]], [[Data-Pipeline]]
- **Entity resolution / dedup** — deterministic keys → embedding similarity → human review; **cosine similarity**; idempotent **BigQuery MERGE** upsert. → [[Data-Pipeline]]
- **Evaluation** — **recall@k**, **nDCG**, **faithfulness** (LLM-judge), **abstain-threshold calibration** (sweep on positives + negatives). → [[Evaluation]]
- **Cost model** — **ingestion** (OCR/page + embeddings/chunk, one-time) vs **serving** (LLM tokens/query, recurring); the specific levers to cut each. → [[FAQ]], [[Production-and-Scale]]
- **Self-host vs managed** — decide **per component** (embeddings easy, OCR a trade, LLM hardest) by volume + residency + doc quality. → [[Production-and-Scale]]
- **Security & isolation** — multi-tenancy (tenant-id filter at the data layer), **RBAC**, **PII/DLP** redaction, data residency, text-to-SQL as untrusted input. → [[Production-and-Scale]]
- **Model landscape** — closed vs open-weight; selecting for a client; the **swappable seam** to stay fresh; **RAG vs fine-tuning** (facts→RAG, behaviour→fine-tune). → [[Model-Landscape]], [[FAQ]]
- **CS foundations** (for the coding round) — **Big-O** & the **logarithm** (halvings to 1); **hash-map** O(1) & how RAM makes it O(1); **two pointers / sliding window**; **linked lists** (dummy head, fast/slow); **binary search**; **top-k frequent** (count → sort `d log d` → take k, or an O(d log k) heap). → full module: **[[Algorithms]]**

## Pages

**Start here**
- **[[Architecture]]** — how a raw document becomes an answer on screen (the two phases, the two engines).
- **[[FAQ]]** — the drill deck: technical decisions, trade-offs, *and* the hardest conceptual AI/ML probes, answered head-on (retrieval · data · production · strategy · AI/ML fundamentals).

**Deep dives**
- **[[Retrieval]]** — the retrieval ladder: BM25 → embeddings → hybrid + RRF → reranking → HNSW.
  - 📓 *derive-it:* [[Foundations]] · [[BM25]] · [[Embeddings]] · [[Hybrid-Search-and-RRF]] · [[Reranking]]
- **[[Evaluation]]** — how we *prove* it works: labeled sets, recall@k / nDCG, threshold calibration.
  - 📓 *derive-it:* [[Retrieval-Metrics]] · [[Threshold-Calibration]]
- **[[Data-Pipeline]]** — ingestion & entity resolution: OCR → two outputs, dedup, provenance.
  - 📓 *derive-it:* [[OCR-and-Extraction]] · [[Chunking]] · [[Entity-Resolution]]
- **[[Production-and-Scale]]** — latency, cost, scaling, multi-tenancy, security, data residency.
  - 📓 *derive-it:* [[Cost-Model]] · [[Latency-and-Scale]] · [[Security-and-Isolation]]

**Landscape & future**
- **[[Roadmap]]** — what we'd add as it scales, and *why not now* (each upgrade behind a trigger).
- **[[Roads-Not-Taken]]** — AI/LLM tech deliberately *not* here (fine-tuning, GraphRAG, agents, long-context…) and why it doesn't fit.

**AI/ML ecosystem (background)**
- **[[Mental-Model]]** ⭐ — *read this first.* The helicopter view: AI engineering = building reliable systems around unreliable models (model · data · app · platform).
- **[[LLM-Fundamentals]]** — how LLMs actually work: tokens, attention, next-token prediction, prompting, tool use.
- **[[Model-Landscape]]** — closed vs open models, and how to *select* for a client's constraints.
- **[[GCP-AI-Stack]]** — which Google Cloud service does what (Vertex · Document AI · Gemini · Vector Search · BigQuery).
- **[[MLOps-and-LLMOps]]** — running AI systems in production: the lifecycle, evals, drift, observability.

**Algorithms (coding interview)**
- **[[Algorithms]]** — the coding-round playbook: pattern-picker, complexity cheat-sheet, and how to *run* the interview.
  - ⭐ **[[Cheatsheet]]** — the one-pager: Big-O growth, every pattern's time/space + tell, data-structure costs.
  - 📓 *Medium (foundations + structures):* [[Complexity]] · [[Hashing-and-Hash-Maps]] · [[Two-Pointers-and-Sliding-Window]] · [[Linked-Lists]] · [[Sorting-and-Binary-Search]] · [[Top-K-and-Heaps]] · [[Stacks-and-Queues]] · [[Intervals]] · [[Trees]] · [[Graphs]] · [[Recursion-and-Backtracking]] · [[Dynamic-Programming]]
  - 📓 *Advanced (situational):* [[Union-Find]] · [[Tries]] · [[Dijkstra-and-Weighted-Shortest-Paths]] · [[Bit-Manipulation]] · [[Range-Queries]]

**Reference**
- **[[Glossary]]** — every concept in one place.

## At a glance

- **Two phases** — an offline **ingest / build** path, and an online **serve** path.
- **Two engines at serve time** — deterministic **compute** over structured tables (numbers / KPIs), and **hybrid retrieval** over a semantic index (fuzzy text).
- **Grounded or silent** — every answer is cited to a source, or the system abstains: *"not in our records."*
- **Measured** — retrieval quality is tracked with a labeled eval set (recall@k, nDCG), so every change is provably better, not vibes.
- **Read model** — the copilot only ever *reads*; all data hygiene lives in a separate, gated write path, so every number stays reproducible and auditable.
