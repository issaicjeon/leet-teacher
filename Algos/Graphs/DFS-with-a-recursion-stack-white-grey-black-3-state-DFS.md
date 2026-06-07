# DFS with Recursion Stack — White/Grey/Black 3-State Cycle Detection

## When to Use
- You need to **detect a cycle in a directed graph** (or an undirected graph with directed-edge framing)
- "Course schedule" style problems where prerequisites form a directed dependency graph
- You want to know "is there a cycle?" or "find any cycle" — **not** count cycles

## Signal — what to look for
- "Determine if courses can be finished" / "is there a circular dependency?"
- "Detect a cycle in a directed graph"
- "Topological sort possible?" — equivalent to "no cycles in directed graph"
- Directed edges (key — undirected cycle detection is simpler with Union-Find or basic DFS)

## The 3-State Idea
Each node is in one of three states during DFS:
- **White (unvisited)** — not yet seen
- **Grey (on the current recursion stack / path)** — actively being explored, ancestor of current node
- **Black (fully processed)** — DFS from this node has returned, no cycles found through it

If DFS encounters a **grey** node (on the current path), there is a back-edge — that's a cycle.
If it encounters a **black** node, the subtree below was already fully checked; safe to skip.

## Two-Set Implementation (Python idiom)
Instead of explicit color labels, use two sets:
- `path` = nodes currently on the DFS stack (grey)
- `visited` = fully processed nodes (black)

White is implicit (in neither set).

## Template
```python
def hasCycle(graph):
    visited = set()
    path = set()

    def dfs(node):
        if node in path:
            return True            # back-edge to grey ancestor → cycle
        if node in visited:
            return False           # black: already cleared

        path.add(node)
        for n in graph[node]:
            if dfs(n):
                return True
        path.remove(node)          # leaving the recursion stack
        visited.add(node)          # mark fully processed
        return False

    for node in graph:
        if dfs(node):
            return True
    return False
```

## Why Two Sets (Not Just One Visited Set)
A single `visited` set conflates "fully processed" with "currently on the path." If DFS encounters a node that's only `visited` (not on the path), that's harmless — different DFS root explored it. But if it's on the **current** path, that's a cycle. Distinguishing the two is essential.

## Why the Outer Loop
The graph may be disconnected. DFS from a single root won't visit other components. The outer `for node in graph` ensures every component is checked.

## Topological Sort Variant
Combine cycle detection with post-order recording: when leaving a node (after processing all children), append it to a list. Reverse the list for topological order. If a cycle is detected, no valid order exists.

```python
def topoSort(graph):
    visited, path = set(), set()
    order = []

    def dfs(node):
        if node in path: return False     # cycle
        if node in visited: return True
        path.add(node)
        for n in graph[node]:
            if not dfs(n): return False
        path.remove(node)
        visited.add(node)
        order.append(node)
        return True

    for node in graph:
        if not dfs(node):
            return []                     # cycle → no valid order
    return order[::-1]
```

## Complexity
- Time: O(V + E)
- Space: O(V) for the two sets + O(V) recursion stack

## Related Algorithms
- **Kahn's Algorithm (BFS topological sort)** — alternative cycle detection via in-degree tracking; iterative (no recursion limit issues)
- **Undirected cycle detection** — simpler: DFS with parent tracking, or Union-Find
- **Tarjan's SCC** — finds *all* strongly connected components (extends 3-state DFS with low-link values)

## Canonical Problems
- Course Schedule (#207)
- Course Schedule II (#210) — also returns the topological order
- Find Eventual Safe States (#802)
- Detect Cycle in a Directed Graph (general)

<!-- FSRS
stability: 1.0
difficulty: 6.0
last_review: 2026-05-06
fsrs_due: 2026-05-09
reps: 0
lapses: 0
state: new
-->
