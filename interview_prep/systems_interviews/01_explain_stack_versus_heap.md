# Explain stack versus heap

Try to answer aloud for one or two minutes before reading on.

## Model answer

The stack holds function frames with values of known size, and is freed automatically when a function returns. It is very fast but limited. The heap is for data that grows or must outlive its function; an allocator manages it. In Rust, a `Vec` handle can be on the stack while its elements are on the heap, and dropping the owner frees them.

## Points to mention

- Speed
- Known size
- Who frees it

## Likely follow-up questions

- What causes a stack overflow?
- Where do the fields of a boxed struct live?

## My version

_Write your own answer, with an example from one of your projects._
