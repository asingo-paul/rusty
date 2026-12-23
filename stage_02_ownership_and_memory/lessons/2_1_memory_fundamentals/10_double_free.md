# Double free

A double free means the same memory is released twice. It can damage the allocator's records and lead to crashes or attacks.

It often happens when two pointers both believe they own the data.

Rust allows one owner. After `let b = a;` with a `String`, `a` can't be used and won't be dropped, so the memory is freed once.
