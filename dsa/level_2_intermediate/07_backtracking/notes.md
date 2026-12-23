# Backtracking

## The idea

Build a solution step by step. When a step can't lead to a valid result, undo it and try the next. The pattern is **choose, explore, undo**.

## Cost

Often exponential, such as O(2ⁿ) for subsets or O(n!) for orderings. Cutting early helps a lot.

## Think of it when

You need all combinations, or must satisfy several rules.

## Common mistakes

Forgetting to undo, or not copying a finished solution before you change it.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. List all subsets: [problem_01.rs](problem_01.rs)
2. List all orderings: [problem_02.rs](problem_02.rs)
3. Solve the N queens puzzle: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
