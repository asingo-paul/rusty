# Priority queues

## The idea

A queue that gives the most important item first. Rust's `BinaryHeap` returns the **largest**; wrap items in `Reverse` for the smallest.

## Cost

Add and remove O(log n), look O(1).

## Think of it when

Scheduling, shortest paths, merging sorted sources.

## Common mistakes

Reversed order by mistake, or `f64` priorities, which don't implement `Ord`.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. A task scheduler with priorities: [problem_01.rs](problem_01.rs)
2. Merge k sorted lists: [problem_02.rs](problem_02.rs)
3. Median of a stream of numbers: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
