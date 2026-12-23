# Heap memory

The heap is for data whose size isn't known at compile time, or that must outlive the function that created it.

An *allocator* finds a free area and returns its address. The program keeps that pointer, usually on the stack.

In Rust, `String`, `Vec` and `Box` put their data on the heap. Allocation takes more work than using the stack.
