# Cheatsheet — every pattern, its Big-O & when to use it

The one-page reference for the whole **[[Algorithms]]** module. Skim it before the interview; use the **tells** to route a fresh problem to the right pattern, and quote the **time/space** unprompted.

## Big-O growth — how bad it gets

| n | O(1) | O(log n) | O(n) | O(n log n) | O(n²) | O(2ⁿ) |
|---|---|---|---|---|---|---|
| 10 | 1 | 3 | 10 | 33 | 100 | 1,024 |
| 100 | 1 | 7 | 100 | 664 | 10,000 | 10³⁰ |
| 1,000 | 1 | 10 | 1,000 | 9,966 | 1,000,000 | 💀 |
| 1,000,000 | 1 | 20 | 10⁶ | 2×10⁷ | 10¹² | 💀 |
| feel | instant | scales forever | fine | fine | dies ~10⁴ | dies ~n=25 |

**Rule of thumb for interview limits:** n ≤ 10 → O(n!)/backtracking ok · n ≤ 20 → O(2ⁿ) bitmask · n ≤ 5,000 → O(n²) ok · n ≤ 10⁶ → need O(n) or O(n log n) · n huge → O(log n) or O(1).

## Pattern picker — Medium (the bare minimum for the round)

| Signal in the problem | Pattern | Time | Space | Page |
|---|---|---|---|---|
| count / seen-before / duplicate / group-by | **hash map** | O(n) | O(n) | [[Hashing-and-Hash-Maps]] |
| sorted array / pair / palindrome / in-place | **two pointers** | O(n) | O(1) | [[Two-Pointers-and-Sliding-Window]] |
| longest / smallest window / substring | **sliding window** | O(n) | O(k) | [[Two-Pointers-and-Sliding-Window]] |
| reverse / nth-from-end / cycle / merge lists | **dummy head + fast/slow** | O(n) | O(1) | [[Linked-Lists]] |
| find in sorted / first-that-satisfies | **binary search** | O(log n) | O(1) | [[Sorting-and-Binary-Search]] |
| general ordering | **sort** | O(n log n) | O(n) | [[Sorting-and-Binary-Search]] |
| top-k / k most frequent / k closest | **heap / partial sort** | O(n log k) | O(k) | [[Top-K-and-Heaps]] |
| valid parens / next-greater / undo | **stack (monotonic)** | O(n) | O(n) | [[Stacks-and-Queues]] |
| level-order / fewest steps (unweighted) | **queue / BFS** | O(n) | O(n) | [[Stacks-and-Queues]] |
| overlap / merge ranges / meeting rooms | **sort intervals + sweep** | O(n log n) | O(n) | [[Intervals]] |
| tree / BST / traversal / depth / path | **DFS recursion / BFS** | O(n) | O(h) | [[Trees]] |
| graph / grid / islands / dependencies / reach | **BFS or DFS + visited** | O(V+E) | O(V) | [[Graphs]] |
| all subsets / permutations / combinations | **backtracking** | O(2ⁿ)·O(n!) | O(n) | [[Recursion-and-Backtracking]] |
| count-ways / min-max, overlapping subproblems | **dynamic programming** | O(states) | O(states) | [[Dynamic-Programming]] |

## Pattern picker — Advanced (situational)

| Signal in the problem | Pattern | Time | Space | Page |
|---|---|---|---|---|
| connected / components / merge sets / redundant edge | **union-find** | O(α(n))≈1 | O(n) | [[Union-Find]] |
| prefix / starts-with / autocomplete / dictionary | **trie** | O(L) | O(Σ·nodes) | [[Tries]] |
| shortest / cheapest with **weights** | **Dijkstra (BFS+heap)** | O((V+E) log V) | O(V) | [[Dijkstra-and-Weighted-Shortest-Paths]] |
| appears-once / no-extra-space / masks / n≤20 subsets | **bit tricks / bitmask** | O(n)·O(2ⁿ) | O(1) | [[Bit-Manipulation]] |
| range sum/min, many queries (± updates) | **prefix sum / Fenwick / segtree** | O(1)–O(log n) | O(n) | [[Range-Queries]] |

## Data-structure operations (average)

| Structure | Access | Search | Insert | Delete | Notes |
|---|---|---|---|---|---|
| Array (dynamic) | O(1) | O(n) | O(1)* end / O(n) mid | O(n) | *amortized push |
| Hash map / set | — | O(1) | O(1) | O(1) | O(n) worst (bad hash) |
| Stack / Queue | — | — | O(1) | O(1) | LIFO / FIFO |
| Linked list | O(n) | O(n) | O(1) given node | O(1) given node | no random access |
| Balanced BST | O(log n) | O(log n) | O(log n) | O(log n) | ordered; in-order = sorted |
| Binary heap | O(1) peek | — | O(log n) | O(log n) | build O(n) |
| Trie | — | O(L) | O(L) | O(L) | L = word length |
| Union-Find | — | O(α)≈1 | O(α)≈1 | — | connectivity only |

## Sorting at a glance

| Algorithm | Best | Avg | Worst | Space | Stable |
|---|---|---|---|---|---|
| Merge sort | n log n | n log n | n log n | O(n) | ✅ |
| Quicksort | n log n | n log n | **n²** | O(log n) | ❌ |
| Heapsort | n log n | n log n | n log n | O(1) | ❌ |
| Insertion | **n** | n² | n² | O(1) | ✅ (tiny/nearly-sorted) |
| Counting / radix | n+k | n+k | n+k | O(n+k) | ✅ (bounded integers) |

*(Ruby's `Array#sort` is O(n log n) and **not** stable; use `sort_by` with a tiebreaker if you need stability.)*

## "Which pattern?" — decision flow

```mermaid
flowchart TD
  A[New problem] --> B{Data shape?}
  B -->|array / string| C{What's asked?}
  B -->|linked list| LL[Dummy head / fast-slow]
  B -->|tree| TR[DFS recursion / BFS]
  B -->|graph or grid| GR{Weighted edges?}
  B -->|intervals / ranges| IV[Sort by start + sweep]
  GR -->|no| BFS[BFS / DFS + visited]
  GR -->|yes| DJ[Dijkstra]
  C -->|count / seen / group| HM[Hash map]
  C -->|sorted, pair, in-place| TP[Two pointers]
  C -->|longest/smallest window| SW[Sliding window]
  C -->|find in sorted| BS[Binary search]
  C -->|top-k| HP[Heap]
  C -->|all combos / permutations| BT[Backtracking]
  C -->|count-ways / min-max, overlap| DP[Dynamic programming]
  C -->|next-greater / valid parens| ST[Monotonic stack]
```

## How to run the round (5 beats)

1. **Restate + clarify** — types, size, edge cases. *One or two questions, then go.*
2. **Brute force out loud** — name its O(·) first.
3. **Optimize** — narrate the *why* ("repeated lookup → hash → O(n)").
4. **Code cleanly** — verbose names, handle the edges you named.
5. **Test an example**, then state **time + space** unprompted.

> ⚠️ Clarify **constraints**, not new **features** — the product/architect reflex that expands scope reads as *can't-scope* in a coding round.

## Practice — one signature problem per pattern

A recognition drill: read the pattern, name a problem; or read a problem, name the pattern. Each links to its worked page.

| Pattern | Problems that scream it |
|---|---|
| [[Hashing-and-Hash-Maps]] | Two Sum · Group Anagrams · Subarray Sum = K |
| [[Two-Pointers-and-Sliding-Window]] | Valid Palindrome · Longest Substring w/o Repeats · Min Window Substring |
| [[Linked-Lists]] | Reverse List · Detect Cycle · Merge Two Sorted |
| [[Sorting-and-Binary-Search]] | Search Rotated Array · First & Last Position · Koko Eating Bananas |
| [[Top-K-and-Heaps]] | K Most Frequent · Kth Largest · Merge k Lists · Median from Stream |
| [[Stacks-and-Queues]] | Valid Parentheses · Daily Temperatures · Min Stack · Sliding Window Max |
| [[Intervals]] | Merge Intervals · Insert Interval · Meeting Rooms II |
| [[Trees]] | Max Depth · Validate BST · Level Order · Lowest Common Ancestor |
| [[Graphs]] | Number of Islands · Course Schedule · Rotting Oranges · Word Ladder |
| [[Recursion-and-Backtracking]] | Subsets · Permutations · Combination Sum · N-Queens |
| [[Dynamic-Programming]] | Climbing Stairs · Coin Change · LIS · House Robber · Edit Distance |
| [[Union-Find]] | Number of Provinces · Redundant Connection · Accounts Merge |
| [[Tries]] | Implement Trie · Add & Search Word · Word Search II |
| [[Dijkstra-and-Weighted-Shortest-Paths]] | Network Delay Time · Cheapest Flights w/ K Stops · Path with Min Effort |
| [[Bit-Manipulation]] | Single Number · Counting Bits · Missing Number |
| [[Range-Queries]] | Range Sum (Immutable) · Range Sum (Mutable) · Product Except Self |

---
**map:** [[Algorithms]] · **full playbook:** the sidebar's *Algorithms* section
