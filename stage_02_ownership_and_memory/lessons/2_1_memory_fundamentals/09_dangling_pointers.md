# Dangling pointers

A dangling pointer holds the address of memory that is no longer valid. A classic case is a function returning a pointer to its own local variable.

Using it can read garbage, crash, or open a security hole.

In safe Rust the borrow checker rejects any reference that could outlive its data. The usual fix is to return the owned value.
