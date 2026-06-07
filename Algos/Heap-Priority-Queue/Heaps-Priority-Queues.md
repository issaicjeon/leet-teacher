# Heaps / Priority Queues

## When to Use
- You need to repeatedly access the **minimum (or maximum)** element of a dynamic collection
- "Top K largest / smallest / closest / most frequent" — classic heap signal
- "Process events in order of priority" — Dijkstra, A*, scheduling
- Streaming / online problems where elements arrive one at a time and you need the running min or max
- Merging k sorted lists / streams

## Signal — what to look for
- "Find the k largest / k smallest / k closest"
- "Find the median of a stream" (two heaps trick)
- "Process tasks in priority order"
- "Merge k sorted lists / arrays / streams"
- "Schedule jobs / meetings / events"
- "Shortest path with non-negative weights" (Dijkstra)
- A standard sorting solution would be O(n log n), but a heap gives O(n log k) for top-k problems

## Python `heapq` Cheat Sheet
Python's `heapq` is a **min-heap**. For max-heap behavior, negate values.

```python
import heapq

heapq.heapify(nums)           # in-place, O(n)
heapq.heappop(nums)           # removes & returns smallest, O(log n)
heapq.heappush(nums, val)     # insert, O(log n)
nums[0]                       # peek smallest (O(1))
                              # heap is NOT sorted overall — only nums[0] is guaranteed to be the min

# Max-heap via negation
heap = []
for x in values:
    heapq.heappush(heap, -x)
largest = -heapq.heappop(heap)

# Heap of (priority, payload) tuples — sorts by first element
heap = []
for key, val in d.items():
    heapq.heappush(heap, (-val, key))
top_key = heapq.heappop(heap)[1]
```

## Top K Pattern (size-k min-heap for k *largest*)
Maintain a min-heap of size k. For each incoming element: push, then pop if size exceeds k. The heap retains the k largest seen so far; its root is the kth largest.

```python
def topKLargest(nums, k):
    heap = []
    for x in nums:
        heapq.heappush(heap, x)
        if len(heap) > k:
            heapq.heappop(heap)
    return heap   # the k largest (unsorted)
```

This is **O(n log k)** — better than sorting (O(n log n)) when k is small.

## Two-Heap Pattern (Median of Stream)
Maintain a max-heap of the lower half and a min-heap of the upper half, balanced in size. The median is either the top of one heap or the average of both tops.

## Dijkstra Pattern
Use a min-heap of `(distance_so_far, node)` tuples. Pop the closest unsettled node, relax its neighbors, push updated distances. Skip stale entries on pop (lazy deletion).

## Internals
A binary heap is an array-backed complete binary tree. For node at index `i`:
- Parent: `(i - 1) // 2`
- Left child: `2 * i + 1`
- Right child: `2 * i + 2`

`heappush` does a "sift up", `heappop` swaps root with last and sifts down. Both O(log n).

## Complexity Summary
| Operation | Complexity |
|---|---|
| `heapify` | O(n) |
| `push` | O(log n) |
| `pop` | O(log n) |
| `peek` (top) | O(1) |
| Top-K from n elements | O(n log k) |
| Build sorted output | O(n log n) — equivalent to heapsort |

## Related Algorithms
- **Sorting** — when you need the full sorted output, not just the top-k
- **Quickselect** — average O(n) for "find the kth" without sorting
- **Bucket Sort** — O(n) for top-k frequent when frequencies are small integers
- **Sorted set / TreeMap** — when you also need ordered iteration or arbitrary deletion (Python: `sortedcontainers.SortedList`)
- **Monotonic Deque** — for sliding-window max/min where the window has a fixed size

## Canonical Problems
- Kth Largest Element in an Array (#215)
- Top K Frequent Elements (#347)
- Find Median from Data Stream (#295)
- Merge K Sorted Lists (#23)
- K Closest Points to Origin (#973)
- Task Scheduler (#621)
- Network Delay Time (#743) — Dijkstra
- Last Stone Weight (#1046)

<!-- FSRS
stability: 2.0
difficulty: 5.0
last_review: 2026-05-05
fsrs_due: 2026-05-08
reps: 1
lapses: 0
state: review
-->
