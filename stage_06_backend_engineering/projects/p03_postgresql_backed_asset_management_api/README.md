# PostgreSQL-backed asset management API

Tracks assets, who holds them and their history.

**Stage:** [6: Backend Engineering with Rust](../../goals.md)  
**Practises:** schema design, joins, constraints, transactions

## Requirements

- [ ] Assets, people and assignments are related tables
- [ ] Assigning an asset uses a transaction
- [ ] An asset can't be held by two people at once

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/assets.json`, `samples/requests.http`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Find a slow query and improve it with an index.

## My notes

_What was hard, what I would change, what I learned._
