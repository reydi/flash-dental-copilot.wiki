# Graphs — trees, but with cycles

A graph is nodes (**vertices**) joined by **edges** — a **[[Trees|tree]]** is just a graph with no cycles and one path between any two nodes. The catch that makes graphs harder: **cycles**, so you must track **visited** or you loop forever. Off **[[Algorithms]]**.

## Represent it: adjacency list

```ruby
graph = Hash.new { |hash, key| hash[key] = [] }
edges.each { |from, to| graph[from] << to; graph[to] << from }  # drop the 2nd push for a directed graph
```
Nearly always an **adjacency list** (`node → its neighbours`), not a matrix — **O(V + E)** space, and you iterate only real edges.

## BFS — shortest path in an unweighted graph

A queue + a visited set explores nearest-first, so the first time you reach a node is by a **shortest** path:
```ruby
require "set"
def shortest_hops(graph, start, target)
  queue = [[start, 0]]
  visited = Set[start]
  until queue.empty?
    node, distance = queue.shift
    return distance if node == target
    graph[node].each do |neighbor|
      next if visited.include?(neighbor)
      visited << neighbor                    # mark on ENQUEUE → each node is queued once
      queue.push([neighbor, distance + 1])
    end
  end
  -1
end
```

## DFS — reachability, components, cycles

Recursion (or a stack) + visited. The engine for **"count islands"** (DFS from each unvisited land cell — a grid *is* a graph), connected components, and cycle detection.

## Topological sort — ordering with dependencies

For a **DAG** (directed, acyclic): order nodes so every edge points forward — course prerequisites, build order. **Kahn's algorithm**: repeatedly take a node with **in-degree 0**, remove it, repeat. If you can't drain them all, there's a **cycle**.

## Complexity & the tell

All of the above are **O(V + E)** — each vertex and edge visited once.
"**Graph / network / grid / map**," "**islands / regions**," "**fewest steps**," "**dependencies / prerequisites / build order**," "**can you reach**" → model it as a graph, then **BFS** (shortest / level) or **DFS** (reach / components) — always with a **visited** set.

## Practice — spot the pattern

Roughly easy → hard:

- **Number of Islands** — count connected land regions in a grid.
- **Clone Graph** — deep-copy a connected undirected graph.
- **Course Schedule** — can all courses be finished given prerequisites? *(cycle / topo sort)*
- **Rotting Oranges** — minutes until every orange rots. *(multi-source BFS)*
- **Word Ladder** — fewest one-letter transformations between two words. *(BFS — hard)*

---
**map:** [[Algorithms]] · **→** [[Recursion-and-Backtracking]]
