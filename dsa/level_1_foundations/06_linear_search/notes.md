# Linear search

## The idea

Look at each item until you find the target or reach the end. It needs no sorting or preparation.

## Cost

Time O(n), space O(1).

## Think of it when

Data is small, unsorted, or searched only once.

## Common mistakes

Returning a fake index such as 0 when nothing was found. Return an `Option`.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Find the position of a value: [problem_01.rs](problem_01.rs)
2. Find the last position of a value: [problem_02.rs](problem_02.rs)
3. Count how often a value occurs: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
