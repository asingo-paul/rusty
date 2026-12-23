# Quiz: 6.4 Database integration

Answer aloud or on paper first, then open the answer.

**1. What happens to a SQLx transaction if the function returns early with `?`?**

<details><summary>Answer</summary>

It is dropped and rolled back.

</details>

**2. Which method suits a search that may find nothing?**

<details><summary>Answer</summary>

`fetch_optional`.

</details>

**3. Why not create a connection for each request?**

<details><summary>Answer</summary>

Connecting is slow, and the database allows only a limited number.

</details>

**4. How do you fix a mistake in a migration that is already in production?**

<details><summary>Answer</summary>

Add a new migration.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
