# Performance and zero-cost abstractions

A zero-cost abstraction is a high-level feature that compiles to code about as fast as what you would write by hand. The idea is: you don't pay for what you don't use.

Iterators and generics are good examples. A chain such as `map` then `filter` usually compiles to a simple loop.

Not everything is free. Bounds checks, `clone()`, heap allocation and reference counting all have a cost. Optimisation also needs a release build: `cargo run --release`.
