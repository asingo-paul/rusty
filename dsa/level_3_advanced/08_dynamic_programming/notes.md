# Dynamic programming

## The idea

Split a problem into overlapping smaller ones and store each answer. Decide on: the **state**, the **rule** joining states, the **start values** and the **order**.

## Cost

Number of states times the work per state.

## Think of it when

The question asks for the best value or number of ways, and the same smaller question returns.

## Common mistakes

Starting with the table. Write the recursive rule first, then add storage.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Ways to climb stairs: [problem_01.rs](problem_01.rs)
2. Fewest coins for an amount: [problem_02.rs](problem_02.rs)
3. Longest common subsequence: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
