# 3.5 Modules and packages: notes

Read each part, then write your own example in the matching numbered file.

## Modules

A module groups related code and controls what others can see: `mod storage { }`.

_Practise in [01_modules.rs](01_modules.rs)_

## Files and modules

`mod storage;` tells Rust to load `src/storage.rs` or `src/storage/mod.rs`. A file isn't part of the program until some `mod` line names it.

_Practise in [02_files_and_modules.rs](02_files_and_modules.rs)_

## pub visibility

`pub` makes an item visible outside its module. `pub(crate)` limits it to your crate. Struct fields need their own `pub`.

_Practise in [03_pub_visibility.rs](03_pub_visibility.rs)_

## Private and public functions

Everything is private by default. Expose the few functions others need, and keep helpers private so you can change them freely.

_Practise in [04_private_and_public_functions.rs](04_private_and_public_functions.rs)_

## use

`use crate::storage::save;` shortens a path. It doesn't load a file; that is the job of `mod`.

_Practise in [05_use.rs](05_use.rs)_

## Paths

`crate::` starts at the crate root, `super::` at the parent module and `self::` at the current one.

_Practise in [06_paths.rs](06_paths.rs)_

## Crates

A crate is the unit the compiler builds: a program (*binary crate*) or a library (*library crate*).

_Practise in [07_crates.rs](07_crates.rs)_

## Packages

A package is one or more crates with a `Cargo.toml`. It can have at most one library and any number of binaries.

_Practise in [08_packages.rs](08_packages.rs)_

## Cargo workspaces

Several packages that share one `Cargo.lock` and `target` folder. Useful when a project splits into several crates.

_Practise in [09_cargo_workspaces.rs](09_cargo_workspaces.rs)_

## External dependencies

Add a crate with `cargo add serde`. Before choosing one, look at its documentation, recent activity and number of dependencies.

_Practise in [10_external_dependencies.rs](10_external_dependencies.rs)_

## Common mistakes

- Creating a file and forgetting its `mod` line.
- Making everything `pub` to remove an error.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
