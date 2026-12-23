# Sets

## The idea

A collection of unique values that quickly answers "is it in there?". `HashSet` has no order, `BTreeSet` is sorted.

## Cost

`HashSet` O(1) on average, `BTreeSet` O(log n).

## Think of it when

Removing duplicates, remembering visited items, comparing groups.

## Common mistakes

Calling `contains` and then `insert`. `insert` already returns `false` if the value was present.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Does a list contain duplicates?: [problem_01.rs](problem_01.rs)
2. Common values of two lists: [problem_02.rs](problem_02.rs)
3. Longest run of consecutive numbers: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
