# Security & isolation — many tenants, one leak is one too many

Serving several clients (BFSI, healthcare) from one system means the interesting failure isn't *"wrong answer,"* it's *"**right answer, wrong tenant**."* How the architecture makes that structurally hard. Off **[[Production-and-Scale]]**.

## Multi-tenancy — filter at the data layer, never the prompt

Every row and vector carries a **tenant id**; retrieval and SQL are **always** filtered by tenant **at the data layer** — not by asking the model nicely.
- Shared tables + **row-level security** → simplest.
- Per-tenant schemas / indexes → stricter isolation.

A caller can only ever read within their **tenant _and_ role** (**RBAC**). The prompt never decides access — a prompt can be injected; a `WHERE tenant_id = ?` cannot.

## PII — redact at ingest, refuse at answer

- **At ingest**, PII is de-identified (Cloud DLP). In this repo that discipline is visible in `pii_redaction.py`.
- **At answer time**, PII is role-scoped and refused where the role isn't entitled.

Two layers, so a leak needs *both* to fail.

## Why the blast radius is small by design

The read-model architecture (**[[Architecture]]**) caps what any attack can achieve:

| Guard | What it stops |
|---|---|
| **Computed, not generated** | a prompt can't fake a KPI — numbers come from code |
| **Grounded + abstain** | answers constrained to cited evidence, or refused (**[[Threshold-Calibration]]**) |
| **Read-only model** | the LLM has **no tools, no writes** |
| **text-to-SQL = untrusted input** | allow-listed tables + read-only replica + AST validation |

Worst case of a prompt injection is an **ungrounded phrasing** — which the citation / abstain gate already catches.

## Data residency (BFSI / Jakarta)

Runs in **GCP `asia-southeast2`** with data-residency controls — data and processing stay in-country, an audit trail on every access. *Lead with "residency controls," not "every model runs in Jakarta"* — not all models are regional, which is exactly why **self-hosting embeddings** (**[[Cost-Model]]**) is often the residency-safe call.

---
**map:** [[Production-and-Scale]]
