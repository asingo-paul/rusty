# Release management

A release is a chosen, tested and described version.

Steps: update the version and changelog, run all checks, tag the commit, publish, and announce. Test first with `cargo publish --dry-run`.

A version on crates.io is permanent and can't be overwritten. `cargo yank` stops new projects from choosing a broken one, but doesn't delete it.
