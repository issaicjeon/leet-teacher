# Union-Find (Disjoint Set Union, DSU)

## What it does
A data structure for tracking a partition of elements into **disjoint sets** with two operations:
- `find(x)` → returns the representative of the set containing `x`
- `union(x, y)` → merges the sets containing `x` and `y` (returns `True` if they were different sets, `False` if already in the same set)

With **path compression** and **union by rank**, each operation runs in essentially constant amortized time.

## When to Use (the signal)
- "Are X and Y in the **same group / connected component**?"
- "Merge groups", "elements joining together over time"
- Edges arrive **online / dynamically** and you need to maintain connectivity
- As a helper inside **Kruskal's MST**
- Detecting cycles in an **undirected** graph as edges are added
- "Number of provinces / connected components" after a series of merges

If the graph is **static** and you just need to count components once → DFS/BFS is simpler. Union-Find shines when merges happen **incrementally**.

## Signal Keywords
- "connected components" (especially with growing edges)
- "redundant connection / extra edge"
- "accounts merge", "friend circles", "provinces"
- "are they in the same group?", "smallest string connected to ..."
- Detecting a cycle as edges are added one by one

## Signal vs. Mechanism
**Signal:** "Dynamic connectivity — group membership that changes as we add relationships."
**Mechanism:** A forest of trees where each node points to a parent; the root represents the set. `find` walks up; `union` links one root under another.
The two optimizations (**path compression** + **union by rank/size**) together give the magical near-O(1) amortized cost.

## Template (Python)
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n + 1))
        self.rank = [0] * (n + 1)

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        # union by rank: attach shorter tree under taller
        if self.rank[px] < self.rank[py]:
            self.parent[px] = py
        elif self.rank[px] > self.rank[py]:
            self.parent[py] = px
        else:
            self.parent[py] = px
            self.rank[px] += 1
        return True
```

### Variant: union by size (also valid)
Some templates track `size[]` instead of `rank[]` and attach the smaller tree under the larger root. Same complexity, slightly easier to reason about ("the root knows how many nodes it represents").

## Why the Optimizations Matter
- **Without optimizations:** find/union could be O(n) — a chain of unions can build a tall tree.
- **Path compression alone:** flattens the tree on every `find`.
- **Union by rank/size alone:** keeps tree height ≤ log n.
- **Both together:** O(α(n)) amortized — α is the inverse Ackermann function, which is ≤ 4 for any input size you'll ever see in practice. **Effectively constant.**

## Complexity
- **Time:** `O(α(n))` ≈ `O(1)` per `find` / `union`, amortized
- **Space:** `O(n)` for `parent` and `rank` arrays
- Building a structure for `m` operations on `n` elements: `O((n + m) · α(n))`

## Common Pitfalls
- **Forgetting path compression** — works correctly but degrades to O(log n) or worse per op.
- **Using `union(x, y)` instead of `union(find(x), find(y))`** when you intended to merge specific roots — your template above is fine because it calls `find` internally.
- **Off-by-one with `n + 1`** sizing — pick one convention (0-indexed or 1-indexed) and stick to it.
- **Iterative vs recursive `find`** — recursive is cleaner but can hit Python recursion limits on adversarial inputs (~10⁴ deep chain). Use iterative `find` if you suspect this.

### Iterative `find` (safer for huge inputs)
```python
def find(self, x):
    root = x
    while self.parent[root] != root:
        root = self.parent[root]
    # path compression: make every node on the path point to root
    while self.parent[x] != root:
        self.parent[x], x = root, self.parent[x]
    return root
```

## Related Algorithms
- **Kruskal's MST** — uses Union-Find to detect cycles when adding the next-cheapest edge
- **DFS/BFS connected components** — alternative for static connectivity
- **Tarjan's offline LCA** — uses Union-Find
- **Weighted Union-Find** — extension for tracking relations like ratios/distances between elements (e.g., #399 Evaluate Division)

## Canonical Problems
- #547 Number of Provinces — classic component count
- #684 Redundant Connection — detect the cycle-creating edge
- #1319 Number of Operations to Make Network Connected
- #721 Accounts Merge — merge by shared emails
- #128 Longest Consecutive Sequence — alternative solution via Union-Find
- #399 Evaluate Division — weighted Union-Find variant
- #685 Redundant Connection II (directed graph variant)

<!-- FSRS
stability: 2.7
difficulty: 5.8
last_review: 2026-05-22
fsrs_due: 2026-05-29
reps: 1
lapses: 0
state: review
-->

## Session Notes
- **2026-05-09 — first introduction.** Surfaced as the alternative algorithm to DFS on Number of Provinces (#547). User completed the DFS solve cleanly, then was introduced to Union-Find as a new tool for dynamic-connectivity problems. Walked through the parent-array model, `find` (walk up to root), and `union` (repoint one root to the other). Did not trace the example or apply it to #547 — session ended after introduction. Next session: trace `union(0,1), union(2,3), union(1,3)` step-by-step on a 5-element parent array, then code Union-Find from scratch and apply to #547.
- **2026-05-22 — first applied use, Redundant Connection (#684).** Named Union-Find as the optimal algorithm on first try. Wrote a clean, idiomatic, correct implementation from scratch with **both optimizations** applied unprompted: recursive `find` with path compression (`self.parent[x] = self.find(self.parent[x])`), and `union` with rank-based tie-breaking. Return-False-on-cycle pattern used as the cycle detector for the redundant edge. Correctly sized arrays as `n+1` for 1-indexed nodes. Complexity stated as O(n) time / O(n) space — canonical formula; α(n) precision added by coach. **Rated Easy.** State graduated new → review (skipped learning). Significant improvement over 2026-05-09 where the algorithm was only conceptually introduced — full template applied correctly two weeks later with no template peek.
