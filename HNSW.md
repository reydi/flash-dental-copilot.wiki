# HNSW — how vector search scales to millions

Rung 5 of the [[Retrieval]] ladder — the engine under [[Embeddings]] retrieval. Derived from first principles.

## The problem

Brute-force semantic search compares the query to **every** vector: O(N·d) per query. Fine for thousands, **fatal at millions** — and you pay it on every query. You need **Approximate Nearest Neighbor (ANN)**: find the ~nearest vectors *without* comparing to all of them. The deal: give up a tiny bit of accuracy (you might occasionally miss the exact #1) for a **massive** speedup (from O(N) to ~O(log N)).

## Building the idea, step by step

**1. Graph + greedy routing.** Connect each vector to its nearby vectors (edges to neighbors). To search: start at some node, look at its neighbors, **move to whichever neighbor is closest to the query**, repeat. You *walk* toward the query — "friend of a friend," like navigating a social network toward a target.

**2. Small-world graphs have short paths.** Add a few **long-range** links and any two nodes are reachable in a handful of hops (the "six degrees of separation" property). So greedy routing reaches the target neighborhood **fast**.

**3. The catch — a flat graph gets stuck.** Greedy walks can trap in local minima, and without long-range links early, you crawl. Fix: **layers**.

**4. HNSW = Hierarchical Navigable Small World.** Build **multiple layers**:
- **Top layer** — few nodes, **long-range** links (the highways / express lanes).
- **Bottom layer** — **all** nodes, short-range links (local streets).

Search **coarse → fine**: start at the top, greedily walk toward the query with big jumps; drop down a layer and refine; ... reach layer 0 for the precise neighbors. It's a **skip-list for vectors**.

> **Analogy — finding a house:** start on the **highway** (top layer, cross the country in a few hops), exit to the **city** (mid layer), then **local streets** (bottom layer). Zoom in progressively → ~O(log N) hops.

## The core — greedy search in one layer (pseudocode)

```ruby
# Walk a layer toward the query; return the ef closest nodes found.
def search_layer(query, entry, layer, ef)
  visited    = Set[entry]
  frontier   = [[dist(query, entry), entry]]     # min-heap: closest unexplored first
  found      = [[dist(query, entry), entry]]     # the ef best so far (track the worst)
  until frontier.empty?
    d, node = frontier.take_nearest
    break if d > found.worst_distance            # nothing closer remains → greedy stop
    layer.neighbors(node).each do |neighbor|
      next if visited.include?(neighbor)
      visited << neighbor
      dn = dist(query, neighbor)
      if dn < found.worst_distance || found.size < ef
        frontier.push([dn, neighbor]); found.push([dn, neighbor])
        found.drop_worst if found.size > ef
      end
    end
  end
  found
end

# Full search: descend the layers coarse→fine.
def hnsw_search(query, index, k)
  entry = index.top_entry_point
  index.top_layer.downto(1) { |l| entry = search_layer(query, entry, index.layer(l), ef: 1).nearest }
  search_layer(query, entry, index.layer(0), ef: EF_SEARCH).top(k)
end
```

## Build & the knobs

**Insert** each vector: pick its max layer randomly (exponentially decaying, so few nodes reach the top), then connect it to its **M** nearest neighbors on each layer it occupies.

- **`M`** — neighbors per node (graph degree). Higher = better recall, **more memory**.
- **`ef_construction`** — how thoroughly to search while building (quality of the graph).
- **`ef_search`** — candidate-list size at query time. Bigger = **more accurate, slower**. This is your live **recall ↔ latency** dial.

**Complexity:** build ~O(N log N) · search ~O(log N) · memory O(N·M).

## You don't implement it — you index with it

HNSW is what vector stores run under the hood for the semantic side: **pgvector** (`USING hnsw`), **Vertex Vector Search**, Pinecone, Weaviate, **FAISS**. You *create an HNSW index* and tune `M` / `ef`; the library does the graph.

**The other scale levers (from [[Retrieval]] §5):** an **inverted index** handles the [[BM25]] (exact-term) side; **metadata filtering** restricts to a tenant / date / region *before* scoring. HNSW is specifically for the **dense/semantic** side.

**Soundbite:** *"Brute-force cosine is O(N) per query. HNSW builds a layered small-world graph — highways up top, local streets at the bottom — and greedily walks the query from coarse to fine in ~O(log N), trading a sliver of recall for a massive speedup. I don't build it; I create an HNSW index and tune M and ef against a recall-vs-latency target."*

---
**←** [[Reranking]] · **map:** [[Retrieval]] · **prove it:** [[Evaluation]]
