# Remove Nth Node From End of List (Two Pointers with Fixed Gap)

## When to Use
- You need to access a node at a position **measured from the end** of a linked list
- O(1) space required — can't dump to an array
- Single-pass requested — the two-pass solution (length, then walk to length-n) works but is sometimes disallowed

## Signal — what to look for
- "Remove the Nth node from the end"
- "Find the kth-to-last node"
- "Find / delete a node from the back" without traversing twice

## The Trick — Fixed-Gap Two Pointers
Maintain a constant gap of `n` between two pointers. When the front pointer (`fast`) reaches the end, the back pointer (`slow`) is exactly `n` positions before the end — i.e., it points at the node *just before* the one we want to remove.

## Template
```python
def removeFromEnd(head, n):
    dummy = ListNode(0, head)       # dummy in case head is removed
    slow = fast = dummy

    # Advance fast n steps to create the gap
    for _ in range(n):
        fast = fast.next

    # Move both until fast reaches the last node
    while fast.next:
        slow = slow.next
        fast = fast.next

    # slow.next is the node to remove
    slow.next = slow.next.next
    return dummy.next
```

## Why the Dummy Node
If the head itself is being removed (n equals the length of the list), we need a node *before* the head to update its `.next`. The dummy node provides that anchor and lets us return `dummy.next` regardless of whether the head changed.

## Why `while fast.next` (not `while fast`)
We want `slow` to land on the predecessor of the target, not on the target itself. Stopping when `fast.next is None` (the last real node) keeps `slow` exactly `n` steps behind — at the predecessor.

## Complexity
- Time: O(n) — single pass
- Space: O(1) — two pointers + dummy

## Related Algorithms
- **Fast/Slow Pointers (Floyd's)** — same family, different gap (slow at half-rate vs. fixed offset)
- **Dummy Node** — composes cleanly with fixed-gap pointers when the head might be removed
- **Two-Pass Solution** — simpler conceptually (compute length, then walk), but uses two passes

## Canonical Problems
- Remove Nth Node From End of List (#19)
- Find Nth Node From the End (variant — return rather than delete)

<!-- FSRS
stability: 1.0
difficulty: 4.5
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
