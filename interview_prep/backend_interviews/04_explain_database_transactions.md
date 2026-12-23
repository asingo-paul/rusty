# Explain database transactions

Try to answer aloud for one or two minutes before reading on.

## Model answer

A transaction groups changes so that all or none happen. ACID stands for atomic, consistent, isolated and durable. A transfer between accounts is the classic case. The isolation level decides what simultaneous transactions can see of each other: stricter means fewer surprises but more waiting or retries. I keep transactions short and make no network calls inside them.

## Points to mention

- All or nothing
- Isolation levels
- Short duration

## Likely follow-up questions

- What is a lost update, and how do you prevent it?
- What does PostgreSQL use by default? (Read committed)

## My version

_Write your own answer, with an example from one of your projects._
