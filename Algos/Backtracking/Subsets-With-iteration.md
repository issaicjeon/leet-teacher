# Subsets — Iterative (Stack-Based DFS)

## When to Use
- You need all 2^n subsets, but want to **avoid recursion** (e.g., language without tail-call optimization, fear of stack overflow on deep n, or interview ask for an iterative solution)
- A more "explicit" mental model of the recursion tree, with the stack visible
- Practice converting recursive backtracking to iterative form

## Signal — what to look for
- "Generate all subsets / power set" — same trigger as the recursive version
- "Implement without recursion" or "iterative solution"
- You want to demonstrate that you can simulate the recursion stack manually

## The Trick
The recursive version's call stack is replaced by an explicit stack of `(index, current_path)` pairs. At each pop, branch into the two recursive calls (include or exclude) by pushing two new items.

## Template
```python
def subsets(self, nums: List[int]) -> List[List[int]]:
    res = []
    stack = [(0, [])]                  # (index, current path)

    while stack:
        i, path = stack.pop()
        if i == len(nums):
            res.append(path)
            continue

        # Branch 1: include nums[i] (push first → processed second)
        stack.append((i + 1, path + [nums[i]]))
        # Branch 2: exclude nums[i] (push second → processed first via LIFO)
        stack.append((i + 1, path))

    return res
```

## Why `path + [nums[i]]` (Not Mutate-and-Undo)
The recursive version mutates `curr` and undoes it. The iterative version uses **immutable concatenation** (`path + [nums[i]]`) — each stack entry holds its own snapshot. This avoids the bookkeeping of a shared mutable list at the cost of more allocations.

## Why No `.copy()` on Append
Because `path` was created via `path + [nums[i]]`, it's already a fresh list — no other stack entry shares it. Appending to `res` doesn't risk aliasing.

## Iteration Order
LIFO stack means the last-pushed branch is processed first. Above, we push "include" first and "exclude" second, so "exclude" runs first — meaning we'll see `[]` before any subsets containing `nums[0]`. To reverse, swap the push order. Either order is valid for the problem.

## Alternative Iterative Pattern — Doubling
A different, very compact iterative method: start with `[[]]`, and for each new element, double the current list of subsets by appending the element to each existing subset.

```python
def subsets_doubling(nums):
    res = [[]]
    for x in nums:
        res += [s + [x] for s in res]
    return res
```

This is slick (O(n · 2^n) time, O(n · 2^n) space) and avoids both recursion and an explicit stack. Often preferred in interviews for its brevity.

## Complexity
- Time: O(n · 2^n)
- Space: O(n · 2^n) for the stack at peak (plus output)

## Related Algorithms
- **Subsets via Recursion** — the recursive twin
- **Bit Manipulation Enumeration** — iterate `mask` from `0` to `2^n - 1`, decode to subset
- **DFS / Backtracking (general)** — this is one explicit-stack version of that family

## Canonical Problems
- Subsets (#78)
- Subsets II (#90) — needs sort-and-skip-duplicates logic added
- Generate Parentheses (#22) — different problem, similar iterative-DFS conversion
- Iterative Pre-/In-/Post-Order Traversals — same "explicit stack replaces recursion" technique

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
