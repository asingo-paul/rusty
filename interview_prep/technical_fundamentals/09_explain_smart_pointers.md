# Explain smart pointers

Try to answer aloud for one or two minutes before reading on.

## Model answer

Smart pointers own data and add behaviour. `Box` puts a value on the heap with one owner. `Rc` shares ownership in one thread and `Arc` between threads. `RefCell` moves borrow checks to run time, and `Mutex` gives one thread access at a time.

## Points to mention

- How many owners?
- One thread or several?
- Interior mutability

## Likely follow-up questions

- How do reference cycles form, and how does `Weak` help?
- Why isn't `Rc` thread-safe?

## My version

_Write your own answer, with an example from one of your projects._
