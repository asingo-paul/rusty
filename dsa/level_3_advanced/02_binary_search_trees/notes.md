# Binary search trees

## The idea

Everything in the left part is smaller than the node and everything in the right part is larger. An in-order visit gives sorted values.

## Cost

Find, insert and remove O(height): O(log n) when balanced, O(n) when it degenerates.

## Think of it when

You need sorted data that changes. In real Rust code use `BTreeMap`.

## Common mistakes

Checking only the direct children when validating. The limits come from all ancestors.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Insert and find: [problem_01.rs](problem_01.rs)
2. Validate a search tree: [problem_02.rs](problem_02.rs)
3. Find the k-th smallest value: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
