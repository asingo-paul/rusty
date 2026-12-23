# Quiz: 8.2 Advanced architecture

Answer aloud or on paper first, then open the answer.

**1. Why does at-least-once delivery need idempotency?**

<details><summary>Answer</summary>

The same message may be processed more than once.

</details>

**2. What is jitter for?**

<details><summary>Answer</summary>

It prevents many clients from retrying at the same moment.

</details>

**3. When are microservices a poor choice?**

<details><summary>Answer</summary>

For a small team or an unclear domain, where the added operations outweigh the benefit.

</details>

**4. A call timed out. Did it fail?**

<details><summary>Answer</summary>

You don't know. It may have succeeded, which is why safe retries matter.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
