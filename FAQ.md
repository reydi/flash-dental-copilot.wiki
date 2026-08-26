# FAQ — Technical decisions & trade-offs

### Why lexical (BM25) *and* semantic (embeddings) — not just embeddings for everything?

They catch different things, so we run **both** and fuse (**hybrid search**):

- **BM25** is precise on **exact tokens** — serial numbers, invoice IDs, product codes, names. Embeddings *smear* these: they match by meaning, so `FD-1042` and `FD-1043` look similar.
- **Embeddings** win when the user's words **differ** from the document's — paraphrase, synonyms, meaning.

You don't choose one — embeddings miss exact IDs, BM25 misses paraphrases. Fusing them (e.g. with **RRF**) gets both.

### How is a typed question turned into a *computed* answer?

A **router** runs first and classifies the question as **number** vs **text**. The number branch does **not** use vector search — it runs **deterministic functions / SQL** over the structured tables. In this project the router is keyword-based → precoded functions; at scale it becomes **LLM text-to-SQL** (schema-aware, read-only, and validated before execution).

### How is the abstain threshold chosen — and what happens if the embedding model changes?

The threshold's job is to separate *should-answer* from *should-abstain*. To calibrate it:

1. Label a set of questions — **both** should-answer and should-abstain.
2. Run the retriever, record the top score for each → two score **distributions**.
3. **Sweep** the threshold; at each value measure **precision** and **recall**; pick the operating point that matches the risk tolerance.

For a decision system, *a confident wrong answer is worse than an honest abstain*, so we **bias toward precision** (a higher threshold). If the embedding model changes, cosine scores land on a **different distribution**, so the old number is meaningless — you **re-run the same sweep** and land on a new one. **The method transfers; the number doesn't.**

### How do you know the retrieval is any good? Prove it.

A **labeled test set** — questions paired with their known-correct documents — measured with:

- **Recall@k** — is the right document anywhere in the top-k? (e.g. `recall@5 = 0.9`)
- **nDCG** — is it near the **top**, not just present? (rewards rank)

When the retrieval logic changes, re-run and watch the metric move. That makes every change **provable, not vibes.**

### What happens when the data genuinely can't answer a question?

The compute path finds no match and falls through; the retrieve path's best document lands **below the abstain threshold** → the system **abstains**: *"not in our records — I don't have a grounded answer for that."* It refuses to invent. The miss is **logged as a data gap**, which feeds the ingestion backlog — so a failure becomes a signal that improves the system. A daily / weekly **answer rate** tracks this over time.

### How does it stay fresh without "learning" from conversation?

It does **not** learn from questions — by design. It is a **read model** over a live store:

- **Machines** keep it fresh through ingestion (new scans → extraction → append).
- **Humans** update it through a **gated capture path** (into the structured store, with provenance + review).
- The copilot only ever **reads** the result.

So it stays current without ever letting a bad document become a trusted answer — and every answer remains reproducible.

### How do you stop the same fact being stored many times?

**Dedup at write time**, not at query time — this is **entity resolution**:

- Deterministic keys (invoice number, serial) handle ~90% via idempotent **upsert** — re-ingesting the same document overwrites, never duplicates.
- Near-duplicates collapse by **embedding similarity**.
- Ambiguous cases route to a **human**.

Questions never enter the index at all, so there is nothing to de-duplicate on the read side.
