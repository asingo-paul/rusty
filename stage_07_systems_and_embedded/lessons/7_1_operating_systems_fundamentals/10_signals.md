# Signals

A signal is a short notice to a process. Common ones: SIGINT (Ctrl+C), SIGTERM (please stop), SIGKILL (stop at once, can't be handled), SIGSEGV (invalid memory access).

A service should handle SIGTERM and shut down cleanly.

Send one with `kill -TERM PID`. In async Rust, use `tokio::signal`. Handlers themselves may do very little, so set a flag and return.
