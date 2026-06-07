# Detect Cycle in a Linked List (Floyd's Phase 1)

## When to Use
- You need to determine **whether a linked list contains a cycle**
- O(1) space required — disqualifies a hash set of visited nodes
- You don't (yet) need to know *where* the cycle starts — just whether one exists

## Signal — what to look for
- "Determine if the linked list has a cycle"
- "Cycle / loop detection" with O(1) space constraint
- Question gives a `pos` parameter for testing where the tail connects (e.g., LeetCode #141 problem statement)

## The Trick
Two pointers traverse the list at different speeds (slow: 1 step/iter, fast: 2 steps/iter). If a cycle exists, fast laps slow inside the cycle and they meet. If no cycle exists, fast falls off the end.

## Template
```python
def hasCycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

## Why the `while fast and fast.next` Guard
- `fast` may become None at the end of an acyclic list — accessing `fast.next` would crash
- `fast.next` may also be None one step before the end — accessing `fast.next.next` would crash
- The combined guard short-circuits safely on both cases

## Why It Terminates if No Cycle Exists
Without a cycle, `fast` advances 2 steps per iteration along a finite list — it must hit None within `n/2` iterations.

## Why It Detects a Cycle
Once both pointers enter the cycle, the gap between them closes by 1 each iteration (fast gains 1 step on slow). The gap is bounded by the cycle length λ, so they meet within λ iterations.

## Complexity
- Time: O(n) — at most n + λ iterations
- Space: O(1)

## Related Algorithms
- **Find beginning of cycle (Floyd's Phase 2)** — once a meeting point is found, reset slow to head and step both at speed 1; they meet at the cycle entry
- **Floyd's Tortoise and Hare on Array** — same algorithm applied to value-as-pointer arrays
- **Hash Set of visited nodes** — alternative O(n) space; simpler to implement when O(1) space isn't required

## Canonical Problems
- Linked List Cycle (#141)
- Linked List Cycle II (#142) — extends to find cycle entry
- Happy Number (#202) — Floyd's on a value-iteration sequence

<!-- FSRS
stability: 1.0
difficulty: 4.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
