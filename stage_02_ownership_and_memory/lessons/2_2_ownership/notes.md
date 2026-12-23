# 2.2 Ownership: notes

Read each part, then write your own example in the matching numbered file.

## What is ownership?

See [01_what_is_ownership.md](01_what_is_ownership.md).

## Ownership rules

Each value has an owner. There is only one owner at a time. When the owner goes out of scope, the value is dropped.

_Practise in [02_ownership_rules.rs](02_ownership_rules.rs)_

## Ownership transfer

Assigning a value, passing it to a function or returning it can transfer ownership: after `takes(s);` the function owns the `String`.

_Practise in [03_ownership_transfer.rs](03_ownership_transfer.rs)_

## Move semantics

A transfer is called a **move**. After `let b = a;` with a `String`, using `a` is error E0382. Only the small handle is copied, not the heap data.

_Practise in [04_move_semantics.rs](04_move_semantics.rs)_

## Copy trait

Simple types that live entirely in their own bytes are `Copy`: integers, floats, `bool`, `char`, shared references, and tuples or arrays of `Copy` types. Assigning them leaves the original usable.

_Practise in [05_copy_trait.rs](05_copy_trait.rs)_

## Clone trait

`a.clone()` makes an explicit duplicate, including heap data for `String` or `Vec`. It can be expensive, so ask first whether borrowing is enough.

_Practise in [06_clone_trait.rs](06_clone_trait.rs)_

## Scope and ownership

A value lives as long as its owner's scope. Moving it into a longer-lived owner makes it live longer.

_Practise in [07_scope_and_ownership.rs](07_scope_and_ownership.rs)_

## Dropping values

Values are dropped at the end of their scope, in reverse order of declaration. `drop(x)` ends one early.

_Practise in [08_dropping_values.rs](08_dropping_values.rs)_

## The Drop trait

Implement `Drop` to run code at clean-up, such as closing a connection. You can't call `x.drop()` directly, and a type can't be both `Drop` and `Copy`.

_Practise in [09_the_drop_trait.rs](09_the_drop_trait.rs)_

## Common mistakes

- Using `clone()` to silence every move error.
- Using a vector after `for x in v`, which moves it. Use `for x in &v`.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
