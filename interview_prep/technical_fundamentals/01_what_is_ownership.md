# What is ownership?

Try to answer aloud for one or two minutes before reading on.

## Model answer

Ownership is Rust's way of managing memory without a garbage collector. Each value has exactly one owner, and it is dropped when that owner goes out of scope. Assigning or passing a non-`Copy` value moves ownership, and the compiler rejects later use of the old variable. This prevents double frees and use-after-free with no run-time cost.

## Points to mention

- One owner
- Move versus `Copy`
- `Drop` at the end of scope

## Likely follow-up questions

- How is a move different from a clone?
- Which types are `Copy`, and why isn't `String`?

## My version

_Write your own answer, with an example from one of your projects._
