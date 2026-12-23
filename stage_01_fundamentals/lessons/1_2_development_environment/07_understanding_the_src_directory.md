# Understanding the src directory

`src/main.rs` is the start of a program and must contain a `main` function. `src/lib.rs` is the start of a library. A package can have both.

`src/bin/` holds extra programs, one per file.

Other common folders sit next to `src`: `tests/` for integration tests, `examples/` and `benches/`. Build results go into `target/`, which should not be committed.
