# Quiz: 4.5 Iterators

Answer aloud or on paper first, then open the answer.

**1. What does `v.iter().map(|x| x + 1);` do on its own?**

<details><summary>Answer</summary>

Nothing. It is lazy, and the compiler warns that it isn't used.

</details>

**2. What do the three `iter` methods give?**

<details><summary>Answer</summary>

`iter`: `&T`. `iter_mut`: `&mut T`. `into_iter` on a `Vec`: `T`.

</details>

**3. What does `zip` do with lengths 3 and 5?**

<details><summary>Answer</summary>

Produces 3 pairs.

</details>

**4. How do you stop at the first error when parsing many strings?**

<details><summary>Answer</summary>

Collect into `Result<Vec<_>, _>`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
