# Quiz: 6.3 Databases

Answer aloud or on paper first, then open the answer.

**1. Where does the foreign key go for users who have many assets?**

<details><summary>Answer</summary>

In the assets table.

</details>

**2. Which join lists all users, including those without assets?**

<details><summary>Answer</summary>

`users LEFT JOIN assets`.

</details>

**3. Why not index every column?**

<details><summary>Answer</summary>

Each index takes space and slows inserts, updates and deletes.

</details>

**4. How do you test for a missing value?**

<details><summary>Answer</summary>

`IS NULL`. `= NULL` is never true.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
