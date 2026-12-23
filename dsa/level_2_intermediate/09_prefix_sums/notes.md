# Prefix sums

## The idea

Store running totals so that the sum of any range is one subtraction. With `p[0] = 0`, the sum of items `a..b` is `p[b] - p[a]`.

## Cost

Prepare O(n), each question O(1), space O(n).

## Think of it when

Many questions about sums over ranges of data that doesn't change.

## Common mistakes

Off-by-one errors without the leading zero, and overflow with large sums.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Range sum questions: [problem_01.rs](problem_01.rs)
2. Find a position where left and right sums match: [problem_02.rs](problem_02.rs)
3. Count ranges that sum to k: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
