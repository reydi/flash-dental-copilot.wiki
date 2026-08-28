# Retrieval metrics — recall@k, MRR, nDCG

Three numbers that turn *"it feels better"* into proof. All measured against the labeled set on **[[Evaluation]]** — each answers a **different** question about the same ranked list.

**Worked example.** Question `who sold FD-1042?`, correct doc = `invoice_FD-1042`. The retriever returns a ranked list; the correct doc lands at **rank 3**:

```
rank 1: manual_DC-300
rank 2: invoice_FD-1099
rank 3: invoice_FD-1042   ← the correct one
rank 4: service_log_88
```

## Recall@k — did we retrieve it at all?

`recall@k = 1 if the correct doc is anywhere in the top-k, else 0` (then averaged over all questions).
- Here: recall@2 = 0 (rank 3 is outside top-2), recall@3 = 1, recall@5 = 1.
- Across a set, `recall@5 = 0.90` → the right doc is in the top-5 for 90% of questions.
- **What it ignores:** *where* in the top-k. Rank 1 and rank 5 both score 1 — that's the gap the next two close.

## MRR — how high was the first hit?

**Mean Reciprocal Rank** = average of `1 / rank` of the first correct hit.
- This question: `1/3 = 0.33`. Rank 1 → 1.0; rank 2 → 0.5; not found → 0.
- Rewards putting the answer **high**; simplest to reason about when there's **one** right answer per question.

## nDCG — is the whole ranking good?

**Normalized Discounted Cumulative Gain.** Each hit is discounted by position with a `log`: `DCG = Σ relevanceᵢ / log₂(i+1)`, then divided by the **ideal** DCG (a perfect ranking) so it lands in `0..1`.
- The `log₂(i+1)` discount is the same *diminishing-returns* log as everywhere else (see **[[Foundations]]**): rank 1 barely discounted, deep ranks heavily.
- Handles **graded** relevance (very / somewhat / not) and **multiple** correct docs — where recall and MRR are binary / single-target.

## Which to quote

| Metric | Answers | Reach for it when |
|---|---|---|
| recall@k | in the top-k at all? | coarse coverage, one target |
| MRR | how high is the first hit? | one right answer, rank matters |
| nDCG | is the full ranking good? | multiple / graded relevance |

Report **recall@k for coverage + nDCG for ordering**: coverage says you *found* it, ordering says the reranker (**[[Reranking]]**) *put it on top*.

```ruby
def recall_at_k(correct, ranked, k) = ranked.first(k).include?(correct) ? 1 : 0

def reciprocal_rank(correct, ranked)
  index = ranked.index(correct)
  index ? 1.0 / (index + 1) : 0.0
end
```

---
**map:** [[Evaluation]] · **→** [[Threshold-Calibration]]
