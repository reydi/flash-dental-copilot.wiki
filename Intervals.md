# Intervals — sort first, then sweep

Problems about **ranges** (`[start, end]`) — meetings, bookings, overlaps. The universal first move: **sort by start**, then make one pass comparing neighbours. Off **[[Algorithms]]**.

## The core: merge overlapping intervals

```ruby
def merge(intervals)
  return [] if intervals.empty?
  sorted = intervals.sort_by(&:first)            # ← the move: sort by start   O(n log n)
  merged = [sorted.first.dup]
  sorted.each do |start, finish|
    last = merged.last
    if start <= last[1]                          # overlaps the current run...
      last[1] = [last[1], finish].max            # ...extend its end
    else
      merged.push([start, finish])               # a gap → start a new run
    end
  end
  merged
end
# [[1,3],[2,6],[8,10]] → [[1,6],[8,10]]
```
Sorting dominates → **O(n log n)**; the sweep itself is O(n).

## Why sort by start

Once sorted by start, an overlap can only be with the **immediately previous** kept interval — so a single linear pass suffices, no all-pairs check. *That's the whole trick.*

## The variants (same skeleton)

| Problem | Tweak |
|---|---|
| **Insert interval** | merge the new one into an already-sorted list |
| **Can attend all meetings?** | sorted — is any `start < previous end`? |
| **Min meeting rooms** | sweep start/end events on a timeline, or a min-heap of end times (**[[Top-K-and-Heaps]]**) |
| **Erase fewest overlaps** | greedy: sort by **end**, keep the earliest-ending |

## The tell

"**Intervals / ranges**," "**overlap**," "**merge**," "**meeting rooms / bookings**," "**[start, end]**" → sort by start (or end), then one sweep.

## Practice — spot the pattern

Roughly easy → hard:

- **Merge Intervals** — merge all overlapping ranges.
- **Insert Interval** — add a new interval into a sorted, non-overlapping list.
- **Meeting Rooms** — can one person attend all meetings? (any overlap?)
- **Meeting Rooms II** — minimum rooms needed for all meetings.
- **Non-overlapping Intervals** — fewest removals to make them disjoint. *(greedy, sort by end)*

---
**map:** [[Algorithms]] · **→** [[Trees]]
