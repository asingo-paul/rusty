# Explain async and await

Try to answer aloud for one or two minutes before reading on.

## Model answer

An `async fn` returns a future, which does nothing until it is polled. `.await` pauses the task until the result is ready, so the thread can run other tasks. A runtime such as Tokio polls the futures. It suits a lot of waiting on I/O; for heavy calculation I use threads.

## Points to mention

- Futures are lazy
- Runtime
- Don't block

## Likely follow-up questions

- What happens if you block in async code?
- What is the difference between a task and a thread?

## My version

_Write your own answer, with an example from one of your projects._
