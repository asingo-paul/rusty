# Breadth-first search

## The idea

Visit all direct neighbours first, then theirs, in growing distance. Use a queue and a visited list.

## Cost

Time O(V + E), space O(V).

## Think of it when

Fewest steps when all edges cost the same.

## Common mistakes

Marking a point as visited when it leaves the queue instead of when it enters, which adds it many times.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Fewest steps in a maze: [problem_01.rs](problem_01.rs)
2. Levels of a tree: [problem_02.rs](problem_02.rs)
3. Rotting oranges: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
