# Complexity — Big-O & logarithms

The measuring stick for every other page. **Big-O = how work grows as the input grows**, ignoring constants and lower-order terms — so you compare *algorithms*, not machines. Off **[[Algorithms]]**.

## Reading Big-O

Keep only the **dominant** term as `n → ∞`:
- `3n + 50` → **O(n)** (drop the constant 3 and the 50).
- `n² + n` → **O(n²)** (n² dwarfs n).
- `n + d log d` → **O(n + d log d)** — neither dominates in general (`d ≤ n`), so you keep both; when `d ≈ n` it collapses to O(n log n). *(This is the exact top-k complexity — see [[Top-K-and-Heaps]].)*

| n | O(1) | O(log n) | O(n) | O(n log n) | O(n²) |
|---|---|---|---|---|---|
| 8 | 1 | 3 | 8 | 24 | 64 |
| 1,024 | 1 | 10 | 1,024 | 10,240 | ~1,000,000 |
| 1,000,000 | 1 | 20 | 1,000,000 | 20,000,000 | 1,000,000,000,000 |

The gap between O(n log n) and O(n²) at a million items is **50,000×** — that's *why* "sort then scan" beats "compare every pair."

## The logarithm, intuitively

`log₂(n)` = **how many times you halve n to reach 1** (equivalently, how many *doublings* to reach n).
```
1,000,000 → 500k → 250k → … → 1     ≈ 20 halvings     so log₂(1,000,000) ≈ 20
```
- Doubling n adds **one** step to a log-n algorithm — that's why the column above barely moves.
- It appears wherever you **repeatedly split in half**: binary search (**[[Sorting-and-Binary-Search]]**), the levels of a merge sort, the graph walk in HNSW (**[[Latency-and-Scale]]**), the diminishing-returns weighting in TF-IDF (**[[Foundations]]**).

## Why sorting is O(n log n)

Divide-and-conquer: split the list in half `log n` times (the **levels**), and at each level you touch all `n` items to merge → `n × log n`. The `log n` is the *number of levels*; the `n` is the *work per level*. **This is where the `log` comes from — not from any deduplication.**

## Time *and* space — always both

Every solution has a time cost **and** a space cost. A hash map turns an O(n²)-time / O(1)-space brute force into O(n)-time / **O(n)-space** — you *bought* speed with memory. State both, and name the trade you made.

## Practice — state the Big-O

For each, give **time + space** and justify in one sentence:

- One loop over `n` doing O(1) work each. *(→ O(n))*
- A loop that **halves** `n` until it reaches 1. *(→ O(log n))*
- Two nested loops, the inner running to the outer's index (1+2+…+n). *(→ O(n²))*
- Count word frequencies, **then** sort the `d` distinct words by count. *(→ O(n + d log d))*
- Recursion that calls itself **twice** on `n-1` with no cache. *(→ O(2ⁿ))*
- Build a hash set from `n` items, then do `n` lookups. *(→ O(n) time, O(n) space)*

---
**map:** [[Algorithms]] · **→** [[Hashing-and-Hash-Maps]]
