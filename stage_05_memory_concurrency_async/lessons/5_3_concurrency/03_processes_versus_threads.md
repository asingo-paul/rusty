# Processes versus threads

A **process** is a running program with its own memory. A **thread** is a path of execution inside a process, and threads share that process's memory.

| | Process | Thread |
|---|---|---|
| Memory | Separate | Shared |
| Cost to create | Higher | Lower |
| Communication | Pipes, sockets, files | Shared data or channels |
| Crash | Usually contained | Can end the whole process |

In Rust, a panic in a spawned thread normally ends only that thread. A memory error or an abort ends the process.
