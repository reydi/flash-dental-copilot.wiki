# Roads Not Taken — AI/LLM tech deliberately not here, and why

Knowing what you *didn't* build — and why — matters as much as what you did. Everything below is popular, real tech that this system does **not** use. Two buckets:

- **Deferred** — right tool, wrong *time* (tracked in **[[Roadmap]]**).
- **Wrong fit** — we wouldn't use it here even at scale, because it doesn't match the problem.

## The map

| Technique | Genuinely good for | Why not here |
|---|---|---|
| **Fine-tuning an LLM** | teaching *behaviour* (tone, format, a narrow skill) | our need is **facts**, which change daily — you'd retrain for every new invoice. Facts → RAG; behaviour → fine-tune. |
| **Training a custom foundation model** | frontier labs with huge data + budget | absurd cost, zero upside; off-the-shelf models + retrieval win. |
| **Pure LLM, no retrieval (parametric memory)** | general knowledge, brainstorming | hallucinates, can't cite, goes stale — the opposite of an auditable decision system. |
| **LLM-generated numbers** | — (anti-pattern here) | LLMs can't reliably compute; **numbers must be code** over structured tables. *Computed, not generated.* |
| **Long-context "stuff everything in"** | small, one-off document sets | cost + latency scale with tokens, "lost in the middle," no citation/provenance, no dedup, doesn't scale to a corpus. |
| **GraphRAG / knowledge graph** | multi-hop, "connect the dots across the whole corpus" | our questions are mostly **single-entity lookups + aggregates**; a graph is expensive to build/maintain for little gain. Earned only if questions become deeply relational. |
| **Agent frameworks (AutoGPT / multi-agent)** | genuine multi-step, tool-using tasks | latency, cost, and unpredictable failure; a single-shot **grounded** answer is more reliable and auditable. Deferred until questions truly need planning. |
| **Vision-LLM reading scans directly** | flexible extraction from odd layouts | **Document AI** is purpose-built for forms — cheaper per page, more deterministic structured output. A *maybe-later*, not a default. |
| **Guardrail frameworks (NeMo, Guardrails AI)** | bolting safety onto an ungrounded LLM | our guardrails are **structural** — computed-not-generated + grounded-or-abstain + read-only + RBAC — so a bolt-on layer is redundant. |
| **RLHF / reinforcement learning** | aligning a model you're training | we don't train a model; irrelevant. |
| **Streaming token generation** | long, essay-style answers | our answers are short cited facts or KPIs; streaming adds little. |
| **Training our own embedding model** | niche domains with special vocabulary | off-the-shelf (Vertex) embeddings are strong and free of training cost. |

## The ones worth explaining

### Fine-tuning vs RAG
The default confusion. **Fine-tuning bakes knowledge into weights** — great for *behaviour* (a consistent format, a narrow extraction skill), terrible for *facts*, because facts change and you can't retrain per invoice. **RAG keeps facts in retrievable, updatable, citable documents.** Here almost everything is facts → RAG. We'd fine-tune only a small extraction/format model, never to store knowledge.

### Why not just a giant context window?
"Dump all the documents into a 1M-token prompt" feels simpler but breaks on every axis: **cost and latency grow with tokens**, models get **"lost in the middle"** of huge contexts, there's **no citation or provenance**, no **dedup**, and it simply **doesn't scale** past a small set. RAG retrieves the *few* relevant chunks — cheaper, faster, citable, and unbounded in corpus size. Long context *complements* RAG (fit more retrieved chunks); it doesn't replace it.

### Why not GraphRAG / a knowledge graph?
GraphRAG shines when answers require **traversing relationships** — "which suppliers connect these three incidents across the whole history." Our questions are overwhelmingly **one entity** ("this unit's history") or **an aggregate** ("overdue count") — both handled by retrieval + SQL. A knowledge graph is real engineering to build and keep in sync; you add it only when the *questions themselves* become multi-hop and relational. Right tool, wrong problem — for now.

### Why not an agent framework?
Agents (plan → call tools → reflect → repeat) are powerful and *unreliable* — more latency, more cost, more ways to fail, and harder to guarantee grounding. For "what's this unit's warranty status," a **single grounded call** is faster, cheaper, and auditable. Agents are earned when a task genuinely needs multiple dependent steps ("compare to the regional average **and** draft the escalation") — a v3 concern, gated behind the reliability work to make them safe.

### Why not a vision-LLM instead of Document AI?
A multimodal model *can* read a scanned invoice directly, and for weird one-off layouts it's flexible. But for **high-volume, structured forms**, Document AI is purpose-built: cheaper per page, more **deterministic** structured output, and easier to validate. It's a genuine "it depends" — you'd benchmark both — but the default for forms at volume is Document AI, with a vision-LLM as a fallback for the messy tail.

## The through-line

Every "no" here comes from the same place: **this is an auditable decision system, not a chatbot.** Anything that trades away *grounding, determinism, citation, or cost-discipline* — generated numbers, ungrounded LLMs, giant-context guessing — is rejected on principle. Anything that adds real value but isn't *earned yet* by scale or question-complexity — embeddings, HNSW, reranking, agents, graphs — is on the **[[Roadmap]]**, behind a measurable trigger.
