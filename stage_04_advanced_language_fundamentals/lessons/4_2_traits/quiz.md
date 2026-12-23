# Quiz: 4.2 Traits

Answer aloud or on paper first, then open the answer.

**1. When do you need `dyn Trait` instead of generics?**

<details><summary>Answer</summary>

When one collection or variable must hold different types at the same time.

</details>

**2. Why might a trait method not be found although the type has it?**

<details><summary>Answer</summary>

The trait isn't in scope. Add a `use`.

</details>

**3. Can you implement `Display` for `Vec<i32>`?**

<details><summary>Answer</summary>

No. Both belong to other crates. Wrap the vector in your own type.

</details>

**4. Can a function returning `impl Trait` return two different types?**

<details><summary>Answer</summary>

No. Use `Box<dyn Trait>` or an enum.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
