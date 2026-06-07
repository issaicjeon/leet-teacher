# Greedy One-Pass with Local Fix

## When to use (the signal)
- Problem gives a **small modification/operation budget** (e.g., "at most one", "at most k" where k is small and constant)
- Task is to check feasibility or count something after modifications to a sequence
- Violations of the target property can be fixed with **local context** (a small window around the violation)
- The fix at each violation does not branch into multiple meaningfully different futures

If all of the above hold → single greedy left-to-right scan, counting how many fixes you've used.

## Signal Keywords
- "at most one modification / replacement / deletion"
- "at most k changes" with k small (typically 1 or 2)
- "can the array be made non-decreasing / palindrome / sorted by changing ≤ k elements?"

## Signal vs. Mechanism
**Signal:** "Small budget of fixes; feasibility/counting question on a sequence."
**Mechanism:** Linear scan; on each violation, decide *deterministically* (from local context) which side to fix; decrement budget.
The trap: thinking it requires DP/backtracking because of "choice." If the local context fully determines the right fix, there's no real branching.

## Core pattern
1. Scan the array once with index `i`.
2. When you detect a violation between `nums[i]` and `nums[i+1]` (or wherever):
   - If you've already used your budget → return failure.
   - Otherwise, use the surrounding context (usually `nums[i-1]` and `nums[i+1]`) to decide which side of the violation to modify, and mutate or track the chosen fix.
   - Decrement budget / set the flag.
3. If scan completes → return success.

## Template (Python, budget = 1)
```python
def check(nums):
    used = False
    for i in range(len(nums) - 1):
        if nums[i] > nums[i+1]:              # violation
            if used:
                return False
            used = True
            if i == 0 or nums[i-1] <= nums[i+1]:
                nums[i] = nums[i+1]           # lower left
            else:
                nums[i+1] = nums[i]           # raise right
    return True
```

## Why it's correct (key insight)
When `nums[i-1] > nums[i+1]`, lowering `nums[i]` would break the `nums[i-1]` pair — so raising `nums[i+1]` is **the only legal fix**. The greedy isn't a heuristic; each step has at most one legal choice given the context.

## Problems using this pattern
- Non-decreasing Array (#665) — at most 1 modification
- Valid Palindrome II (#680) — at most 1 deletion
- (Contrast) Remove K Digits (#402) — greedy + monotonic stack, larger budget

## Complexity
- Time: O(n) — single pass
- Space: O(1) — just a flag / counter

## Related Algorithms
- **Greedy + Monotonic Stack** (e.g., Remove K Digits) — when budget is larger and choices interact
- **Two Pointers** — often the structural setup for palindrome-style local-fix problems
- **DP on Sequences** — the heavyweight alternative when fixes really do branch

<!-- FSRS
stability: 2.88
difficulty: 5.2
last_review: 2026-05-27
fsrs_due: 2026-06-03
reps: 3
lapses: 0
state: review
-->
