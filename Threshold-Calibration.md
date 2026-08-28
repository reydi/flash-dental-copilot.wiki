# Threshold calibration — where "abstain" begins

The retriever always returns a *best* match; **calibration decides whether that best is good enough to show, or too weak to trust.** One number in the code — `ABSTAIN_SIMILARITY_THRESHOLD = 0.16` (`grounding.py:15`) — and this page is how you'd choose it on *evidence*, not by feel. Deep-dive off **[[Evaluation]]**.

The gate itself (`grounding.py`):
```python
if best_match is None or best_match.similarity_score < ABSTAIN_SIMILARITY_THRESHOLD:
    # abstain: "not in our records"
```

## The two distributions

Run the retriever over the labeled set (**[[Evaluation]]**) — which has **should-answer** *and* **should-abstain** questions — and record the **top similarity score** for each. You now have two piles of scores:
- **answerable** questions → mostly high scores,
- **out-of-scope** questions → mostly low scores.

They **overlap**. The threshold is the vertical line you draw through that overlap.

```
out-of-scope   ▁▂▅▇▅▂▁
answerable                 ▁▂▅▇▆▃▁
score →      0.05    0.16↑    0.40
                   threshold
```

## The sweep

1. Sort all top-scores.
2. For each candidate threshold, compute on the labeled set:
   - **precision** = of the questions we *answered*, how many *should* have been answered,
   - **recall** = of the questions we *should* have answered, how many we did.
3. Raise the threshold → precision ↑, recall ↓ (answer less, but more surely). Lower it → the reverse.
4. Pick the **operating point** matching your risk tolerance.

| threshold | precision | recall | note |
|---|---|---|---|
| 0.10 | 0.78 | 0.98 | answers almost everything, some wrong |
| **0.16** | **0.94** | **0.91** | chosen operating point |
| 0.30 | 0.99 | 0.62 | rarely wrong, abstains too often |

*(Illustrative numbers — the **shape** of the trade-off is the point.)*

## Bias toward precision

For a **decision** copilot, a confident wrong answer costs more than an honest abstain — so pick a **higher** threshold than an F1-optimal point would. The abstain log then becomes the ingestion backlog (**[[Data-Pipeline]]**): every miss is a real data gap to fill.

## The number doesn't transfer; the method does

Swap the scorer — TF-IDF → embeddings (**[[Embeddings]]**) — and **both distributions shift**, so `0.16` is meaningless on the new scale. **Re-run the exact same sweep.** Calibration is a *procedure*, not a constant. *The method transfers; the number doesn't.*

---
**map:** [[Evaluation]]
