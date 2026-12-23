# Arrays

## The idea

Items of equal size stored side by side. The address of any item can be calculated, so access by index is immediate. In Rust use `[T; N]` or `Vec<T>`.

## Cost

Access O(1), search O(n), add at the end O(1) amortised, insert or remove in the middle O(n).

## Think of it when

You need order, fast access by position, or simply a default list.

## Common mistakes

Off-by-one errors, and unsigned index subtraction such as `i - 1` when `i` is 0.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Find the largest and second-largest value: [problem_01.rs](problem_01.rs)
2. Rotate an array by k places: [problem_02.rs](problem_02.rs)
3. Merge two sorted arrays: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
