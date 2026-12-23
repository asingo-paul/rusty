# 6.3 Databases: notes

Read each part, then write your own example in the matching numbered file.

## Relational databases

Data in tables that refer to each other. You describe the result you want with SQL, and the database decides how to get it.

_Practise in [01_relational_databases.sql](01_relational_databases.sql)_

## PostgreSQL

A free, reliable, feature-rich relational database. Connect with `psql`. `\dt` lists tables and `\d name` describes one.

_Practise in [02_postgresql.sql](02_postgresql.sql)_

## Tables

A table holds one kind of thing. Each column has a name and type: `CREATE TABLE assets (id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name TEXT NOT NULL);`.

_Practise in [03_tables.sql](03_tables.sql)_

## Rows and columns

A row is one record and a column is one property. Rows have no order unless you ask with `ORDER BY`.

_Practise in [04_rows_and_columns.sql](04_rows_and_columns.sql)_

## Primary keys

Uniquely identifies a row; it can't repeat or be null. Use a generated number or a UUID instead of changeable data such as an email.

_Practise in [05_primary_keys.sql](05_primary_keys.sql)_

## Foreign keys

A column that refers to a row in another table: `owner_id BIGINT REFERENCES users(id)`. The database refuses a reference to a row that doesn't exist.

_Practise in [06_foreign_keys.sql](06_foreign_keys.sql)_

## Relationships

One-to-many: put the foreign key on the "many" side. Many-to-many: use a third table with two foreign keys. One-to-one: a unique foreign key.

_Practise in [07_relationships.sql](07_relationships.sql)_

## Joins

Combine tables. `INNER JOIN` keeps only matches. `LEFT JOIN` keeps every left row and fills missing values with `NULL`.

_Practise in [08_joins.sql](08_joins.sql)_

## Indexes

A sorted structure that speeds up searching. It costs space and slows writes. Index columns you filter, join or sort on, and check with `EXPLAIN ANALYZE`.

_Practise in [09_indexes.sql](09_indexes.sql)_

## Transactions

A group of changes that all happen or none: `BEGIN; ... COMMIT;` or `ROLLBACK`. The guarantees are called ACID: atomic, consistent, isolated and durable.

_Practise in [10_transactions.sql](10_transactions.sql)_

## Constraints

Rules enforced by the database: `NOT NULL`, `UNIQUE`, `CHECK (quantity >= 0)` and foreign keys. They hold even when the application has a bug.

_Practise in [11_constraints.sql](11_constraints.sql)_

## Normalization

Store each fact once. Split tables so that a change happens in one place. Duplicate data on purpose only when you have measured a need.

_Practise in [12_normalization.sql](12_normalization.sql)_

## SQL queries

`SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT`. Also `INSERT`, `UPDATE` and `DELETE`. Test the `WHERE` with a `SELECT` before you update or delete.

_Practise in [13_sql_queries.sql](13_sql_queries.sql)_

## Common mistakes

- Running `UPDATE` or `DELETE` without `WHERE`.
- Using floating-point types for money. Use `NUMERIC` or whole cents.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
