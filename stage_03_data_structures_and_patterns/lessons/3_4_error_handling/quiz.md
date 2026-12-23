# Quiz: 3.4 Error handling

Answer aloud or on paper first, then open the answer.

**1. `Option` or `Result` for looking up a contact by name?**

<details><summary>Answer</summary>

`Option`. Not being found needs no further reason.

</details>

**2. What does `?` do on `Err`?**

<details><summary>Answer</summary>

Returns early from the function with that error, converted with `From` if needed.

</details>

**3. When is a panic right?**

<details><summary>Answer</summary>

For a bug or a broken assumption that the program can't sensibly continue from.

</details>

**4. Can `main` use `?`?**

<details><summary>Answer</summary>

Yes, if it returns a `Result`, for example `Result<(), Box<dyn std::error::Error>>`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
