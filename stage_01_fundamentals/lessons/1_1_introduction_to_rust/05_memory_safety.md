# Memory safety

A program is memory-safe when it only touches memory it is allowed to use, while that memory is still valid.

Typical violations are use-after-free, double free, reading past the end of an array, and data races. They cause crashes and many serious security holes.

Safe Rust prevents these with ownership, borrowing, bounds checks and thread-safety rules. Memory leaks are still possible, because a leak wastes memory but doesn't corrupt it. `unsafe` code can break the guarantees.
