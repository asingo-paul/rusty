# Multi-threaded file processor

Processes many files in parallel.

**Stage:** [5: Memory, Concurrency and Asynchronous Programming](../../goals.md)  
**Practises:** threads, channels, `Arc`, `Mutex`

## Requirements

- [ ] Uses a fixed number of worker threads
- [ ] Combines the results correctly
- [ ] One unreadable file doesn't stop the rest

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/input/file_01.txt`, `samples/input/file_02.txt`, `samples/input/file_03.txt`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Compare the speed with 1, 2, 4 and 8 threads.

## My notes

_What was hard, what I would change, what I learned._
