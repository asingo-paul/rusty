# Queues

## The idea

First in, first out, like people waiting. Use `VecDeque` with `push_back` and `pop_front`.

## Cost

Add and remove at the ends O(1) amortised.

## Think of it when

Work is handled in order of arrival, or in breadth-first search.

## Common mistakes

Using `Vec::remove(0)`, which moves all other items and costs O(n).

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Build a queue from two stacks: [problem_01.rs](problem_01.rs)
2. Build a ring buffer of fixed size: [problem_02.rs](problem_02.rs)
3. Count the requests in the last minute: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
