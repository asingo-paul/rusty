# Binary search

## The idea

Look at the middle of **sorted** data and drop the half that can't contain the target. Repeat. Decide whether your range includes its end, and keep to it.

## Cost

Time O(log n), space O(1) when written as a loop.

## Think of it when

Data is sorted, or an answer can be tested as "too small" or "large enough".

## Common mistakes

Using it on unsorted data, or never shrinking the range, which loops forever. Use `lo + (hi - lo) / 2` for the middle.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Find a value or report that it is missing: [problem_01.rs](problem_01.rs)
2. Find the first occurrence among duplicates: [problem_02.rs](problem_02.rs)
3. Find the whole-number square root: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
