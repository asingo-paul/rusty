# Quiz: 8.3 Advanced Rust concepts

Answer aloud or on paper first, then open the answer.

**1. What is the difference between derive and attribute macros?**

<details><summary>Answer</summary>

Derive adds code next to the item. An attribute macro can replace the item.

</details>

**2. Why does `Iterator` use an associated type for `Item`?**

<details><summary>Answer</summary>

Each iterator has exactly one item type, and callers needn't name it.

</details>

**3. How do you implement a foreign trait for a foreign type?**

<details><summary>Answer</summary>

Wrap the type in your own newtype.

</details>

**4. How much memory does `PhantomData<T>` use?**

<details><summary>Answer</summary>

None.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
