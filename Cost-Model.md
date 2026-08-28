# Cost model — ingestion vs serving

Where the money actually goes, and the levers that move each. The two buckets scale with **different** things — confusing them is the classic mistake. Deep-dive off **[[Production-and-Scale]]**.

## Two buckets, two scaling laws

| | **Ingestion** | **Serving** |
|---|---|---|
| Scales with | how much **data** you have | how much **traffic** you get |
| When | one-time, as the corpus loads | every query, forever |
| Line items | OCR **per page** + embeddings **per chunk** | LLM **tokens per answer** |
| Nickname | the onboarding hit | the recurring hit |
| Idle cost | — | **scales to zero** (Cloud Run) |

## Worked math

Onboard a client with **50,000 pages**, ~2 chunks/page:
- OCR: `50,000 pages × ~$0.0015 = ~$75` — **once.**
- Embeddings: `100,000 chunks × ~200 tokens × ~$0.00002/1k ≈ $0.40` — **once.**

Then **10,000 questions/month**, ~1,500 tokens each (prompt + retrieved context + answer):
- LLM: `10,000 × 1,500 tokens × rate` — **every month**, and it grows with **traffic**, not data.

*The corpus is a one-time bill; tokens are rent.* (Illustrative rates — the **structure** is the point.)

## The levers (by bucket)

**Cut the onboarding hit:**
- cheaper / open **OCR** and **self-hosted embeddings** (also the residency angle — **[[Security-and-Isolation]]**),
- **don't re-embed unchanged data** (idempotent ingest — **[[Entity-Resolution]]**).

**Drive the recurring hit toward zero:**
- **compute KPIs in code** — a computed number costs **zero tokens** (this system's core move — **[[Architecture]]**),
- **cheaper model** (Gemini Flash) or a **cascade** (cheap model first, escalate only when needed),
- **fewer, better chunks** via a reranker (**[[Reranking]]**),
- **contextual compression** (trim chunks before the LLM),
- **semantic / prompt caching** (reuse answers to similar questions, and cached prompt prefixes).

**The soundbite:** *ingestion cost scales with your data and is paid once; serving cost scales with traffic and is paid forever — so the highest-leverage move is answering with **computed numbers that cost no tokens at all**.*

---
**map:** [[Production-and-Scale]] · **→** [[Latency-and-Scale]]
