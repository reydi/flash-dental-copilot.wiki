# Dynamic programming — don't solve the same subproblem twice

The category most candidates fear. DP applies when a problem has **overlapping subproblems** (the same smaller question recurs) and **optimal substructure** (the best answer is built from best sub-answers). The move: **solve each subproblem once and cache it.** Off **[[Algorithms]]**.

## From slow recursion to DP, in three steps

Fibonacci — naïve recursion recomputes the same values exponentially (**O(2ⁿ)**):
```ruby
def fib(n) = n < 2 ? n : fib(n - 1) + fib(n - 2)   # recomputes fib(3), fib(2)… over and over
```

**① Memoize** (top-down) — cache each answer the first time → **O(n)**:
```ruby
def fib(n, memo = {})
  return n if n < 2
  memo[n] ||= fib(n - 1, memo) + fib(n - 2, memo)
end
```

**② Tabulate** (bottom-up) — fill a table from the base cases up; same O(n), no recursion:
```ruby
def fib(n)
  table = [0, 1]
  (2..n).each { |i| table[i] = table[i - 1] + table[i - 2] }
  table[n]
end
```

**③ Optimize space** — keep only what you reuse (here, the last two values) → O(1) space.

## How to set one up

1. **Signal:** "**count the ways**," "**min / max / longest / fewest**," "**can you reach**" — *and* choices whose subproblems overlap.
2. **State:** what defines a subproblem? (an index, remaining capacity, `i` & `j` into two strings…)
3. **Recurrence:** how does one state build from smaller ones? (coin change: `ways[amount] += ways[amount - coin]`.)
4. **Base case + fill order:** seed the smallest, fill toward the answer.

| Classic | State | Recurrence idea |
|---|---|---|
| Coin change | amount left | best / sum over each coin choice |
| Longest common subseq. | (i, j) in two strings | match → 1 + diagonal, else max(skip either) |
| 0/1 knapsack | (item, capacity) | take vs. skip the item |
| Edit distance | (i, j) | min(insert, delete, replace) |

## Backtracking vs. DP

**[[Recursion-and-Backtracking]]** *enumerates* every solution; DP *counts or optimizes* over them by caching. If you wrote a recursion and notice it re-solving the same arguments → **add a memo**, and it's now DP.

## The tell

"**Number of ways**," "**min / max cost**," "**longest / shortest**," "**can you make X**," over choices with **overlapping subproblems** → DP. Start from the plain recursion, then cache.

## Practice — spot the pattern

Roughly easy → hard:

- **Climbing Stairs** — ways to reach step n taking 1 or 2 at a time. *(it's Fibonacci)*
- **House Robber** — max sum with no two adjacent picks.
- **Coin Change** — fewest coins to make an amount.
- **Longest Increasing Subsequence** — length of the longest increasing run (not contiguous).
- **Edit Distance** — min inserts/deletes/replaces to turn one string into another. *(2-D DP — hard)*

---
**map:** [[Algorithms]] · **advanced →** [[Union-Find]]
