# 1.6 Functions: notes

Read each part, then write your own example in the matching numbered file.

## Function declarations

`fn greet() { }` declares a function. Its order in the file doesn't matter, and every program starts at `main`.

_Practise in [01_function_declarations.rs](01_function_declarations.rs)_

## Parameters

Each parameter needs a name and a type: `fn add(a: i32, b: i32)`. The caller passes *arguments* that must match.

_Practise in [02_parameters.rs](02_parameters.rs)_

## Return types

The type after `->` is what the function gives back: `fn add(a: i32, b: i32) -> i32`. Without it, the function returns `()`.

_Practise in [03_return_types.rs](03_return_types.rs)_

## Expressions versus statements

A **statement** does something and has no useful value, such as `let x = 5;`. An **expression** produces a value, such as `x + 1`, a block or an `if`.

_Practise in [04_expressions_versus_statements.rs](04_expressions_versus_statements.rs)_

## Returning values

The last expression, without a semicolon, is the return value: `a + b`. Use `return` to leave early. Adding a semicolon to the last line makes the function return `()`.

_Practise in [05_returning_values.rs](05_returning_values.rs)_

## Function scope

A function sees only its parameters, its own variables, and items such as constants. It can't see the caller's variables.

_Practise in [06_function_scope.rs](06_function_scope.rs)_

## Nested functions

A function can be declared inside another and is only visible there. It can't use the outer function's variables; that needs a closure (Stage 4).

_Practise in [07_nested_functions.rs](07_nested_functions.rs)_

## Basic recursion

A recursive function calls itself. It needs a **base case** that stops, and each call must move toward it. Very deep recursion overflows the stack.

_Practise in [08_basic_recursion.rs](08_basic_recursion.rs)_

## Common mistakes

- Ending the return expression with a semicolon.
- Writing one long `main` instead of small functions with clear names.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
