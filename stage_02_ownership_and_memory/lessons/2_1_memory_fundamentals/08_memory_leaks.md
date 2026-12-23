# Memory leaks

A leak is memory that is no longer needed but is never freed. A long-running service that leaks slowly uses more and more memory.

Rust makes leaks unlikely, but doesn't forbid them. They can come from `Rc` cycles, `std::mem::forget`, or a collection that only ever grows.

A leak is wasteful but not a memory-safety violation, because no invalid memory is read.
