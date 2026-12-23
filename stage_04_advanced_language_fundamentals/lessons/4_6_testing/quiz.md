# Quiz: 4.6 Testing

Answer aloud or on paper first, then open the answer.

**1. Can an integration test call a private function?**

<details><summary>Answer</summary>

No. It only sees the public API.

</details>

**2. Why use `#[cfg(test)]`?**

<details><summary>Answer</summary>

So that test code isn't compiled into the normal program.

</details>

**3. How do you see printed output from passing tests?**

<details><summary>Answer</summary>

`cargo test -- --nocapture`.

</details>

**4. What makes a good test name?**

<details><summary>Answer</summary>

One that says which behaviour is expected.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
