# Background job processing service

A service that takes jobs from PostgreSQL and runs them.

**Stage:** [6: Backend Engineering with Rust](../../goals.md)  
**Practises:** transactions, row locking, graceful shutdown, tracing

## Requirements

- [ ] Jobs survive a restart
- [ ] Two workers never run the same job at the same time
- [ ] Failures are retried and recorded

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/jobs.json`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Add metrics and a health check.

## My notes

_What was hard, what I would change, what I learned._
