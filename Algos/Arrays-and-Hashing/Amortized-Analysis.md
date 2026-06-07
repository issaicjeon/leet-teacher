# Amortized Analysis

## What It Is
An analysis technique for computing the **average cost per operation** over a worst-case sequence of operations, even when individual operations may be expensive. Useful when a naive worst-case-per-operation bound dramatically overestimates the *total* cost across a sequence.

## When to Use This Reasoning
- A loop or operation appears O(n²) at first glance, but each element is actually touched a bounded number of times *in total*
- You're analyzing data structures that occasionally do expensive work but rarely (e.g., dynamic array doubling, Union-Find path compression)
- A nested-loop algorithm has an inner loop whose **total work across all outer iterations** is bounded — not its work per outer iteration

## Signal — patterns that need amortized framing
- Two-pointer / sliding-window algorithms where one pointer never moves backward
- Hash-set "chain extension" loops (Longest Consecutive Sequence)
- Dynamic array `append` (occasional resize, but amortized O(1))
- Union-Find with path compression and union by rank → α(n) per op
- Monotonic stack — each element pushed and popped at most once

## The Core Argument Structure
Rather than asking "what's the cost of *one* operation?", ask:
> **"What is the total cost across all n operations, divided by n?"**

For Longest Consecutive Sequence:
- Per-x work in the inner `while` loop can be O(n) in the worst case
- BUT: across the entire algorithm, each element is "walked past" by the inner loop at most once
- Total inner-loop work is O(n), so amortized cost per outer iteration is O(1)
- Combined: O(n) total

## The Phrase to Memorize
> *"Each element is touched at most once in total across all inner-loop iterations."*

This sentence is the mental anchor for amortized analysis. If you can say it about your algorithm and prove it, you have an amortized argument.

## Three Standard Methods
1. **Aggregate analysis** — bound the total work across all n operations, divide by n
2. **Accounting (banker's) method** — assign each operation an "amortized cost"; cheap ops save credits, expensive ops spend them
3. **Potential method** — define a potential function on the data structure; amortized cost = actual cost + ΔΦ

For LeetCode purposes, **aggregate analysis is almost always sufficient** — it's the "each element is touched at most once" argument.

## Common Examples
| Operation / Algorithm | Worst-case per op | Amortized | Why |
|---|---|---|---|
| Dynamic array `append` | O(n) (on resize) | O(1) | Resize cost spread across n cheap appends |
| Two pointers / sliding window | O(n) inner loop | O(1) per outer | Pointer monotonically advances |
| Monotonic stack push | O(n) (long pop chain) | O(1) | Each element pushed/popped once |
| Union-Find with path compression + rank | log n | α(n) ≈ O(1) | Inverse Ackermann — practically constant |
| Longest Consecutive Sequence inner walk | O(n) | O(1) per start | Each element walked-past once total |

## How to Articulate It Precisely (for interviews)
Don't say "the inner loop is O(1)" — that's wrong per-iteration. Say:
> *"The inner loop's total work across all iterations of the outer loop is bounded by O(n) because [each element is X at most once]. The outer loop runs n times, so total work is O(n) + O(n) = O(n), giving amortized O(1) per outer iteration."*

## Related Concepts
- **Big-O vs Amortized vs Average-case** — three distinct analyses; don't conflate them
- **Worst-case sequence** — amortized bounds hold for adversarial inputs (unlike average-case)
- **Potential function (Φ)** — formalism that proves amortized bounds rigorously

## Why It Matters
Without amortized reasoning, you'd reject correct O(n) algorithms as "looks like O(n²)." Conversely, claiming amortized O(1) without proof can be wrong (e.g., dynamic array shrinking too aggressively breaks the analysis). Both directions of the mistake show up in interviews.

<!-- FSRS
stability: 1.0
difficulty: 6.0
last_review: never
fsrs_due: 2026-05-02
reps: 0
lapses: 0
state: new
-->
