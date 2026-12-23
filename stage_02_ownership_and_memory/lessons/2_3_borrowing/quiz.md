# Quiz: 2.3 Borrowing

Answer aloud or on paper first, then open the answer.

**1. Can `&x` and `&mut x` be in use at the same time?**

<details><summary>Answer</summary>

No. Shared and mutable borrows can't overlap.

</details>

**2. When does a borrow end?**

<details><summary>Answer</summary>

After the last use of the reference.

</details>

**3. Why can't you push to a vector while holding a reference to its first element?**

<details><summary>Answer</summary>

Pushing may move the elements in memory, which would leave the reference dangling.

</details>

**4. Can a function return `&String` to a local `String`?**

<details><summary>Answer</summary>

No. The `String` is dropped when the function ends. Return the `String`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
