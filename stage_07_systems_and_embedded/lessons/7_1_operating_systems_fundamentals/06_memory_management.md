# Memory management

The kernel gives memory to processes in **pages**, usually 4 KiB. The allocator in your program takes larger areas and divides them for `Box`, `Vec` and others.

Memory that was requested may only get real RAM when it is first used.

If memory runs out, Linux may end a process (the *OOM killer*). Watch *RSS*, the amount really in RAM, with `ps` or `top`.
