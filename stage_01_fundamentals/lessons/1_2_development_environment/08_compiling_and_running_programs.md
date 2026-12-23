# Compiling and running programs

While writing, use `cargo check` often because it is the quickest. Use `cargo run` to try the program, and `cargo run -- hello` to pass `hello` to your program.

The default *debug* build compiles quickly but runs slowly. `cargo build --release` takes longer and produces a much faster program in `target/release/`.
