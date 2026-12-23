# Quiz: 4.4 Closures

Answer aloud or on paper first, then open the answer.

**1. How does a closure differ from an `fn`?**

<details><summary>Answer</summary>

A closure can use variables from around it.

</details>

**2. Which trait do you ask for if you call the closure once?**

<details><summary>Answer</summary>

`FnOnce`. It accepts the most closures.

</details>

**3. Why do threads usually need `move`?**

<details><summary>Answer</summary>

The thread may outlive the current function, so it must own its data.

</details>

**4. Does `move` make a closure `FnOnce`?**

<details><summary>Answer</summary>

Not by itself. That depends on what the body does with the captured values.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
