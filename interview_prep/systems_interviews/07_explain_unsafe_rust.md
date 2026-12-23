# Explain unsafe Rust

Try to answer aloud for one or two minutes before reading on.

## Model answer

`unsafe` allows operations the compiler can't check, such as reading through raw pointers and calling C functions. It doesn't turn off the borrow checker. The programmer must make sure the rules hold. I keep such blocks small, hide them behind a safe interface, document the reasons and test with Miri.

## Points to mention

- Five extra abilities
- Soundness
- Safe wrapper

## Likely follow-up questions

- What is undefined behaviour?
- When is `unsafe` justified?

## My version

_Write your own answer, with an example from one of your projects._
