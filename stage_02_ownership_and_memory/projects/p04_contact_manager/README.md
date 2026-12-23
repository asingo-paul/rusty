# Contact manager

Stores contacts in memory while the program runs.

**Stage:** [2: Ownership, Borrowing and Memory Management](../../goals.md)  
**Practises:** ownership inside a collection, `&` versus `&mut`

## Requirements

- [ ] Add, list, find and delete contacts
- [ ] Searching must not copy the whole list
- [ ] Handles a contact that doesn't exist

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/contacts.txt`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Edit a contact in place. You will need a little of `Vec` from Stage 3.

## My notes

_What was hard, what I would change, what I learned._
