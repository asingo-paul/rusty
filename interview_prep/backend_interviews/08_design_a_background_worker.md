# Design a background worker

Try to answer aloud for one or two minutes before reading on.

## Model answer

The API stores a job and answers quickly. Workers take jobs, for example from PostgreSQL with `FOR UPDATE SKIP LOCKED`, so no two take the same one. A lease or timeout returns the job if a worker dies. Failures are retried with growing delays, and finally moved to a dead-letter list. Since a job may run twice, handlers must be idempotent.

## Points to mention

- Durable queue
- Leases
- Retries
- Idempotency
- Metrics

## Likely follow-up questions

- How do you shut down cleanly?
- When would you use a real message broker?

## My version

_Write your own answer, with an example from one of your projects._
