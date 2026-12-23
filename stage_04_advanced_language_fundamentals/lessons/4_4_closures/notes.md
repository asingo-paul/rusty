# 4.4 Closures: notes

Read each part, then write your own example in the matching numbered file.

## Closure syntax

A closure is an unnamed function you can store or pass: `|x| x + 1`. Use braces for several lines.

_Practise in [01_closure_syntax.rs](01_closure_syntax.rs)_

## Closure parameters

Listed between the bars: `|a, b| a + b`. Types are optional: `|a: i32| a * 2`.

_Practise in [02_closure_parameters.rs](02_closure_parameters.rs)_

## Closure return values

The value of the body is returned. With an explicit return type, the braces are required: `|x: i32| -> i32 { x + 1 }`.

_Practise in [03_closure_return_values.rs](03_closure_return_values.rs)_

## Closure type inference

The types are fixed by the first use. A closure used with an `i32` can't then be used with a `String`.

_Practise in [04_closure_type_inference.rs](04_closure_type_inference.rs)_

## Fn

Can be called many times and only reads what it captured, or captures nothing.

_Practise in [05_fn.rs](05_fn.rs)_

## FnMut

Can be called many times and may change what it captured. The closure variable must be `mut` to call it.

_Practise in [06_fnmut.rs](06_fnmut.rs)_

## FnOnce

Can be called at least once. A closure that moves a captured value out can only be called one time. Every closure implements it.

_Practise in [07_fnonce.rs](07_fnonce.rs)_

## Capturing variables

Closures use surrounding variables by reference, mutable reference or value, whichever is the least needed. `move` forces ownership, which threads usually need.

_Practise in [08_capturing_variables.rs](08_capturing_variables.rs)_

## Common mistakes

- Asking for `Fn` when `FnMut` or `FnOnce` would accept more closures.
- Using a variable after a `move` closure took it.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
