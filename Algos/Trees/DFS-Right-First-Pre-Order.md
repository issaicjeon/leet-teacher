# DFS Right-First Pre-Order (Depth-Indexed)

## When to Use
- Per-level tree problem where you need the **first node visible from one side** at each depth (most commonly the rightmost)
- You want a DFS alternative to BFS for "right side view" / "left side view" type problems
- Need to track the answer in a flat array indexed by depth

## Signal — what to look for
- "Right Side View" / "Left Side View" / "First node at each level"
- The answer at each depth is exactly one node, determined by visit order (the first node you see on the way down on a chosen side)
- You want O(h) auxiliary space (recursion) instead of O(n) for the BFS queue

## The Trick
Walk DFS in pre-order (process root, then recurse), choosing **right child before left child**. The first time you reach depth `d`, the node you're processing is the rightmost one at that depth — because you've prioritized rightward descent.

Track depth with a counter (or the length of the result array — clever trick below).

## Template
```python
def rightSideView(root):
    res = []

    def dfs(node, depth):
        if not node:
            return
        if len(res) == depth:        # first time we reach this depth
            res.append(node.val)
        dfs(node.right, depth + 1)   # right first
        dfs(node.left, depth + 1)

    dfs(root, 0)
    return res
```

## Why `len(res) == depth` Works
`res` is filled in increasing-depth order: each depth's first visit appends one element. So `len(res)` is always equal to "the next depth that hasn't been written yet." When we reach a node at depth `d` and `len(res) == d`, it means no rightward node at this depth has been recorded yet — and because we descended right-first, *this* node is the rightmost. Append it.

If `len(res) > depth`, we've already recorded the rightmost at this depth (some sibling further right won, earlier in the recursion). Skip the append but continue recursing.

## Pre-Order vs In-Order vs Post-Order Refresher
- **Pre-order:** root → left → right (or right → left for "right-first")
  Use when the **answer at a node depends only on having visited it**, not on subtree info
- **In-order:** left → root → right (BST traversal yields sorted order)
- **Post-order:** left → right → root
  Use for **bottom-up aggregation** — children's answers must be computed first

For "first at each depth" problems, you need pre-order so that the first time you *visit* a depth is the answer.

## Complexity
- Time: O(n) — each node visited once
- Space: O(h) recursion stack
  - O(log n) for balanced trees
  - O(n) worst case for skewed trees

The result array is also O(h) (one entry per depth that has any node).

## Related Algorithms
- **BFS Level-Order** — alternative for the same class of problems; uses O(width) queue space instead of O(height) stack
- **DFS Left-First Pre-Order** — for Left Side View, just swap recursion order
- **Tree Traversal — Pre/In/Post** — the broader family these orderings belong to

## Canonical Problems
- Binary Tree Right Side View (#199)
- Binary Tree Left Side View (variant)
- Find Largest Value in Each Tree Row (#515) — same structure, different per-depth aggregator

## Articulation (signal-vs-mechanism)
1. **Structural property:** "The answer at depth d is the *first* node we encounter at that depth when descending in a chosen orientation (right-first or left-first)."
2. **Why right-first pre-order fits:** "Pre-order processes a node before its children; right-first ordering ensures the first depth-d encounter is the rightmost depth-d node."

<!-- FSRS
stability: 3.61
difficulty: 5.5
last_review: 2026-05-25
fsrs_due: 2026-05-28
reps: 2
lapses: 0
state: review
-->
