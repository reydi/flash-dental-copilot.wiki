# Recursion & backtracking — build, recurse, undo

**Recursion** = a function that solves a problem by calling itself on a smaller piece (a base case stops it). **Backtracking** = recursion that **explores choices**: make a choice, recurse, **undo it**, try the next — the tool for "**all** combinations / permutations / subsets." Off **[[Algorithms]]**.

## Recursion in one frame

Every recursion is a **base case** (when to stop) + a **recursive case** (shrink toward the base):
```ruby
def factorial(n) = n <= 1 ? 1 : n * factorial(n - 1)
```
The call stack *is* the bookkeeping — which is why **[[Trees]]** and **[[Graphs]]** DFS are naturally recursive.

## The backtracking template

Choose → explore → **un-choose**. All subsets of `[1, 2, 3]`:
```ruby
def subsets(numbers)
  results = []
  walk = lambda do |start, current|
    results << current.dup                    # every node on the way is a valid subset
    (start...numbers.length).each do |index|
      current.push(numbers[index])            # choose
      walk.call(index + 1, current)           # explore with the choice made
      current.pop                             # UN-choose — the backtrack step
    end
  end
  walk.call(0, [])
  results
end
```
The `push … recurse … pop` is the signature. **Permutations, combination sum, N-queens, word search, generate-parentheses** are all this skeleton with a different choice set + a prune.

## Pruning — where the speed is

Backtracking is exponential (**O(2ⁿ)** subsets, **O(n!)** permutations) — unavoidable when you must *enumerate* them. The skill is **pruning**: abandon a branch the instant it can't succeed (combination-sum stops the moment the running total exceeds the target). A good prune turns "times out" into "passes."

## The tell

"**All / every** subset / permutation / combination," "**generate**," "**find all paths**," "**does a valid arrangement exist**" → backtracking (choose / recurse / undo). If it asks for a **count** or an **optimum** instead of *all* of them, that's usually **[[Dynamic-Programming]]**, not enumeration.

## Practice — spot the pattern

Roughly easy → hard:

- **Subsets** — all subsets of a set of distinct numbers.
- **Permutations** — all orderings of distinct numbers.
- **Combination Sum** — all combinations summing to a target (reuse allowed).
- **Generate Parentheses** — all valid combinations of n pairs.
- **Word Search** — does a word exist along a path in a grid? *(backtrack on the grid)* · **N-Queens** *(hard)*

---
**map:** [[Algorithms]] · **→** [[Dynamic-Programming]]
