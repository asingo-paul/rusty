# Quiz: 7.4 Embedded Rust

Answer aloud or on paper first, then open the answer.

**1. What do you lose with `no_std`?**

<details><summary>Answer</summary>

The parts that need an OS, such as files, threads and standard networking. `core` remains.

</details>

**2. Which bus would you use for ten slow sensors with few pins?**

<details><summary>Answer</summary>

I2C, if their addresses don't clash.

</details>

**3. Why keep an interrupt handler short?**

<details><summary>Answer</summary>

It delays the main program and other interrupts.

</details>

**4. UART shows strange characters. What do you check first?**

<details><summary>Answer</summary>

The baud rate on both sides, then the ground and TX/RX wiring.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
