# Quiz: 7.3 Low-level Rust

Answer aloud or on paper first, then open the answer.

**1. Does `unsafe` turn off the borrow checker?**

<details><summary>Answer</summary>

No. It only allows a few extra operations.

</details>

**2. What are the bytes `[0x01, 0x02]` as a big-endian `u16`?**

<details><summary>Answer</summary>

0x0102, which is 258.

</details>

**3. How do you test whether bit 5 of `x` is set?**

<details><summary>Answer</summary>

`x & (1 << 5) != 0`.

</details>

**4. Which tool can find undefined behaviour in tests?**

<details><summary>Answer</summary>

Miri, with `cargo miri test` on nightly.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
