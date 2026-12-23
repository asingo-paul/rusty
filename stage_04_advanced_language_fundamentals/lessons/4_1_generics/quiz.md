# Quiz: 4.1 Generics

Answer aloud or on paper first, then open the answer.

**1. Do generics slow the program down at run time?**

<details><summary>Answer</summary>

No. Monomorphization creates specific code for each type.

</details>

**2. Why can't you compare two `T` values with `>` directly?**

<details><summary>Answer</summary>

Not every type can be ordered. Add the bound `T: PartialOrd`.

</details>

**3. What is the turbofish for?**

<details><summary>Answer</summary>

Naming a type explicitly in a call, such as `collect::<Vec<_>>()`.

</details>

**4. When shouldn't you use generics?**

<details><summary>Answer</summary>

When only one type is ever used. A plain type is easier to read.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
