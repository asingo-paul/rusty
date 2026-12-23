# 5.5 Advanced error handling: notes

Read each part, then write your own example in the matching numbered file.

## Custom error types

Usually an enum with one variant per kind of failure, such as `NotFound` or `Io(std::io::Error)`. Callers can then react differently.

_Practise in [01_custom_error_types.rs](01_custom_error_types.rs)_

## Implementing Error

Implement `Debug`, `Display` (the message) and `std::error::Error`. Often the `Error` implementation has no body.

_Practise in [02_implementing_error.rs](02_implementing_error.rs)_

## Error source chains

`source()` returns the underlying cause, so a log can show "could not load config", caused by "permission denied".

_Practise in [03_error_source_chains.rs](03_error_source_chains.rs)_

## anyhow

A crate with one flexible error type for applications. `anyhow::Result<T>` accepts almost any error through `?`.

_Practise in [04_anyhow.rs](04_anyhow.rs)_

## thiserror

A crate that generates the `Display`, `Error` and `From` code for your own error enum with `#[error("...")]` and `#[from]`.

_Practise in [05_thiserror.rs](05_thiserror.rs)_

## Error context

Add what you were doing: `.with_context(|| format!("reading {path}"))?`. Low-level messages alone rarely say enough.

_Practise in [06_error_context.rs](06_error_context.rs)_

## Application versus library errors

See [07_application_versus_library_errors.md](07_application_versus_library_errors.md).

## Common mistakes

- Turning errors into plain strings too early.
- Logging the same error at every level. Log it once, where it is handled.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
