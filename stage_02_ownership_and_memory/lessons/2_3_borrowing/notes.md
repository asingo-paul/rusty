# 2.3 Borrowing: notes

Read each part, then write your own example in the matching numbered file.

## What is borrowing?

See [01_what_is_borrowing.md](01_what_is_borrowing.md).

## Immutable references

`&x` lets you read a value. Creating many is fine. Example: `fn length(s: &str) -> usize`.

_Practise in [02_immutable_references.rs](02_immutable_references.rs)_

## Mutable references

`&mut x` lets you change a value you don't own. The variable itself must be `mut`: `let mut s = ...; edit(&mut s);`.

_Practise in [03_mutable_references.rs](03_mutable_references.rs)_

## Reference rules

At any moment you may have **either** any number of `&T` **or** exactly one `&mut T`. References must always be valid.

_Practise in [04_reference_rules.rs](04_reference_rules.rs)_

## Multiple immutable references

Several readers are safe together because none of them can change the data.

_Practise in [05_multiple_immutable_references.rs](05_multiple_immutable_references.rs)_

## Mutable borrowing restrictions

While a `&mut` is in use, no other access is allowed. This prevents data races, and prevents changing a list while someone is reading it.

_Practise in [06_mutable_borrowing_restrictions.rs](06_mutable_borrowing_restrictions.rs)_

## Dangling references

A reference to data that no longer exists. Rust rejects it: a function can't return a reference to its own local variable. Return the owned value instead.

_Practise in [07_dangling_references.rs](07_dangling_references.rs)_

## Borrow checker

The part of the compiler that checks these rules. A borrow ends after its **last use**, not always at the closing brace, so moving a line can solve an error.

_Practise in [08_borrow_checker.rs](08_borrow_checker.rs)_

## Lifetime of a reference

The part of the code where a reference must stay valid. It can't be longer than the life of the data it refers to.

_Practise in [09_lifetime_of_a_reference.rs](09_lifetime_of_a_reference.rs)_

## Common mistakes

- Taking `String` as a parameter when the function only reads it.
- Keeping a reference alive across a line that changes the original.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
