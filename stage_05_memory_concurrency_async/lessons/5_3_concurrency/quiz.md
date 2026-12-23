# Quiz: 5.3 Concurrency

Answer aloud or on paper first, then open the answer.

**1. Does Rust prevent deadlocks?**

<details><summary>Answer</summary>

No. It prevents data races in safe code.

</details>

**2. Why does a receiving loop never end?**

<details><summary>Answer</summary>

A sender is still alive, often the original in `main`. Drop it.

</details>

**3. What is the difference between a data race and a race condition?**

<details><summary>Answer</summary>

A data race is unsynchronised memory access with at least one write. A race condition is any bug that depends on timing.

</details>

**4. When do you choose a channel over a mutex?**

<details><summary>Answer</summary>

When work or data is handed from one thread to another.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
