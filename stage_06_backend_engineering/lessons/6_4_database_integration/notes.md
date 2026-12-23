# 6.4 Database integration: notes

Read each part, then write your own example in the matching numbered file.

## SQLx

An async SQL library, not an ORM: you write SQL. The `query!` macros check it against a real database while compiling; `sqlx::query` doesn't.

_Practise in [01_sqlx.rs](01_sqlx.rs)_

## Database connection pools

Opening a connection is slow, so a pool keeps some open and lends them out. Create one at start-up and set a maximum.

_Practise in [02_database_connection_pools.rs](02_database_connection_pools.rs)_

## Async queries

`fetch_one` expects a row, `fetch_optional` returns an `Option`, `fetch_all` returns a `Vec`, and `execute` is for changes.

_Practise in [03_async_queries.rs](03_async_queries.rs)_

## Migrations

Numbered SQL files that change the schema step by step. Run them with `sqlx migrate run`. Never edit one that has been applied elsewhere; add a new one.

_Practise in [04_migrations.rs](04_migrations.rs)_

## Prepared statements

The SQL and the values travel separately: `WHERE id = $1` with `.bind(id)`. This prevents injection and lets the database reuse its plan.

_Practise in [05_prepared_statements.rs](05_prepared_statements.rs)_

## Transactions

`let mut tx = pool.begin().await?;`, run queries with `&mut *tx`, then `tx.commit().await?`. If it is dropped without a commit, it is rolled back.

_Practise in [06_transactions.rs](06_transactions.rs)_

## Repository patterns

Put data access behind functions or a trait, such as `find_asset(id)`. Handlers stay simple, and tests can replace the database when useful.

_Practise in [07_repository_patterns.rs](07_repository_patterns.rs)_

## Database error handling

Turn known cases into meaningful ones: a missing row becomes 404, a unique violation becomes 409. Log the rest and return a plain 500.

_Practise in [08_database_error_handling.rs](08_database_error_handling.rs)_

## Common mistakes

- Building SQL with `format!` from user input.
- Running one query per item in a loop (the N+1 problem). Use a join or `= ANY($1)`.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
