# Trees

## The idea

Nodes with children and one root, without circles. Visit them *pre-order*, *in-order*, *post-order* or level by level. In Rust a simple tree uses `Option<Box<Node>>`.

## Cost

Visiting everything O(n); stack space equals the height.

## Think of it when

Data has levels: folders, menus, organisations.

## Common mistakes

Forgetting the empty tree, and very deep trees that overflow the stack.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Find the height: [problem_01.rs](problem_01.rs)
2. Visit level by level: [problem_02.rs](problem_02.rs)
3. Check whether a tree is symmetrical: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
