# Blocking versus non-blocking

A **blocking** call holds the thread until it finishes. A **non-blocking** one returns at once, and the task continues later.

In async code, one blocking call stops every other task on that thread. `std::thread::sleep` blocks; `tokio::time::sleep(...).await` doesn't.

For unavoidable blocking or heavy work, use `tokio::task::spawn_blocking`.
