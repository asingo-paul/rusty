# Quiz: 7.2 Networking

Answer aloud or on paper first, then open the answer.

**1. You send two messages on TCP, and the receiver gets them in one read. Is that a bug?**

<details><summary>Answer</summary>

No. TCP is a byte stream. Your protocol needs framing.

</details>

**2. What does a read returning 0 mean?**

<details><summary>Answer</summary>

The other side closed its sending direction (for a non-empty buffer).

</details>

**3. When is UDP a good choice?**

<details><summary>Answer</summary>

When fresh data matters more than receiving every message.

</details>

**4. Why listen on `127.0.0.1` in development?**

<details><summary>Answer</summary>

So that only your own machine can connect.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
