# Release builds

`cargo build --release` turns on optimisation.

Options in `[profile.release]`: `lto` and `codegen-units = 1` can make a faster, smaller program but compile more slowly; `strip` removes symbols.

Test the release version, because integer overflow wraps there by default instead of panicking. Give each release a version and record its commit.
