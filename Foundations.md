# Foundations — the primitives under retrieval

The four building blocks every rung of **[[Retrieval]]** stands on. Derived from first
principles so you can reproduce them on a blank file. Anchored to `retrieval.py`.

## Tokenization & bag-of-words

**Tokenize** = text → comparable word-units: lowercase → split on non-alphanumerics → drop **stop-words** → **stem** (`fail/fails/failing` → one token). **Bag-of-words** = represent a doc by *which words it contains* (and how often), ignoring order. In the repo, `tokenize_into_terms` also drops interrogatives (`who/why/how`) so question-words don't match documents.

## TF-IDF — and *why the log*

A word's weight in a doc = **TF × IDF**.
- **TF** — how often the word appears in *this* doc.
- **IDF** — how *rare* the word is across *all* docs = **discriminative power**. `the` is everywhere → useless; `hydraulic` is rare → distinguishing. `IDF = log(N / df)`.

**Why the `log`?** Without it, `N/df` explodes for rare words — with 1M docs, a word in 1 doc scores 1,000,000 vs 1,000 for a word in 1,000 docs (a 1000× gap), so one freak-rare token (a typo, a serial) **hijacks the whole score**:

| word in `df` docs | raw `N/df` | `log(N/df)` |
|---|---|---|
| 1 | 1,000,000 | 13.8 |
| 10 | 100,000 | 11.5 |
| 1,000 | 1,000 | 6.9 |
| 500,000 | 2 | 0.69 |

Now the rarest is ~2× the moderately-rare, not 1000×. **Deep idea: the log encodes *diminishing returns on rarity*** — each 10× rarer adds a fixed step (~2.3), not 10×. *(This idea returns in [[BM25]], applied to term frequency.)* The log changes each weight's **value**, not *how many* words you score.

## Cosine similarity

Text → a **vector**. **Cosine** = the angle between two vectors:
```
cos(A,B) = (A · B) / (|A| · |B|)     dot product ÷ the two magnitudes
```
`1` = same direction = same meaning; `0` = unrelated. Ignores length, only **direction**. In the repo, `cosine_similarity` is exactly `dot/(mag·mag)` — and the **same function serves both TF-IDF and neural-embedding vectors**; only the vector source changes (see [[Embeddings]] — the "production seam").

## Hash sets — why set ops are O(1) (all the way down to RAM)

Set intersection `&` / union `|` aren't nested loops. **A Set is a hash table:**
1. **Hash** the word → a number (`"card"` → `8837261`).
2. **Fold** to an index: `% num_buckets` → e.g. `2`.
3. **Jump** to `buckets[2]` and look only there → **O(1) average.**

Because the location comes from the word's *content* (its hash), **order is irrelevant** — sets are unordered. Intersection = **one pass** over A with O(1) lookups in B → **O(|A|+|B|)**, not O(|A|·|B|).

**Why `buckets[2]` doesn't loop — array random access:** an array is contiguous memory; element `i` lives at `base + i×size`. Reading `buckets[2]` = compute `1000 + 2×8 = 1016` (one multiply+add), then the RAM **decoder** (hardware) activates *exactly* that cell **in parallel** — it never walks 0,1,2. That's what "Random Access Memory" means. A **linked list** scatters nodes, so you *must* follow pointers → O(n). Arrays are O(1) because the address is *computed*, not *searched*.

```
RAM decoder: address → one cell, one step        (O(1), hardware)
Array:       element i = base + i×size, one jump  (O(1) random access)
Hash set:    hash word → index → array jump       (O(1) lookup, avg)
Jaccard:     A & B = one pass + O(1) lookups       (O(m), not O(m²))
```
*(Average O(1); two words can collide into one bucket → a tiny scan there. Rare with a good hash.)*

**Complexity soundbite:** *"`find_similar` is O(n·m) — scoring each of n docs is O(m) because set intersection is one pass with O(1) hash lookups, not a nested scan."*

---
**map:** [[Retrieval]] · **→** [[BM25]]
