# Reorder List (Find Middle + Reverse Second Half + Merge)

## When to Use
- Problem requires interleaving the front and back of a linked list (L0 → Ln → L1 → Ln-1 → ...)
- Need to access nodes from "the back" without doubly-linked structure or O(n) array
- O(1) space required — disqualifies copying to an array

## Signal — what to look for
- "Reorder L0 → L1 → ... Ln-1 → Ln such that the result is L0 → Ln → L1 → Ln-1 ..."
- Any problem that requires walking the list "forward and backward in lockstep" while constrained to O(1) space
- Composite signal: midpoint + reversal + merge

## The Three-Phase Pattern
This is the canonical problem for the **find-middle + reverse-second-half + merge** combo, which underlies many linked-list problems requiring symmetric access.

1. **Find the middle** with fast/slow pointers (the seam where we'll split)
2. **Reverse the second half** with three-pointer iterative reversal
3. **Merge the two halves** by alternating nodes from each

## Template
```python
def reorderList(head):
    if not head:
        return None

    # Phase 1: Find middle (slow ends at end of first half)
    slow, fast = head, head.next
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    # Phase 2: Reverse second half
    second = slow.next
    slow.next = None        # cut the list — critical
    prev = None
    while second:
        nxt = second.next
        second.next = prev
        prev = second
        second = nxt

    # Phase 3: Merge two halves alternately
    first, second = head, prev
    while second:
        tmp1, tmp2 = first.next, second.next
        first.next = second
        second.next = tmp1
        first = tmp1
        second = tmp2
```

## Why `slow, fast = head, head.next`
Starting fast one step ahead of slow makes slow end at the *last node of the first half* on even-length lists, which is what we want for splitting cleanly. For odd lengths, slow ends on the middle and the second half is shorter — also correct.

## Critical Detail
After splitting at slow, set `slow.next = None`. Without this cut, the merge phase will create a cycle when it points back into the second half.

## Complexity
- Time: O(n) — three linear passes
- Space: O(1) — only pointers

## Related Algorithms
- **Fast/Slow Pointers** — Phase 1
- **Linked List Reversal** — Phase 2
- **Merge Two Sorted Lists** — analogous structure for Phase 3, though here we alternate without comparison
- **Palindrome Linked List (#234)** — same first two phases, then *compare* instead of merge
- **Maximum Twin Sum (#2130)** — same first two phases, then *sum pairs*

## Canonical Problems
- Reorder List (#143)
- Palindrome Linked List (#234)
- Maximum Twin Sum (#2130)

## Common Mistakes
- Forgetting to cut the list (`slow.next = None`) → creates a cycle
- Using `slow, fast = head, head` (instead of `head, head.next`) → off-by-one on even lengths, second half is too long
- Fusing find-middle and reverse into one pass — possible but adds bug surface; do them separately

<!-- FSRS
stability: 1.0
difficulty: 6.5
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
