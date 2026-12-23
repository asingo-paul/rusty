# Multi-tenant backend application

One backend that serves several organisations separately.

**Stage:** [6: Backend Engineering with Rust](../../goals.md)  
**Practises:** authorization, middleware, data isolation

## Requirements

- [ ] Every request belongs to a known tenant
- [ ] Tests prove that one tenant can't read another's data
- [ ] Roles apply within a tenant

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/requests.http`, `samples/tenants.json`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Try PostgreSQL row-level security.

## My notes

_What was hard, what I would change, what I learned._
