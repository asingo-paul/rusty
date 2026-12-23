# Shortest paths

## The idea

Find the cheapest route in a weighted graph. **BFS** for equal weights, **Dijkstra** for non-negative weights, **Bellman-Ford** when weights may be negative.

## Cost

Dijkstra with a heap O((V + E) log V). Bellman-Ford O(V × E).

## Think of it when

Routing, networks, lowest total cost.

## Common mistakes

Using Dijkstra with negative weights, or forgetting to skip outdated heap entries.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Write Dijkstra: [problem_01.rs](problem_01.rs)
2. Time for a signal to reach all points: [problem_02.rs](problem_02.rs)
3. Cheapest flight with limited stops: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
