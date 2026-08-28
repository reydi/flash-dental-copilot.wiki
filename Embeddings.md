# Embeddings — "meaning as a vector"

Rung 2 of the [[Retrieval]] ladder. Fixes [[BM25]]'s blind spot: lexical search matches **words**, so `"cancel my plan"` vs `"stop a subscription"` share zero words → BM25 ≈ 0.

## The intuition

An embedding maps text to a **point in space** (a vector) so that **similar meaning → nearby points**. `car`≈`automobile`, `card`≠`banana`. Then **"similar" = "nearby" = cosine** — the exact machinery from [[Foundations]]. Only the vector changes; the ranking code doesn't.

## How a model learns meaning

> *"You shall know a word by the company it keeps."* (the distributional hypothesis)

Words in **similar contexts** get **similar vectors**. `cat` and `dog` both appear near *pet, feed, vet* → train a model to predict a word from its neighbors (**word2vec**) and it's *forced* to give them similar vectors. **Meaning emerges as geometry**, purely from "what appears next to what," over billions of sentences.

**Proof the vectors really encode meaning — vector arithmetic:**
```
king − man + woman ≈ queen
```
The model learned *directions* that encode concepts (a "gender" axis, a "royalty" axis). Modern sentence embeddings (Vertex `text-embedding`, BERT-style — see [[GCP-AI-Stack]]) do this for whole sentences, often via contrastive training (pull paraphrase-pairs together, push unrelated apart).

## Sparse vs dense — the production seam

```
sparse (TF-IDF):  [0, 0, 0.31, 0, 0.72, …]      thousands of dims, mostly 0, matches exact words
dense (embedding):[0.12, -0.44, 0.88, 0.05, …]  ~768 dims, all meaningful, matches meaning
```
Both feed the **same `cosine_similarity`.** Swapping `embed_text_as_tfidf_vector` → a Vertex embedding call = lexical → semantic, ranking code unchanged. That one function is the seam flagged in `retrieval.py`.

**Strength:** paraphrase, synonyms, intent. **Weakness:** smears exact IDs (`FD-1042` ≈ `FD-1043`), needs a model + a vector store (scaled by [[Retrieval]] §5, HNSW). Combine with BM25 → [[Hybrid-Search-and-RRF]].

**Soundbite:** *"Lexical matches spelling; embeddings map text to points where distance is meaning, so paraphrases with no shared words still land near each other — scored with the same cosine, just over dense vectors."*

---
**←** [[BM25]] · **map:** [[Retrieval]] · **→** [[Hybrid-Search-and-RRF]]
