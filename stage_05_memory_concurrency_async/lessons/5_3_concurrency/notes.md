# 5.3 Concurrency: notes

Read each part, then write your own example in the matching numbered file.

## What is concurrency?

See [01_what_is_concurrency.md](01_what_is_concurrency.md).

## What is parallelism?

See [02_what_is_parallelism.md](02_what_is_parallelism.md).

## Processes versus threads

See [03_processes_versus_threads.md](03_processes_versus_threads.md).

## Creating threads

Rust's standard threads are operating system threads. Each has its own stack. Creating thousands is wasteful, so use a pool or async tasks.

_Practise in [04_creating_threads.rs](04_creating_threads.rs)_

## thread::spawn

`thread::spawn(move || { ... })` starts a thread. It must own its data. `thread::scope` lets threads borrow local data safely.

_Practise in [05_thread_spawn.rs](05_thread_spawn.rs)_

## join handles

`spawn` returns a handle. `handle.join()` waits and returns the thread's result, or an `Err` if it panicked. When `main` ends, other threads are stopped.

_Practise in [06_join_handles.rs](06_join_handles.rs)_

## Message passing

Threads send values instead of sharing them. Sending transfers ownership, so the sender can't touch the value any more.

_Practise in [07_message_passing.rs](07_message_passing.rs)_

## Channels

`mpsc::channel()` gives a sender and a receiver: many senders, one receiver. The receiving loop ends when all senders are dropped. `sync_channel(n)` limits the queue.

_Practise in [08_channels.rs](08_channels.rs)_

## Shared-state concurrency

Several threads access the same data under a lock. It is simple for counters and caches, but every access must be protected.

_Practise in [09_shared_state_concurrency.rs](09_shared_state_concurrency.rs)_

## Mutexes

`let mut n = m.lock().unwrap(); *n += 1;`. Keep the locked section short. If a thread panics while holding it, the mutex becomes *poisoned*.

_Practise in [10_mutexes.rs](10_mutexes.rs)_

## Arc and Mutex together

`Arc` lets each thread own a handle, and `Mutex` controls changes. Clone the `Arc` for each thread before moving it in.

_Practise in [11_arc_and_mutex_together.rs](11_arc_and_mutex_together.rs)_

## Deadlocks

Two threads each wait for a lock the other holds. Always take locks in the same order, and hold as few as possible. Rust doesn't prevent this.

_Practise in [12_deadlocks.rs](12_deadlocks.rs)_

## Race conditions

The result depends on timing. Rust prevents **data races** (unsynchronised access to the same memory), but not logical races such as check-then-act.

_Practise in [13_race_conditions.rs](13_race_conditions.rs)_

## Atomic operations

`AtomicUsize` and similar types change a value in one indivisible step, without a lock. Good for counters and flags. When unsure of the ordering, start with `SeqCst`.

_Practise in [14_atomic_operations.rs](14_atomic_operations.rs)_

## Send and Sync

`Send`: a value can move to another thread. `Sync`: `&T` can be used from several threads. The compiler works both out. `Rc` has neither.

_Practise in [15_send_and_sync.rs](15_send_and_sync.rs)_

## Common mistakes

- Forgetting to `join`, so that the program ends before the work is done.
- Holding a lock while doing slow work such as reading a file.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
