# Two Pointers (Opposite Ends)

## When to Use
- You're searching over **pairs** in a linear sequence
- You can prove that one pointer is **exhausted** — every remaining pair with it fixed is strictly worse
- Often signaled by: optimizing over a pair, sorted or bounded input, width × height style formula

## Signal — what to look for
- "find a pair that satisfies X" with a sorted (or boundable) input
- "max area / min difference / closest sum" formed by *two* indices
- Width × height or min-of-two-values × span style formulas
- A safe-discard argument exists ("everything past one pointer is strictly worse")

## Template
```python
left, right = 0, len(arr) - 1
best = 0
while left < right:
    best = max(best, compute(arr, left, right))
    if arr[left] <= arr[right]:
        left += 1
    else:
        right -= 1
return best
```

## Greedy Correctness Argument
When `arr[left] <= arr[right]`: every pair `(left, x)` for `x < right` has smaller width AND height capped at `arr[left]`. None can beat the current pair. Safe to discard `left`.

This **uniqueness-of-legal-move** structure is the real signal — not just "two ends." If you can't articulate the discard proof, two pointers may be the wrong tool.

## Complexity
- Time: O(n) — each pointer moves at most n times total
- Space: O(1)

## Related Algorithms
- **Fast/Slow Pointers** — same family, but pointers move at different *rates* on the same sequence (cycle detection, midpoint)
- **Sliding Window** — both pointers move forward; window size variable
- **Binary Search** — when the discard argument is "halve the search space" rather than "advance one pointer"

## Canonical Problems
- Container With Most Water (#11)
- Trapping Rain Water (#42)
- Two Sum II (#167)
- 3Sum (#15)

<!-- FSRS
stability: 5.88
difficulty: 5.0
last_review: 2026-05-23
fsrs_due: 2026-05-30
reps: 3
lapses: 0
state: review
-->
