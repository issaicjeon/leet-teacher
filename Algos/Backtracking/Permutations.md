# Permutations (Backtracking)

## When to Use
- Generate **all orderings** of a set of distinct elements (n! results)
- The problem explicitly asks for "all permutations" / "all arrangements"
- Each output uses **every input element exactly once**, but in a different order
- The search space is small enough for exponential enumeration (n ≤ ~10 typically)

## Signal — what to look for
- "Return all possible orderings / arrangements of nums"
- "Generate all permutations" — exact phrasing
- Output size implicitly factorial: n! results
- Constraint: small n (n ≤ 10 or so)

## Backtracking Pattern
1. Maintain a partial path `curr`.
2. If `len(curr) == len(nums)`, the path is a complete permutation → record a copy.
3. Otherwise, try each input element not yet used: append it, recurse, pop it.

The "append-recurse-pop" structure is the canonical backtracking shape: temporarily extend the partial solution, explore, then undo before trying the next branch.

## Template
```python
class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        res = []

        def dfs(curr):
            if len(curr) == len(nums):
                res.append(curr.copy())     # snapshot — list is mutated
                return

            for x in nums:
                if x not in curr:           # don't reuse an element
                    curr.append(x)
                    dfs(curr)
                    curr.pop()              # undo

        dfs([])
        return res
```

## Why `curr.copy()` Is Required
`curr` is a single list mutated throughout the recursion. Without copying, every `res` entry would be the same reference, and the final `res` would be `[[], [], ..., []]`. Always snapshot before recording.

## Performance Note: `if x not in curr`
The membership check is O(n), making the overall complexity O(n · n!). For large n this matters; replace with a `used = [False] * n` boolean array indexed by position for O(1) checks:

```python
def permute(nums):
    res = []
    used = [False] * len(nums)
    curr = []

    def dfs():
        if len(curr) == len(nums):
            res.append(curr.copy())
            return
        for i in range(len(nums)):
            if not used[i]:
                used[i] = True
                curr.append(nums[i])
                dfs()
                curr.pop()
                used[i] = False

    dfs()
    return res
```

## Complexity
- Time: O(n · n!) — n! permutations, each of length n to record (or generate)
- Space: O(n) recursion depth + O(n · n!) for output

## Variants
- **Permutations II (#47)** — input has duplicates. Sort first, then skip `nums[i]` if `nums[i] == nums[i-1]` and `nums[i-1]` was not used in the current branch (avoids repeating identical permutations)
- **Next Permutation (#31)** — generate the *next* lexicographic permutation in O(n) without enumeration
- **Kth Permutation (#60)** — pick a specific permutation by index, using factorial decomposition

## Related Algorithms
- **Subsets** — same backtracking shape but record at every node, not just leaves
- **Combinations** — order doesn't matter; index advances monotonically
- **DFS / Backtracking** — the family this belongs to
- **Bit Manipulation** — for small alphabets, a bitmask can replace `used[]`

## Canonical Problems
- Permutations (#46)
- Permutations II (#47) — handles duplicates
- Letter Combinations of a Phone Number (#17)
- N-Queens (#51) — permutation of column placements
- Beautiful Arrangement (#526)

<!-- FSRS
stability: 2.0
difficulty: 5.0
last_review: 2026-05-10
fsrs_due: 2026-05-13
reps: 1
lapses: 0
state: learning
-->
