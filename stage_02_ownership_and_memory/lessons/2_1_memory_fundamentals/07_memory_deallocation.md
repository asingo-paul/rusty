# Memory deallocation

Deallocation means giving memory back.

Languages choose different methods: by hand in C (`free`), a garbage collector in Go or Java, and **ownership** in Rust.

When the owner of a Rust value goes out of scope, the value is dropped and its heap memory is freed. It happens exactly once and at a predictable point.
