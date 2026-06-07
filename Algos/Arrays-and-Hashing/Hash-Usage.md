# Hash Map / Character Count Array

## When to Use
- You need to compare two collections by **multiset equality** (anagrams, permutations, character matches) without paying the O(n log n) cost of sorting
- You need O(1) lookup, insertion, or counting of element occurrences
- You're checking complement existence (Two Sum-style: "have I seen `target - x`?")
- Frequency / count of each element matters more than order

## Signal — what to look for
- "anagram", "permutation of letters", "rearrange to match"
- "find pair that sums to k", "check if X exists in O(1)"
- "count occurrences", "most frequent"
- Constraint: alphabet is bounded (e.g., 26 lowercase letters) → prefer fixed-size count array over `dict`

## Template — Character Count (fixed alphabet)
```python
s = "racecar"
count = [0] * 26
for c in s:
    count[ord(c) - ord('a')] += 1
```

## Template — General Hash Map
```python
seen = {}
for i, x in enumerate(nums):
    if target - x in seen:
        return [seen[target - x], i]
    seen[x] = i
```

## Complexity
- Time: O(n) — single pass; lookups/inserts are O(1) amortized
- Space: O(k) where k = number of distinct keys (or O(1) for fixed alphabet)

## Related Algorithms
- **Hash Set** — when you only care about membership, not counts
- **Prefix Sum + Hashmap** — for subarray-sum problems
- **Sliding Window + Hash** — for substring problems with character constraints (Longest Substring Without Repeating)

## Canonical Problems
- Two Sum (#1)
- Valid Anagram (#242)
- Group Anagrams (#49)
- Contains Duplicate (#217)

```python
s = "racecar"
count = [0] * 26
for i in s:
	count[ord(i) - ord('a')] += 1
```

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
