# Union-Find (Disjoint Set) — are these two connected?

A structure that answers **"are A and B in the same group?"** and **"merge these two groups"** in near-O(1) — the go-to for **connectivity** questions where you don't need the actual path. Advanced tier of **[[Algorithms]]**; the connectivity companion to **[[Graphs]]**.

## The idea

Each element points to a **parent**; following parents up reaches a **root** that names the set. Two elements are connected **iff they share a root**.
```ruby
class UnionFind
  def initialize(n)
    @parent = (0...n).to_a          # each element its own root at first
    @rank = Array.new(n, 0)         # tree height, for balancing
  end

  def find(x)                       # root of x, flattening as it goes
    @parent[x] = find(@parent[x]) if @parent[x] != x   # path compression
    @parent[x]
  end

  def union(a, b)
    root_a, root_b = find(a), find(b)
    return false if root_a == root_b                    # already together (→ a cycle, if an edge)
    root_a, root_b = root_b, root_a if @rank[root_a] < @rank[root_b]  # smaller tree under bigger
    @parent[root_b] = root_a
    @rank[root_a] += 1 if @rank[root_a] == @rank[root_b]
    true
  end
end
```

## Why it's basically O(1)

Two optimizations — **path compression** (`find` flattens the tree) + **union by rank** (attach the shorter tree under the taller) — make each operation **O(α(n))**, the inverse-Ackermann function, which is ≤ 4 for any `n` you'll ever meet. Effectively constant.

## What it's for

- **Number of connected components / provinces** — union every edge, count distinct roots.
- **Cycle detection in an undirected graph** — if `union(a, b)` returns false, that edge closes a cycle.
- **Kruskal's MST** — sort edges, union them cheapest-first, skip any that would form a cycle.
- **"Accounts merge," "redundant connection," "friend circles"** — all disguised connectivity.

## Union-Find vs. BFS/DFS

BFS/DFS (**[[Graphs]]**) also find components — but Union-Find wins when edges **arrive incrementally** (streaming / online) and you must answer connectivity *as you go*, without re-traversing.

## The tell

"**Connected / same group**," "**number of components / provinces / circles**," "**redundant edge / cycle in undirected**," "**merge sets**" → Union-Find.

## Practice — spot the pattern

Roughly easy → hard:

- **Number of Connected Components** — in an undirected graph.
- **Number of Provinces** — groups of directly/indirectly connected cities.
- **Redundant Connection** — the one edge that turns a tree into a graph with a cycle.
- **Accounts Merge** — group emails that belong to the same person.
- **Number of Islands II** — count regions as land is added **online**. *(the streaming case)*

---
**map:** [[Algorithms]] · **→** [[Tries]]
