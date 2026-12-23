# What is asynchronous programming?

Asynchronous programming lets one thread handle many tasks that spend most of their time **waiting**, for example for a network reply.

When a task has to wait, it steps aside and another runs. Think of a waiter serving many tables instead of standing at one.

It suits servers and clients with many connections. For heavy calculation, use threads.
