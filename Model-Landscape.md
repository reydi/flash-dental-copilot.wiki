# Model Landscape & selection

A Forward-Deployed Engineer's real job is often **picking the right model for a client's constraints** — not chasing the top of a leaderboard.

## Two families

| | **Closed / proprietary (API)** | **Open-weight (self-host or managed)** |
|---|---|---|
| Examples | OpenAI GPT-4-class · Anthropic Claude · **Google Gemini** | Meta **Llama** · **Mistral** · Alibaba **Qwen** · **DeepSeek** |
| Pros | frontier quality, fully managed, no infra | **data stays in your walls**, cheaper at scale, fine-tunable, no vendor lock-in |
| Cons | cost per token, data leaves your infra (unless enterprise/regional), lock-in | you run the infra, often a step behind the frontier |

## How to actually choose (the FDE lens)

Weigh these, in roughly this order for an enterprise/BFSI client:

1. **Data residency & privacy** — can the data leave the country / the client's walls? For Indonesian BFSI, often **no** → favours **open-weight self-hosted** *or* a **regional managed** model (Gemini in the Jakarta region with data-residency controls).
2. **Quality needed** — does the task need frontier reasoning, or is it extraction/classification a smaller model nails? Don't pay for GPT-4-class to read an invoice.
3. **Cost & latency** — tokens × volume. A small/open model or **Gemini Flash** may be 10–20× cheaper than a frontier model at similar quality for the task.
4. **Fine-tunability** — need to bake in a format/behaviour? Open-weight is easier to fine-tune.
5. **Context length**, tool-use quality, multimodal needs.

## The moves worth naming

- **Swappable model seam** — architect so the LLM is one replaceable component (Gemini Flash by default; swap to an open model if cost/residency demands). The copilot has exactly this seam.
- **Right-size the model per task** — a pipeline can use a **cheap model for extraction/routing** and a **stronger one only for the hard generation step**. Cascade.
- **Small models + distillation** — a large model's behaviour distilled into a small, cheap one for a narrow task.
- **Managed open-weight** — you can run Llama/Mistral **on Vertex AI** and keep it in-region — best of both (control + no ops burden).

## Soundbite

> *"I don't default to the biggest model — I pick for the client's constraints. For BFSI in Indonesia, data residency usually rules out sending data to a US API, so I'd lean on a regional-managed Gemini or a self-hosted open-weight model on Vertex, and right-size per task — a cheap model for extraction, a stronger one only where reasoning is needed."*
