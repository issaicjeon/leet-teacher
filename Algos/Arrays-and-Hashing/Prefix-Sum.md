# Prefix Sum (and Prefix Sum + HashMap)

## When to Use
- The problem is about **subarray sums** (range sum, count of subarrays with target sum, equilibrium index)
- You need O(1) range sum queries on a static array
- Input may contain **negative numbers** — sliding window doesn't work for arbitrary signs
- "Count number of subarrays with exact sum k" → Prefix Sum + HashMap (O(n))

## Signal — what to look for
- "subarray sum equals k", "number of subarrays with sum X"
- "range sum query", "sum from index i to j"
- "find equilibrium index" / "pivot index"
- Negative values present + subarray question → almost always prefix sum (sliding window fails)
- Constant-time updates not required (dynamic = use Fenwick / Segment Tree instead)

## Decision Tree
```
Is the problem about subarrays?
    |
    ├── Yes
    |     |
    |     ├── Contains negative numbers?
    |     |       └── Prefix Sum
    |     |
    |     ├── Count subarrays with exact sum?
    |     |       └── Prefix Sum + HashMap
    |     |
    |     └── Only positives + longest/shortest?
    |             └── Sliding Window
    |
    └── No
          └── Probably not prefix sum
```

## Template — Build Prefix Array
```python
def prefix_sum(nums):
    arr = [0] * len(nums)
    arr[0] = nums[0]
    for i in range(1, len(arr)):
        arr[i] = arr[i - 1] + nums[i]
    return arr
```

**Range query:** `sum(L..R) = prefix[R] - prefix[L-1]`

Example: `nums = [2, 4, 1, 6, 3]`, prefix = `[2, 6, 7, 13, 16]`
- `sum(1..3) = 4 + 1 + 6 = 11`
- `prefix[3] - prefix[0] = 13 - 2 = 11` ✓

## Template — Prefix Sum + HashMap (Subarray Sum Equals K)
```python
def prefix_sum_with_map(nums, k):
    count = {0: 1}        # critical: empty prefix has sum 0, occurring once
    prefix = 0
    res = 0
    for i in nums:
        prefix += i
        if prefix - k in count:
            res += count[prefix - k]
        count[prefix] = 1 + count.get(prefix, 0)   # update AFTER lookup
    return res
```

**Two critical details:**
1. `{0: 1}` initialization handles subarrays starting at index 0
2. The map update **must come after** the lookup — otherwise you'd count a subarray of length 0 (when `k == 0`)

## Complexity
- **Build:** O(n) time, O(n) space
- **Range query:** O(1) per query after build
- **Subarray-sum-equals-k:** O(n) time, O(n) space

## Related Algorithms
- **Sliding Window** — better when array is all positive and you need longest/shortest subarray
- **Fenwick Tree / Segment Tree** — when array gets updates between queries
- **Prefix XOR** — same trick for XOR-based subarray problems
- **2D Prefix Sum** — for sub-matrix sum queries (Range Sum Query 2D)

## Canonical Problems
- Range Sum Query - Immutable (#303)
- Subarray Sum Equals K (#560)
- Continuous Subarray Sum (#523)
- Contiguous Array (#525) — prefix sum trick on +1/-1 transformation
- Find Pivot Index (#724)

<!-- FSRS
stability: 3.3
difficulty: 4.0
last_review: 2026-05-22
fsrs_due: 2026-05-25
reps: 2
lapses: 0
state: review
-->
