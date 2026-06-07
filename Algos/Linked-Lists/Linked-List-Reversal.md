# Linked List In-Place Reversal

## When to Use
- You need to walk a linked list "backward" (linked lists don't support this natively)
- Problem asks to reverse all or part of a list
- Paired with fast/slow to access second half from the middle forward (palindrome, twin sum, reorder)
- O(1) space required (recursion would be O(n))

## Signal — what to look for
- "reverse a linked list" / "reverse between positions"
- "palindrome linked list" — reverse second half to compare with first
- "reorder list" / "rearrange list" — typically requires reversal of one half
- "find pair / sum at symmetric positions" — reverse + walk in parallel

## Template — Reverse Entire List

```python
prev = None
curr = head
while curr:
    tmp = curr.next      # save next
    curr.next = prev     # flip pointer
    prev = curr          # advance prev
    curr = tmp           # advance curr
return prev              # new head
```

Mental model: three pointers "leapfrog" down the list, flipping one arrow per iteration.

## Template — Reverse from Node `start` to End

Same loop, just start `curr = start` instead of `curr = head`. Returns new head of the reversed segment.

## Template — Reverse a Sublist (positions m to n)
Use a dummy node and a `prev` walker to step to position `m-1`, then reverse the next `n-m+1` nodes, then re-stitch.

## Common Pitfalls
- **Forgetting to save `curr.next`** before overwriting it — creates a broken list or infinite loop
- **Returning `curr` instead of `prev`** — `curr` is None when loop exits; `prev` is the new head
- **Fusing reversal with other traversal** (e.g., find middle + reverse in one loop) — possible but error-prone; separate phases first, fuse only if asked
- Forgetting to terminate the new tail (set `head.next = None` after splitting and reversing a sublist)

## Complexity
- Time: O(n) — one pass
- Space: O(1)

## Related Algorithms
- **Fast/Slow Pointers** — typical companion for "reverse second half" patterns
- **Dummy Node** — for sublist-reversal problems where the head might change
- **Recursive reversal** — O(n) space variant; useful for understanding but not for interviews when O(1) space is asked

## Canonical Problems
- Reverse Linked List (#206) — the template problem
- Reverse Linked List II (#92) — reverse between positions m and n
- Palindrome Linked List (#234) — reverse second half
- Maximum Twin Sum (#2130) — reverse second half
- Reorder List (#143) — reverse second half
- Reverse Nodes in k-Group (#25) — repeated sublist reversal

<!-- FSRS
stability: 2.0
difficulty: 5.0
last_review: 2026-05-07
fsrs_due: 2026-05-10
reps: 1
lapses: 0
state: review
-->
