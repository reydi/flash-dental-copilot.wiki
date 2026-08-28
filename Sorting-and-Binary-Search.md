# Sorting & binary search — order buys speed

Sorting costs **O(n log n)** once, and repays it: a sorted array unlocks **binary search** (O(log n)) and makes the two-pointer tricks possible. The skill is knowing *when to pay* for the sort. Off **[[Algorithms]]**.

## Binary search — the log in action

On a **sorted** array, halve the search space each step (the halving from **[[Complexity]]**):
```ruby
def binary_search(sorted, target)
  low, high = 0, sorted.length - 1
  while low <= high
    mid = low + (high - low) / 2                 # midpoint (this form avoids overflow in other langs)
    case sorted[mid] <=> target
    when 0  then return mid
    when -1 then low = mid + 1                    # sorted[mid] < target → search the upper half
    else         high = mid - 1                   # sorted[mid] > target → search the lower half
    end
  end
  nil
end
```
~20 steps for a million elements. The subtle cousin — **"first element that satisfies P"** — is the same loop shrinking toward a boundary; a surprising number of "search" problems are this in disguise.

## Why a good sort is O(n log n)

Merge sort: `log n` levels of halving × O(n) work merging each level (**[[Complexity]]**). You can't general-purpose *comparison*-sort faster than n log n. Quicksort is the same on average, O(n²) in the worst case (bad pivots).

## When to pay for the sort

- **Pays off:** many searches afterward (sort once, then O(log n) each), pair/triplet problems (sort → two pointers), "k largest" for small-ish n.
- **Doesn't:** you need **one** pass and order doesn't help → a hash map at O(n) beats sorting's O(n log n). *Counting frequencies needs no sort — only **ranking** them does (see [[Top-K-and-Heaps]]).*

## The tell

"**Sorted input**," "**find / first-that**," "**median / kth**," "**would sorting simplify this?**" → binary search, or sort-then-scan.

## Practice — spot the pattern

Roughly easy → hard:

- **Binary Search** — find a target in a sorted array.
- **First and Last Position** — the start/end index of a target (boundary search).
- **Search in Rotated Sorted Array** — sorted, then rotated at an unknown pivot.
- **Kth Largest Element** — via sort (or a heap — see [[Top-K-and-Heaps]]).
- **Koko Eating Bananas** — min eating speed to finish in H hours. *(binary-search the **answer**)*

---
**map:** [[Algorithms]] · **→** [[Top-K-and-Heaps]]
