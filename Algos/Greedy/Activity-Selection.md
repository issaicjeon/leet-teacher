# Activity Selection (Interval Scheduling Maximization)

## What it does
Given a list of activities `(start, end)`, selects the **maximum number of mutually non-overlapping activities**. The classic greedy: sort by **end time**, then pick the earliest-ending activity that doesn't conflict with the most recently chosen one.

## When to Use (the signal)
- "Maximum number of meetings / activities / jobs you can attend / schedule"
- "Maximum non-overlapping intervals"
- A set of intervals + the goal of choosing as many as possible without overlap
- Each activity is independent — no weights, no priorities, just count

If activities have **weights** (different rewards) → that's **Weighted Interval Scheduling**, which needs DP, not greedy. If you need to *merge* overlapping intervals into the smallest set → that's **Interval Merging**, a different pattern.

## Signal Keywords
- "maximum number of non-overlapping intervals/meetings/activities"
- "minimum number to remove so the rest don't overlap" (#435 — equivalent: keep the max non-overlapping set, remove the rest)
- "maximum events you can attend" (with the standard "one at a time" rule)
- "minimum arrows to burst all balloons" (#452 — same pattern, dual framing)

## Signal vs. Mechanism
**Signal:** "Pick the most non-conflicting intervals from a set."
**Mechanism:** Sort by end time, sweep left-to-right, take any interval whose start ≥ last chosen end.
The mechanism looks deceptively similar to "sort by start time" — that's wrong and gives suboptimal answers. **Sort by end time.**

## Template (Python)
```python
def activitySelection(activities):
    """
    activities: list of (start, end) tuples
    Returns: max-size set of non-overlapping activities (one valid choice)
    """
    # Sort by end time
    activities.sort(key=lambda x: x[1])

    res = []
    prev_end = float('-inf')

    for start, end in activities:
        if start >= prev_end:
            res.append((start, end))
            prev_end = end

    return res
```

(Use `>=` if intervals that touch at endpoints don't conflict — the standard convention. Use `>` if `[1,3]` and `[3,5]` *do* conflict; check the problem statement.)

## Why It Works (Exchange Argument)
Claim: picking the activity that ends earliest is always safe.
**Proof sketch:** Let `A` be an optimal solution. Sort `A` by end time and let its first activity be `a₁`. Let `g` be the activity with the globally earliest end time. If `g ≠ a₁`, swap `a₁` for `g` — `g` ends no later than `a₁`, so all subsequent activities in `A` are still non-conflicting. The new solution has the same size and starts with `g`. Repeating this argument inductively shows the greedy choice always matches an optimal solution.

## Complexity
- **Time:** `O(n log n)` for the sort; `O(n)` for the sweep → **O(n log n)**
- **Space:** `O(1)` extra (or `O(n)` if you store the chosen intervals)

## Common Pitfalls
- **Sorting by start time** — wrong; gives suboptimal counts (e.g., one giant early-starting interval blocks several short later ones).
- **Using `>` vs `>=`** for conflict — depends on whether endpoints touching counts as overlap.
- Confusing with **Merge Intervals (#56)** — that pattern combines overlapping intervals into one; this pattern *picks* a subset.
- For "minimum to remove" framings, the answer is `n - (max non-overlapping count)`.

## Related Algorithms
- **Interval Merging (#56)** — sort by start, fold overlaps together
- **Weighted Interval Scheduling** — DP variant when activities have values
- **Job Sequencing with Deadlines** — greedy + heap variant
- **Sweep Line** — generalizes to "max overlap at any time" / "min rooms" problems
- **Greedy in general** — same exchange-argument template

## Canonical Problems
- #435 Non-overlapping Intervals — minimum to remove (equivalent framing)
- #452 Minimum Number of Arrows to Burst Balloons — sort by end, count groups
- #646 Maximum Length of Pair Chain — direct application
- #1353 Maximum Number of Events That Can Be Attended — variant where you can attend on any day in the range (uses heap, not pure activity selection — good contrast)

<!-- FSRS
stability: 1.0
difficulty: 5.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
