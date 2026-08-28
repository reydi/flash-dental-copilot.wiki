# Deep-Dive Questions

The hardest **conceptual** probes a senior technical reviewer fires at a system like this — with crisp model answers. Complements the **[[FAQ]]** (system *decisions*) with the deeper **AI/ML** questions. Each answer follows the same shape: **claim → mechanism → the trade-off / when it flips.**

### What's the difference between RAG and agentic RAG?
Plain RAG is a **fixed, single-shot pipeline**: retrieve once → generate. **Agentic RAG** lets the LLM **act as an agent that decides** — whether to retrieve, what to query, retrieve *multiple* times, rewrite the query, use *multiple* tools, and **reflect-and-re-retrieve** if the results are weak. RAG is a straight line; agentic RAG is a **dynamic, multi-step loop.**

This is the same axis as **loop vs harness engineering**:
- **Harness** — *you* engineer a deterministic pipeline; the LLM does **bounded jobs at fixed points**. Reliable, testable, cheap. *(This system is a harness.)*
- **Loop** — the LLM drives its own **Reason → Act → Observe** loop dynamically. Flexible, but costlier and less predictable.

**Decide:** default to the **harness**; reach for the **loop** only when the task is genuinely open-ended and the steps can't be predetermined — and gate it behind the reliability work, because a loop fails in more ways. See **[[Roads-Not-Taken]]**.

### When do you use Document AI (vision) vs plain OCR?
- **Plain OCR** (Vision API / Tesseract) pulls **raw text** out of an image — a text blob, no structure.
- **Document AI** adds **layout + entity understanding** — it knows the page is an invoice and returns **structured fields**: invoice number, date, line-item **tables**, key-value pairs — handling complex layouts and handwriting.

Use **OCR when you just need text** you'll parse yourself; **Document AI when you need structured extraction from forms.** Document AI costs more per page but saves brittle parsing logic. A **multimodal Vision-LLM** is the flexible fallback for odd, low-volume layouts. See **[[Data-Pipeline]]**, **[[Production-and-Scale]]** (self-host vs managed).

### How do you handle the fast-evolving model landscape?
Keep the model behind a **swappable seam**, and evaluate each new one on the **client's actual task with your eval harness** (recall@k / faithfulness) — **not** the leaderboard. Weigh **cost / latency / residency**, not just quality. **Task-fit over hype:** a new model ships only when the eval says it's genuinely better for *this* workload. See **[[Model-Landscape]]**, **[[Evaluation]]**.

### What are the *specific* techniques to reduce RAG cost?
- **Retrieve fewer, better chunks** — tune top-k down; add a **reranker** so you send fewer but more relevant chunks.
- **Contextual compression** — compress/summarize retrieved chunks *before* the LLM (fewer input tokens).
- **Semantic caching** — cache answers to *similar* questions; **prompt caching** — reuse a cached prompt prefix.
- **Model cascade / routing** — a cheap model for easy questions, escalate only when needed.
- **Compute-by-code** — KPIs in SQL, zero tokens.
- **Smaller / quantized / self-hosted models**; **self-host embeddings**; **don't re-embed unchanged data**.

Name the split: **ingestion cost** (OCR per page + embeddings per chunk, one-time) vs **serving cost** (LLM tokens per query, recurring). See **[[Production-and-Scale]]**.

### What does a transformer do?
It's the core of an LLM — a **stacked** architecture that, at each step, uses **attention** to weigh **how much every other token matters** to the current one (resolving context and ambiguity), then predicts a **probability distribution over the next token**, samples one, appends it, and **repeats** (**autoregressive**). All its knowledge is **patterns from training data** — which is why it produces **plausible, not necessarily true** text, and why this system **grounds** answers in evidence and **computes** numbers by code rather than trusting the model. See **[[LLM-Fundamentals]]**.

### How do you structure messy documents (PDFs, scans, spreadsheets)?
One extraction pass (**Document AI**) over each scan produces **two outputs**: the **unstructured text → the semantic index** (for retrieval) and the **structured fields → SQL tables** (for computed KPIs), plus the **archived original** for provenance. Low-confidence extractions are **quarantined for a human**, never silently trusted. See **[[Architecture]]**, **[[Data-Pipeline]]**.

---

*How to answer any of these well: **lead with the strongest point**, **anchor with one concrete example**, **name the trade-off**, and **close on the "so what."** Short by default; go deep only when probed.*
