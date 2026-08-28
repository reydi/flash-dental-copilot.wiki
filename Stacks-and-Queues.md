# Stacks & queues — LIFO, FIFO, and the monotonic trick

Two dead-simple structures that unlock a surprising number of problems. A **stack** is last-in-first-out (a pile of plates); a **queue** is first-in-first-out (a line at a till). Off **[[Algorithms]]**.

## The two, in Ruby

Ruby's `Array` is both:
```ruby
stack = []
stack.push(x); stack.pop; stack.last      # LIFO — add / remove / peek the top

queue = []
queue.push(x); queue.shift; queue.first   # FIFO — add at back, remove from front
```
*(`shift` is O(n) on a big Array; for a hot loop use a real deque. In an interview, `Array` is fine — just name it.)*

## Stack pattern ① — matching / nesting

Anything with **pairs that nest** (parentheses, tags, undo): push an opener, pop on its closer.
```ruby
def balanced?(text)
  pairs = { ")" => "(", "]" => "[", "}" => "{" }   # closer => its opener
  stack = []
  text.each_char do |char|
    if pairs.value?(char)                          # an opener
      stack.push(char)
    elsif pairs.key?(char)                         # a closer
      return false unless stack.pop == pairs[char]
    end
  end
  stack.empty?                                     # nothing left unclosed
end
```

## Stack pattern ② — the monotonic stack

Keep the stack **sorted** (here, decreasing) by popping anything that violates it — the trick for **"next greater / warmer / smaller element."** Each index is pushed and popped once → **O(n)**, not O(n²).
```ruby
def next_greater(numbers)
  result = Array.new(numbers.length, -1)
  stack = []                                       # holds indices; their values stay decreasing
  numbers.each_with_index do |value, index|
    while stack.any? && numbers[stack.last] < value
      result[stack.pop] = value                    # `value` is the next-greater for that index
    end
    stack.push(index)
  end
  result
end
```

## Queues — BFS and streams

A queue is the engine of **breadth-first search** (level-by-level) over **[[Trees]]** and **[[Graphs]]**, and of sliding-window-max (a **deque**). If a problem explores "nearest first" or "level by level," reach for a queue.

## The tell

"**Valid parentheses / nesting**," "**next greater / smaller**," "**undo / most-recent-first**" → stack. "**Level order**," "**fewest steps**," "**process in arrival order**" → queue.

## Practice — spot the pattern

Roughly easy → hard:

- **Valid Parentheses** — are the brackets balanced and correctly nested?
- **Min Stack** — push/pop/top and **getMin**, all O(1).
- **Evaluate Reverse Polish Notation** — compute a postfix expression.
- **Daily Temperatures** — days until a warmer day. *(monotonic stack)*
- **Sliding Window Maximum** — max of every window of size k. *(monotonic deque — hard)*

---
**map:** [[Algorithms]] · **→** [[Intervals]]
