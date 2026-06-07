# Subsets — Backtracking by Include/Exclude

## When to Use
- Generate **all 2^n subsets** of a collection
- Problem asks for the "power set" or "all combinations"
- The decision at each element is a clean binary choice: **include it or skip it**
- n ≤ ~20 (otherwise 2^n becomes infeasible)

## Signal — what to look for
- "Return all subsets" / "return the power set"
- "All combinations" without a fixed length k (if length is fixed, this is the Combinations variant)
- Decision per element feels binary: in/out, take/leave, use/don't-use
- 2^n output size acceptable given constraints

## The Two-Branch Recursion
For each index `i`, two choices:
1. **Include** `nums[i]` in the current path → recurse to `i+1`, then undo
2. **Exclude** `nums[i]` → recurse to `i+1` directly

When `i == len(nums)`, the path is a complete subset → record a copy.

This is a **binary recursion tree** of depth n with 2^n leaves — each leaf corresponds to one subset.

## Template
```python
def subsets(self, nums: List[int]) -> List[List[int]]:
    res = []
    curr = []

    def dfs(i):
        if i == len(nums):
            res.append(curr.copy())
            return

        # Branch 1: include nums[i]
        curr.append(nums[i])
        dfs(i + 1)
        curr.pop()

        # Branch 2: exclude nums[i]
        # If there's a difference between subset variants (e.g., dedup), the branch logic goes here
        dfs(i + 1)

    dfs(0)
    return res
```

## Alternative — "For-Loop" Backtracking
Same problem, different pattern: loop from index `i` onward, optionally including each element. Records at every level (not just leaves).

```python
def subsets(nums):
    res = []
    curr = []
    def dfs(start):
        res.append(curr.copy())     # record at every node
        for i in range(start, len(nums)):
            curr.append(nums[i])
            dfs(i + 1)
            curr.pop()
    dfs(0)
    return res
```

Both produce 2^n subsets. The include/exclude version makes the binary decision explicit; the for-loop version generalizes to "k-combinations" by adding `if len(curr) == k: record; return`.

## Why `curr.copy()`
`curr` is a single list mutated across the recursion tree. Without copying, every appended entry would be the same reference and the final `res` would all point to the same (eventually empty) list.

## Subsets II — Handling Duplicates (#90)
Sort the input. In the for-loop version, skip `nums[i]` if `i > start` and `nums[i] == nums[i-1]` — this prevents enumerating the same subset twice via two equal elements at the same position.

## Complexity
- Time: O(n · 2^n) — 2^n subsets, each up to length n to copy
- Space: O(n) recursion + O(n · 2^n) output

## Related Algorithms
- **Combinations (k-subsets)** — same pattern with a length filter
- **Permutations** — order matters; uses `used[]` flags
- **Subsets via iteration** — non-recursive variant using a stack or doubling
- **Bit Manipulation** — enumerate 0..2^n-1 and use the binary representation as a mask
- **DFS / Backtracking** — the family this belongs to

## Canonical Problems
- Subsets (#78)
- Subsets II (#90) — handles duplicates
- Combinations (#77) — fixed-length subsets
- Combination Sum (#39, #40) — subsets satisfying a target

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: 2026-05-06
fsrs_due: 2026-05-09
reps: 0
lapses: 0
state: new
-->
