# Quiz: 2.2 Ownership

Answer aloud or on paper first, then open the answer.

**1. After `let b = a;`, is `a` usable if it is an `i32`? A `String`?**

<details><summary>Answer</summary>

The `i32` yes, because it is `Copy`. The `String` no, because it was moved.

</details>

**2. Does a move copy heap data?**

<details><summary>Answer</summary>

No. It copies only the handle and makes the old variable unusable.

</details>

**3. In which order are two local variables dropped?**

<details><summary>Answer</summary>

In reverse order of declaration: the last one first.

</details>

**4. How can a function use a `String` without taking it?**

<details><summary>Answer</summary>

Borrow it: accept `&str` or `&String`, preferably `&str`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
