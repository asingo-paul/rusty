# Greedy algorithms

## The idea

Always take the option that looks best now and never go back. It is correct only for some problems, so you need a reason why it works.

## Cost

Often O(n log n), because of sorting first.

## Think of it when

A local choice provably leads to the best total, such as intervals sorted by end.

## Common mistakes

Trusting it without a proof. With coins 1, 3 and 4, the amount 6 breaks the largest-first rule.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Most meetings that don't overlap: [problem_01.rs](problem_01.rs)
2. Jump game: [problem_02.rs](problem_02.rs)
3. Fewest rooms for all meetings: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
