# Evaluation — how we know it works

The difference between "it feels better" and "recall@5 went from 0.90 to 0.96." Being able to *prove* quality — and prove that a change helped — is the single strongest credibility signal in a RAG system.

> 📓 **This page is the map.** Two steps get a *derive-it-and-code-it* page — worked examples + code + the *why*:
> **[[Retrieval-Metrics]]** (recall@k · MRR · nDCG) → **[[Threshold-Calibration]]** (the abstain sweep).

## The labeled test set

A set of questions paired with their **known-correct** documents — and critically, **both** kinds:

- **should-answer** questions (a good document exists), and
- **should-abstain** questions (out of scope / no good document).

You need the negatives too, because half the system's job is knowing when to say *"not in our records."*

```
"who sold FD-1042?"          → correct: invoice_FD-1042
"why does FD-1042 fail?"     → correct: manual_DC-300_suction
"what's the capital of France?" → should ABSTAIN
```

## Retrieval metrics

- **Recall@k** — is the right document anywhere in the top-k? (`recall@5 = 0.9` → right doc in the top-5 for 90% of questions). *Did we retrieve it at all?*
- **MRR** (Mean Reciprocal Rank) — average of `1/rank` of the first correct hit. Rewards putting the answer high.
- **nDCG** — like recall but **discounts by position**: the right doc at rank 1 beats rank 5. *Did we rank it near the top?*

## Generation metrics (when an LLM writes the answer)

- **Faithfulness** — is every claim in the answer supported by the cited evidence? (no hallucination). Usually scored by an **LLM judge**.
- **Answer relevance** — does the answer actually address the question?
- **Context precision/recall** — did we retrieve the *right* context to answer from?

**RAGAS** is a framework that automates several of these with LLM judges.

## Calibrating the abstain threshold

The threshold separates *should-answer* from *should-abstain*:

1. Run the retriever on the labeled set; record the **top score** for each question.
2. You now have two **score distributions** (answerable vs not).
3. **Sweep** the threshold; at each value compute **precision** and **recall**; pick the operating point matching your risk tolerance.

For a decision system, **bias toward precision** (a higher threshold): a confident wrong answer is worse than an honest abstain. Change the scorer (e.g. TF-IDF → embeddings) and the distributions shift — **re-run the same sweep**. *The method transfers; the number doesn't.*

## Offline vs online

- **Offline** — the labeled set above, run on every change. A **regression gate**: a retrieval change that drops recall doesn't ship.
- **Online** — real traffic: **answer rate** (grounded vs abstained), thumbs-up/down, and **A/B tests** of retrieval variants. The **abstain log** surfaces real data gaps → the ingestion backlog.

## Why this matters in an interview

*"How do you know it's good?"* is where most candidates hand-wave. Answering with a labeled set + recall@k/nDCG + a regression gate says: *I build systems I can prove, and improve on evidence, not vibes.*
