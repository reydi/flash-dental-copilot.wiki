# Top-k & heaps — the problem we drilled

The canonical Airwallex-style warm-up: **"the k most frequent items."** It stitches together three earlier pages — a **hash** to count (**[[Hashing-and-Hash-Maps]]**), a **sort or heap** to rank (**[[Sorting-and-Binary-Search]]**) — and it's the same shape as the copilot ranking documents by score (**[[Retrieval-Metrics]]**). Off **[[Algorithms]]**.

## The full-sort solution

```ruby
def top_k_frequent(words, k)
  counts = words.tally                            # ① hash count:  O(n)
  counts.max_by(k) { |_word, count| count }       # ② rank + take: O(d log d)
        .map(&:first)
end
```
Complexity, said precisely:
- Count every word into a hash → **O(n)** (`n` = total words).
- Rank the **`d` distinct** words by count → **O(d log d)**.
- Total **O(n + d log d)**. *(Not O(n) — the ranking isn't free; and since `d ≤ n`, the worst case is O(n log n).)*

This is exactly the corrected complexity from the mock: the `log` factor scales with the **distinct** count `d`, and the `d log d` comes from the **sort**, not from any deduping.

## Why a heap can beat the full sort

If you only need the **top k** (not a full ordering), a **size-k min-heap** avoids sorting all `d`:
- Push items in; whenever the heap exceeds size k, pop the **smallest**.
- Each push/pop is O(log k) → **O(d log k)**, which beats O(d log d) when **k ≪ d**.

```
full sort: rank ALL d items, then take k   → O(d log d)
min-heap:  keep only the k best seen so far → O(d log k)     (k ≪ d ⇒ faster)
```
A **min**-heap for the *top* k sounds backwards — but the *smallest* of your current top-k sits at the root, so a new item only has to beat **that** one value to earn its place (and evict it).

## A heap, in one breath

A binary heap is an array where every parent ≤ its children (min-heap). `push` / `pop` bubble an element up/down through **log n** levels → O(log n) each. It hands you the **current extreme in O(1)** without keeping everything sorted — the right tool for "the k best / closest / largest streaming past." *(Ruby has no built-in heap; in an interview, name it and either hand-roll one or justify the O(d log d) sort.)*

## The tell

"**k most / least**," "**k closest**," "**top k**," "**k largest in a stream**" → count-then-heap (or count-then-partial-sort). State **O(n + d log d)** first, then offer the **O(d log k)** heap refinement — naming both is the senior signal.

## Practice — spot the pattern

Roughly easy → hard:

- **Kth Largest Element** — in an unsorted array.
- **Top K Frequent Elements** — the drilled one.
- **K Closest Points to Origin** — the k nearest points.
- **Merge k Sorted Lists** — one sorted output (a heap of the k heads).
- **Find Median from a Data Stream** — median as numbers arrive. *(two heaps — hard)*

---
**map:** [[Algorithms]] · **→** [[Stacks-and-Queues]]
