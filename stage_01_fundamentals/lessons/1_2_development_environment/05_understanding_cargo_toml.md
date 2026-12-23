# Understanding Cargo.toml

`Cargo.toml` is the *manifest*: you write it, and it describes the project.

The `[package]` section holds the name, version and edition. The `[dependencies]` section lists outside crates.

A dependency version such as `"1.2"` means any compatible version from 1.2.0 up to, but not including, 2.0.0.
