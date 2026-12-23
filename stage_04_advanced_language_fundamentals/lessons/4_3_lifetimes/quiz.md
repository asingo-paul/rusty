# Quiz: 4.3 Lifetimes

Answer aloud or on paper first, then open the answer.

**1. Does adding `'a` make a value live longer?**

<details><summary>Answer</summary>

No. It only describes how references are related.

</details>

**2. Why does `longest(x, y)` need an annotation?**

<details><summary>Answer</summary>

The compiler can't know which input the result borrows from.

</details>

**3. Does `T: 'static` mean the value lives until the program ends?**

<details><summary>Answer</summary>

No. It means the value holds no borrows that could expire.

</details>

**4. A struct with a lifetime causes trouble everywhere. What is a simple alternative?**

<details><summary>Answer</summary>

Store owned data, such as `String`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
