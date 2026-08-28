# Algorithms — the coding-interview playbook

The map for the coding round (Airwallex Stage 1). Not a CS course — the **handful of patterns** that solve most interview problems, plus how to *run* the interview so the right pattern shows up. Terse one-liners live in **[[Glossary]]** ("Computer-science foundations"); the *derive-it-and-code-it* pages (Ruby) are below.

> ⭐ **In a hurry? → [[Cheatsheet]]** — every pattern's Big-O and tell on one page.
>
> 📓 Each pattern has a worked page — Ruby + complexity + when to reach for it.
> **Medium — the bare minimum for the round:**
> [[Complexity]] → [[Hashing-and-Hash-Maps]] → [[Two-Pointers-and-Sliding-Window]] → [[Linked-Lists]] → [[Sorting-and-Binary-Search]] → [[Top-K-and-Heaps]] → [[Stacks-and-Queues]] → [[Intervals]] → [[Trees]] → [[Graphs]] → [[Recursion-and-Backtracking]] → [[Dynamic-Programming]]
> **Advanced — situational, after the medium set is solid:**
> [[Union-Find]] · [[Tries]] · [[Dijkstra-and-Weighted-Shortest-Paths]] · [[Bit-Manipulation]] · [[Range-Queries]]

## How to run a coding interview

The pattern matters less than the process. Five beats:

1. **Restate + clarify — briefly.** Confirm input types, size, edge cases (empty, duplicates, negatives). *One or two questions, then go.*
2. **Brute force out loud first.** State the obvious O(n²) solution and name its cost — shows you can always ship *something*.
3. **Optimize to the target.** "The repeated work is the lookup → a hash map makes it O(1) → O(n)." Narrate the *why*, not just the what.
4. **Code it cleanly.** Verbose names; handle the edges you named in step 1.
5. **Test with a concrete example**, then state the final **time + space** complexity unprompted.

> ⚠️ **Your specific tell:** the product/architect reflex turns clarifying questions into *scope expansion* ("should we also handle the slowest query?"). In a coding round that reads as *can't-scope*, not *thorough*. Clarify the **constraints**, not new **features** — solve the problem asked, and mention extensions only after it works.

## The pattern picker — Medium (the bare minimum)

| See this in the problem | Reach for | Page |
|---|---|---|
| "count / seen before / duplicate / group by" | **hash map** | [[Hashing-and-Hash-Maps]] |
| "sorted array / pair / palindrome / in place" | **two pointers** | [[Two-Pointers-and-Sliding-Window]] |
| "longest / smallest window / substring" | **sliding window** | [[Two-Pointers-and-Sliding-Window]] |
| "reverse / nth from end / cycle / merge lists" | **dummy head + fast/slow** | [[Linked-Lists]] |
| "find in sorted / first that satisfies" | **binary search** | [[Sorting-and-Binary-Search]] |
| "top-k / k most frequent / k closest" | **heap or partial sort** | [[Top-K-and-Heaps]] |
| "valid parens / next greater / undo" | **stack** (monotonic) | [[Stacks-and-Queues]] |
| "level order / fewest steps (unweighted)" | **queue / BFS** | [[Stacks-and-Queues]] |
| "overlap / merge ranges / meeting rooms" | **sort intervals + sweep** | [[Intervals]] |
| "tree / BST / traversal / depth / path" | **DFS recursion or BFS** | [[Trees]] |
| "graph / grid / islands / dependencies / reach" | **BFS or DFS + visited** | [[Graphs]] |
| "all subsets / permutations / combinations" | **backtracking** | [[Recursion-and-Backtracking]] |
| "count ways / min-max, overlapping subproblems" | **dynamic programming** | [[Dynamic-Programming]] |

## The pattern picker — Advanced (situational)

Learn these *after* the medium set is solid — they turn up in harder rounds or systemsy fintech questions, not every interview.

| See this in the problem | Reach for | Page |
|---|---|---|
| "connected / components / merge sets / redundant edge" | **union-find** | [[Union-Find]] |
| "prefix / starts-with / autocomplete / dictionary" | **trie** | [[Tries]] |
| "shortest / cheapest with **weights**" | **Dijkstra** (BFS + heap) | [[Dijkstra-and-Weighted-Shortest-Paths]] |
| "appears once / no extra space / masks / n≤20 subsets" | **bit tricks / bitmask** | [[Bit-Manipulation]] |
| "range sum/min, many queries (± updates)" | **prefix sum / Fenwick / segtree** | [[Range-Queries]] |

## Complexity cheat-sheet

| Big-O | Name | Example |
|---|---|---|
| O(1) | constant | hash lookup |
| O(log n) | logarithmic | binary search, HNSW walk |
| O(n) | linear | one scan |
| O(n log n) | linearithmic | a good sort |
| O(n²) | quadratic | nested loop |
| O(V + E) | graph traversal | BFS / DFS |
| O(2ⁿ) · O(n!) | exponential | subsets / permutations |
| O(α(n)) ≈ 1 | inverse-Ackermann | union-find op |
| O((V+E) log V) | weighted shortest path | Dijkstra |

See **[[Complexity]]** for *why* each, the **[[Cheatsheet]]** for the full time+space table, and **[[Latency-and-Scale]]** for the same O(log n) living inside the copilot's retrieval.

---
**map for:** the coding round · **start:** [[Complexity]]
