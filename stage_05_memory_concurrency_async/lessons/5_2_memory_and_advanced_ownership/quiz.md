# Quiz: 5.2 Memory and advanced ownership

Answer aloud or on paper first, then open the answer.

**1. Why can you pass `&String` to a function wanting `&str`?**

<details><summary>Answer</summary>

Deref coercion converts it.

</details>

**2. Why can a struct with a `u8` and a `u32` take 8 bytes?**

<details><summary>Answer</summary>

Padding keeps the `u32` aligned.

</details>

**3. What problem does `Pin` solve?**

<details><summary>Answer</summary>

It keeps a value at one address, so references into itself stay valid.

</details>

**4. How do you run a value's clean-up early?**

<details><summary>Answer</summary>

Call `drop(value)`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
