# Topological sorting

## The idea

Put tasks in an order that respects all dependencies. Repeatedly take one with no open requirements (Kahn's method). It works only without circles.

## Cost

Time O(V + E), space O(V).

## Think of it when

Build steps, course requirements, start-up order.

## Common mistakes

Not noticing a circle: if fewer items come out than went in, there is one.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Can all courses be finished?: [problem_01.rs](problem_01.rs)
2. Give a valid course order: [problem_02.rs](problem_02.rs)
3. Find the order of build steps: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
