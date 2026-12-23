# 3.1 Structs: notes

Read each part, then write your own example in the matching numbered file.

## Defining structs

A struct groups named fields into your own type: `struct User { name: String, age: u32 }`.

_Practise in [01_defining_structs.rs](01_defining_structs.rs)_

## Creating instances

`let u = User { name: String::from("Ana"), age: 30 };`. Every field needs a value. If a variable has the field's name, write just `name`.

_Practise in [02_creating_instances.rs](02_creating_instances.rs)_

## Field access

Read with `u.name`. Taking a non-`Copy` field out moves it, and then the whole struct can't be used. Borrow with `&u.name`.

_Practise in [03_field_access.rs](03_field_access.rs)_

## Mutable structs

The whole variable is `mut` or not; you can't mark single fields. Then `u.age += 1;` works.

_Practise in [04_mutable_structs.rs](04_mutable_structs.rs)_

## Tuple structs

Fields without names: `struct Meters(f64);`. Wrapping one value like this (the *newtype* pattern) stops you mixing up units.

_Practise in [05_tuple_structs.rs](05_tuple_structs.rs)_

## Unit-like structs

A struct with no fields: `struct Marker;`. It is useful when a type needs behaviour (a trait) but no data.

_Practise in [06_unit_like_structs.rs](06_unit_like_structs.rs)_

## Struct update syntax

`User { age: 31, ..old }` takes the remaining fields from `old`. Non-`Copy` fields are moved out of `old`.

_Practise in [07_struct_update_syntax.rs](07_struct_update_syntax.rs)_

## Methods

Functions called on a value: `u.greet()`. Use `&self` to read, `&mut self` to change and `self` to consume the value.

_Practise in [08_methods.rs](08_methods.rs)_

## Associated functions

Functions without `self`, called with `::`, such as `User::new("Ana")`. They are often constructors; `new` is a convention, not a keyword.

_Practise in [09_associated_functions.rs](09_associated_functions.rs)_

## impl blocks

`impl User { }` holds the methods and associated functions of a type. A type can have several such blocks.

_Practise in [10_impl_blocks.rs](10_impl_blocks.rs)_

## Common mistakes

- Storing `&str` in a struct too early, which forces you into lifetimes. Use `String` at first.
- Taking `self` in a method that only reads.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
