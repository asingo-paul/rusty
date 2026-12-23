# 3.4 Error handling: notes

Read each part, then write your own example in the matching numbered file.

## What are errors?

See [01_what_are_errors.md](01_what_are_errors.md).

## Recoverable errors

Problems the program can handle, such as a missing file. They are returned as `Result`, and the caller decides what to do.

_Practise in [02_recoverable_errors.rs](02_recoverable_errors.rs)_

## Unrecoverable errors

Bugs or broken assumptions. The program panics rather than continuing with wrong data.

_Practise in [03_unrecoverable_errors.rs](03_unrecoverable_errors.rs)_

## `panic!`

`panic!("message")` stops the current thread, normally after cleaning up its values. Set `RUST_BACKTRACE=1` to see how the program got there.

_Practise in [04_panic.rs](04_panic.rs)_

## `Result<T, E>`

`Result<T, E>` is an enum: `Ok(value)` or `Err(error)`. Handle it with `match`, `?` or methods such as `map_err` and `unwrap_or`.

_Practise in [05_result.rs](05_result.rs)_

## `Option<T>`

`Option<T>` says a value may be absent. It replaces null, and you must deal with the empty case before using the value.

_Practise in [06_option.rs](06_option.rs)_

## Some and None

`Some(value)` holds a value and `None` means there is none. `None` doesn't say why; use `Result` when the reason matters.

_Practise in [07_some_and_none.rs](07_some_and_none.rs)_

## unwrap

Returns the value or panics. Fine in tests and quick experiments, risky with anything a user or network controls.

_Practise in [08_unwrap.rs](08_unwrap.rs)_

## expect

Like `unwrap`, with your own message. Write why it should never fail: `.expect("config was validated at start")`.

_Practise in [09_expect.rs](09_expect.rs)_

## The ? operator

`let text = read()?;` continues on `Ok` and returns the error to the caller on `Err`. The function itself must return a compatible `Result` or `Option`.

_Practise in [10_question_mark_operator.rs](10_question_mark_operator.rs)_

## Custom error messages

Say what failed and with which input: "cannot read `users.csv`: file not found". Print errors with `eprintln!`, which writes to standard error.

_Practise in [11_custom_error_messages.rs](11_custom_error_messages.rs)_

## Error propagation

Passing an error up to a caller that has enough context to decide. `?` also converts the error type using `From`.

_Practise in [12_error_propagation.rs](12_error_propagation.rs)_

## Common mistakes

- Leaving `unwrap()` on user input, files or network data.
- Replacing a detailed error with "something went wrong".

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
