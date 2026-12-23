# Quiz: 3.3 Collections

Answer aloud or on paper first, then open the answer.

**1. What is the difference between `v[10]` and `v.get(10)` on a short vector?**

<details><summary>Answer</summary>

`v[10]` panics. `v.get(10)` returns `None`.

</details>

**2. How do you count words in a text?**

<details><summary>Answer</summary>

Use a `HashMap` and `*map.entry(word).or_insert(0) += 1`.

</details>

**3. Which collection removes duplicates?**

<details><summary>Answer</summary>

`HashSet`.

</details>

**4. You need keys in sorted order. What do you use?**

<details><summary>Answer</summary>

`BTreeMap`.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
