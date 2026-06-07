# BFS Multi-Source Spread (Grid)

## When to Use
- Problem describes things **spreading outward** from one or more starting points (fire, infection, rot, water rising, signal propagation)
- You need the **time / minimum number of steps** for the spread to reach all targets
- Grid is the input; "neighbors" are 4-directional (or 8-directional)
- Multiple simultaneous sources — they all start spreading at step 0

## Signal — what to look for
- "Rotting Oranges" — rot spreads to adjacent fresh oranges, find time until all rot
- "Walls and Gates" — fill each empty room with distance to nearest gate
- "01 Matrix" — distance to nearest 0 for every cell
- "Shortest Bridge" — first BFS finds island, second BFS expands until hitting the other
- "Number of steps for X to reach Y" with a grid + uniform-cost moves

The defining feature: **multiple sources spreading at the same rate**. A multi-source BFS handles all of them simultaneously, computing minimum distance for every cell in O(m·n).

## Algorithm
1. Enqueue **all source cells** initially with distance 0.
2. Run standard BFS, expanding to 4-directional unvisited neighbors.
3. Each level corresponds to one "step" of the spread; nodes processed at level k are those at distance k from the *nearest* source.
4. Stop when the queue is empty (full spread completed) or when a target condition is met.

## Template
```python
from collections import deque

def bfs_spread(grid):
    rows, cols = len(grid), len(grid[0])
    q = deque()

    # Seed all sources
    for r in range(rows):
        for c in range(cols):
            if is_source(grid, r, c):
                q.append((r, c, 0))

    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
    max_time = 0

    while q:
        r, c, t = q.popleft()
        max_time = max(max_time, t)
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and is_target(grid, nr, nc):
                grid[nr][nc] = SPREAD_MARK             # mark visited
                q.append((nr, nc, t + 1))
    return max_time
```

## The Multi-Source Trick
The reason this gives **shortest distance to nearest source** for free: BFS expands by levels. Because every source starts at distance 0 in the same queue, the first time any cell is reached, it's reached via the shortest path from *some* source — necessarily the nearest one.

If you ran BFS from each source separately and merged, you'd pay O(sources · m·n). Multi-source BFS pays O(m·n) once.

## Variants
- **Track time per level explicitly:** use the `for _ in range(len(q))` batch trick (see BFS Level-Order) instead of carrying time in the tuple
- **Multiple distinct spreaders that interact:** you may need a separate BFS per type (Shortest Bridge: separate "find island" pass from "expand outward" pass)
- **Cost-weighted spread:** if step costs vary, use Dijkstra instead of BFS

## Complexity
- Time: O(m·n) — each cell enqueued and dequeued at most once
- Space: O(m·n) — queue can hold an entire level

## Related Algorithms
- **BFS (single source)** — when there's only one starting point
- **DFS** — fine for reachability but loses the "shortest distance" guarantee
- **Dijkstra** — for non-uniform step costs
- **0-1 BFS (deque)** — when edge weights are 0 or 1
- **Bidirectional BFS** — for single-source single-target shortest path on huge graphs

## Canonical Problems
- Rotting Oranges (#994)
- 01 Matrix (#542)
- Walls and Gates (#286)
- Shortest Bridge (#934)
- As Far From Land as Possible (#1162)

```python
q = deque()
q.append((r, c))
directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
while q:
    for dr, dc in directions:
        # create new cells and do stuff
```

<!-- FSRS
stability: 1.0
difficulty: 5.5
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
