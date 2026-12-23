# System calls

A system call is how a program asks the kernel to do something: `open`, `read`, `write`, `mmap`, `socket`.

It switches the CPU from user mode to kernel mode and back, which costs more than a normal function call. This is why buffered reading and writing is faster than many tiny calls.

See them live with `strace ./program`.
