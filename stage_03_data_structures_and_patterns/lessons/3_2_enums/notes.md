# 3.2 Enums: notes

Read each part, then write your own example in the matching numbered file.

## Defining enums

An enum is a type that is exactly one of several options: `enum Status { Active, Blocked }`.

_Practise in [01_defining_enums.rs](01_defining_enums.rs)_

## Enum variants

Name a variant with its type: `Status::Active`. All variants have the same type, `Status`.

_Practise in [02_enum_variants.rs](02_enum_variants.rs)_

## Data inside enum variants

Variants can carry different data: `enum Shape { Circle(f64), Rect { w: f64, h: f64 } }`. This keeps data only where it makes sense.

_Practise in [03_data_inside_enum_variants.rs](03_data_inside_enum_variants.rs)_

## match expressions

`match` chooses by variant and unpacks its data: `Shape::Circle(r) => 3.14 * r * r`. A *guard* adds a condition: `x if x > 0`.

_Practise in [04_match_expressions.rs](04_match_expressions.rs)_

## if let

Use it when only one pattern matters: `if let Some(name) = user { }`. It can have an `else`.

_Practise in [05_if_let.rs](05_if_let.rs)_

## let else

Unpack or leave early: `let Some(id) = found else { return; };`. After it, `id` is available without extra nesting.

_Practise in [06_let_else.rs](06_let_else.rs)_

## Exhaustive matching

The compiler requires every variant to be handled. Avoid `_` on your own enums, so that adding a variant shows you every place to update.

_Practise in [07_exhaustive_matching.rs](07_exhaustive_matching.rs)_

## Nested enums

An enum can contain another enum, and patterns can look inside both: `Event::Key(Key::Enter)`. An enum that contains itself needs `Box`.

_Practise in [08_nested_enums.rs](08_nested_enums.rs)_

## Common mistakes

- Matching on a value and accidentally moving its data. Match on `&value`.
- Using several `bool` fields where one enum would forbid impossible combinations.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
