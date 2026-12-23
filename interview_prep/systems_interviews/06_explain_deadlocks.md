# Explain deadlocks

Try to answer aloud for one or two minutes before reading on.

## Model answer

A deadlock occurs when tasks wait for each other in a circle, so none continues. Four conditions are needed: exclusive use, holding while waiting, no forced release, and circular waiting. I usually prevent it by taking locks in one fixed order, holding them briefly and never doing I/O while locked. Rust doesn't prevent deadlocks.

## Points to mention

- Four conditions
- Lock order
- Short locked sections

## Likely follow-up questions

- Can one thread deadlock itself?
- How do databases solve deadlocks?

## My version

_Write your own answer, with an example from one of your projects._
