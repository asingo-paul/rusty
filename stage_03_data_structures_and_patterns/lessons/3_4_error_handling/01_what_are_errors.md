# What are errors?

An error is a situation in which an operation can't do what was asked.

Ask who can do something about it. A missing file or bad input is **expected**: report it and continue. An impossible internal state is a **bug**: stop.

Rust has no exceptions. A function that can fail says so in its return type, so callers can't overlook it.
