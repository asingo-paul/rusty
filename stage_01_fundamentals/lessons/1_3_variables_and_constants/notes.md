# 1.3 Variables and constants: notes

Read each part, then write your own example in the matching numbered file.

## Variable declaration

A variable gives a name to a value: `let age = 30;`. You can add the type yourself: `let age: u32 = 30;`.

_Practise in [01_variable_declaration.rs](01_variable_declaration.rs)_

## let

`let` creates a *binding*. Bindings are immutable by default, so assigning again is an error. This makes code easier to follow.

_Practise in [02_let.rs](02_let.rs)_

## mut

`let mut count = 0;` allows the value to change later. The type still can't change. Add `mut` only when you need it.

_Practise in [03_mut.rs](03_mut.rs)_

## Constants

`const MAX_USERS: u32 = 100;` always needs a type, its value must be known at compile time, and it may be declared outside functions.

_Practise in [04_constants.rs](04_constants.rs)_

## Variable shadowing

A second `let` with the same name creates a **new** variable that hides the old one: `let x = "5"; let x = x.len();`. Unlike `mut`, this can change the type.

_Practise in [05_variable_shadowing.rs](05_variable_shadowing.rs)_

## Naming conventions

Variables, functions and modules use `snake_case`, types use `UpperCamelCase` and constants use `SCREAMING_SNAKE_CASE`. The compiler warns when you don't.

_Practise in [06_naming_conventions.rs](06_naming_conventions.rs)_

## Scope

A variable exists from its declaration to the end of its block `{ }`. An inner block can see outer variables, but not the other way round.

_Practise in [07_scope.rs](07_scope.rs)_

## Initialization

A variable must have a value before you read it. You may declare first and assign once later, but the compiler checks that every path assigns it.

_Practise in [08_initialization.rs](08_initialization.rs)_

## Common mistakes

- Adding `mut` everywhere to avoid errors.
- Expecting shadowing in an inner block to change the outer variable.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
