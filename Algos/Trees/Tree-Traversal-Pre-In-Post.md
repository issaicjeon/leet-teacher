# Tree Traversal — Pre / In / Post Order

## What They Are
Three depth-first orderings of a binary tree, distinguished by **when the root is processed relative to its children**:

| Order | Sequence | Root processed |
|---|---|---|
| Pre-order  | **root** → left → right | *before* children |
| In-order   | left → **root** → right | *between* children |
| Post-order | left → right → **root** | *after* children |

(Mirror variants — right-first — are equally valid; just swap left/right.)

## When to Use Which

### Pre-order — "process on the way down"
- The answer at a node depends only on **visiting it**, not on its subtree
- You're recording **path-from-root** information
- "Serialize a tree" — pre-order makes deserialization natural
- "First node at each depth" — pre-order with depth counter (Right Side View, Left Side View)
- Building a copy of a tree

### In-order — "left, me, right"
- **BST queries** — in-order traversal of a BST yields nodes in **sorted order**
- "Kth smallest in a BST" (#230) — count nodes during in-order traversal
- "Validate BST" (#98) — in-order should produce a strictly increasing sequence
- "Recover BST" — find swapped pair via in-order

### Post-order — "process on the way up"
- The answer at a node is a **function of its children's answers** (aggregation)
- "Maximum depth", "diameter", "balanced?", "sum of subtree" → all post-order
- "Lowest common ancestor" — recurse into children, then decide at the root
- Tree DP — children's DP values combined at the parent
- Deletion of a tree (free children before freeing parent)

## Operational Memory Aid
> **Pre = root first** (writing as you descend)
> **In = root middle** (reading sorted order from a BST)
> **Post = root last** (combining children's answers)

If you can state in one sentence "when does the root get processed" for each name, you've linked the names to the operational meaning. The names alone are inert; the linkage is what unlocks them.

## Recursive Templates
```python
def preorder(node):
    if not node: return
    visit(node)
    preorder(node.left)
    preorder(node.right)

def inorder(node):
    if not node: return
    inorder(node.left)
    visit(node)
    inorder(node.right)

def postorder(node):
    if not node: return
    postorder(node.left)
    postorder(node.right)
    visit(node)
```

## Iterative Templates (using a stack)
**Pre-order iterative:**
```python
def preorder_iter(root):
    if not root: return []
    stack, res = [root], []
    while stack:
        node = stack.pop()
        res.append(node.val)
        if node.right: stack.append(node.right)   # push right first so left pops first
        if node.left:  stack.append(node.left)
    return res
```

**In-order iterative:**
```python
def inorder_iter(root):
    stack, res = [], []
    curr = root
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        res.append(curr.val)
        curr = curr.right
    return res
```

**Post-order iterative:** (reverse of "modified pre-order: root → right → left")
```python
def postorder_iter(root):
    if not root: return []
    stack, res = [root], []
    while stack:
        node = stack.pop()
        res.append(node.val)
        if node.left:  stack.append(node.left)
        if node.right: stack.append(node.right)
    return res[::-1]
```

## Decision Heuristic
Ask yourself two questions:
1. **Does the answer at a node depend on subtree info?** → Post-order (bottom-up).
2. **Does it only depend on path-from-root?** → Pre-order (top-down).
3. **Is this a BST and you want sorted order?** → In-order.

If you can answer this before coding, you won't accidentally use post-order where pre-order is needed (or vice versa).

## Complexity (all three)
- Time: O(n)
- Space: O(h) for recursion or explicit stack

## Related Algorithms
- **BFS Level-Order** — orthogonal traversal style (by depth, not by depth-first ordering)
- **Bottom-Up Tree Recursion** — synonym for post-order DFS aggregation
- **DFS Right-First Pre-Order** — pre-order with right-before-left for rightmost-per-depth problems

## Canonical Problems
- Binary Tree Pre-/In-/Post-Order Traversal (#144, #94, #145)
- Validate BST (#98) — in-order
- Kth Smallest in BST (#230) — in-order
- Construct Binary Tree from Pre-order and In-order (#105) — uses both orderings together
- Diameter of Binary Tree (#543) — post-order
- Right Side View (#199) — pre-order, right-first

<!-- FSRS
stability: 4.44
difficulty: 6.3
last_review: 2026-05-24
fsrs_due: 2026-05-29
reps: 2
lapses: 0
state: review
-->
