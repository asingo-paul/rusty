# Asynchronous HTTP client

Fetches many URLs at the same time.

**Stage:** [5: Memory, Concurrency and Asynchronous Programming](../../goals.md)  
**Practises:** async/await, Tokio tasks, error context

## Requirements

- [ ] Requests run concurrently with a limit
- [ ] Each has a timeout
- [ ] Prints the status and time for each URL

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/urls.txt`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Retry temporary failures.

## My notes

_What was hard, what I would change, what I learned._
