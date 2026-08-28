# Range queries — prefix sums, Fenwick & segment trees

A family for **"answer many questions about ranges of an array"** — sum of `[i..j]`, min of a window — faster than recomputing each time. Pick the lightest tool the updates allow. Advanced tier of **[[Algorithms]]**.

## Prefix sums — static arrays (the 90% case)

If the array **doesn't change**, precompute a running total once; every range-sum is then **O(1)**:
```ruby
def prefix_sums(numbers)
  sums = [0]
  numbers.each { |n| sums << sums.last + n }   # sums[i] = total of the first i numbers
  sums
end
# range_sum(i, j) inclusive = sums[j + 1] - sums[i]
```
Build O(n), query O(1). The same idea in 2-D answers submatrix sums; a **difference array** is its inverse (many range *updates*, one final read).

## When the array changes: Fenwick & segment trees

If values get **updated between queries**, a static prefix sum goes stale. Two structures give **O(log n)** for *both* update and query:

| Structure | Update | Query | Notes |
|---|---|---|---|
| Prefix sum | O(n) | O(1) | **no updates** |
| **Fenwick (BIT)** | O(log n) | O(log n) | compact; sums / invertible ops |
| **Segment tree** | O(log n) | O(log n) | any associative op (min/max/gcd); range-update with lazy |

Both earn their `log n` the same way as everyone else — a **balanced binary structure over the array**, so a range touches only ~log n nodes (the halving from **[[Complexity]]**).

## Picking one

- Range sums, **no updates** → **prefix sum**. Don't over-engineer.
- Range sums **with point updates** → **Fenwick** (simplest that works).
- Range **min/max/gcd**, or **range** updates → **segment tree** (+ lazy propagation).

## The tell

"**Sum / min / max of a range**," asked **many times**, especially **with updates in between** → prefix sum (static) or Fenwick / segment tree (dynamic).

## Practice — spot the pattern

Roughly easy → hard:

- **Range Sum Query — Immutable** — many range sums, no updates. *(prefix sum)*
- **Product of Array Except Self** — product of all others, no division. *(prefix/suffix)*
- **Subarray Sum Equals K** — prefix sum meets a hash (see [[Hashing-and-Hash-Maps]]).
- **Range Sum Query — Mutable** — sums with point updates. *(Fenwick / segment tree)*
- **Range Minimum Query** — repeated min-of-range. *(segment tree)*

---
**map:** [[Algorithms]]
