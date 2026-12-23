# Explain lifetimes

Try to answer aloud for one or two minutes before reading on.

## Model answer

A lifetime is the part of the program in which a reference is valid. The compiler usually infers it. I add annotations when it can't tell how input and output references are related, as in a function returning one of two string slices. Annotations describe relationships; they don't extend the life of data.

## Points to mention

- Elision rules
- Structs that hold references
- `'static`

## Likely follow-up questions

- What does `T: 'static` mean?
- When would you store owned data instead?

## My version

_Write your own answer, with an example from one of your projects._
