# Quiz: 6.2 Rust web development

Answer aloud or on paper first, then open the answer.

**1. Why must `Json` be the last parameter?**

<details><summary>Answer</summary>

It consumes the request body, which can be read only once.

</details>

**2. Where should the database pool live?**

<details><summary>Answer</summary>

In the application state.

</details>

**3. What does `IntoResponse` do?**

<details><summary>Answer</summary>

It says how a type becomes an HTTP response.

</details>

**4. Why use a separate type for responses?**

<details><summary>Answer</summary>

So that internal or secret fields aren't exposed by accident.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
