# Explain borrowing

Try to answer aloud for one or two minutes before reading on.

## Model answer

Borrowing means using a value through a reference without owning it. I can have many shared references or one mutable reference at a time, and none may outlive the data. That rule prevents data races and invalid references while compiling.

## Points to mention

- `&T` versus `&mut T`
- A borrow ends after its last use
- No dangling references

## Likely follow-up questions

- Why can't you push to a vector while holding a reference into it?
- How does `RefCell` change this?

## My version

_Write your own answer, with an example from one of your projects._
