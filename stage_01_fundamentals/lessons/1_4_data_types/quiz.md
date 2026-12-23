# Quiz: 1.4 Data types

Answer aloud or on paper first, then open the answer.

**1. Why doesn't `let x: i64 = my_i32;` compile?**

<details><summary>Answer</summary>

Rust doesn't convert number types automatically. Use `i64::from(my_i32)`.

</details>

**2. What does `300_i32 as u8` give?**

<details><summary>Answer</summary>

44. `as` keeps only the lowest 8 bits, without an error.

</details>

**3. Are `[i32; 3]` and `[i32; 4]` the same type?**

<details><summary>Answer</summary>

No. The length is part of an array's type.

</details>

**4. Why avoid `f64` for money?**

<details><summary>Answer</summary>

Many decimal amounts can't be stored exactly, so small errors build up. Store whole cents.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
