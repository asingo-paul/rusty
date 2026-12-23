# Scheduling

The scheduler decides which thread runs next and for how long. Linux is *preemptive*: it can interrupt a thread to be fair to the others.

A waiting thread uses no CPU time until it is woken.

Tokio tasks are *cooperative*: they give way at `.await`. A task that computes for a long time without awaiting holds up the others.
