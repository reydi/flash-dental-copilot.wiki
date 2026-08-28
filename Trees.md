# Trees — recursion with two branches

A tree is nodes each pointing to children; a **binary tree** has ≤ 2. Almost every tree problem is *"do something at this node, then recurse into its children"* — recursion is the native tool. Off **[[Algorithms]]**.

```ruby
Node = Struct.new(:value, :left, :right)
```

## DFS — depth first (recursion / stack)

Go deep before wide. Three orders, differing only in *when* you touch the node:
```ruby
def inorder(node, out = [])
  return out unless node
  inorder(node.left, out)      # left
  out << node.value            #   node   ← for a BST, in-order yields SORTED order
  inorder(node.right, out)     # right
  out
end
```
- **pre-order** (node, left, right) — copy / serialize a tree.
- **in-order** (left, node, right) — a **BST** in-order is **sorted**.
- **post-order** (left, right, node) — finish children before the parent (delete, or compute height).

Recursion rides the call stack; the same walk is doable with an explicit **[[Stacks-and-Queues]]** stack.

## BFS — breadth first (a queue)

Level by level, with a **queue** — the tool for "shortest path in an unweighted tree" or "level order":
```ruby
def level_order(root)
  return [] unless root
  levels, level = [], [root]
  until level.empty?
    levels << level.map(&:value)
    level = level.flat_map { |node| [node.left, node.right].compact }   # next level
  end
  levels
end
```

## The recursion template (height, and most problems)

```ruby
def height(node)
  return 0 unless node
  1 + [height(node.left), height(node.right)].max
end
```
Depth, diameter, "is balanced?", "max path sum" are all this shape: **recurse both sides, combine, return.**

## BST — the ordered tree

A **binary search tree** keeps `left < node < right`, so search / insert / delete is **O(h)** — O(log n) if balanced, O(n) if degenerate (inserting already-sorted keys makes it a linked list). It's the *tree* form of **[[Sorting-and-Binary-Search]]**.

## The tell

"**Tree / binary tree / BST**," "**traversal / level order**," "**depth / path / ancestor**" → DFS recursion (or BFS with a queue). For a BST, remember **in-order = sorted**.

## Practice — spot the pattern

Roughly easy → hard:

- **Maximum Depth of a Binary Tree** — the height.
- **Level-Order Traversal** — values grouped by level (BFS).
- **Validate a BST** — is it a valid binary search tree?
- **Lowest Common Ancestor** — deepest node that is ancestor to both targets.
- **Diameter of a Binary Tree** — longest path between any two nodes. *(post-order)*

---
**map:** [[Algorithms]] · **→** [[Graphs]]
