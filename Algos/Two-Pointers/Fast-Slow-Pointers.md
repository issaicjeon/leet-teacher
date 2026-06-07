# Fast/Slow Pointers (Floyd's Two-Pointer)

## When to Use
Linked list problems where you need to:
- Find the **middle** of a list in one pass without knowing length
- Detect a **cycle** (the two-pointer cycle detection variant)
- Access a **symmetric position** (paired with reversal for palindrome/twin-sum-style problems)
- You need O(1) space (vs. the O(n) alternative of copying to array)

## Signal — what to look for
- You need a "landmark" position in a linked list that you can't reach with a single pointer — middle, cycle entry, or mirror position — and you don't know the length in advance
- Constraint: O(1) space required → can't dump to an array
- "Detect cycle", "find middle", "kth from end"

## Template — Find Middle

```python
slow = fast = head
while fast and fast.next:
    fast = fast.next.next
    slow = slow.next
# For even n: slow lands on (n/2)th node (0-indexed)
# For odd n:  slow lands on middle node
```

### Why `while fast and fast.next`
- `fast` guards against empty list / odd-length overshoot
- `fast.next` ensures `fast.next.next` is safe to access
- Short-circuit evaluation: `fast.next` only evaluated if `fast` is truthy

## Variants
- **Cycle detection:** same structure, but check `if slow == fast: cycle detected`
- **Find kth from end:** advance `fast` k steps first, then move both together until `fast` hits None
- **Find middle then reverse second half:** combine with reversal for palindrome / twin sum / reorder list
- **Cycle entry point (Floyd's):** after meeting, reset slow to head and move both at speed 1; they meet at cycle start

## Complexity
- Time: O(n) — fast moves 2n/2 = n steps
- Space: O(1)

## Related Algorithms
- **Two Pointers (opposite ends)** — both pointers move toward each other instead of one chasing
- **Linked List Reversal** — frequent companion technique for symmetric-position problems
- **Floyd's Tortoise and Hare on arrays** — same algorithm applied to value-as-pointer arrays (Find Duplicate Number)

## Canonical Problems
- Middle of the Linked List (#876)
- Linked List Cycle (#141)
- Linked List Cycle II (#142, find cycle start)
- Palindrome Linked List (#234)
- Maximum Twin Sum (#2130)
- Reorder List (#143)

<!-- FSRS
stability: 6.0
difficulty: 4.8
last_review: 2026-05-27
fsrs_due: 2026-06-02
reps: 2
lapses: 0
state: review
-->
