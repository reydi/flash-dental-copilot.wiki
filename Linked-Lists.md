# Linked lists — pointers, not indices

Arrays give O(1) random access but O(n) insert/delete in the middle; **linked lists** flip that — O(1) insert/delete *given the node*, but O(n) to **find** one (you follow pointers, there's no `base + i × size`, see **[[Foundations]]**). Interviews test pointer manipulation, not data crunching. Off **[[Algorithms]]**.

## The dummy-head (sentinel) trick

Put a throwaway node **before** the real head so insert/delete has **no special case** for the first element; return `dummy.next` at the end.
```ruby
Node = Struct.new(:value, :next_node)

def remove_all(head, target)
  dummy = Node.new(nil, head)                    # sentinel sits before the head
  current = dummy
  while current.next_node
    if current.next_node.value == target
      current.next_node = current.next_node.next_node   # skip it — no head special-case
    else
      current = current.next_node
    end
  end
  dummy.next_node                                # the real (possibly new) head
end
```
Without the sentinel you'd branch every time the head *itself* matches. The dummy erases that edge case.

## Reverse a list — the three-pointer dance

```ruby
def reverse(head)
  previous = nil
  current = head
  while current
    following = current.next_node                # 1. save the next node
    current.next_node = previous                 # 2. flip the arrow backward
    previous = current                           # 3. advance both pointers
    current = following
  end
  previous                                       # new head
end
```
O(n) time, O(1) space. Draw it with 3 nodes before coding — reversal bugs almost always come from losing `following`.

## Fast / slow in action

- **Middle:** slow +1, fast +2; when fast reaches the end, slow is the middle.
- **Cycle (Floyd's):** if fast ever equals slow, there's a loop; if fast reaches `nil`, there isn't.

## The tell

"**Reverse**," "**nth from end**," "**merge two lists**," "**detect a cycle**," "**remove**" → dummy head and/or fast-slow pointers. Always draw the pointers first.

## Practice — spot the pattern

Roughly easy → hard:

- **Reverse a Linked List** — in place, O(1) space.
- **Middle of the List** — one pass, fast/slow.
- **Linked List Cycle** — detect a loop (then find where it starts).
- **Merge Two Sorted Lists** — into one sorted list.
- **Remove Nth Node From End** — in a single pass.

---
**map:** [[Algorithms]] · **→** [[Sorting-and-Binary-Search]]
