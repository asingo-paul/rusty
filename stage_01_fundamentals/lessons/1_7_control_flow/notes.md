# 1.7 Control flow: notes

Read each part, then write your own example in the matching numbered file.

## if and else

`if` runs a block when a condition is true. No brackets are needed around the condition, but braces are required. As an expression, both branches must have the same type.

_Practise in [01_if_and_else.rs](01_if_and_else.rs)_

## else if

Checks several conditions in order and runs only the first match. If you compare one value with many options, `match` is clearer.

_Practise in [02_else_if.rs](02_else_if.rs)_

## match introduction

`match` compares a value with patterns and must cover every possibility. `_` means "anything else": `match n { 1 => "one", 2 | 3 => "few", _ => "many" }`.

_Practise in [03_match_introduction.rs](03_match_introduction.rs)_

## loop

`loop` repeats forever until `break`. It suits menus and retries.

_Practise in [04_loop.rs](04_loop.rs)_

## while

`while` repeats as long as a condition is true. Use it when you don't know the number of rounds in advance.

_Practise in [05_while.rs](05_while.rs)_

## for

`for x in 0..5` gives 0 to 4, and `0..=5` includes 5. `for` is the usual choice for ranges and collections, and avoids index mistakes.

_Practise in [06_for.rs](06_for.rs)_

## break

Leaves the nearest loop at once. In `loop` it can return a value: `let n = loop { break 5; };`.

_Practise in [07_break.rs](07_break.rs)_

## continue

Skips the rest of this round and starts the next one.

_Practise in [08_continue.rs](08_continue.rs)_

## Loop labels

Name an outer loop to control it from an inner one: `'outer: for ...`, then `break 'outer;` or `continue 'outer;`.

_Practise in [09_loop_labels.rs](09_loop_labels.rs)_

## Common mistakes

- Counting with `while` and an index where `for` is simpler.
- Mixing up `..` and `..=`.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
