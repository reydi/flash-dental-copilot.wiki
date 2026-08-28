# Dijkstra & weighted shortest paths — BFS with a price

Plain **BFS** finds the fewest *edges* because every edge costs 1 (**[[Graphs]]**). The moment edges have **different weights** (distance, time, fee), fewest-hops ≠ cheapest — you need **Dijkstra**: a BFS that always expands the **cheapest-so-far** node next, using a min-heap. Advanced tier of **[[Algorithms]]**.

## The algorithm

Greedily settle the closest unsettled node, **relax** its neighbours, repeat:
```ruby
def dijkstra(graph, start)           # graph[node] => [[neighbor, weight], ...]
  best = Hash.new(Float::INFINITY)
  best[start] = 0
  heap = [[0, start]]                # [cost, node] — a min-heap (see [[Top-K-and-Heaps]])
  until heap.empty?
    cost, node = heap.min            # a real heap pops in O(log n); .min shown for clarity
    heap.delete([cost, node])
    next if cost > best[node]        # stale entry — a cheaper cost was already settled
    graph[node].each do |neighbor, weight|
      if cost + weight < best[neighbor]
        best[neighbor] = cost + weight            # relax
        heap.push([best[neighbor], neighbor])
      end
    end
  end
  best
end
```
With a binary heap: **O((V + E) log V)**.

## The catch: no negative edges

Dijkstra assumes that once a node is settled you've found its cheapest cost — which breaks if a later **negative** edge could undercut it. For negative weights use **Bellman-Ford** (O(V·E); also detects negative cycles). For a fast goal-directed search on a map/grid, **A\*** = Dijkstra + a heuristic that steers toward the target.

## When each

| Situation | Use |
|---|---|
| all edges weight 1 | **BFS** (**[[Graphs]]**) |
| non-negative weights | **Dijkstra** |
| negative weights possible | **Bellman-Ford** |
| single target + good heuristic | **A\*** |

## The tell

"**Shortest / cheapest / fastest**" with **weights / costs / times** on the edges → Dijkstra (heap-based). "Fewest steps," unweighted → plain BFS.

## Practice — spot the pattern

Roughly easy → hard:

- **Network Delay Time** — time for a signal to reach all nodes.
- **Cheapest Flights Within K Stops** — min cost with a stop limit. *(Bellman-Ford / bounded Dijkstra)*
- **Path With Minimum Effort** — grid path minimizing the largest single step.
- **Swim in Rising Water** — earliest time you can cross a rising grid.
- **Shortest Path in a Weighted Graph** — the baseline.

---
**map:** [[Algorithms]] · **→** [[Bit-Manipulation]]
