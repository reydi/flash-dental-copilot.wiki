# Hashing & hash maps — the O(1) workhorse

The single most useful interview tool: **"have I seen this / how many / grouped by what"** in **O(1) average**. The deep version of the hash-set story in **[[Foundations]]**; off **[[Algorithms]]**.

## What a hash map actually does

1. **Hash** the key → a big number: `"card"` → `8837261`.
2. **Fold** to a bucket index: `8837261 % num_buckets` → e.g. `2`.
3. **Jump** to `buckets[2]` (array random access — one address computation) and read/write there. **O(1) average.**

The location comes from the key's *content*, so you never **loop** to find it. Why `buckets[2]` is one step and not a walk: an array is contiguous RAM, `address = base + i × size`, and the hardware decoder activates that cell directly (the RAM-level derivation is in **[[Foundations]]**).

## Collisions

Two keys can fold to the same bucket. Handled by a tiny list per bucket (chaining) — still ~O(1) when the table is sized so buckets stay short. Worst case is O(n) if *everything* collides (a pathological hash); real hashes make that vanishingly rare.

## The three patterns you'll actually use

**① Seen-before / dedup** — O(n) time, O(n) space:
```ruby
def has_duplicate?(items)
  seen = Set.new
  items.each { |item| return true unless seen.add?(item) }  # add? is nil if already present
  false
end
```

**② Count / frequency** — the counting hash:
```ruby
counts = Hash.new(0)
words.each { |word| counts[word] += 1 }   # counts["fail"] => 3
# or simply:  words.tally
```

**③ Complement lookup (two-sum)** — turn an O(n²) pair-search into O(n):
```ruby
def two_sum(numbers, target)
  seen = {}                                     # value => index
  numbers.each_with_index do |number, index|
    complement = target - number
    return [seen[complement], index] if seen.key?(complement)
    seen[number] = index
  end
  nil
end
```
The move: **the thing you'd nested-loop to find, you pre-store in a hash and look up in O(1).**

## When NOT to reach for it

Hashing destroys **order** and spends **memory**. If the input is already **sorted**, two pointers (**[[Two-Pointers-and-Sliding-Window]]**) often solve the same problem in O(1) space.

## Practice — spot the pattern

Roughly easy → hard:

- **Two Sum** — return the indices of the two numbers that add to a target.
- **Group Anagrams** — bucket words that are letter-rearrangements of each other.
- **First Unique Character** — index of the first non-repeating char in a string.
- **Subarray Sum Equals K** — count contiguous subarrays summing to `k` (prefix sum + hash).
- **Longest Consecutive Sequence** — longest run of consecutive integers in an unsorted array, in O(n).

---
**map:** [[Algorithms]] · **→** [[Two-Pointers-and-Sliding-Window]]
