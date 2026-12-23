# Background job processing system

Accepts jobs and runs them in the background.

**Stage:** [5: Memory, Concurrency and Asynchronous Programming](../../goals.md)  
**Practises:** async channels, tasks, cancellation, error types

## Requirements

- [ ] A queue feeds several workers
- [ ] Failed jobs are retried a limited number of times
- [ ] Shuts down without losing accepted jobs

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/jobs.json`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Delay a job until a given time.

## My notes

_What was hard, what I would change, what I learned._
