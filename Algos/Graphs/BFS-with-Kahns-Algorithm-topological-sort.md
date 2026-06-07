# Kahn's Algorithm — BFS Topological Sort

## When to Use
- You need a **valid linear ordering** of nodes in a DAG such that every edge goes "forward"
- "Course schedule" — find an order to take courses respecting prerequisites
- Build/dependency systems
- Detect cycles in directed graphs (Kahn's also reports if no valid order exists)
- You prefer iterative BFS over recursive DFS topological sort (no recursion-depth concerns)

## Signal — what to look for
- "Find an order such that every X comes before Y if X is a prerequisite of Y"
- "Determine if all tasks can be finished given these dependencies"
- "Build / install order for packages with dependencies"
- "Schedule courses subject to prerequisite constraints"
- Directed graph + need a valid linear order

## Algorithm — Indegree Trim
1. Compute in-degree for each node (number of incoming edges).
2. Initialize a queue with all nodes that have in-degree 0 (no prerequisites).
3. Repeatedly pop a node, append it to the order, and decrement the in-degree of each of its neighbors. If a neighbor's in-degree drops to 0, enqueue it.
4. If the final order contains all nodes → valid topological order. Otherwise → there's a cycle, and no valid order exists.

## Template
```python
from collections import deque

def khan(graph):
    indegree = {node: 0 for node in graph}
    for node in graph:
        for n in graph[node]:
            indegree[n] += 1

    q = deque([node for node in graph if indegree[node] == 0])
    order = []

    while q:
        node = q.popleft()
        order.append(node)

        for n in graph[node]:
            indegree[n] -= 1
            if indegree[n] == 0:
                q.append(n)

    if len(order) == len(graph):
        return order
    return None        # cycle detected
```

## Why It Detects Cycles
Every node in a cycle has in-degree ≥ 1 from another cycle node. None of them can ever drop to 0, so they never enter the queue. If the final `len(order) < len(graph)`, the leftover nodes must lie on cycles.

## Why BFS (vs DFS Topological Sort)
- **Iterative** — no Python recursion-depth limit issues
- **Cycle detection is a free side-effect** of the count check
- Produces order in **forward** direction naturally (DFS produces reverse via post-order)
- The order is **lexicographically minimal** if you use a min-heap as the queue (often required by problems like Alien Dictionary)

## DFS Variant (for comparison)
DFS topological sort uses post-order: when leaving a node, append it. Reverse the result. Cycle detection requires the 3-state grey/black trick. Recursion depth can be a concern.

## Complexity
- Time: O(V + E) — visit every node and every edge once
- Space: O(V) for the in-degree map and queue

## Variants
- **Lexicographically smallest order** — use a min-heap (`heapq`) instead of deque so smallest indegree-0 node is always popped first
- **Detect/Prove acyclicity** — same algorithm; check `len(order) == len(graph)` at the end
- **Course Schedule II** — return the order itself (this template already does it)
- **Alien Dictionary** — build the graph from word ordering, then run Kahn's on character nodes

## Related Algorithms
- **DFS Topological Sort (3-state)** — recursive alternative; companion file
- **Cycle detection in directed graph** — Kahn's reports it as a byproduct
- **Strongly Connected Components (Tarjan/Kosaraju)** — extends DAG decomposition to general digraphs by first contracting SCCs

## Canonical Problems
- Course Schedule (#207)
- Course Schedule II (#210)
- Alien Dictionary (#269)
- Sequence Reconstruction (#444)
- Minimum Height Trees (#310) — adapted Kahn's on undirected graph
- Parallel Courses (#1136)

<!-- FSRS
stability: 2.0
difficulty: 6.0
last_review: 2026-05-27
fsrs_due: 2026-05-28
reps: 2
lapses: 0
state: learning
-->
