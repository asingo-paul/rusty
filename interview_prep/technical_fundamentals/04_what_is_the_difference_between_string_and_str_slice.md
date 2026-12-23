# What is the difference between String and &str?

Try to answer aloud for one or two minutes before reading on.

## Model answer

`String` is an owned, growable, heap-allocated text. `&str` is a borrowed view of UTF-8 text stored somewhere: in a `String`, or in the program for a literal. I take `&str` as a parameter because it accepts both, and use `String` when I must own or change the text.

## Points to mention

- Owned versus borrowed
- Pointer, length and capacity versus pointer and length
- Deref coercion

## Likely follow-up questions

- Why can't you index a `String`?
- What does `len()` count?

## My version

_Write your own answer, with an example from one of your projects._
