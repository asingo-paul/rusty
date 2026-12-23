# CSV processing application

Reads a CSV file, processes it and writes the result.

**Stage:** [4: Advanced Language Fundamentals](../../goals.md)  
**Practises:** iterators, traits, errors, integration tests

## Requirements

- [ ] Turns rows into typed records
- [ ] Reports the line number of bad rows
- [ ] Handles an empty file

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/empty.csv`, `samples/malformed.csv`, `samples/valid.csv`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Handle quoted fields containing commas, then compare with the `csv` crate.

## My notes

_What was hard, what I would change, what I learned._
