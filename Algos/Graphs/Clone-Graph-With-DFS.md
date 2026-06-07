# Clone Graph (DFS / Recursive)

## When to Use
- Problem says "**deep copy** an undirected/directed graph"
- You're comfortable with recursion and the graph isn't pathologically deep
- You prefer the concise recursive expression of "clone this node, then clone all its neighbors"

## Signal — what to look for
- "Return a deep copy / clone of the graph"
- The node class has a `val` field and a `neighbors` list (LeetCode #133 signature)
- You want a 10-line solution rather than the ~15-line BFS version

## The Trick
Same `original_node → cloned_node` map as the BFS version, but use recursion. The map acts as a memoization cache: if a node has already been cloned (it's in the map), return the cached clone immediately — this is what breaks cycles and avoids infinite recursion.

## Template
```python
class Solution:
    def cloneGraph(self, node: Optional['Node']) -> Optional['Node']:
        if not node:
            return None
        d = {}

        def dfs(node):
            if node in d:
                return d[node]                    # base case: already cloned
            d[node] = Node(node.val)              # create clone before recursing
            for n in node.neighbors:
                d[node].neighbors.append(dfs(n))
            return d[node]

        return dfs(node)
```

## Critical Order — Create Clone Before Recursing
The line `d[node] = Node(node.val)` happens **before** we recurse into neighbors. This is essential: if a neighbor's recursion comes back to this node (cycle), the cache hit `d[node]` returns the (still-incomplete) clone, breaking the cycle.

If you instead wrote `for n in node.neighbors: dfs(n); finally d[node] = Node(...)`, a cycle would loop forever — `node` wouldn't be in `d` when the recursion returned to it.

This is a classic "register the placeholder before recursing" pattern, also seen in:
- Memoizing recursive DP that may re-encounter a state
- Topological sort with the 3-state coloring
- Tarjan's SCC algorithm

## Why It Handles Cycles
Each node is created in `d` exactly once (first visit). Subsequent visits short-circuit on the `if node in d` check. Edges are appended only during the first visit, so the cloned graph mirrors the original exactly.

## Complexity
- Time: O(V + E)
- Space: O(V) for the map + O(V) recursion stack

## DFS vs BFS for Clone Graph
| Aspect | DFS | BFS |
|---|---|---|
| Code | More concise | Slightly more code |
| Stack depth | O(V) recursion — risk on deep graphs | Iterative — no recursion concern |
| Graph traversal order | Depth-first | Level-by-level |
| Correctness | Same | Same |

For LeetCode-sized inputs (up to ~100 nodes), DFS is fine and more readable. For huge graphs in production, prefer BFS.

## Related Algorithms
- **Clone Graph (BFS)** — iterative twin
- **Memoized recursion / DP** — same "cache before recursing" pattern
- **DFS general traversal** — clone graph is one application

## Canonical Problems
- Clone Graph (#133)
- Copy List with Random Pointer (#138) — same memoization trick
- Clone N-ary Tree (#1490)

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
