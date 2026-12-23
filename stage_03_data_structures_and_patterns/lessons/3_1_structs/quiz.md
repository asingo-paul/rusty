# Quiz: 3.1 Structs

Answer aloud or on paper first, then open the answer.

**1. What do `&self`, `&mut self` and `self` mean?**

<details><summary>Answer</summary>

Read the value, change it, or take ownership of it.

</details>

**2. How do you print a struct with `{:?}`?**

<details><summary>Answer</summary>

Add `#[derive(Debug)]` above it.

</details>

**3. Why might `old` be unusable after `..old`?**

<details><summary>Answer</summary>

Non-`Copy` fields such as `String` were moved out of it.

</details>

**4. What does a newtype such as `struct UserId(u32)` give you?**

<details><summary>Answer</summary>

A distinct type, so an ID can't be confused with another number.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
