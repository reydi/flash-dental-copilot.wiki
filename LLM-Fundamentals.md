# LLM Fundamentals

Background for the AI/ML ecosystem this system lives in — enough to explain *what's under the hood*, not just how to call an API.

## How an LLM works, in one arc

1. **Tokens** — text is split into **subword tokens** (`"failing"` → `fail` + `ing`). The model reads and writes tokens, not words. Context length is measured in tokens.
2. **Embeddings (input)** — each token becomes a **vector** (a list of numbers) so the model can do math on meaning.
3. **Transformer + attention** — the core. **Self-attention** lets each token **weigh how much every other token matters** for predicting the next one ("*it* refers to *the unit*"). "**Multi-head**" = several attention patterns in parallel; **positional encoding** tells it word order; **feed-forward layers** transform the result; this block is **stacked dozens of times**.
4. **Next-token prediction** — the model outputs a **probability distribution over the next token**, picks one, appends it, and repeats. That's it — an LLM is a very good **autoregressive next-token predictor**.

> The one-liner: *"It's a stacked transformer that, at each step, uses attention to weigh the whole context and predict the most likely next token — then feeds it back in and repeats."*

## How it's trained (three stages)

- **Pre-training** — predict the next token over a huge corpus of text. This is where raw capability + world knowledge come from (and it's frozen at a **knowledge cutoff**).
- **Fine-tuning / instruction-tuning** — teach it to follow instructions and answer helpfully.
- **Alignment (RLHF / DPO)** — human preference feedback shapes it to be helpful, honest, safe.

## Things you'll be asked about

- **Context window** — how many tokens it can attend to at once. Big ≠ free: cost + latency scale with tokens, and models get **"lost in the middle"** of huge contexts (why RAG beats stuffing everything in).
- **Temperature / sampling** — `temperature=0` → deterministic (pick the top token); higher → more varied/creative. For grounded, factual answers you run **low temperature**.
- **In-context learning / few-shot** — you steer behaviour by putting **examples in the prompt**, no retraining. This is why prompting is so powerful.
- **Why it hallucinates** — it predicts **plausible** tokens, not **true** ones. It has no built-in notion of truth — which is exactly why we **ground** answers in retrieved evidence and **compute** numbers by code.
- **Parameters** — the learned weights (e.g. "8B" = 8 billion). More params ≈ more capability but more cost/latency.

## Prompting & tool use (the applied layer)

- **System / user / assistant** roles; **few-shot examples**; **chain-of-thought** ("think step by step") for reasoning.
- **Structured output** — force the model to return valid JSON (via schema/JSON-mode) so downstream code can parse it. Essential for pipelines.
- **Function / tool calling** — the model can emit a structured "call this tool with these args"; your code runs the tool and returns the result. This is the primitive under **agents** and under **text-to-SQL**.

## How this maps to the copilot

- Embeddings power **retrieval** ([[Retrieval]]).
- Structured output + function calling power the **compute router** and **text-to-SQL** ([[FAQ]]).
- Because the model **predicts plausible tokens**, we never let it invent numbers or facts — **[[Architecture|computed + grounded]]**.
