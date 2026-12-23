# Stacks

## The idea

Last in, first out, like a pile of plates. A `Vec` with `push` and `pop` is already a stack.

## Cost

Push, pop and look at the top O(1).

## Think of it when

Matching pairs, undo, going back, or replacing recursion.

## Common mistakes

Popping an empty stack. `pop()` returns an `Option`, so handle `None`.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Validate brackets: [problem_01.rs](problem_01.rs)
2. Build a stack that also reports its minimum in O(1): [problem_02.rs](problem_02.rs)
3. Calculate a postfix expression: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
