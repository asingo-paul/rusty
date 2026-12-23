# Graphs

## The idea

Points (*vertices*) joined by lines (*edges*), with or without direction and weight. The usual form is an adjacency list, `Vec<Vec<usize>>`. Indexes avoid ownership trouble in Rust.

## Cost

Adjacency list: space O(V + E). Matrix: space O(V²).

## Think of it when

Things are connected: networks, maps, dependencies.

## Common mistakes

Not marking visited points, which loops forever, and forgetting separate parts.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Build a graph from a list of edges: [problem_01.rs](problem_01.rs)
2. Count the separate parts: [problem_02.rs](problem_02.rs)
3. Detect a circle: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
