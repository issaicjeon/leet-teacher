# Binary Search

## When to Use
- Input is **sorted** (or monotonic in some property)
- You can construct a **monotonic predicate** `f(x)` such that `f` flips from False to True (or vice versa) at exactly one point — even if the input itself isn't sorted
- O(log n) is required by the constraints (n ~ 10^9, multiple queries)
- Search space is a contiguous range of integers (or a sorted array of values)

## Signal — what to look for
- "Sorted array" + "find target" or "find position" → standard binary search
- "Find the smallest / largest X such that condition" → binary search on answer space
- Constraints with very large numbers (10^9, 10^18) where O(n) is too slow
- "Rotated sorted array" / "mountain array" — sorted-ish with a known structure
- Two sorted arrays + median/kth → binary search on partition

## Decision Tree
```
Is the input sorted or monotonic?
    |
    ├── Yes
    |     |
    |     ├── Searching for value?
    |     |       └── Binary Search
    |     |
    |     ├── Searching for first/last position?
    |     |       └── Binary Search (boundaries)
    |     |
    |     └── Searching for minimum valid answer?
    |             └── Binary Search on answer space
    |
    └── No
          |
          ├── Can we create a monotonic condition?
          |       └── Binary Search on answer
          |
          └── Otherwise → not binary search
```

The signal is **monotonic predicate**, not just "sorted array." Koko Eating Bananas (#875) has no sorted input — the predicate `canFinishWithSpeed(k)` is monotonic in `k`, which is what makes binary search apply.

## Template — Standard Binary Search
```python
def search(self, nums: List[int], target: int) -> int:
    start, end = 0, len(nums) - 1
    while start <= end:
        mid = start + (start + end) // 2
        if nums[mid] > target:
            end = mid - 1
        elif nums[mid] < target:
            start = mid + 1
        else:
            return mid
    return -1
```

## Template — Find First True (binary search on predicate)
```python
def first_true(lo, hi, predicate):
    # invariant: predicate(hi) is True, predicate(lo - 1) is False
    while lo < hi:
        mid = (lo + hi) // 2
        if predicate(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

## Common Gotchas
- **Integer overflow on `(start + end) // 2`** in languages with bounded ints (use `start + (end - start) // 2`)
- `<=` vs `<` in the loop condition: use `start <= end` when both bounds are inclusive and you may need to compare a boundary; use `start < end` when narrowing to a single answer
- Off-by-one on `end = mid` vs `end = mid - 1` — depends on whether `mid` is still a candidate

## Variants
- **Binary search on partition (two arrays)** — Median of Two Sorted Arrays (#4). Search the partition position; valid cut requires `L1 ≤ R2 AND L2 ≤ R1`
- **Binary search on rotated sorted array** — at each step, identify which half is still sorted
- **Binary search on answer space** — Koko Eating Bananas (#875), Capacity to Ship Packages, Split Array Largest Sum

## Complexity
- Time: O(log n) per search
- Space: O(1) iterative, O(log n) recursive

## Related Algorithms
- **Linear Scan** — O(n) baseline; replaced by binary search when constraints demand
- **Two Pointers** — also exploits monotonicity, but in a different shape (pair search vs. point search)
- **Ternary Search** — for unimodal functions, not monotonic ones

## Canonical Problems
- Binary Search (#704)
- Search a 2D Matrix (#74)
- Koko Eating Bananas (#875)
- Find Minimum In Rotated Sorted Array (#153)
- Search In Rotated Sorted Array (#33)
- Median of Two Sorted Arrays (#4) — partition variant

## Articulation Template (signal-vs-mechanism)
1. **Structural property:** "There is a *monotonic predicate* on the search space — once it becomes True at value k, it remains True for all values ≥ k (or ≤ k)."
2. **Why binary search fits:** "Each comparison eliminates half of the remaining candidates, giving O(log n)."

<!-- FSRS
stability: 5.02
difficulty: 6.0
last_review: 2026-05-23
fsrs_due: 2026-05-30
reps: 3
lapses: 0
state: review
-->
