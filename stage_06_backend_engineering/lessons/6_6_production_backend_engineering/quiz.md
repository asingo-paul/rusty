# Quiz: 6.6 Production backend engineering

Answer aloud or on paper first, then open the answer.

**1. Why look at p95 and not only the average?**

<details><summary>Answer</summary>

The average hides the slow requests some users experience.

</details>

**2. Should a liveness check fail when the database is down?**

<details><summary>Answer</summary>

Usually not. Restarting the app wouldn't fix the database. Readiness should fail.

</details>

**3. What must you decide before caching something?**

<details><summary>Answer</summary>

How old it may become and how it is removed or refreshed.

</details>

**4. Why handle SIGTERM?**

<details><summary>Answer</summary>

So that a deployment doesn't cut off running requests or lose jobs.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
