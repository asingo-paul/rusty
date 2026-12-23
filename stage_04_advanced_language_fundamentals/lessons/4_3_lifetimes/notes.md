# 4.3 Lifetimes: notes

Read each part, then write your own example in the matching numbered file.

## What are lifetimes?

See [01_what_are_lifetimes.md](01_what_are_lifetimes.md).

## Lifetime annotations

Written with an apostrophe after the `&`: `&'a str`. The name is arbitrary; `'a` is customary.

_Practise in [02_lifetime_annotations.rs](02_lifetime_annotations.rs)_

## Lifetime parameters

Declared like generics: `fn longest<'a>(x: &'a str, y: &'a str) -> &'a str`. It says the result is valid only while both inputs are.

_Practise in [03_lifetime_parameters.rs](03_lifetime_parameters.rs)_

## Lifetime elision

Rules that let you leave them out: with one reference input, the output gets its lifetime; in a method, the output gets the lifetime of `&self`.

_Practise in [04_lifetime_elision.rs](04_lifetime_elision.rs)_

## Struct lifetimes

`struct Parser<'a> { text: &'a str }` borrows its text, so it can't outlive that text. Owning a `String` is often simpler.

_Practise in [05_struct_lifetimes.rs](05_struct_lifetimes.rs)_

## Generic lifetimes

A type can be generic over a lifetime and a type together: `struct Ref<'a, T> { value: &'a T }`. Lifetimes are listed first.

_Practise in [06_generic_lifetimes.rs](06_generic_lifetimes.rs)_

## Static lifetime

`&'static T` is valid for the whole program, such as string literals. As a bound, `T: 'static` means `T` contains no short-lived borrows; owned types satisfy it.

_Practise in [07_static_lifetime.rs](07_static_lifetime.rs)_

## Lifetime bounds

`T: 'a` says that any references inside `T` live at least as long as `'a`.

_Practise in [08_lifetime_bounds.rs](08_lifetime_bounds.rs)_

## Lifetime relationships

`'a: 'b` means `'a` lasts at least as long as `'b`. A longer reference can be used where a shorter one is expected.

_Practise in [09_lifetime_relationships.rs](09_lifetime_relationships.rs)_

## Common mistakes

- Adding `'static` to make an error disappear.
- Trying to return a reference to a local value with annotations. Return an owned value.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
