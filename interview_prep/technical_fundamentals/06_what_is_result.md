# What is Result?

Try to answer aloud for one or two minutes before reading on.

## Model answer

`Result<T, E>` represents success, `Ok(value)`, or failure, `Err(error)`. It is for errors a caller can handle. I pass errors up with `?`, which can convert the type with `From`, and add context on the way. I keep `panic!` for bugs.

## Points to mention

- `Ok` and `Err`
- The `?` operator
- Panic versus recoverable error

## Likely follow-up questions

- When is `unwrap` acceptable?
- When `anyhow` and when `thiserror`?

## My version

_Write your own answer, with an example from one of your projects._
