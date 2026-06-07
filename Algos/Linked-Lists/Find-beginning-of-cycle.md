# Find Beginning of Cycle (Floyd's Two-Phase Algorithm)

## When to Use
- A linked list contains a cycle (or you suspect one), and you need to **return the node where the cycle begins**
- O(1) space required — disqualifies a hash set
- Extension of `hasCycle`: detection alone isn't enough; you need the entry point

## Signal — what to look for
- "Return the node where the cycle begins, or null if no cycle"
- "Find the start of the loop" / "find the duplicate's first occurrence" (in array variants)
- Linked List Cycle II (#142)
- Find Duplicate Number (#287) — same algorithm applied to value-as-pointer array

## Algorithm — Two Phases
**Phase 1 (detect):** Run Floyd's slow/fast detector. If they meet, a cycle exists; their meeting point is somewhere inside the cycle.

**Phase 2 (locate entry):** Reset `slow` to `head`. Move both `slow` and `fast` at speed 1. They meet at the cycle entry.

## Template
```python
def detectCycleStart(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            break
    else:
        return None    # while-else: ran to completion without breaking → no cycle

    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next

    return slow
```

The `while/else` is Python idiom: the `else` block runs only if the loop terminates *without* a `break`. Here it cleanly handles "no cycle found."

## Why Phase 2 Works (Sketch)
Let:
- `μ` = distance from list start to cycle entry
- `λ` = cycle length
- `k` = distance from cycle entry to the meeting point inside the cycle

When slow and fast meet, slow has walked `μ + k` steps. Fast has walked `2(μ + k)`. Fast has also walked `μ + k + nλ` for some integer n (because fast is k steps inside the cycle and has gone n full loops). Equating: `μ + k = nλ`, so `μ ≡ -k (mod λ)`.

That means: walking μ more steps from the meeting point lands you at a position k steps *back from the meeting point* — which is exactly the cycle entry. Walking μ steps from the head also lands at the entry. So if both pointers move at speed 1 from those two starting points, they meet at the entry.

## Complexity
- Time: O(n) — Phase 1 is O(n), Phase 2 is O(μ) ≤ O(n)
- Space: O(1)

## Related Algorithms
- **Detect cycle (Phase 1 only)** — when you only need True/False
- **Floyd's Tortoise and Hare on Array** — Find the Duplicate Number (#287) — exact same two-phase logic
- **Hash Set** — alternative O(n) space, conceptually simpler but disallowed by typical constraints

## Canonical Problems
- Linked List Cycle II (#142)
- Find the Duplicate Number (#287)

<!-- FSRS
stability: 1.0
difficulty: 7.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
