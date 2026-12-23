# Virtual memory

Each process sees its own private range of addresses. Hardware (the MMU) and *page tables* translate them to real RAM.

Benefits: processes are isolated, memory can be shared on purpose, and files can be mapped into memory.

A *page fault* occurs when a page isn't ready; the kernel then loads it. An invalid access ends in a segmentation fault. *Swap* moves rarely used pages to disk, which is slow.
