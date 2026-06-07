# DFS on an Undirected Graph (with Edge-List Build)

## When to Use
- You need to **traverse all reachable nodes** from a source in an undirected graph
- The input is given as an **edge list**, and you need to convert it into an adjacency list before traversal
- Reachability / connected-component identification
- You want a recursive, depth-first exploration (vs. BFS's level-by-level)

## Signal — what to look for
- "Determine if path exists from A to B"
- "Count connected components"
- "Find all nodes reachable from X"
- Input format: list of `(u, v)` edge tuples — needs to be converted to adjacency list first

## Two-Step Template
1. **Build adjacency list** from the edge list. For undirected graphs, add both directions: `graph[u].append(v)` and `graph[v].append(u)`.
2. **Run DFS** with a visited set, recursing into each unvisited neighbor.

## Template
```python
from collections import defaultdict

def dfs(edges):
    def dfs_inner(node, visited, graph):
        if node in visited:
            return
        visited.add(node)
        # process node here (e.g., print, accumulate)
        for n in graph[node]:
            dfs_inner(n, visited, graph)

    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)        # undirected → both directions

    visited = set()
    dfs_inner(edges[0][0], visited, graph)
```

## Critical Detail — Both Directions for Undirected
Forgetting `graph[v].append(u)` is a classic bug. The graph would behave as directed, and DFS would miss back-edges. Always mirror every edge for undirected graphs.

## Why a Visited Set
DFS without a visited set on a graph with cycles loops forever. Even on a tree (no cycles), failing to mark visited causes infinite recursion across the parent edge once you start treating it as undirected.

## Connected Components Variant
Wrap the DFS in an outer loop over all nodes; each unvisited node triggers a new DFS that exhausts one component. Increment a counter per outer-loop trigger.

```python
def countComponents(n, edges):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    components = 0

    def dfs(node):
        if node in visited: return
        visited.add(node)
        for n in graph[node]:
            dfs(n)

    for node in range(n):
        if node not in visited:
            dfs(node)
            components += 1
    return components
```

## Cycle Detection on Undirected Graphs
For undirected cycle detection, pass the parent into DFS and skip it: a back-edge to *any* visited non-parent node indicates a cycle. (Different from directed cycle detection, which uses 3-state grey/black.)

```python
def hasCycle(node, parent, visited, graph):
    visited.add(node)
    for n in graph[node]:
        if n == parent:
            continue
        if n in visited:
            return True
        if hasCycle(n, node, visited, graph):
            return True
    return False
```

## Complexity
- Time: O(V + E) — each node and edge visited a constant number of times
- Space: O(V) recursion + O(V + E) graph

## Related Algorithms
- **BFS on undirected graph** — iterative twin; gives shortest path in unweighted graphs
- **Union-Find** — alternative for connected components, especially when edges arrive dynamically
- **Connected Components on Implicit Grid** — same idea on a 2D grid input

## Canonical Problems
- Number of Connected Components in an Undirected Graph (#323)
- Graph Valid Tree (#261) — connected + no cycles
- Find if Path Exists in Graph (#1971)
- Course Schedule (#207) — directed variant; uses 3-state DFS

<!-- FSRS
stability: 1.0
difficulty: 4.5
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
