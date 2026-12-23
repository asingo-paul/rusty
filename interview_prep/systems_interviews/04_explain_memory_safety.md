# Explain memory safety

Try to answer aloud for one or two minutes before reading on.

## Model answer

Memory safety means a program never uses memory it shouldn't: no use-after-free, double free, out-of-bounds access or data races. C leaves this to the programmer, and garbage-collected languages handle lifetime at run time. Safe Rust uses compile-time ownership and borrowing, plus run-time bounds checks.

## Points to mention

- Types of violations
- Compile-time and run-time checks
- Limits: `unsafe` and leaks

## Likely follow-up questions

- Is a memory leak unsafe?
- Does Rust prevent integer overflow?

## My version

_Write your own answer, with an example from one of your projects._
