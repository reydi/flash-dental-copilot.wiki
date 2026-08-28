# Two pointers & sliding window — one pass, O(1) space

When a hash map's *extra memory* is overkill, walk the input with **two indices** instead. The whole family is one pass — usually **O(n) time, O(1) space**. Off **[[Algorithms]]**.

## Two pointers — converge from both ends

On a **sorted** array, move inward from the ends:
```ruby
def pair_sum_sorted(numbers, target)            # numbers is sorted ascending
  low, high = 0, numbers.length - 1
  while low < high
    sum = numbers[low] + numbers[high]
    return [low, high] if sum == target
    sum < target ? low += 1 : high -= 1          # too small? raise the floor. too big? lower the ceiling.
  end
  nil
end
```
Each step provably discards one end → **O(n)**, no hash needed. The same shape solves **palindrome check** and **reverse in place**.

## Fast / slow pointers

Two pointers at **different speeds** — the trick for linked lists (**[[Linked-Lists]]**): the fast one moves 2× to find the **middle** (when fast hits the end, slow is halfway), or to detect a **cycle** (if fast ever meets slow, there's a loop).

## Sliding window — a growing/shrinking range

For **"longest / smallest contiguous …"**, grow the window with the right pointer and shrink it from the left when a constraint breaks:
```ruby
def longest_unique_substring(text)
  last_seen = {}                                 # char => last index
  start = 0
  best = 0
  text.chars.each_with_index do |char, index|
    start = last_seen[char] + 1 if last_seen[char] && last_seen[char] >= start
    last_seen[char] = index
    best = [best, index - start + 1].max
  end
  best
end
```
The window never moves backward → each character enters and leaves at most once → **O(n)**. *(Window problems often pair a hash with the two pointers — the hash tracks what's in the window.)*

## The tell

"**Sorted** array," "**pair / triplet**," "**in place**," "**contiguous** subarray/substring," "**longest / shortest** window" → two pointers or a window, not a nested loop.

## Practice — spot the pattern

Roughly easy → hard:

- **Valid Palindrome** — ignoring case and non-alphanumerics, is it a palindrome?
- **Two Sum II** — same, but the array is **sorted** (do it in O(1) space).
- **Container With Most Water** — most water between two vertical lines.
- **Longest Substring Without Repeating Characters** — length of the longest such window.
- **Minimum Window Substring** — smallest substring of S containing all chars of T. *(hard window)*

---
**map:** [[Algorithms]] · **→** [[Linked-Lists]]
