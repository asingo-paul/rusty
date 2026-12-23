# Explain HTTP methods

Try to answer aloud for one or two minutes before reading on.

## Model answer

GET reads, POST creates or triggers something, PUT replaces, PATCH changes part, and DELETE removes. GET is safe. GET, PUT and DELETE are idempotent, so they can be repeated after a network failure. POST isn't, so I would add an idempotency key for something like payments.

## Points to mention

- Safe
- Idempotent
- Typical status codes

## Likely follow-up questions

- How do you make a POST safe to retry?
- PUT or PATCH?

## My version

_Write your own answer, with an example from one of your projects._
