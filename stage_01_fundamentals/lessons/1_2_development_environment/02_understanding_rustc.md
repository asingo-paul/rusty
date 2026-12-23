# Understanding rustc

`rustc` is the compiler. It turns a `.rs` file into a program: `rustc 02_let.rs` creates an executable called `02_let`.

It works well for the single-file lessons here. For anything with several files or outside crates, Cargo calls `rustc` for you.

`rustc --explain E0382` prints a longer explanation of an error code. Use this often.
