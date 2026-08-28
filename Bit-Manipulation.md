# Bit manipulation — think in binary

Sometimes the O(1)-space, O(1)-time trick is to treat an integer as a **row of bits**. Rarely the *point* of a problem, but the elegant key to a handful of classics. Advanced tier of **[[Algorithms]]**.

## The operators

| Op | Does | Handy for |
|---|---|---|
| `&` | AND | test / clear bits (mask) |
| `\|` | OR | set bits |
| `^` | XOR | flip; **cancel pairs** |
| `~` | NOT | invert |
| `<<` `>>` | shift | ×2 / ÷2, build masks |

Two identities do most of the work:
- `x & (x - 1)` clears the **lowest set bit** (loop until 0 to count set bits).
- `a ^ a == 0` and `a ^ 0 == a` → **XOR cancels duplicates**.

## Pattern ① — XOR to find the unique

Every number appears twice except one. XOR them all; the pairs cancel, the loner survives — **O(n) time, O(1) space** (beats a hash set):
```ruby
def single_number(numbers) = numbers.reduce(0, :^)
```

## Pattern ② — a bitmask as a tiny set

For `n ≤ ~20`, a subset is an **integer** where bit `i` means "item i is in." Enumerate all `2ⁿ` subsets by counting `0 … (1 << n) - 1` — the iterative twin of subset **[[Recursion-and-Backtracking|backtracking]]**, and the standard encoding for **bitmask DP** (**[[Dynamic-Programming]]**).
```ruby
def subsets(items)
  (0...(1 << items.length)).map do |mask|
    items.each_index.select { |i| mask[i] == 1 }.map { |i| items[i] }   # mask[i] = Ruby's i-th bit
  end
end
```

## The tell

"**Appears once / twice**," "**without extra space**," "**toggle / flags / mask**," "**count bits**," "**n ≤ 20 subsets**" → bit tricks. Don't force it — reach here only when the bit view is genuinely simpler.

## Practice — spot the pattern

Roughly easy → hard:

- **Single Number** — the one value that appears once (all others twice). *(XOR)*
- **Number of 1 Bits** — count set bits (Hamming weight).
- **Counting Bits** — set-bit count for every number 0…n.
- **Missing Number** — the one integer missing from 0…n.
- **Subsets (bitmask)** — enumerate all subsets by counting 0…(2ⁿ−1).

---
**map:** [[Algorithms]] · **→** [[Range-Queries]]
