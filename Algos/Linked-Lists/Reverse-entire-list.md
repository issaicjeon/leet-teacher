# Reverse Entire Linked List (Iterative Three-Pointer)

## When to Use
- The "hello world" of linked-list manipulation: reverse the direction of every `next` pointer
- Building block for palindrome, reorder list, twin sum, and reverse-in-k-group problems
- O(1) space required — alternative recursive solution costs O(n) stack

## Signal — what to look for
- "Reverse a linked list" — direct ask
- A sub-step inside a larger problem: "reverse the second half", "reverse the segment from m to n"
- O(1) space constraint — recursion is disallowed

## Algorithm
Walk the list with three pointers (`prev`, `curr`, `tmp`):
1. Save `curr.next` into `tmp` so we don't lose the rest of the list.
2. Flip `curr.next` to point to `prev` (the reversed-so-far chain).
3. Advance `prev` and `curr` forward by one position.
4. When `curr` is None, `prev` is the new head.

## Template
```python
def reverseList(head):
    curr = head
    prev = None
    while curr:
        tmp = curr.next
        curr.next = prev
        prev = curr
        curr = tmp
    return prev
```

## Why This Order Matters
You must save `tmp = curr.next` **before** writing `curr.next = prev`. If you flip first, you've lost the link to the rest of the list and you cannot advance.

## Visual Trace (head = 1 → 2 → 3 → None)
```
Start:  prev=None, curr=1
Step 1: prev=1,    curr=2          (1 → None)
Step 2: prev=2,    curr=3          (2 → 1 → None)
Step 3: prev=3,    curr=None       (3 → 2 → 1 → None)
Return prev = 3
```

## Complexity
- Time: O(n) — visits each node exactly once
- Space: O(1) — three pointers regardless of list length

## Related Algorithms
- **Linked List In-Place Reversal (sublist)** — same loop body, different start/end
- **Recursive reversal** — `reverse(head.next)` then re-stitch; O(n) stack space
- **Fast/Slow + Reversal** — standard combination for palindrome / twin-sum / reorder problems

## Canonical Problems
- Reverse Linked List (#206)

<!-- FSRS
stability: 1.0
difficulty: 3.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
