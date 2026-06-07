# Bottom-Up Tree Recursion (Post-Order DFS for Aggregation)

## When to Use
- The answer at a node is some **function of its children's answers**
- You're computing an **aggregate property** over the subtree (height, sum, min, max, count, validity flag)
- The natural recurrence is `f(node) = combine(f(node.left), f(node.right), node.val)`
- You don't need information *flowing down* from ancestors

## Signal — what to look for
- "Maximum depth", "minimum depth", "diameter of binary tree"
- "Sum of all paths", "subtree sum equal to X"
- "Is this tree balanced / valid BST / symmetric"
- "Lowest common ancestor"
- "Count of nodes / good nodes / leaves"
- The structure of the recurrence is "first solve children, then combine"

## Mental Model
"Bottom-up" recursion is post-order DFS: process children first, then the current node. Each call answers a question about the **subtree rooted at the current node** by composing answers from the two subtree-rooted calls below it.

## Pseudocode
1. Return a base value for the null node.
2. `left_ans = bottom_up(root.left)` — recurse on left child
3. `right_ans = bottom_up(root.right)` — recurse on right child
4. Return `combine(left_ans, right_ans, root.val)`

## Worked Example — Maximum Depth

For a single node, what is the maximum depth `x` of the subtree rooted at it? If we know the max depth `l` of the left subtree and `r` of the right subtree, then `x = max(l, r) + 1`.

```cpp
int maximum_depth(TreeNode* root) {
    if (!root) {
        return 0;                // base case: null node
    }
    int left_depth = maximum_depth(root->left);
    int right_depth = maximum_depth(root->right);
    return max(left_depth, right_depth) + 1;
}
```

## Python Template
```python
def aggregate(root):
    if not root:
        return BASE_VALUE        # e.g., 0, -1, float('-inf'), True
    left = aggregate(root.left)
    right = aggregate(root.right)
    return combine(left, right, root.val)
```

## Common Combinators
| Aggregate | Base | Combine |
|---|---|---|
| Max depth | 0 | `max(left, right) + 1` |
| Min depth | 0 (with leaf check) | `min(left, right) + 1` |
| Sum of subtree | 0 | `left + right + node.val` |
| Count nodes | 0 | `left + right + 1` |
| Balanced? | (height, bool) | check balance + propagate height |

## Tips & Pitfalls
- **Empty tree height** — a common interview convention is to define empty tree's height as -1, so a single node has height 0. Choose your convention and be consistent.
- **Multiple-condition aggregates** — e.g., "balanced" requires *both* subtrees balanced AND height difference ≤ 1. Encode this either by returning a tuple `(height, is_balanced)` or by using a sentinel value (-1) to signal failure.
- **Don't fuse with traversal-mode** — if you also need root-to-leaf path info, you may need a hybrid (top-down passes context down + bottom-up returns aggregate).

## Bottom-Up vs Top-Down
- **Bottom-up (post-order):** Combine children's results. Use when the answer depends on subtree info.
- **Top-down (pre-order):** Pass context down to children. Use when the answer depends on path-from-root info.

Bottom-up is also referred to as **DFS for trees** in many problem sets.

## Complexity
- Time: O(n) — each node visited once
- Space: O(h) recursion stack, where h = tree height (O(log n) balanced, O(n) skewed)

## Related Algorithms
- **DFS Pre-Order (Top-Down)** — for problems where info flows root-to-leaf
- **BFS Level-Order** — for per-level questions
- **Tree DP** — bottom-up where each node returns *multiple* aggregates (e.g., "best including this node" + "best excluding this node")

## Canonical Problems
- Maximum Depth of Binary Tree (#104)
- Balanced Binary Tree (#110)
- Diameter of Binary Tree (#543)
- Lowest Common Ancestor of a Binary Tree (#236)
- House Robber III (#337) — tree DP variant
- Validate Binary Search Tree (#98)

<!-- FSRS
stability: 1.0
difficulty: 5.5
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
