# Quiz: 8.1 Performance engineering

Answer aloud or on paper first, then open the answer.

**1. What is the first step when a program is slow?**

<details><summary>Answer</summary>

Measure it: a release build, realistic data and a profiler.

</details>

**2. In a flame graph, what does a wide block mean?**

<details><summary>Answer</summary>

A large share of the time was spent in that function and those it calls.

</details>

**3. Why can a `Vec` beat a linked list for inserting?**

<details><summary>Answer</summary>

Its data is contiguous and cache-friendly, unlike scattered nodes.

</details>

**4. A part takes 5% of the time. What is the most you can gain there?**

<details><summary>Answer</summary>

About 5%. Work on the largest part first.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
