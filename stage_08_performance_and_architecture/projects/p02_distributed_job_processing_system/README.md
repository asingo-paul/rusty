# Distributed job processing system

Jobs shared across several worker processes.

**Stage:** [8: Performance, Architecture and Engineering Mastery](../../goals.md)  
**Practises:** distributed systems, idempotency, fault tolerance

## Requirements

- [ ] A crashed worker's jobs are picked up by another
- [ ] Running a job twice does no harm
- [ ] Retries wait longer each time

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/jobs.json`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Kill workers at random and prove nothing is lost.

## My notes

_What was hard, what I would change, what I learned._
