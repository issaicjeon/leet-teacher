# Connected Components on an Implicit Grid Graph (DFS)

## When to Use
- Problem describes counting "regions / groups / clusters / circles / islands / chunks"
- Input is an **implicit graph**: a 2D grid, an adjacency matrix, or a structure where adjacency is defined by a rule (same row/col, shared attribute, etc.)
- The answer is the **count** (or per-component property) of **connected components**
- Input is **static** — all edges/cells known up front (if dynamic, use Union-Find instead)

## Signal — what to look for
- "Count islands / regions / clusters / provinces / connected groups"
- 2D grid input where adjacency is defined as 4- or 8-directional neighbors
- Adjacency expressed via a matrix, edge list, or shared-attribute rule
- Answer is the count (or sum of per-component values) of connected components
- Input is static (no insertions/deletions over time)

**Trigger sentence:** "I can use this because the input defines an implicit graph (nodes = X, edges = Y) and the answer is the count of connected components."

## Core Pattern
1. Iterate over every cell/node in the input.
2. When you find an unvisited "active" cell (e.g., land), launch DFS from it.
3. The DFS exhausts the entire component — marking every cell as visited.
4. After DFS returns, increment the component counter.
5. Subsequent outer-loop visits to cells in that component see them as visited and skip.

**Visited tracking trick (grid problems):** mutate the grid in place
(e.g., `'1'` → `'0'`). Saves O(m·n) auxiliary space vs. a separate visited set,
and lets a single guard handle out-of-bounds + water + already-visited.

## Template (Python, 4-directional grid)
```python
class Solution:
    def numIslands(self, grid):
        if not grid:
            return 0
        count = 0
        for i in range(len(grid)):
            for j in range(len(grid[0])):
                if grid[i][j] == "1":
                    self.dfs(grid, i, j)
                    count += 1
        return count

    def dfs(self, grid, r, c):
        if (r < 0 or c < 0 or r >= len(grid) or c >= len(grid[0])
                or grid[r][c] != "1"):
            return
        grid[r][c] = "0"  # mark visited
        self.dfs(grid, r - 1, c)
        self.dfs(grid, r + 1, c)
        self.dfs(grid, r, c - 1)
        self.dfs(grid, r, c + 1)
```

## Why It's Correct
- Each component is entered exactly once (first unvisited cell triggers DFS).
- DFS guarantees all cells reachable from the entry point are visited and marked.
- Counter increments exactly once per component → total count is correct.

## Decision Tree — DFS vs BFS vs Union-Find
```
Static input + just need count?     → DFS (simplest) or BFS
Need shortest path within group?    → BFS
Edges/cells arrive dynamically?     → Union-Find
Need per-component property
  (size, color, member list)?       → DFS or BFS
Recursion depth risk (huge grid)?   → BFS (iterative)
```

## Complexity
- **Time:** O(m·n) — each cell visited at most twice (outer scan + recursion)
- **Space:** O(m·n) worst case — recursion stack equals largest component size

## Common Disguises
- **Grid:** #200 Number of Islands, #695 Max Area of Island, #130 Surrounded Regions
- **Adjacency matrix:** #547 Number of Provinces (cities × cities, M[i][j]=1)
- **Edge list / shared attribute:** #721 Accounts Merge (emails connected by shared email)
- **Geometric:** #947 Most Stones Removed (stones in same row/col are connected)

## Gotchas
- **Don't claim O(1) space.** Recursion stack scales with input.
- **Don't claim "linear."** Two-dimensional input → say O(m·n).
- **Mutation may not be allowed.** If interviewer disallows modifying input, use a separate `visited` set — adds O(m·n) explicit space.
- **Recursion limit.** In Python, deep recursion (>~1000) hits the default limit. For huge grids, switch to BFS (iterative).

## Related Algorithms
- **BFS on grid** — same problem, iterative; better for huge grids
- **Union-Find** — necessary when edges arrive dynamically
- **DFS for cycle detection** — same traversal, different goal

<!-- FSRS
stability: 2.0
difficulty: 5.0
last_review: 2026-05-22
fsrs_due: 2026-05-25
reps: 1
lapses: 0
state: learning
-->
