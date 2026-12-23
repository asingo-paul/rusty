# Using Clippy

Clippy is a *linter*: it finds code that compiles but is unusual, slow or probably wrong. Run it with `cargo clippy`.

Each warning names the lint and links to an explanation. Read it: Clippy teaches you idiomatic Rust.

`cargo clippy -- -D warnings` turns warnings into errors, which is common in CI.
