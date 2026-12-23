# Quiz: 2.4 Slices

Answer aloud or on paper first, then open the answer.

**1. What two things does a slice reference contain?**

<details><summary>Answer</summary>

A pointer to the first element and a length.

</details>

**2. Why prefer `&[i32]` to `&Vec<i32>` as a parameter?**

<details><summary>Answer</summary>

It accepts vectors, arrays and parts of them.

</details>

**3. What happens with `&"é"[0..1]`?**

<details><summary>Answer</summary>

It panics. `é` takes two bytes, and byte 1 isn't a character boundary.

</details>

**4. How do you avoid a panic when a range may be invalid?**

<details><summary>Answer</summary>

Use `get(range)`, which returns an `Option`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
