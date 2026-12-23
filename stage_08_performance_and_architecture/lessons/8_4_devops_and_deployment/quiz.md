# Quiz: 8.4 DevOps and deployment

Answer aloud or on paper first, then open the answer.

**1. Why use a multi-stage Docker build?**

<details><summary>Answer</summary>

The final image holds only the program, so it is smaller and exposes less.

</details>

**2. In Compose, why can't the API reach the database at `localhost`?**

<details><summary>Answer</summary>

Inside a container, `localhost` is that container. Use the service name.

</details>

**3. Is a database replica a backup?**

<details><summary>Answer</summary>

No. Deletions and mistakes are copied to it too.

</details>

**4. What do you do first in an outage?**

<details><summary>Answer</summary>

Limit the effect on users, often by rolling back.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
