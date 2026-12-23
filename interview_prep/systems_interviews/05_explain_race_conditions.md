# Explain race conditions

Try to answer aloud for one or two minutes before reading on.

## Model answer

A race condition is a bug where the result depends on timing. A data race is a special case: simultaneous, unsynchronised access to the same memory with at least one write. Safe Rust prevents data races, but not logical ones such as checking a balance and then withdrawing. The fix is to make check and change one step, with a lock, an atomic operation or a transaction.

## Points to mention

- Data race versus race condition
- Check-then-act
- One atomic step

## Likely follow-up questions

- Give an example in a database.
- How would you test for one?

## My version

_Write your own answer, with an example from one of your projects._
