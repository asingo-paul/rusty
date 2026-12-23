# Use-after-free

Use-after-free means reading or writing memory after it was released. The area may already hold other data, so the program may seem to work and fail later.

It is one of the most common causes of serious security problems in C and C++ programs.

In Rust, using a value after it was moved or dropped is a compile error, and no reference can outlive its data.
