# Understanding Cargo workspaces

A workspace is a group of packages with a common `Cargo.lock` and `target` folder. The root `Cargo.toml` has a `[workspace]` section listing its members.

Large projects use them to separate parts such as core, command line and macros.

`cargo test --workspace` tests everything, `-p name` selects one, and `cargo tree` shows how things depend on each other.
