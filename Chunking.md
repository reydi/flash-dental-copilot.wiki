# Chunking — the unit of retrieval

Retrieval doesn't return *documents*, it returns **chunks** — and the chunk boundary quietly decides whether a fact survives or gets cut in half. Second stage on **[[Data-Pipeline]]**, between **[[OCR-and-Extraction]]** and the index.

## Why chunk at all

- An **embedding** (**[[Embeddings]]**) of a whole 40-page manual is a blurry *average* — it matches everything weakly and nothing strongly.
- The LLM has a bounded context window; you want to send the *relevant paragraph*, not the book.
- So: split into chunks, embed each, retrieve only the few that matter.

## How big, and where to cut

Two failure modes pull in opposite directions:
- **Too big** → the embedding blurs (one relevant sentence diluted by 500 others) and you burn tokens.
- **Too small** → the fact is **severed from its context**. A chunk reading `"replace it every service"` is useless — replace *what*? Its subject was in the previous sentence.

| Document | Chunk | Why |
|---|---|---|
| service-log entry | **one chunk** | already atomic — one job, one record |
| long manual | split on **section / semantic boundary** | keep a coherent idea whole |
| spreadsheet | **one row (or group) per chunk** | a row is a self-contained fact |

Two knobs:
- **Boundary** — prefer *semantic* cuts (headings, blank lines) over blind every-N-tokens, so you don't slice mid-sentence. The production default is **recursive splitting**: cut on the biggest natural boundary (paragraphs); if a piece is still over the size cap, cut it on the next (sentences), then words — so chunks stay as *whole* as possible under the limit.
- **Overlap** — repeat ~1–2 sentences across each seam, so a fact that straddles the boundary still appears **whole** in at least one chunk.

```
manual §3  "...check the hydraulic seal          chunk A ┐
            before replacing the pump."                   ├ overlap: "...before
           "Before replacing the pump,           chunk B ┘  replacing the pump..."
            drain the line first."
```

## Carry metadata on every chunk

Each chunk travels with **source, serial, date, region** — used for **filtered retrieval** (restrict by tenant / date *before* scoring, see **[[Latency-and-Scale]]**) and for **citation** (every answer names its source). No metadata → no filter, no provenance.

**Concrete here:** the `manual_DC-300_suction` doc — *"recurring failure is usually a clogged filter; check and replace the filter every service"* — must stay in **one chunk**. Split the symptom from the fix and a query about *"recurring suction failure"* retrieves half an answer.

**The trade-off:** chunks too big = blurry embeddings + wasted tokens; too small = facts severed from their context. Tune it against the eval set (**[[Retrieval-Metrics]]**), like every other retrieval knob.

---
**map:** [[Data-Pipeline]] · **→** [[Entity-Resolution]]
