# 6.5 Authentication and security: notes

Read each part, then write your own example in the matching numbered file.

## Password hashing

Never store passwords. Store a slow, salted hash made with Argon2id. Use a tested crate and its verify function. Fast hashes such as SHA-256 are wrong for this.

_Practise in [01_password_hashing.rs](01_password_hashing.rs)_

## JWT

A signed token with claims such as the user ID and expiry. It is signed, **not encrypted**: anyone can read it. Check the signature, algorithm and expiry, and keep the lifetime short.

_Practise in [02_jwt.rs](02_jwt.rs)_

## Session management

Server-side sessions are easy to revoke. Tokens need no lookup but are hard to cancel. For an ordinary web app, sessions in a secure cookie are a good default.

_Practise in [03_session_management.rs](03_session_management.rs)_

## Role-based access control

Give users roles and roles permissions. Check on the server for every request, and also check that the record belongs to the user.

_Practise in [04_role_based_access_control.rs](04_role_based_access_control.rs)_

## Input validation

Accept what is known to be good: type, length, range, format. Do it at the edge of the system, and convert to a type that can only hold valid values.

_Practise in [05_input_validation.rs](05_input_validation.rs)_

## SQL injection prevention

Use bound parameters for every value. Table and column names can't be bound, so choose them from a fixed list in your code.

_Practise in [06_sql_injection_prevention.rs](06_sql_injection_prevention.rs)_

## Secrets management

Keep keys and passwords out of code, logs and git. If one is committed, **replace it**; deleting the line leaves it in the history.

_Practise in [07_secrets_management.rs](07_secrets_management.rs)_

## Environment variables

Configuration given from outside the program, read with `std::env::var`. A `.env` file is handy locally. Commit only `.env.example` with fake values.

_Practise in [08_environment_variables.rs](08_environment_variables.rs)_

## Rate limiting

Limit requests per user or address over time and answer 429 when exceeded. Most important on login and expensive routes.

_Practise in [09_rate_limiting.rs](09_rate_limiting.rs)_

## Secure error handling

Tell the client little and the log more. At login, use the same message for an unknown email and a wrong password.

_Practise in [10_secure_error_handling.rs](10_secure_error_handling.rs)_

## TLS basics

TLS encrypts the connection and checks the server's certificate. Use an established library or a proxy, renew certificates automatically, and never turn verification off.

_Practise in [11_tls_basics.rs](11_tls_basics.rs)_

## Common mistakes

- Inventing your own cryptography.
- Logging passwords, tokens or whole request bodies.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
