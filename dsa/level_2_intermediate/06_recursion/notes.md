# Recursion

## The idea

Solve a problem using a smaller version of itself. You need a base case and a step that moves toward it. Trust that the smaller call works.

## Cost

Number of calls times the work per call; stack space equals the depth.

## Think of it when

Data is nested (trees, folders) or the problem splits naturally.

## Common mistakes

A missing base case, or solving the same part again and again. Save results (*memoisation*).

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Sum a list: [problem_01.rs](problem_01.rs)
2. Raise a number to a power in O(log n): [problem_02.rs](problem_02.rs)
3. List all files in nested folders: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
