# User authentication API

Lets users register, log in and reach protected routes.

**Stage:** [6: Backend Engineering with Rust](../../goals.md)  
**Practises:** Axum, SQLx, JWT, middleware

## Requirements

- [ ] Passwords are hashed with a password-hashing algorithm such as Argon2
- [ ] Protected routes reject missing or expired tokens
- [ ] Errors don't reveal whether an email exists

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/requests.http`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Refresh tokens and rate limiting on login.

## My notes

_What was hard, what I would change, what I learned._
