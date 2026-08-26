# MLOps & LLMOps

How AI systems are run *in production* over time — the lifecycle, and how it differs for LLM apps. The JD emphasised MLOps, so this is worth owning.

## Classic MLOps — the ML lifecycle

```
data → train → validate → deploy → monitor → (drift?) → retrain
```

The discipline that makes ML repeatable and reliable:

- **Versioning** — data, code, **and model** (a model registry).
- **CI/CD for models** — automated train/eval/deploy pipelines.
- **Feature store** — consistent features between training and serving.
- **Monitoring** — performance, **data drift** (inputs change) and **concept drift** (the relationship changes), triggering retraining.

## LLMOps — what's different

With LLM apps you usually **don't train a model** — you orchestrate **prompts, retrieval, and tools** around a pre-trained one. So the focus shifts:

| Classic MLOps | LLMOps |
|---|---|
| train + version **weights** | version **prompts, chains, retrieval configs** |
| feature drift | **retrieval quality** drift, prompt regressions |
| model metrics (AUC, RMSE) | **eval sets** (recall@k, nDCG, faithfulness) |
| retrain on drift | re-index, re-calibrate thresholds, swap models |

The pillars of running an LLM app well:

1. **Evaluation** — offline eval sets as a **regression gate**, plus online metrics. This is the heart — see **[[Evaluation]]**.
2. **Observability / tracing** — trace each request through the pipeline (retrieved chunks, scores, prompt, tokens, latency) so you can debug *why* an answer was wrong.
3. **Cost & token monitoring** — tokens are money; watch cost-per-answer.
4. **Guardrails** — grounding, abstain, PII, RBAC (structural here, not bolted on).
5. **Human feedback loop** — thumbs up/down and the **abstain log** feed the improvement backlog.
6. **Safe rollout** — A/B test prompts/models/retrievers; version and roll back.

## How the copilot already does LLMOps

- **Eval-gated retrieval** (recall@k / nDCG) — changes are provable.
- **Answer rate + abstain log** as online health + the data-gap backlog.
- **Swappable model seam** — roll a new model behind the eval gate.
- **Read/write separation + provenance** — every answer auditable.

## Soundbite

> *"For an LLM app, MLOps becomes LLMOps: I'm not retraining weights, I'm versioning prompts and retrieval, gating every change on an eval set, tracing each request for cost and quality, and feeding the abstain log back into the ingestion backlog. The eval harness is the center of gravity — it's how you improve on evidence instead of vibes."*
