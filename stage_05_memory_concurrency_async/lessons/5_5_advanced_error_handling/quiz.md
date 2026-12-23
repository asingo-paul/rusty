# Quiz: 5.5 Advanced error handling

Answer aloud or on paper first, then open the answer.

**1. Which traits should an error type have?**

<details><summary>Answer</summary>

`Debug`, `Display` and `std::error::Error`.

</details>

**2. Why keep the source error?**

<details><summary>Answer</summary>

So the original cause isn't lost when you add a higher-level message.

</details>

**3. Why avoid `anyhow` in a library's public API?**

<details><summary>Answer</summary>

Callers can't easily match on specific failures.

</details>

**4. What does `#[from]` in thiserror do?**

<details><summary>Answer</summary>

It creates a `From` conversion, so `?` can turn that error into yours.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
