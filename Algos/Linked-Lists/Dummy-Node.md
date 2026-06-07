# Dummy Node (Sentinel) for Linked Lists

## When to Use
- The **head of the list might change**, or you might need to insert/remove the original head
- You're **building a new list** from scratch (merge, partition, deduplicate-while-building)
- You want to **avoid special-case code for the head** — sentinel makes every node feel "internal"

## Signal — what to look for
- "Merge two sorted lists" / "merge K sorted lists"
- "Remove the Nth node from the end" — the answer might delete the head
- "Partition list around value x"
- "Remove duplicates from sorted list II" — head itself may be a duplicate
- Anywhere you'd otherwise write `if not head: special case` repeatedly

## The Trick
Create a placeholder node `dummy` whose `.next` will be the head of the eventual list. Operate freely with a `curr = dummy` walker. At the end, return `dummy.next` — which is now the *true* head, whatever it became.

## Template — Merge Two Sorted Lists
```python
class Solution:
    def mergeTwoLists(self, list1, list2):
        dummy = ListNode()
        curr = dummy

        while list1 and list2:
            if list1.val <= list2.val:
                curr.next = list1
                list1 = list1.next
            else:
                curr.next = list2
                list2 = list2.next
            curr = curr.next

        curr.next = list1 if list1 else list2
        return dummy.next
```

## Template — Remove from Front (head may be deleted)
```python
def removeElements(head, val):
    dummy = ListNode(0, head)
    curr = dummy
    while curr.next:
        if curr.next.val == val:
            curr.next = curr.next.next
        else:
            curr = curr.next
    return dummy.next
```

## Why It Works
The dummy node is a fixed reference point that **does not move and is never deleted**. Every operation can assume "I have a previous node to write to," which eliminates the head-is-special branch. Returning `dummy.next` peels away the sentinel and yields the actual list.

## Complexity
- Time: O(n) — same as the underlying operation
- Space: O(1) — one extra node

## Related Algorithms / Patterns
- **Linked List Reversal** — sometimes uses dummy when reversing a sublist (Reverse Linked List II #92)
- **Two Pointers (slow/fast on linked list)** — Remove Nth From End uses both dummy AND fast/slow
- **Linked List In-Place Operations** — partition, merge, deduplicate

## Canonical Problems
- Merge Two Sorted Lists (#21)
- Remove Linked List Elements (#203)
- Remove Nth Node From End of List (#19)
- Partition List (#86)
- Remove Duplicates from Sorted List II (#82)

<!-- FSRS
stability: 1.0
difficulty: 4.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
