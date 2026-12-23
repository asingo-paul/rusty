# Quiz: 1.6 Functions

Answer aloud or on paper first, then open the answer.

**1. Why does `fn f() -> i32 { 5; }` fail?**

<details><summary>Answer</summary>

The semicolon turns `5` into a statement, so the block returns `()` instead of `i32`.

</details>

**2. Is `if` a statement or an expression?**

<details><summary>Answer</summary>

An expression: `let x = if ok { 1 } else { 2 };`.

</details>

**3. Can a nested `fn` use a variable of the outer function?**

<details><summary>Answer</summary>

No. Use a closure or pass it as a parameter.

</details>

**4. What happens without a base case?**

<details><summary>Answer</summary>

The recursion doesn't stop and the program ends with a stack overflow.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
