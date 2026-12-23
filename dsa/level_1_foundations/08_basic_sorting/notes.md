# Basic sorting

## The idea

Put items in order. *Bubble*, *selection* and *insertion* sort are simple; *merge* and *quick* sort are faster. *Stable* sorting keeps the order of equal items. In real code use `sort` (stable) or `sort_unstable`.

## Cost

Simple sorts O(n²). Merge sort O(n log n) with O(n) space. Quicksort O(n log n) on average, O(n²) at worst.

## Think of it when

Order makes the next step easy, such as binary search or finding duplicates.

## Common mistakes

Sorting `f64` directly: it has no total `Ord`, so use `sort_by(f64::total_cmp)`.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Write insertion sort: [problem_01.rs](problem_01.rs)
2. Write merge sort: [problem_02.rs](problem_02.rs)
3. Sort people by age, then by name: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
