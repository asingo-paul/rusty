# Depth-first search

## The idea

Follow one path as far as possible, then go back. Use recursion or your own stack.

## Cost

Time O(V + E), space O(V).

## Think of it when

Finding circles, connected parts or any path.

## Common mistakes

Expecting the shortest path. DFS doesn't guarantee it.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Count islands in a grid: [problem_01.rs](problem_01.rs)
2. Is there a path between two points?: [problem_02.rs](problem_02.rs)
3. Detect a circle in a directed graph: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
