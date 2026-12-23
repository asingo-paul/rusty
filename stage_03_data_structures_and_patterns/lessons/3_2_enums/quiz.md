# Quiz: 3.2 Enums

Answer aloud or on paper first, then open the answer.

**1. When is an enum better than a struct?**

<details><summary>Answer</summary>

When a value is one of several alternatives, not all fields at once.

</details>

**2. Why is an enum better than a text field for a status?**

<details><summary>Answer</summary>

Misspelled or invalid statuses can't exist, and the compiler checks every case.

</details>

**3. What must the `else` of `let else` do?**

<details><summary>Answer</summary>

Leave the current flow, for example with `return`, `break` or `panic!`.

</details>

**4. Why does a recursive enum need `Box`?**

<details><summary>Answer</summary>

Otherwise its size would be infinite. `Box` has a fixed size.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
