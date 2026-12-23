# Sliding windows

## The idea

Keep a range over neighbouring items. Extend it at the right and shrink it from the left when it breaks the rule, updating the result instead of recalculating it.

## Cost

Usually time O(n), because each item enters and leaves once.

## Think of it when

The question asks for the longest, shortest or best **contiguous** part.

## Common mistakes

Forgetting to remove the item that leaves. Negative numbers break the usual sum version.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Largest sum of k neighbours: [problem_01.rs](problem_01.rs)
2. Longest part without repeated letters: [problem_02.rs](problem_02.rs)
3. Shortest part with at least a given sum: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
