# Two pointers

## The idea

Use two positions that move through the data, either from both ends or at different speeds. It often replaces a loop within a loop.

## Cost

Usually time O(n), space O(1).

## Think of it when

Data is sorted and you look for a pair, or you change a list in place.

## Common mistakes

Moving the wrong pointer. Be able to say why the skipped options can't be the answer.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Find a pair with a given sum in sorted data: [problem_01.rs](problem_01.rs)
2. Remove duplicates from sorted data in place: [problem_02.rs](problem_02.rs)
3. Container with most water: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
