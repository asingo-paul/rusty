# 5.4 Asynchronous Rust: notes

Read each part, then write your own example in the matching numbered file.

## What is asynchronous programming?

See [01_what_is_asynchronous_programming.md](01_what_is_asynchronous_programming.md).

## Blocking versus non-blocking

See [02_blocking_versus_non_blocking.md](02_blocking_versus_non_blocking.md).

## async functions

`async fn load() -> String` returns a future. Calling it runs **nothing** until the future is awaited or spawned.

_Practise in [03_async_functions.rs](03_async_functions.rs)_

## await

`load().await` runs the future and pauses this task until it is ready. Meanwhile the thread can do other work. It is only allowed inside async code.

_Practise in [04_await.rs](04_await.rs)_

## Futures

A `Future` is a value that represents work which will finish later. The compiler turns async functions into state machines.

_Practise in [05_futures.rs](05_futures.rs)_

## Future polling

The executor calls `poll`. The answer is `Ready(value)` or `Pending`. If pending, a *waker* tells the executor when to try again.

_Practise in [06_future_polling.rs](06_future_polling.rs)_

## Executors

The part that polls futures until they finish. Rust's standard library doesn't include a general one.

_Practise in [07_executors.rs](07_executors.rs)_

## Async runtimes

A runtime combines an executor with timers and network I/O. Tokio is the most widely used.

_Practise in [08_async_runtimes.rs](08_async_runtimes.rs)_

## Tokio

Add it with `cargo add tokio --features full` while learning. `#[tokio::main]` starts the runtime for `main`.

_Practise in [09_tokio.rs](09_tokio.rs)_

## Tasks

`tokio::spawn(async move { ... })` runs a task in the background and returns a handle you can await. Tasks are much lighter than threads.

_Practise in [10_tasks.rs](10_tasks.rs)_

## Async channels

`tokio::sync::mpsc` (many to one), `oneshot` (a single reply), `broadcast` (everyone gets it) and `watch` (latest value). A bounded channel slows down fast senders.

_Practise in [11_async_channels.rs](11_async_channels.rs)_

## Async mutexes

Use `tokio::sync::Mutex` only if you must hold the lock across an `.await`. For short sections without one, `std::sync::Mutex` is fine.

_Practise in [12_async_mutexes.rs](12_async_mutexes.rs)_

## Timeouts

`tokio::time::timeout(duration, future).await` gives an error if it takes too long. Put one on every network call.

_Practise in [13_timeouts.rs](13_timeouts.rs)_

## Cancellation

Dropping a future stops it at its last `.await`. Dropping a task's handle does **not** stop the task; use `abort()` or a cancellation token.

_Practise in [14_cancellation.rs](14_cancellation.rs)_

## Concurrent task execution

`join!` waits for all, `try_join!` stops at the first error, `select!` continues with whichever finishes first, and `JoinSet` manages a changing number of tasks.

_Practise in [15_concurrent_task_execution.rs](15_concurrent_task_execution.rs)_

## Async error handling

`?` works as usual. Awaiting a spawned task gives a `Result` around its own result, because the task may have panicked or been cancelled.

_Practise in [16_async_error_handling.rs](16_async_error_handling.rs)_

## Common mistakes

- Holding a `std::sync::Mutex` guard across an `.await`.
- Starting unlimited tasks. Use a semaphore or a bounded queue.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
