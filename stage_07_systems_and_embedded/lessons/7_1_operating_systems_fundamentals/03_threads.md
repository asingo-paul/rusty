# Threads

A thread is a sequence of execution inside a process. Threads share memory and open files, but each has its own stack and registers.

The kernel schedules threads, and those of one process can run on several cores at once.

Sharing makes communication quick and mistakes easy, which is why Rust checks `Send` and `Sync`.
