# Clone Graph (BFS)

## When to Use
- Problem says "**deep copy** an undirected/directed graph" — every node and every edge must be duplicated
- You need to handle **cycles** in the graph (a naive recursive clone would loop forever)
- You want an iterative traversal — no recursion limit concerns

## Signal — what to look for
- "Return a deep copy / clone of the graph"
- The node class has a `val` field and a `neighbors` list (LeetCode #133 signature)
- Graph may be cyclic — must handle via visited/copy mapping

## The Trick
Maintain a **`original_node → cloned_node` map**. The map serves dual purpose:
1. Acts as a "visited" check — if a node is in the map, it's already been cloned
2. Stores the cloned counterpart so neighbors can wire up to the right object

For each original node visited:
1. Ensure its clone exists in the map (create if missing)
2. For each neighbor, ensure that neighbor's clone exists in the map
3. Append the neighbor's clone to the current clone's `neighbors` list

## Template
```python
from collections import deque

class Solution:
    def cloneGraph(self, node: Optional['Node']) -> Optional['Node']:
        if not node:
            return None

        q = deque([node])
        d = {node: Node(node.val)}    # original → clone

        while q:
            curr = q.popleft()
            for n in curr.neighbors:
                if n not in d:
                    q.append(n)
                    d[n] = Node(n.val)
                d[curr].neighbors.append(d[n])
        return d[node]
```

## Why BFS (vs DFS)
- **Iterative** — no recursion-stack overflow on large graphs
- Easier to reason about visited-tracking when the graph has cycles
- DFS is also valid (see companion file `Clone-Graph-With-DFS.md`); choose based on personal preference and recursion-depth concerns

## Critical Detail — Don't Re-Wire on Re-Visit
The `if n not in d` check ensures we **only enqueue** a neighbor when we first see it. The clone-creation also happens only at first sight. But every time we visit `curr`, we iterate its full neighbors list and append the corresponding clones to `d[curr].neighbors` — this is what builds the full edge set.

This implies a subtle correctness consideration: each edge (u, v) will be seen twice (once when visiting u, once when visiting v). For an undirected graph that's exactly right — both `d[u].neighbors` and `d[v].neighbors` get the appropriate clone appended. If the input graph has duplicate edges, you'd inherit those duplicates.

## Complexity
- Time: O(V + E) — visit every node, every edge once during enumeration of neighbors
- Space: O(V) for the map and queue

## Related Algorithms
- **Clone Graph (DFS)** — recursive twin; same logic, different traversal style
- **BFS / DFS general traversal** — clone graph is a specific application
- **Hash Map** — the `d` dict is the central tool — without it, cycles cause infinite loops

## Canonical Problems
- Clone Graph (#133)
- Copy List with Random Pointer (#138) — analogous trick on a linked list with extra random links
- Clone N-ary Tree (#1490)

<!-- FSRS
stability: 1.0
difficulty: 5.5
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
