# What is Option?

Try to answer aloud for one or two minutes before reading on.

## Model answer

`Option<T>` represents a value that may be missing: `Some(value)` or `None`. It replaces null, and the type forces me to handle the empty case. I use `match`, `if let`, `?`, or methods such as `map` and `unwrap_or`.

## Points to mention

- No null in safe references
- `Some` and `None`
- When to use `Result` instead

## Likely follow-up questions

- What is the difference between `unwrap_or` and `unwrap_or_else`?
- Why can `Option<&T>` be the same size as `&T`?

## My version

_Write your own answer, with an example from one of your projects._
