# 4.6 Testing: notes

Read each part, then write your own example in the matching numbered file.

## Unit tests

Small tests of one piece of code, usually in the same file. A test is a function marked `#[test]`. They can reach private functions.

_Practise in [01_unit_tests.rs](01_unit_tests.rs)_

## Integration tests

Files in `tests/` that use your library from outside, through its public functions only. Each file is built as its own crate.

_Practise in [02_integration_tests.rs](02_integration_tests.rs)_

## Test modules

`#[cfg(test)] mod tests { use super::*; }` is compiled only when testing.

_Practise in [03_test_modules.rs](03_test_modules.rs)_

## `assert!`

`assert!(condition)` fails if the condition is false. You can add a message: `assert!(x > 0, "x was {x}")`.

_Practise in [04_assert.rs](04_assert.rs)_

## `assert_eq!`

`assert_eq!(left, right)` shows both values on failure. The types need `PartialEq` and `Debug`.

_Practise in [05_assert_eq.rs](05_assert_eq.rs)_

## `assert_ne!`

`assert_ne!(left, right)` fails when the two values are equal.

_Practise in [06_assert_ne.rs](06_assert_ne.rs)_

## `should_panic`

`#[should_panic(expected = "text")]` passes only if the code panics with that text. For a `Result`, check the `Err` instead.

_Practise in [07_should_panic.rs](07_should_panic.rs)_

## Test organization

Name tests after behaviour, such as `rejects_empty_name`. Each test should arrange data, act, then check. `cargo test name` runs matching tests.

_Practise in [08_test_organization.rs](08_test_organization.rs)_

## Documentation tests

Examples in `///` comments are run by `cargo test`, so documentation can't silently go out of date. They work for library crates.

_Practise in [09_documentation_tests.rs](09_documentation_tests.rs)_

## Common mistakes

- Testing only the case where everything works.
- Tests that depend on each other's order. They run in parallel by default.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
