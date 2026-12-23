# Quiz: 5.4 Asynchronous Rust

Answer aloud or on paper first, then open the answer.

**1. What happens if you call an async function without `.await`?**

<details><summary>Answer</summary>

Nothing runs. The compiler warns about the unused future.

</details>

**2. Do two `.await` lines one after the other run at the same time?**

<details><summary>Answer</summary>

No, one after the other. Use `join!` or spawn tasks.

</details>

**3. Why is `std::thread::sleep` bad in async code?**

<details><summary>Answer</summary>

It blocks the thread, so other tasks on it can't run.

</details>

**4. Does dropping a Tokio `JoinHandle` cancel the task?**

<details><summary>Answer</summary>

No. It keeps running in the background.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
