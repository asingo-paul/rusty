# What are generics?

Try to answer aloud for one or two minutes before reading on.

## Model answer

Generics let me write code once for many types, such as `Vec<T>`. Trait bounds state what the type must support. The compiler creates a specific version per type (monomorphization), so it runs as fast as hand-written code, but compile time and program size can grow.

## Points to mention

- Type parameters
- Trait bounds
- Monomorphization

## Likely follow-up questions

- Generic parameter or associated type?
- What does it cost?

## My version

_Write your own answer, with an example from one of your projects._
