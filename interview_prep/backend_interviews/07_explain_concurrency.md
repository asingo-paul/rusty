# Explain concurrency

Try to answer aloud for one or two minutes before reading on.

## Model answer

Concurrency means handling several tasks in overlapping time; parallelism means running them at the same instant. In a Rust backend, async tasks handle many waiting connections on few threads, and heavy work goes to a separate thread pool. Shared state is protected with locks or passed as messages, and the database protects shared data with transactions.

## Points to mention

- Concurrency versus parallelism
- Async for I/O
- Protecting shared state

## Likely follow-up questions

- Two users buy the last item at once: what do you do?
- What is backpressure?

## My version

_Write your own answer, with an example from one of your projects._
