# Bucket Sort

## When to Use
- Input is **uniformly distributed** over a known range (e.g., floats in [0, 1))
- You need a **non-comparison sort** that beats the O(n log n) comparison-sort lower bound
- You're solving a "Top K Frequent" style problem and the **bucket index can encode frequency** (e.g., `buckets[freq] = [items with that freq]`) — gives O(n) selection
- Memory is cheap, and you can afford O(n + k) auxiliary space

## Signal — what to look for
- "Top K frequent elements" (use frequency as bucket index)
- "Sort an array of floats / decimals" with known range
- Input distribution hint: "uniformly distributed", "values between 0 and 1"
- The comparison-sort lower bound (Ω(n log n)) is too slow given the constraints

## Algorithm Steps (classic float-sort version)
1. Create `n` buckets (one per slot in the unit interval).
2. Place each value `x` into bucket index `⌊n · x⌋`.
3. Sort each bucket individually (insertion sort works well — each bucket is small).
4. Concatenate all buckets in order.

## Template
```python
def insertion_sort(bucket):
    for i in range(1, len(bucket)):
        key = bucket[i]
        j = i - 1
        while j >= 0 and bucket[j] > key:
            bucket[j + 1] = bucket[j]
            j -= 1
        bucket[j + 1] = key

def bucket_sort(arr):
    n = len(arr)
    buckets = [[] for _ in range(n)]

    # Place each element in a bucket
    for num in arr:
        bi = int(n * num)
        buckets[bi].append(num)

    # Sort individual buckets
    for bucket in buckets:
        insertion_sort(bucket)

    # Concatenate buckets
    index = 0
    for bucket in buckets:
        for num in bucket:
            arr[index] = num
            index += 1

arr = [0.897, 0.565, 0.656, 0.1234, 0.665, 0.3434]
bucket_sort(arr)
```

## Top-K-Frequent Variant (the LeetCode interview hit)
```python
def topKFrequent(nums, k):
    counts = {}
    for x in nums:
        counts[x] = counts.get(x, 0) + 1

    buckets = [[] for _ in range(len(nums) + 1)]
    for num, freq in counts.items():
        buckets[freq].append(num)

    res = []
    for i in range(len(buckets) - 1, 0, -1):
        for num in buckets[i]:
            res.append(num)
            if len(res) == k:
                return res
```

## Complexity
- **Average:** O(n + k) where k = number of buckets — beats comparison sort
- **Worst case:** O(n²) when all elements land in one bucket
- **Space:** O(n + k)

## Related Algorithms
- **Counting Sort** — bucket sort when keys are integers in a small range
- **Radix Sort** — extends counting/bucket sort to multi-digit keys
- **Heap (min-heap of size k)** — alternative for Top K Frequent: O(n log k) instead of O(n)
- **Quickselect** — Top K with O(n) average, but doesn't preserve frequency information

## Canonical Problems
- Top K Frequent Elements (#347)
- Top K Frequent Words (#692)
- Sort Colors (#75) — counting-sort variant with 3 buckets

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
