# What is ownership?

Ownership is Rust's system for managing memory: every value has one variable, field or collection responsible for it. When that owner ends, the value is cleaned up.

Compare it with a library book that has exactly one borrower on record. Handing it over changes the record; the previous person no longer has it.

The rules are checked while compiling, so they cost nothing at run time.
