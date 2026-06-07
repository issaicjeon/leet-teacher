# Dijkstra's Algorithm (Single-Source Shortest Path, Non-negative Weights)

## What it does
Finds the shortest path distance from a single source node to every other node in a **weighted graph with non-negative edge weights**. Greedily expands the closest unvisited node first using a min-heap.

## When to Use (the signal)
- Weighted graph (edges have costs/distances/times)
- **All weights are non-negative**
- Asked for **shortest / cheapest / fastest** path from one source
- Problem says "minimum total cost to reach", "shortest time for signal to reach", "cheapest path with cost-per-edge"

If weights can be negative → use **Bellman-Ford** instead. If unweighted (or all weights equal) → plain **BFS**. If you need all-pairs → **Floyd-Warshall**.

## Signal Keywords
- "shortest path" + edge weights given
- "minimum cost / minimum time / minimum effort" to reach a node
- "network delay", "cheapest flight", "minimum effort path"
- Graph stated as `edges = [[u, v, w], ...]` or weighted adjacency list

## Signal vs. Mechanism
**Signal:** "shortest path on a weighted graph with non-negative weights, single source."
**Mechanism:** min-heap of `(cur_dist, node)`, pop smallest, relax neighbors, skip stale entries.
Don't confuse the mechanism (heap-based greedy expansion) with BFS — BFS only works when every edge has the same weight.

## Template (Python, lazy deletion)
```python
import heapq
from collections import defaultdict

def dijkstra(n, edges, src):
    """
    n: number of nodes (0..n-1)
    edges: list of (u, v, w) — directed; for undirected, add both directions
    src: source node
    Returns: dist[] where dist[i] = shortest distance from src to i (inf if unreachable)
    """
    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))

    dist = [float('inf')] * n
    dist[src] = 0
    heap = [(0, src)]                    # (cur_dist, node)

    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:                  # stale entry — skip
            continue
        for v, w in graph[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(heap, (nd, v))

    return dist
```

## Why It Works
Because weights are non-negative, once we pop a node from the heap with distance `d`, no future path through any other unvisited node can do better — any detour only adds non-negative weight. This greedy choice is provably optimal (it fails the moment a single edge can be negative, because a "longer" partial path could later become shorter).

## Lazy Deletion Trick
Python's `heapq` doesn't support decrease-key. Instead of updating an existing heap entry, we just push the new shorter distance. When we pop a node, we check `if d > dist[u]: continue` to skip outdated entries. This keeps the code simple at the cost of `O(E)` extra heap entries.

## Complexity
- **Time:** `O((V + E) log V)` with a binary heap. With a Fibonacci heap: `O(E + V log V)` (rarely worth it).
- **Space:** `O(V + E)` for graph + dist + heap.

## Common Pitfalls
- Using Dijkstra on a graph with negative edges (silently wrong answer — not a crash). Verify weights ≥ 0 before reaching for it.
- Forgetting the stale-entry skip (`if d > dist[u]: continue`) — code still produces the right answer but does extra work.
- For undirected graphs, forgetting to add both `(u,v,w)` and `(v,u,w)`.
- Treating "minimum number of edges" problems with Dijkstra when plain BFS suffices.

## Related Algorithms
- **Bellman-Ford** — works with negative weights, slower (O(V·E))
- **BFS** — Dijkstra's special case when all weights are 1 (or equal)
- **A\*** — Dijkstra + heuristic, good for goal-directed search
- **Floyd-Warshall** — all-pairs shortest paths, O(V³)
- **0-1 BFS** (deque) — Dijkstra's special case when weights ∈ {0, 1}, O(V+E)

## Canonical Problems
- #743 Network Delay Time — pure Dijkstra
- #1631 Path With Minimum Effort — Dijkstra on a grid with custom cost (max edge along path)
- #787 Cheapest Flights Within K Stops — Dijkstra/Bellman-Ford with state (node, stops)
- #2421 Number of Good Paths
- #1514 Path with Maximum Probability — Dijkstra with max-heap

<!-- FSRS
stability: 1.0
difficulty: 6.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
