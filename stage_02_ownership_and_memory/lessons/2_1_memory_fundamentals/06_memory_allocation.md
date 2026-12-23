# Memory allocation

Allocation means reserving memory for use. Stack space is reserved automatically by a function call. Heap space is requested from the allocator.

In C you call `malloc` yourself. In Rust, creating a `Box`, or adding to a `Vec` or `String`, does it for you.

A growing `Vec` sometimes needs a larger area: it allocates, moves the elements, and frees the old one. `Vec::with_capacity(n)` avoids repeated growth.
