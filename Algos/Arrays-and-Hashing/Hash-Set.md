# Hash Set / Sequence Start Detection

## When to Use
- You need **O(1) membership testing** without caring about counts or values
- You need to **deduplicate** a collection
- You're checking "does X exist in this set?" repeatedly during a scan
- Pattern: "Sequence Start Detection" — for each candidate, check whether the predecessor is *absent* (only sequence starts trigger work)

## Signal — what to look for
- "longest consecutive sequence", "longest run of X"
- "find duplicates", "first repeat"
- "exists in set Y" / "X is/isn't in Y"
- Need O(1) membership but no count/index needed → set, not map
- Question structure: "do this for the first occurrence of each group"

## The Sequence Start Trick (Longest Consecutive Sequence)
Naive: for every number, walk upward until the chain breaks. That's O(n²) worst case.
**Trick:** only walk from a number `x` if `x - 1` is **not** in the set. Each chain is then walked exactly once across the entire algorithm → amortized O(n).

## Template — Longest Consecutive Sequence
```python
def longestConsecutive(nums):
    s = set(nums)
    best = 0
    for x in s:
        if x - 1 in s:
            continue          # not a start; will be reached from a smaller x
        length = 1
        while x + length in s:
            length += 1
        best = max(best, length)
    return best
```

## Why Amortized O(n)
Across all outer iterations, the inner `while` loop's total work is bounded by `|s|`, because each element is "extended past" at most once (only by the start of its run). Even though some outer iterations look O(k), the *total* across all iterations is O(n).

This is the classic **amortized analysis** framing: "each element is touched at most once *in total* across all inner loop executions."

## Complexity
- Time: O(n) expected — building the set is O(n); the scan with the `x - 1` guard is amortized O(n)
- Space: O(n) for the set

## Related Algorithms
- **Hash Map** — when you also need to remember positions or counts (e.g., Two Sum)
- **Union-Find** — alternative for connected-component-style consecutive grouping
- **Sorting** — naive O(n log n) approach for Longest Consecutive Sequence; less efficient

## Canonical Problems
- Longest Consecutive Sequence (#128)
- Contains Duplicate (#217)
- Happy Number (#202) — set tracks visited cycle states
- Valid Sudoku (#36) — sets per row/col/box

## Common Misstep
Reaching for a min-heap or sorted structure first when a hash set with O(1) membership is the actual right tool. **Ask first:** "Do I need order, or just membership?"

<!-- FSRS
stability: 6.6
difficulty: 4.5
last_review: 2026-05-25
fsrs_due: 2026-05-31
reps: 3
lapses: 0
state: review
-->
