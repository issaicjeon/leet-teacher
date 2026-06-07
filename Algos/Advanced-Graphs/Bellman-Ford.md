# Bellman-Ford (Single-Source Shortest Path with Negative Edges)

## When to Use
- You need **single-source shortest path** in a weighted graph that may contain **negative edge weights**
- You need to **detect negative-weight cycles** (Dijkstra cannot handle these)
- The graph is small enough that O(V·E) is acceptable
- Distributed/decentralized algorithms (Bellman-Ford-style updates also underlie distance-vector routing protocols like RIP)

## Signal — what to look for
- "Shortest path with edge weights that may be negative"
- "Detect a negative cycle reachable from the source"
- "Find a path with at most k edges" (Bellman-Ford with edge-count limiting — see "Cheapest Flights Within K Stops")
- Constraint that rules out Dijkstra (negative weights present)

## Algorithm Idea
**Relax every edge V-1 times.** A shortest path uses at most V-1 edges (else it has a cycle, which can't shorten total cost in a non-negative-cycle graph). After V-1 rounds of edge relaxation, all shortest distances have stabilized.

If, on a Vth pass, any distance still improves, there's a **negative cycle reachable from the source**.

## Template
```python
def bellmanFord(n, edges, src):
    INF = float('inf')
    dist = [INF] * n
    dist[src] = 0

    # Relax all edges V-1 times
    for _ in range(n - 1):
        updated = False
        for u, v, w in edges:
            if dist[u] != INF and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                updated = True
        if not updated:
            break       # early exit — no relaxation possible

    # Negative-cycle check: one more pass
    for u, v, w in edges:
        if dist[u] != INF and dist[u] + w < dist[v]:
            return None     # negative cycle detected

    return dist
```

## Why V-1 Iterations Suffice
A shortest simple path has at most V-1 edges. Each iteration of the outer loop guarantees that for every edge `(u, v, w)`, if `dist[u]` is correct after at most k edges, then `dist[v]` becomes correct after at most k+1 edges. Inductively, after V-1 iterations all `dist[]` values reflect shortest paths of any length.

## Negative Cycle Detection
On the Vth iteration, if any edge can still be relaxed, the graph has a negative cycle reachable from the source — costs can decrease indefinitely. Bellman-Ford reports this; Dijkstra would silently produce wrong answers.

## Variant — Cheapest Flights Within K Stops (#787)
Limit relaxation to k+1 rounds (since "k stops" = k+1 edges). Use a snapshot of `dist` at the start of each round to avoid using newly-updated values within the same round (which would overcount edges).

## Complexity
- Time: O(V · E) — V-1 iterations, each scanning all E edges
- Space: O(V) for the `dist` array

## Bellman-Ford vs Dijkstra
| Aspect | Dijkstra | Bellman-Ford |
|---|---|---|
| Negative weights | ✗ | ✓ |
| Negative cycle detection | ✗ | ✓ |
| Time complexity | O((V+E) log V) | O(V·E) |
| Best for | Non-negative weights, large graphs | Negative weights or cycle detection |

## Related Algorithms
- **Dijkstra** — faster, but no negative weights
- **SPFA (Shortest Path Faster Algorithm)** — Bellman-Ford optimization using a queue; faster in practice but same worst case
- **Floyd-Warshall** — all-pairs shortest paths; O(V³); also handles negative edges (no negative cycles)
- **Johnson's Algorithm** — combines Bellman-Ford + Dijkstra for sparse all-pairs shortest paths

## Canonical Problems
- Cheapest Flights Within K Stops (#787)
- Network Delay Time (#743) — Dijkstra works since weights are non-negative; Bellman-Ford is a valid alternative
- Negative Weight Cycle Detection (general)

<!-- FSRS
stability: 1.0
difficulty: 7.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
