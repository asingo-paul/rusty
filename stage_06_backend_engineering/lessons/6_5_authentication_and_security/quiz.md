# Quiz: 6.5 Authentication and security

Answer aloud or on paper first, then open the answer.

**1. Can a client read the content of a normal JWT?**

<details><summary>Answer</summary>

Yes. It is signed, not encrypted, so put no secrets in it.

</details>

**2. Why must a password hash be slow?**

<details><summary>Answer</summary>

So that guessing many passwords from a stolen database is expensive.

</details>

**3. You committed an API key and removed it in the next commit. Is it safe?**

<details><summary>Answer</summary>

No. It is still in the history. Revoke it.

</details>

**4. Why isn't checking the role enough for `GET /invoices/7`?**

<details><summary>Answer</summary>

You must also check that this user may see that invoice.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
