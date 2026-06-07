# BFS Level-Order Traversal

## When to Use
**Signal triad:**
1. Tree input (or DAG with depth)
2. Per-level computation — the answer decomposes by depth
3. One node, one aggregate, or one collection per level in the output

If all three hold → BFS with `for _ in range(len(q))` batch trick.

## Signal — what to look for
- Rightmost / leftmost node at each level (#199 Right Side View, similar Left Side View)
- Average / sum / max / min per level (#637, #515)
- Zigzag traversal (#103) — needs explicit level boundaries to reverse alternating levels
- "All nodes at depth k"
- Shortest path in unweighted graph (closest analogue: BFS by edge-distance)
- Connect Next Right Pointer (#116)

**Anti-signal:** if the answer needs root-to-leaf paths or subtree aggregates, DFS is more natural.

## Core Mechanic
```python
from collections import deque

def bfs_per_level(root):
    if not root:
        return []
    q = deque([root])
    res = []
    while q:
        level_size = len(q)             # snapshot — critical
        for i in range(level_size):     # process one level as a batch
            node = q.popleft()
            # ... per-node logic; track i==0 for "first", i==level_size-1 for "last" ...
            if node.left:  q.append(node.left)
            if node.right: q.append(node.right)
    return res
```

**The key invariant:** `len(q)` snapshot at the start of each outer iteration = exact count of nodes at the current depth. Children enqueued during the inner loop belong to the *next* level and won't be touched this iteration.

## Right Side View — two equivalent strategies
1. **Right-before-left enqueue + take `i==0`:** queue at each level is sorted right→left, so first dequeued is rightmost.
2. **Left-before-right enqueue + take `i==level_size-1`:** standard order, last dequeued is rightmost.

Both O(n) time, O(n) space. Pick whichever reads cleaner.

## Complexity
- **Time:** O(n) — each node enqueued and dequeued exactly once, constant work per node.
- **Space:** O(n) — queue's peak size is the **widest level** of the tree. For a balanced tree the bottom level holds ~n/2 nodes → O(n). For degenerate skewed trees the queue stays small but the result array can grow to O(n). Either way, O(n) auxiliary.

## Common Mistakes
- Forgetting to snapshot `len(q)` before the inner loop — if you read `len(q)` mid-loop, it's already grown with the next level's nodes, and your batches drift.
- Forgetting the empty tree case (`if not root: return []`).
- Confusing "level" with "depth from a specific node" — BFS levels are always from the BFS source.

## Articulation Template (for the signal-vs-mechanism muscle)
1. **Structural property:** "The answer at each depth depends on [one node / an aggregate of all nodes] per level."
2. **Why BFS fits:** "BFS groups nodes by depth into discrete batches, so I can compute the per-level answer at the level boundary without extra bookkeeping."

## Related Algorithms
- **DFS with depth counter** — alternative for some per-level problems (Right Side View can be DFS pre-order with depth)
- **BFS for shortest path** — same algorithm applied to graphs for shortest-edge-distance
- **Bottom-Up Tree (post-order DFS)** — when the answer is a subtree aggregate, not a per-level aggregate

## Canonical Problems
- Binary Tree Right Side View (#199)
- Binary Tree Level Order Traversal (#102)
- Average of Levels in Binary Tree (#637)
- Maximum Width of Binary Tree (#662)
- Binary Tree Zigzag Level Order Traversal (#103)
- Populating Next Right Pointers (#116, #117)

<!-- FSRS
stability: 2.0
difficulty: 5.0
last_review: 2026-05-22
fsrs_due: 2026-05-25
reps: 1
lapses: 0
state: learning
-->
