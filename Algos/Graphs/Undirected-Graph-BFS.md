# BFS on an Undirected Graph

## When to Use
- You need to **traverse all reachable nodes** from a source in an undirected graph
- "Shortest path" in an unweighted graph (number of edges, not weighted distance)
- Connectivity check ("is target reachable from source?")
- Spreading / level-by-level exploration on an explicit graph

## Signal — what to look for
- "Find shortest path / minimum number of edges from A to B" in an unweighted graph
- "Number of nodes within distance k of source"
- "Are X and Y connected?"
- "Genetic mutation" / "word ladder" — BFS over an implicit transition graph
- The graph is given as an edge list, adjacency list, or rule-derived adjacency

## Template
```python
from collections import deque

def bfs(graph, start):
    visited = set()
    q = deque([start])
    visited.add(start)

    while q:
        curr = q.popleft()
        # process curr (e.g., print, accumulate, compare to target)
        for n in graph[curr]:
            if n not in visited:
                q.append(n)
                visited.add(n)
```

## Why Add to `visited` at Enqueue (Not Dequeue)
If you mark visited only on dequeue, the same node can be pushed multiple times by different neighbors before any of those copies pop. That blows up the queue size and can cause incorrect distance counts on level-tracking variants. **Always mark visited at enqueue time** in BFS.

## Variant — Shortest Path in Unweighted Graph
Carry the distance alongside each enqueued node, or use the `for _ in range(len(q))` level-batch trick.

```python
def shortestPath(graph, start, target):
    if start == target: return 0
    visited = {start}
    q = deque([(start, 0)])
    while q:
        node, d = q.popleft()
        for n in graph[node]:
            if n == target:
                return d + 1
            if n not in visited:
                visited.add(n)
                q.append((n, d + 1))
    return -1   # unreachable
```

## Why BFS Gives Shortest Path (in Unweighted Graphs)
BFS visits nodes in order of increasing edge-distance from the source. The first time it reaches a target, it's via the fewest-edges path. This guarantee fails for weighted graphs — use Dijkstra instead.

## Complexity
- Time: O(V + E)
- Space: O(V) for the queue and visited set

## Related Algorithms
- **DFS on undirected graph** — also visits all reachable nodes; doesn't give shortest path
- **Dijkstra** — for weighted shortest path (non-negative weights)
- **Bidirectional BFS** — speeds up shortest path on huge graphs by searching from both ends
- **0-1 BFS** — for graphs with weights in {0, 1} only

## Canonical Problems
- Number of Provinces (#547)
- Word Ladder (#127) — BFS over implicit one-letter-change graph
- Minimum Genetic Mutation (#433)
- Open the Lock (#752)
- Shortest Path in Binary Matrix (#1091)

<!-- FSRS
stability: 1.0
difficulty: 4.5
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
