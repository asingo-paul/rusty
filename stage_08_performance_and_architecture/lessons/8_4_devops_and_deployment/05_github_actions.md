# GitHub Actions

GitHub Actions runs workflows stored in `.github/workflows/`. A workflow has a trigger (such as `push`), jobs, and steps.

For Rust: check out the code, install the toolchain, restore the cache, then run `cargo fmt --check`, `cargo clippy -- -D warnings` and `cargo test`.

Keep keys in repository secrets, give the token few permissions, and fix third-party actions to a specific version.
