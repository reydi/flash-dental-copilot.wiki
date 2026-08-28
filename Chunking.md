# Chunking — the unit of retrieval

Retrieval doesn't return *documents*, it returns **chunks** — and the chunk boundary quietly decides whether a fact survives or gets cut in half. Second stage on **[[Data-Pipeline]]**, between **[[OCR-and-Extraction]]** and the index.

## Why chunk at all

- An **embedding** (**[[Embeddings]]**) of a whole 40-page manual is a blurry *average* — it matches everything weakly and nothing strongly.
- The LLM has a bounded context window; you want to send the *relevant paragraph*, not the book.
- So: split into chunks, embed each, retrieve only the few that matter.

## How big, and where to cut

| Document | Chunk | Why |
|---|---|---|
| service-log entry | **one chunk** | already atomic — one job, one record |
| long manual | split on **section / semantic boundary** | keep a coherent idea whole |
| spreadsheet | **one row (or group) per chunk** | a row is a self-contained fact |

Two knobs:
- **Boundary** — prefer *semantic* cuts (headings, blank lines) over blind every-N-tokens, so you don't slice mid-sentence.
- **Overlap** — repeat ~1–2 sentences across each seam, so a fact that straddles the boundary still appears **whole** in at least one chunk.

```
manual §3  "...check the hydraulic seal          chunk A ┐
            before replacing the pump."                   ├ overlap: "...before
           "Before replacing the pump,           chunk B ┘  replacing the pump..."
            drain the line first."
```

## Carry metadata on every chunk

Each chunk travels with **source, serial, date, region** — used for **filtered retrieval** (restrict by tenant / date *before* scoring, see **[[Latency-and-Scale]]**) and for **citation** (every answer names its source). No metadata → no filter, no provenance.

**The trade-off:** chunks too big = blurry embeddings + wasted tokens; too small = facts severed from their context. Tune it against the eval set (**[[Retrieval-Metrics]]**), like every other retrieval knob.

---
**map:** [[Data-Pipeline]] · **→** [[Entity-Resolution]]
