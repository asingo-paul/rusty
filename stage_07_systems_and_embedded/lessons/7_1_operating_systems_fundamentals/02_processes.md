# Processes

A process is a running program with its own memory, open files and ID (PID).

On Linux, a new process is usually made by `fork` (copy this one) and `exec` (load another program). The parent collects the exit status with `wait`; until then a finished child is a *zombie*.

Exit code 0 means success. Look at processes with `ps aux` or `top`. In Rust, use `std::process::Command`.
