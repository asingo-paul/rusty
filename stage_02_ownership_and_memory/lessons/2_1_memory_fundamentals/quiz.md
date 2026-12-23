# Quiz: 2.1 Memory fundamentals

Answer aloud or on paper first, then open the answer.

**1. Where are the characters of a `String` stored?**

<details><summary>Answer</summary>

On the heap. The pointer, length and capacity are in the `String` value itself, often on the stack.

</details>

**2. Why is stack allocation fast?**

<details><summary>Answer</summary>

It only moves a pointer. There is no search for free space.

</details>

**3. What is the difference between a leak and a dangling pointer?**

<details><summary>Answer</summary>

Leaked memory is valid but never freed. A dangling pointer refers to memory that is no longer valid.

</details>

**4. How does Rust prevent a double free?**

<details><summary>Answer</summary>

Each value has one owner, and only the owner's end frees it.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
