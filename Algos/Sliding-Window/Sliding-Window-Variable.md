# Sliding Window (Variable Size)

## When to Use
- Problem asks for the **longest** or **shortest** contiguous subarray/substring satisfying some constraint
- Array values are **non-negative** (key restriction — negatives break monotonicity, which forces prefix-sum instead)
- The constraint can be tracked **incrementally** as the window grows or shrinks (sum, count of distinct chars, max element, etc.)
- A "budget" exists — at most k of something, no more than k distinct values, etc.

## Signal — what to look for
- "longest subarray with at most k zeros / at most k distinct characters"
- "smallest subarray with sum at least X" (positive values)
- "longest substring without repeating characters"
- "longest substring with at most one zero" (e.g., #1493)
- Constraint: positive values + longest/shortest contiguous range → almost always sliding window

## Anti-Signal — when NOT to use
- Negative numbers + subarray sum → use prefix sum + hashmap instead (window can't safely shrink)
- "Count number of subarrays with exact X" → prefix sum, not window
- Non-contiguous selection → not sliding window

## Core Mechanic
Two pointers, both moving forward. **Right** expands the window (add an element). When the constraint is violated, **left** shrinks the window until the constraint is restored. Track the best valid window seen so far.

```python
def sliding_window_variable(nums):
    count = {}   # frequency map
    left = 0
    res = 0

    for right in range(len(nums)):
        # expand window (include s[right])
        count[nums[right]] = 1 + count.get(nums[right], 0)

        # shrink window until valid
        while condition(count):   # define your condition here
            count[nums[left]] -= 1
            if count[nums[left]] == 0:
                del count[nums[left]] # if you need to
            left += 1

        # update result either in or after while loop
        res = max(res, right - left + 1)

    return res
```

## Template — Longest Subarray With at Most One Zero (LeetCode #1493 variant)
```python
def longestSubarray(nums):
    left = 0
    zeros = 0
    best = 0
    for right in range(len(nums)):
        if nums[right] == 0:
            zeros += 1
        while zeros > 1:                    # constraint violated → shrink
            if nums[left] == 0:
                zeros -= 1
            left += 1
        best = max(best, right - left + 1)
    return best
```

For #1493 specifically (must delete exactly one element), the answer is `best - 1` because the problem requires the deletion even if no zero exists.

## Template — At Most K Distinct Characters
```python
def lengthOfLongestSubstringKDistinct(s, k):
    counts = {}
    left = 0
    best = 0
    for right, c in enumerate(s):
        counts[c] = counts.get(c, 0) + 1
        while len(counts) > k:
            counts[s[left]] -= 1
            if counts[s[left]] == 0:
                del counts[s[left]]
            left += 1
        best = max(best, right - left + 1)
    return best
```

## The Stop Condition for `left`
Critical precision point: the inner `while` loop runs **as long as the constraint is violated**, not "until something becomes equal." On exit, the window is the *largest valid window ending at `right`*. The answer is the max of those across all `right`.

## Complexity
- Time: **O(n) — amortized.** Both pointers traverse the array at most once total. The inner `while` looks like O(n) per outer iteration but `left` only moves forward, so total work is O(n).
- Space: O(k) where k is the size of the auxiliary structure (hash map, set, counter)

## Related Algorithms
- **Sliding Window (fixed size)** — when window length is given (e.g., max sum of k consecutive)
- **Prefix Sum + HashMap** — for negative numbers or "exact" subarray-count problems
- **Two Pointers (opposite ends)** — different access pattern; both pointers move toward each other
- **Monotonic Deque** — for "max in sliding window" (#239) where you need the max efficiently

## Canonical Problems
- Longest Substring Without Repeating Characters (#3)
- Longest Repeating Character Replacement (#424)
- Permutation in String (#567) — fixed-size variant
- Minimum Window Substring (#76)
- Longest Subarray of 1's After Deleting One Element (#1493)
- Fruit Into Baskets (#904) — at-most-2-distinct

## Articulation Template (signal-vs-mechanism)
1. **Structural property:** "The valid windows form a *monotone family* — extending the right pointer can only keep things the same or violate the constraint, and shrinking from the left can only restore it."
2. **Why sliding window fits:** "A two-pointer scan visits each element O(1) amortized times, exploiting the monotonicity to avoid re-checking earlier windows."

<!-- FSRS
stability: 3.0
difficulty: 5.0
last_review: 2026-05-22
fsrs_due: 2026-05-25
reps: 2
lapses: 0
state: review
-->
