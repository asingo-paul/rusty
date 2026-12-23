# Explain threads versus processes

Try to answer aloud for one or two minutes before reading on.

## Model answer

A process has its own memory, so processes are isolated but communicate with more effort. Threads share one process's memory, so they are cheaper and share data easily, but need synchronisation. I use processes for isolation and threads for parallel work on shared data.

## Points to mention

- Isolation
- Shared memory
- Cost

## Likely follow-up questions

- What does each thread have for itself?
- Where do async tasks fit in?

## My version

_Write your own answer, with an example from one of your projects._
