# Linked lists

## The idea

Each node holds a value and a link to the next node. In Rust, a singly linked list uses `Option<Box<Node<T>>>`, which makes it a good ownership exercise.

## Cost

Insert or remove at the front O(1), search and access by position O(n).

## Think of it when

Mostly for learning and interviews. In real programs, `Vec` or `VecDeque` is usually faster.

## Common mistakes

Losing the rest of the list while changing links. `Option::take()` is the key tool.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Reverse a list: [problem_01.rs](problem_01.rs)
2. Find the middle node with two pointers: [problem_02.rs](problem_02.rs)
3. Merge two sorted lists: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
