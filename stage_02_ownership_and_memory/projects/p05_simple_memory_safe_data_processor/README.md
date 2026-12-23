# Simple memory-safe data processor

Processes a list of records through several steps.

**Stage:** [2: Ownership, Borrowing and Memory Management](../../goals.md)  
**Practises:** moves, borrowing, slices, `Drop`

## Requirements

- [ ] Loads, filters and summarises the records
- [ ] Uses no `clone()` unless you can justify it in a comment
- [ ] You can say who owns the data at each step

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/records.txt`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Print a message when the data is dropped, and predict when it appears.

## My notes

_What was hard, what I would change, what I learned._
