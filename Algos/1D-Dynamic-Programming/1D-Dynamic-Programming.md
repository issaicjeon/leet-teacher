# 1D Dynamic Programming

## When to Use
- The problem asks for **number of ways**, **min/max over a sequence**, or **can you reach/is it possible**, AND
- The subproblem is fully described by a **single index** `i` into a sequence, AND
- A naive recursion recomputes the same `(i)` subproblem repeatedly (overlapping subproblems).

## The Core Idea
DP = recursion that stops recomputing the same answer twice. A naive recursion walks an exponential tree with many repeated nodes; there are only O(n) *distinct* subproblems. Solve each once, cache it, reuse → exponential tree collapses to a linear walk.

## Two Preconditions
1. **Overlapping subproblems** — the same sub-question recurs (this is what makes caching pay off; if subproblems never repeat it's divide-and-conquer, not DP).
2. **Optimal substructure** — the optimal whole is built from optimal parts.

## The Recipe (five decisions)
1. **State** — what does `dp[i]` mean? (one index → "1D")
2. **Recurrence** — how `dp[i]` depends on smaller states.
3. **Base case** — smallest states known outright.
4. **Order** — fill states so dependencies are ready first.
5. **Answer** — which state holds the final result.

## Two Forms
- **Top-down (memoization):** natural recursion + cache. Collects return values coming *up* the tree.
- **Bottom-up (tabulation):** iterate from base cases upward, filling an array.
- **Space optimization:** if `dp[i]` depends only on the last *k* entries, replace the array with *k* rolling variables → O(1) space.

## Template — House Robber style (dp[i] depends on i-1, i-2)
```python
def rob(nums):
    prev2, prev1 = 0, 0          # best for ...i-2, ...i-1
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1
```

## Complexity
- Time = (number of distinct states) × (work per state). For O(1) work/state → **O(n)**.
- Space = states you must keep → O(n), often **O(1)** with rolling variables.

## Signals
- "number of ways", "min/max cost over a sequence", "can you reach"
- a per-position choice that depends only on a few earlier positions
- exponential brute-force recursion that recomputes the same single-index subproblem

## Canonical Problems
- House Robber (#198) — easiest Medium 1D DP
- Climbing Stairs (#70), Min Cost Climbing Stairs (#746) — Fib-shaped
- Coin Change (#322), Word Break (#139), Decode Ways (#91)
- Maximum Subarray (#53) — Kadane, a 1D DP in disguise

## Related Algorithms
- **2D DP** — when the state needs two indices (grids, two strings)
- **Backtracking** — same recursion-tree lens, but no overlap to cache (enumerate all)
- **Greedy** — when a local choice is provably optimal without exploring subproblems

## Articulation (signal-vs-mechanism)
1. **Structural property:** "The answer for the whole sequence decomposes into the answer for a shorter prefix, and the same prefix-subproblems recur."
2. **Why DP fits:** "Overlapping subproblems make caching turn an exponential recursion into O(n); a single index fully identifies each subproblem, so the table is 1D."

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: 2026-05-25
fsrs_due: 2026-05-28
reps: 0
lapses: 0
state: new
-->
