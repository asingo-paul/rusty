# 4.1 Generics: notes

Read each part, then write your own example in the matching numbered file.

## Generic functions

`fn first<T>(items: &[T]) -> Option<&T>` works for any type `T`. You write the logic once.

_Practise in [01_generic_functions.rs](01_generic_functions.rs)_

## Generic structs

`struct Pair<T> { a: T, b: T }`. Use two parameters, `<T, U>`, when the types may differ.

_Practise in [02_generic_structs.rs](02_generic_structs.rs)_

## Generic enums

`Option<T>` and `Result<T, E>` are generic enums you already use.

_Practise in [03_generic_enums.rs](03_generic_enums.rs)_

## Generic methods

`impl<T> Pair<T> { }` gives methods to every `Pair`. `impl Pair<f64> { }` gives them only to pairs of `f64`.

_Practise in [04_generic_methods.rs](04_generic_methods.rs)_

## Generic types

`Vec<i32>` and `Vec<String>` are different concrete types made from one generic type. Sometimes you must name it: `"5".parse::<i32>()` (the *turbofish*).

_Practise in [05_generic_types.rs](05_generic_types.rs)_

## Monomorphization

The compiler creates a separate version for each concrete type used. The result is fast, at the price of longer compiles and larger programs.

_Practise in [06_monomorphization.rs](06_monomorphization.rs)_

## Generic constraints

A constraint (*bound*) says what `T` must be able to do: `fn largest<T: PartialOrd>(...)`. Without one, you can do almost nothing with a `T`.

_Practise in [07_generic_constraints.rs](07_generic_constraints.rs)_

## Common mistakes

- Making code generic before a second type needs it.
- Adding more bounds than the function uses.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
