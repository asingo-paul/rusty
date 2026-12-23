# Understanding Cargo.lock

`Cargo.lock` records the exact version of every dependency that was used. Cargo writes it, so don't edit it by hand.

It makes builds repeatable: a teammate or server gets the same versions as you.

Commit it to git. `cargo update` moves to newer versions that `Cargo.toml` allows.
