# Explain Send and Sync

Try to answer aloud for one or two minutes before reading on.

## Model answer

`Send` means a value can be moved to another thread. `Sync` means it can be used from several threads through a shared reference; `T` is `Sync` exactly when `&T` is `Send`. The compiler derives both automatically. `Rc` has neither because its counter isn't atomic.

## Points to mention

- Automatic marker traits
- `Arc<Mutex<T>>`
- They prevent data races, not deadlocks

## Likely follow-up questions

- Is `Cell` `Send`? Is it `Sync`?
- Why is implementing them by hand `unsafe`?

## My version

_Write your own answer, with an example from one of your projects._
