# Heaps

## The idea

A complete binary tree stored in an array, in which each parent is at least as large (max-heap) as its children. The children of `i` are at `2i + 1` and `2i + 2`.

## Cost

Look at the top O(1), add and remove O(log n), build from a list O(n).

## Think of it when

You repeatedly need the largest or smallest item.

## Common mistakes

Expecting a heap to be fully sorted. Only the top is certain.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Write a max-heap: [problem_01.rs](problem_01.rs)
2. Find the k largest values: [problem_02.rs](problem_02.rs)
3. Heap sort: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
