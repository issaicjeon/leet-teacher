# Boyer-Moore Majority Vote

## When to Use
- You need to find the **majority element** (an element appearing more than ⌊n/2⌋ times) in a sequence
- You need O(1) extra space — a hash map count would be O(n) space
- Input may be unsorted; sorting + middle-pick (O(n log n)) is too slow

## Signal — what to look for
- "majority element", "appears more than half the time", "more than n/2 occurrences"
- Follow-up constraint: "do it in O(n) time and O(1) space"
- Generalizations: "elements appearing more than n/3 times" → Boyer-Moore with two candidates

## Algorithm Intuition
Imagine each non-majority element "cancels out" one majority occurrence. Because the majority element appears > n/2 times, it cannot be fully cancelled — at least one instance survives the pairing.

## Steps
1. Initialize a candidate `elem` and a counter `count = 0`.
2. Walk the array:
   - If `count == 0`, set `elem = nums[i]` (adopt a new candidate).
   - Else if `nums[i] == elem`, increment `count`.
   - Else, decrement `count`.
3. After the pass, `elem` is the only possible majority. If the problem doesn't guarantee one exists, do a second pass to verify `count(elem) > n/2`.

## Template
```python
def majorityElement(nums):
    elem = nums[0]
    count = 0
    for i in range(len(nums)):
        if nums[i] == elem:
            count += 1
        elif count == 0:
            elem = nums[i]
            count += 1
        else:
            count -= 1

    # Verification pass (omit if majority is guaranteed to exist)
    count = 0
    for i in nums:
        if elem == i:
            count += 1
    if count > len(nums) // 2:
        return elem
    return -1  # no majority
```

## Complexity
- Time: O(n) — one or two linear passes
- Space: O(1) — just `elem` and `count`

## Related Algorithms
- **Hash Map counting** — works for any frequency question but uses O(n) space
- **Sorting + middle index** — exploits that the majority element occupies the middle position when sorted, but is O(n log n)
- **Boyer-Moore (n/3 variant)** — track two candidates with two counters for "elements > n/3 times"

## Canonical Problems
- Majority Element (#169)
- Majority Element II (#229) — n/3 variant

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
