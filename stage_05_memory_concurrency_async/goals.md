# Stage 5: Memory, Concurrency and Asynchronous Programming

**Objective:** Understand how Rust handles complex memory ownership and concurrent workloads.  
**Target:** Weeks 8–10 (a target, not a deadline)

## What to expect

You share data between threads and run many tasks at once. Rust turns data races into compile errors, but deadlocks and logic mistakes are still yours to avoid.

**Likely sticking point:** Holding a lock for too long, and blocking inside async code.

## What you should be able to do

### [5.1 Smart pointers](lessons/5_1_smart_pointers/)

- [ ] Choose between `Box`, `Rc`, `Arc`, `RefCell` and `Mutex` and defend the choice
- [ ] Create a reference cycle, then break it with `Weak`

### [5.2 Memory and advanced ownership](lessons/5_2_memory_and_advanced_ownership/)

- [ ] Write a small smart pointer with `Deref` and `Drop`
- [ ] Explain alignment and padding
- [ ] Say in one or two sentences what problem `Pin` solves

### [5.3 Concurrency](lessons/5_3_concurrency/)

- [ ] Share work between threads using channels and using `Arc<Mutex<T>>`
- [ ] Cause a deadlock on purpose and fix it
- [ ] Explain what `Send` and `Sync` promise

### [5.4 Asynchronous Rust](lessons/5_4_asynchronous_rust/)

- [ ] Explain what happens when a future is awaited
- [ ] Run tasks concurrently with timeouts and cancellation
- [ ] Recognise code that would block the runtime

### [5.5 Advanced error handling](lessons/5_5_advanced_error_handling/)

- [ ] Design an error type that keeps the original cause
- [ ] Explain why libraries often use `thiserror` and applications often use `anyhow`

## What you will build

1. [Multi-threaded file processor](projects/p01_multi_threaded_file_processor/README.md): Processes many files in parallel.
2. [Concurrent task manager](projects/p02_concurrent_task_manager/README.md): Runs many tasks and tracks their state.
3. [TCP network client](projects/p03_tcp_network_client/README.md): A client that talks to a TCP server.
4. [Asynchronous HTTP client](projects/p04_asynchronous_http_client/README.md): Fetches many URLs at the same time.
5. [Background job processing system](projects/p05_background_job_processing_system/README.md): Accepts jobs and runs them in the background.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Build a concurrent or asynchronous application that handles multiple tasks, errors and shared state safely.
