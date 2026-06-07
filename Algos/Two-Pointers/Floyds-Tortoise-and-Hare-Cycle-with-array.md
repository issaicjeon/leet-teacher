# Floyd's Tortoise and Hare — Cycle Detection on an Array

## When to Use
- Array of integers in `[1, n]` of length `n+1`, and the problem asks you to find the **duplicate** value
- O(1) extra space required, and you cannot modify the input (rules out hash set and sorting)
- The "value as pointer" trick applies: treat each `nums[i]` as an index pointing to the next node — duplicates create a cycle

## Signal — what to look for
- "find the duplicate number" with constraints `nums[i] ∈ [1, n]` and `len(nums) == n+1`
- "do it in O(1) space without modifying the array"
- Pigeonhole reasoning: n+1 numbers in [1, n] → at least one repeats
- The phrase "you must use only constant extra space" rules out the obvious approaches

## Why It Works
View `nums` as a function `f: i → nums[i]`. Starting at index 0 and repeatedly applying `f` creates a sequence. Because some value `d` repeats, two distinct indices map to `d` — meaning the sequence eventually loops, and the loop's entry point is exactly the duplicate value.

This reduces the problem to **finding the start of a cycle** in a linked list, solvable by Floyd's two-phase algorithm.

## Template
```python
def findDuplicate(self, nums: List[int]) -> int:
    # Phase 1: Find intersection point in the cycle
    slow = nums[0]
    fast = nums[0]
    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break

    # Phase 2: Find entrance to the cycle (the duplicate)
    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow
```

## The Two Phases — Why Reset Works
- **Phase 1:** Slow moves 1 step, fast moves 2. They must meet inside the cycle.
- **Phase 2:** Reset slow to start; move both at speed 1. They meet at the cycle entry.

The proof: let `μ` = distance from start to cycle entry, `λ` = cycle length, `k` = distance from entry to meeting point. The meeting condition (2 · slow_dist = fast_dist mod λ) implies `μ ≡ -k mod λ`. So advancing slow `μ` steps from the start, and advancing fast `μ` steps from the meeting point, both land on the cycle entry.

## Complexity
- Time: O(n) — both phases linear in the cycle traversal length
- Space: O(1) — two integer indices

## Related Algorithms
- **Linked List Cycle II (#142)** — same algorithm, applied to a real linked list rather than a value-as-pointer array
- **Detect cycle (#141)** — Phase 1 only — no need for cycle entry
- **Hash Set** — O(n) space alternative, simpler but disallowed by problem constraints
- **Binary Search on count** — alternative O(n log n) approach for Find Duplicate Number

## Canonical Problems
- Find the Duplicate Number (#287)
- Linked List Cycle II (#142)

<!-- FSRS
stability: 1.7
difficulty: 6.5
last_review: 2026-05-27
fsrs_due: 2026-05-30
reps: 1
lapses: 0
state: review
-->
