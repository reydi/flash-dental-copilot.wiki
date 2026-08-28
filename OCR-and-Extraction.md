# OCR & extraction — one pass, two outputs

The first ingest stage on **[[Data-Pipeline]]**: turn a scanned page into *both* searchable text *and* typed fields — the wedge that lets a messy operation get BI-grade answers without first cleaning its data.

*(In this demo the corpus is seeded from structured JSON; in production this stage runs Document AI over real scans. The shape below is what that stage does.)*

## Plain OCR vs Document AI

| | Plain OCR (Tesseract / Vision API) | Document AI |
|---|---|---|
| Returns | a **raw text blob** | **structured fields** + layout + tables |
| Knows it's an invoice? | no | yes — invoice no., date, line items |
| Handwriting / forms | weak | strong |
| Cost / page | low | higher |
| Reach for it when | you just need text you'll parse yourself | you need structure out of forms |

Rule of thumb: **OCR for text, Document AI for structure.** A multimodal **Vision-LLM** is the flexible fallback for odd, low-volume layouts (see **[[Model-Landscape]]**).

## One pass → two outputs (+ archive)

```
scan → Document AI ┬── unstructured text → chunk → embed → semantic index   (retrieval)
                   ├── typed fields              →        → SQL tables        (computed KPIs)
                   └── original file             →        → object storage    (provenance)
```

The **same** extraction feeds the fuzzy-text engine *and* the numbers engine — see **[[Architecture]]**. Text flows on to **[[Chunking]]**; typed fields go to the structured store, keyed for **[[Entity-Resolution]]**; the original is archived so every answer is traceable to its source.

## Never trust a low-confidence field

Document AI returns a **confidence** per field. Below a threshold, the field is **quarantined for a human**, never silently written — the same *"abstain rather than invent"* discipline as retrieval (**[[Threshold-Calibration]]**), applied at ingest. What's quarantined is a **work queue, not a guess** — and its size is a live quality metric (**[[Production-and-Scale]]** observability).

---
**map:** [[Data-Pipeline]] · **→** [[Chunking]]
