# Quiz: 2.5 Strings

Answer aloud or on paper first, then open the answer.

**1. When do you choose `String` over `&str`?**

<details><summary>Answer</summary>

When you need to own, store or change the text.

</details>

**2. What does `"añb".len()` return?**

<details><summary>Answer</summary>

4. `a` and `b` take one byte each and `ñ` takes two.

</details>

**3. After `let c = a + &b;`, which can you still use?**

<details><summary>Answer</summary>

`b` and `c`. `a` was moved.

</details>

**4. Is a `char` always what a person sees as one letter?**

<details><summary>Answer</summary>

No. Some visible characters are made of several `char` values.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
