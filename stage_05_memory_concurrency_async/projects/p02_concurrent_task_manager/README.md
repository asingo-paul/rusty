# Concurrent task manager

Runs many tasks and tracks their state.

**Stage:** [5: Memory, Concurrency and Asynchronous Programming](../../goals.md)  
**Practises:** shared state, locks, enums as state

## Requirements

- [ ] Tasks are pending, running, done or failed
- [ ] Limits how many run at once
- [ ] Status can be read while tasks run

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/tasks.json`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Add task priorities or cancellation.

## My notes

_What was hard, what I would change, what I learned._
