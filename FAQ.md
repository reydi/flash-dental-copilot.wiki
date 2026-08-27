# FAQ — Technical decisions & trade-offs

Grouped: **[Retrieval & answering](#retrieval--answering)** · **[Data & ingestion](#data--ingestion)** · **[Production, scale & security](#production-scale--security)** · **[Strategy](#strategy)** · **[Edge cases](#edge-cases)**

See also **[[Roadmap]]** (what we'd add, and why not now) and **[[Roads-Not-Taken]]** (AI/LLM tech deliberately *not* here, and why).

---

## Retrieval & answering

### Why lexical (BM25) *and* semantic (embeddings) — not just embeddings?
They catch different things, so we run **both** and fuse (**hybrid search**):
- **BM25** is precise on **exact tokens** — serial numbers, invoice IDs, product codes, names. Embeddings *smear* these (`FD-1042` and `FD-1043` look similar by meaning).
- **Embeddings** win when the user's words **differ** from the document's — paraphrase, synonyms.

You don't choose one — embeddings miss exact IDs, BM25 misses paraphrases. Fusing them (e.g. **RRF**) gets both. See **[[Retrieval]]**.

### How is a typed question turned into a *computed* answer?
A **router** classifies the question as **number** vs **text**. The number branch does **not** use vector search — it runs **deterministic functions / SQL** over structured tables. Keyword-routed functions today; **LLM text-to-SQL** (schema-aware, read-only, validated) at scale.

### How is the abstain threshold chosen, and what if the embedding model changes?
Label questions (should-answer **and** should-abstain), run the retriever, look at the two score **distributions**, and **sweep** the threshold measuring **precision/recall** — pick the operating point by risk tolerance. For a decision system we bias to **precision** (higher threshold): a confident wrong answer is worse than an honest abstain. Swap the embedding model → scores land on a **different distribution** → re-run the sweep. **The method transfers; the number doesn't.** See **[[Evaluation]]**.

### How do you know the retrieval is any good? Prove it.
A **labeled test set** measured with **recall@k** (is the right doc in the top-k?) and **nDCG** (is it near the top?). Change the retriever, re-run, watch the metric move — **provable, not vibes.**

### What happens when the data genuinely can't answer a question?
Compute finds no match → falls through; retrieve's best document is **below the abstain threshold** → the system **abstains** ("not in our records"). It refuses to invent, and **logs the miss as a data gap** feeding the ingestion backlog — a failure becomes a signal. A daily/weekly **answer rate** tracks it.

### How do you chunk documents for the index?
Chunking decides retrieval quality more than almost anything. A service log is small and self-contained (one chunk); a long manual is split by **section / semantic boundary** with a little **overlap** so a fact isn't cut in half. Each chunk carries **metadata** (source, serial, date) for filtered retrieval and citation.

### When would you add a reranker?
When recall is fine but ranking isn't — the right doc is retrieved but not at the top. Retrieve ~50–100 cheaply (BM25 + embeddings), then a **cross-encoder** re-reads each *query+doc pair together* and reorders. Slow but precise → retrieve wide, rerank narrow. Biggest single quality jump past hybrid. See **[[Retrieval]]**.

### Where does the LLM actually add value — vs the deterministic parts?
Not for numbers (computed by code) and not for facts (retrieved + cited). The LLM earns its place in three spots: **extraction** of messy fields from scans, **query understanding** (text-to-SQL, rewriting), and **grounded generation** — phrasing a fluent answer *from the cited evidence*. It **explains**; it never **decides the number**.

---

## Data & ingestion

### How does it stay fresh without "learning" from conversation?
It's a **read model** over a live store. Machines keep it fresh via ingestion (new scans → extraction → append); humans update it via a **gated capture path** (structured store, provenance, review); the copilot only **reads**. So it's always current, never poisoned by chat.

### How do you stop the same fact being stored many times?
**Dedup at write time** — **entity resolution**: deterministic keys (invoice #, serial) handle ~90% via idempotent **upsert** (re-ingest overwrites, never duplicates); near-duplicates collapse by **embedding similarity**; ambiguous cases go to a human. See **[[Data-Pipeline]]**.

### How do you handle OCR errors, handwriting, and Indonesian text?
Three layers: **Document AI** handles print + much handwriting; **low-confidence extractions are quarantined for a human** (never silently trusted); and retrieval **stemming + fuzzy matching** absorbs residual typos. Bahasa is a non-issue for retrieval (tokenizes the same); the embedding model just needs to be multilingual.

### How does text-to-SQL stay safe (no hallucinated or destructive queries)?
Treat generated SQL as **untrusted input** — validate before running, **at runtime, per query.** (The query doesn't exist until the user asks, so this is a **request-path gate, not a CI/deploy check** — a common mix-up. CI tests the text-to-SQL system's *quality* on example questions; it can't validate a query that will be generated live.) The stack:

- **Read-only credentials on a replica** — the connection literally cannot write.
- **Schema-aware / semantic layer** — the LLM only sees an **allow-listed** set of tables + columns (and curated metrics, so common KPIs bypass generation entirely).
- **Runtime validation** — parse the SQL (AST), require a single `SELECT`, reject any write/DDL or non-allow-listed table, `EXPLAIN`/dry-run it.
- **Sandbox** — statement **timeout** + **row cap**.
- **Fallback** — if it doesn't validate, **abstain**; never run an unvalidated query.

Worst case is a *rejected* query, never a bad write. Same discipline as never trusting user input — because generated SQL **is** untrusted input.

---

## Production, scale & security

### How is it sub-second?
The heavy work (OCR, embedding, indexing) is **offline** in the ingest path. At serve time it's an **ANN lookup** (approximate nearest neighbour, not a full scan) + a cheap rerank + rendering. The compute path is just a **SQL aggregate**. Nothing at request time is O(corpus). See **[[Production-and-Scale]]**.

### What's expensive, and how do you keep cost low?
Cost splits into two buckets: **ingestion** (one-time, scales with data) — **OCR per page** + **embeddings per chunk**, paid once as the corpus comes in — and **serving** (per query, scales with traffic) — **LLM tokens per answer**. The onboarding hit is the corpus; the recurring hit is tokens. Drive it down by: **computing KPIs by code** (zero tokens), a **cheaper model** (Gemini Flash), **fewer retrieved chunks**, **caching** repeated questions, and **scale-to-zero** serving (Cloud Run). See **[[Production-and-Scale]]**.

### Can you run OCR and embeddings without a paid service?
Yes — and it's a key **cost + residency** lever. **Embeddings are easy to self-host** — open models (BGE, E5, Sentence-Transformers) run cheaply on your own hardware and are competitive with paid APIs — often the *right* call for a residency-constrained client. **OCR is possible** (Tesseract, PaddleOCR) but **Document AI is meaningfully better on messy forms/handwriting**, so it's an accuracy-vs-cost trade. The **LLM** is the hardest to self-host. Decide **per component** by **volume + residency + document quality** — see **[[Production-and-Scale]]**.

### How does it scale to millions of documents?
Brute-force cosine is O(n) per query — fine for thousands, dead at millions. You switch to an **ANN index (HNSW)** that finds nearest neighbours in ~O(log n) by walking a navigable graph, plus sharding/filtering by metadata. BM25 uses an **inverted index** so only documents sharing a query term are scored. See **[[Retrieval]]**.

### Why pgvector, and not a dedicated vector DB (Pinecone / Weaviate / Milvus)?
At this scale, **fewer moving parts wins.** pgvector keeps the **structured tables and the embeddings in one Postgres** — one system to operate, secure, and back up — and lets you combine a **SQL metadata filter + vector search in a single query**. A dedicated store adds infra + cost you haven't earned yet. You move to one when scale/latency genuinely outgrows pgvector (millions of vectors, strict p95 targets). *Right-size first; migrate on a trigger, not on hype.*

### How do you serve multiple clients (multi-tenancy) without leaking data?
Every row and vector carries a **tenant id**; retrieval and SQL are **always filtered by tenant** at the data layer (not in the prompt). Options range from shared tables with row-level security to per-tenant schemas/indexes for stricter isolation. The copilot can only ever read within the caller's tenant + role (**RBAC**).

### Data residency and compliance (Jakarta / BFSI)?
Runs in **GCP `asia-southeast2` (Jakarta)** with **data-residency controls** — data and processing stay in-country. PII is de-identified (Cloud DLP) at ingest, access is role-scoped (RBAC), and every answer is traceable to a source (audit). *(Note: not every model is regional — lead with "data-residency controls," not "every model runs in Jakarta.")*

### How do you defend against prompt injection / adversarial input?
The architecture limits the blast radius: **numbers are computed, not generated**, so a prompt can't fake a KPI; **retrieval is grounded**, so answers are constrained to cited evidence; **the LLM has no tools/write access** (read model); text-to-SQL is **allow-listed + read-only**. Injection can at worst produce an ungrounded phrasing, which the citation/abstain gate catches.

### What do you monitor in production?
**Answer rate** (% grounded vs abstained), **latency** (p50/p95), **retrieval metrics** on a rolling eval set, **abstain reasons** (surfacing data gaps), **cost per answer**, and **extraction confidence** (how much is quarantined for humans). The abstain log *is* the product-improvement backlog.

---

## Strategy

### RAG vs fine-tuning — when would you fine-tune?
Default to **RAG**: facts live in retrievable, updatable, citable documents — you never retrain to add a new invoice. **Fine-tune** only for *behaviour*, not facts: a consistent format/tone, a domain-specific extraction task, or shrinking a small model for cost. Facts → RAG; behaviour → fine-tune. Most needs are RAG.

### When would you make it agentic?
When a question needs **multiple steps or tools** — "compare this clinic's SLA to the regional average and draft the escalation." An agent plans, calls the compute + retrieve tools, and composes. But agentic adds latency, cost, and failure modes, so v1 stays a **single-shot grounded copilot**; agents are earned when the questions genuinely need multi-hop reasoning.

---

## Edge cases

### Two documents disagree (same serial, different values)?
**Survivorship at write time**: the structured table keeps the canonical value (most recent / highest-confidence source) with **provenance** to every contributing document. If the disagreement is material, surface both with their dates rather than silently pick one. Never average conflicting facts.

### The computed number disagrees with a document?
**The computed value wins** — it's deterministic over the structured tables. A contradicting document is flagged as a data-quality issue (stale scan, extraction error) for the ingestion backlog, not shown as the answer.

### A question needs both a number *and* context ("why is Kalimantan's first-time-fix low?")?
Run **both** engines and compose: the compute path gives the stat (Kalimantan FTF = 63%), the retrieve path grounds the "why" with cited service logs / stockout notes. The answer is a computed number **plus** cited evidence.

### An ambiguous question with several interpretations?
Prefer a **best-effort grounded answer with its citation**, so the user sees *what* was answered and can refine. For genuinely split intent, ask **one clarifying question** rather than guess. Never fabricate to resolve ambiguity.

### "As of when?" — time-sensitive questions?
Every record carries a timestamp; the answer states the **as-of date** and store freshness. KPIs are computed over the current structured table, so they reflect the last ingest — shown, not hidden.

### Off-topic or adversarial input (football, "capital of France", injection)?
Below the abstain threshold → **abstain**. Interrogatives are stop-words, so "who / why" don't match documents that merely contain them. Injection can't fake a KPI (computed) or an ungrounded fact (citation + abstain gate).

### PII appears in a retrieved document the user didn't ask about?
De-identified at **ingest** (Cloud DLP) and refused at **answer** time — redaction is a property of the data + the guard layer, not of the question. RBAC further scopes what a role can see.

### Near-duplicate results crowd the top-k?
**MMR** (maximal marginal relevance) diversifies the top results, so you don't return five phrasings of the same document; upstream **entity resolution** also collapses duplicate sources.

### A brand-new tenant with almost no data (cold start)?
It **abstains honestly** and logs every miss — which *is* the ingestion to-do list. Value still lands immediately on whatever *is* ingested (computed KPIs over the first structured records), and coverage grows as documents arrive.
