# Kruskal's Algorithm — Minimum Spanning Tree

## What it does
Finds a **Minimum Spanning Tree (MST)** of a weighted, connected, undirected graph: a set of `V-1` edges that connects all vertices with the **minimum total edge weight**, no cycles. Sorts all edges by weight and greedily adds each edge unless it would form a cycle (detected via Union-Find).

## When to Use (the signal)
- "Connect all nodes with **minimum total cost**"
- "Build a network of pipes / cables / roads connecting every city"
- Graph is **undirected** and **weighted**
- You need a *tree* (no cycles, fully connected) — not a shortest path
- Sparse graphs (relatively few edges compared to V²) — Kruskal beats Prim's here

If the question is "shortest path from A to B" → that's Dijkstra/Bellman-Ford, not MST. MST minimizes total edge weight; shortest path minimizes one source-to-target path (the MST path between two nodes is *not* in general the shortest path).

## Signal Keywords
- "minimum spanning tree", "MST"
- "connect all points/cities with minimum cost"
- "minimum cost to connect every node"
- An array of weighted edges + the goal of spanning everything cheaply

## Signal vs. Mechanism
**Signal:** "Connect everyone, minimize total weight."
**Mechanism:** Sort edges by weight; for each in ascending order, if its two endpoints are in different components, union them and take the edge.
Don't confuse with Dijkstra: Dijkstra grows shortest *paths from one source*; Kruskal grows a global cheapest *forest* until it's a single tree.

## Kruskal sorts edges by weight and greedily adds the smallest edge that doesn't form a cycle, using Union-Find to detect cycles efficiently.

## Template (Python)
```python
def kruskal(n, edges):
    """
    n = number of nodes (0..n-1)
    edges = [(u, v, w), ...]
    Returns: (mst_weight, mst_edges)
    """
    edges.sort(key=lambda x: x[2])  # sort by weight
    uf = UnionFind(n)

    mst_weight = 0
    mst_edges = []

    for u, v, w in edges:
        if uf.union(u, v):          # only add if no cycle
            mst_weight += w
            mst_edges.append((u, v, w))
            if len(mst_edges) == n - 1:
                break

    return mst_weight, mst_edges
```

(Requires the `UnionFind` class — see `Union-Find.md`.)

## Why It Works (Cut Property)
For any cut of the graph (any partition of vertices into two non-empty sets), the **minimum-weight edge crossing the cut belongs to some MST**. Sorting edges and accepting each smallest non-cycle edge is exactly choosing min-weight crossing edges for evolving cuts. The exchange argument: swapping in any cheaper crossing edge can only decrease total weight.

## Complexity
- **Time:** `O(E log E)` for the sort, plus `O(E · α(V))` for Union-Find operations (effectively linear after sort) → **dominated by O(E log E)**
- **Space:** `O(V)` for Union-Find + output edges

For dense graphs where `E ≈ V²`, Prim's with a heap is `O(E log V)` — same big-O as Kruskal asymptotically (since `log E = log V² = 2 log V`), but Prim's with an array is `O(V²)`, which beats Kruskal on very dense graphs.

## Common Pitfalls
- Forgetting that `uf.union(u, v)` returns `False` when they're already connected — that's how cycles are skipped. If your Union-Find returns `True` always, you'll add cycle edges.
- Stopping after fewer than `n-1` edges and assuming an MST exists — if the graph is disconnected, you get a *minimum spanning forest*, not a tree.
- Using on a directed graph — MSTs are defined for undirected graphs. For directed, see "minimum arborescence" / Edmonds' algorithm.

## Related Algorithms
- **Prim's algorithm** — alternative MST construction, grows from one vertex with a heap; better on dense graphs
- **Union-Find (DSU)** — required helper for cycle detection
- **Borůvka's algorithm** — third MST algorithm, parallelizable
- **Kruskal's reverse-delete** — variant that removes heaviest edges instead

## Canonical Problems
- #1584 Min Cost to Connect All Points — classic MST on a complete graph (Manhattan distance)
- #1135 Connecting Cities With Minimum Cost
- #1489 Find Critical and Pseudo-Critical Edges in MST
- #1168 Optimize Water Distribution in a Village

<!-- FSRS
stability: 1.0
difficulty: 6.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
