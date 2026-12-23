# Explain connection pooling

Try to answer aloud for one or two minutes before reading on.

## Model answer

Opening a database connection is slow, and the database supports only so many. A pool keeps some open and lends them to requests. If all are in use, requests wait until a timeout. I limit the size, remembering that every instance of the app has its own pool.

## Points to mention

- Reuse
- Maximum size
- Waiting timeout

## Likely follow-up questions

- What happens if the pool is too large?
- How do you find a connection leak?

## My version

_Write your own answer, with an example from one of your projects._
