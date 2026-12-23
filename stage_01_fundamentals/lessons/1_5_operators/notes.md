# 1.5 Operators: notes

Read each part, then write your own example in the matching numbered file.

## Arithmetic operators

`+ - * / %`. Dividing integers drops the fraction: `7 / 2` is `3`. Both sides must have the same type. Integer division by zero panics.

_Practise in [01_arithmetic_operators.rs](01_arithmetic_operators.rs)_

## Comparison operators

`== != < > <= >=` produce a `bool`. Both sides must have comparable types.

_Practise in [02_comparison_operators.rs](02_comparison_operators.rs)_

## Logical operators

`&&` (and), `||` (or) and `!` (not). `&&` and `||` *short-circuit*: the right side isn't run if the left side already decides the answer.

_Practise in [03_logical_operators.rs](03_logical_operators.rs)_

## Assignment operators

`=` stores a value in a variable. An assignment has the value `()`, so `a = b = 5` doesn't do what it does in C.

_Practise in [04_assignment_operators.rs](04_assignment_operators.rs)_

## Compound assignment

`+= -= *= /= %=` update a variable: `total += 5;`. The variable must be `mut`. Rust has no `++` or `--`.

_Practise in [05_compound_assignment.rs](05_compound_assignment.rs)_

## Operator precedence

Multiplication and division come before addition, then comparisons, then `&&`, then `||`. Use brackets when a reader might hesitate.

_Practise in [06_operator_precedence.rs](06_operator_precedence.rs)_

## Common mistakes

- Expecting `1 / 2` to be `0.5`. Use `1.0 / 2.0`.
- Writing `=` where you mean `==` in a condition.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
