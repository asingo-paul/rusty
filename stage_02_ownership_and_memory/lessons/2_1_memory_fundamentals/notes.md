# 2.1 Memory fundamentals: notes

Each topic has its own file. This page is the summary.

## Topics

- [What is computer memory?](01_what_is_computer_memory.md)
- [RAM](02_ram.md)
- [Stack memory](03_stack_memory.md)
- [Heap memory](04_heap_memory.md)
- [Stack versus heap allocation](05_stack_versus_heap_allocation.md)
- [Memory allocation](06_memory_allocation.md)
- [Memory deallocation](07_memory_deallocation.md)
- [Memory leaks](08_memory_leaks.md)
- [Dangling pointers](09_dangling_pointers.md)
- [Double free](10_double_free.md)
- [Use-after-free](11_use_after_free.md)

## Common mistakes

- Thinking a `Vec` is entirely on the stack or entirely on the heap. Its handle and its elements are in different places.
- Assuming the heap is bad. It is necessary; avoid only needless allocation.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
