# Quiz: 5.1 Smart pointers

Answer aloud or on paper first, then open the answer.

**1. Which type shares changeable data between threads?**

<details><summary>Answer</summary>

Usually `Arc<Mutex<T>>`.

</details>

**2. What happens if you call `borrow_mut()` twice at the same time on a `RefCell`?**

<details><summary>Answer</summary>

The second call panics.

</details>

**3. Does `Rc::clone` copy the data?**

<details><summary>Answer</summary>

No. It increases the count.

</details>

**4. When is a mutex unlocked?**

<details><summary>Answer</summary>

When the guard returned by `lock()` is dropped.

</details>

## Explain it

- [ ] I can explain this lesson for two minutes without notes.
