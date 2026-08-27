# The Big Picture — a mental model for AI engineering

One idea that makes every other term slot into place. Read this first; the rest of the wiki is the detail underneath it.

## The shift: the LLM is a *component*, not the system

It's tempting to think *"the LLM is the AI system."* It isn't. **The LLM is one component — a brilliant but frozen, forgetful, and unreliable text engine.** Everything else in AI engineering is the **scaffolding you build *around* it** to make it useful, factual, and safe.

## Four boxes

```
                 ┌───────────────────────────────────────────┐
  YOUR APP  ─────│  the orchestrator  (Cloud Run · your code) │
 (the manager)   │  router · pipeline · grounding · guardrails│
                 └───────────────┬───────────────────────────┘
                       calls ↓        ↑ reads
      ┌────────────────────────┐   ┌────────────────────────────┐
      │  MODELS (the talent)    │   │  YOUR DATA (the truth)      │
      │  LLM: generate / judge  │   │  vector DB: map of meaning  │
      │  embeddings: → meaning  │   │  SQL tables: the numbers    │
      │  frozen · hosted on     │   │  documents: the source      │
      │  Vertex / an API        │   │  (on YOUR infra, you own it)│
      └────────────────────────┘   └────────────────────────────┘
                     (all running on THE PLATFORM — GCP, in-region)
```

- **Models — the talent.** The LLM (generate, judge) and the embedding model (turn text into meaning-vectors). Hired talent: smart, but **frozen** (doesn't learn from you), **forgetful** (no memory of past chats), and prone to **confident lies** (hallucination).
- **Your data — the truth.** Vector DB (a map of meaning), SQL tables (the numbers), source documents. Fresh, citable, computable — and **you** control it.
- **Your app — the orchestrator.** Your code decides **compute vs retrieve**, feeds the model **only trusted evidence**, **checks its work** (grounding / abstain), and **never lets it invent numbers**.
- **The platform — where it all runs.** GCP: Vertex (models), Cloud Run (app), BigQuery (tables), Cloud SQL/pgvector (vectors) — in-region for residency.

## The definition

> **AI engineering = building reliable systems around unreliable-but-powerful models.**

Every technique you've learned is a way to **compensate for something the frozen, hallucinating model can't be trusted to do alone:**

| Model weakness | The scaffolding that fixes it |
|---|---|
| Frozen / stale knowledge | **RAG** — inject fresh facts at query time |
| Can't cite; makes things up | **Grounding + abstain** — answer only from retrieved evidence, or "not in our records" |
| Can't reliably compute | **Computed, not generated** — numbers by code over structured tables |
| No proof it's any good | **Evals** — recall@k / nDCG / faithfulness on a labeled set |
| No safety by default | **Guardrails** — PII, RBAC, read-only, allow-listed SQL |
| Costs money per token | **Right-sizing** — small model per task, retrieve few chunks, cache |

## The lens for any new buzzword

Ask one question: **is this about the model, the data, the app, or the platform?**

- MoE · fine-tuning · context window · temperature → **the model**
- pgvector · chunking · entity resolution · HNSW → **the data**
- routing · grounding · RAG · agents · guardrails → **the app**
- Vertex · Cloud Run · SLAs · residency → **the platform**

Twelve terms collapse into four boxes. That's the helicopter view — and it's why this system is *reliable*: the clever, fallible part (the model) is boxed in by everything around it.
