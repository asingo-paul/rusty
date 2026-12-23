# File descriptors

A file descriptor is a small number that a process uses for something open: a file, a socket or a pipe. 0 is standard input, 1 is standard output and 2 is standard error.

Each process has a limit (`ulimit -n`). Never closing them leads to "Too many open files".

In Rust, `File` and `TcpStream` own their descriptor and close it when dropped. See a process's list in `/proc/PID/fd`.
