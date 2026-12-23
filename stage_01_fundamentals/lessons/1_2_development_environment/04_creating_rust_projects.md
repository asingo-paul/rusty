# Creating Rust projects

`cargo new my_app` creates a new folder with a project inside. `cargo init` turns the current folder into a project.

Add `--lib` for a library, which has `src/lib.rs` instead of `src/main.rs`.

In this workspace the project folders already exist, so use `cargo init` inside them. Package names can't start with a digit, which is why the folders are named `p01_...`.
