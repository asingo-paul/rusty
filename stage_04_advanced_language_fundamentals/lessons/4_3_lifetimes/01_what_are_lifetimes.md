# What are lifetimes?

A lifetime is the part of the program during which a reference is valid. Every reference has one, and usually the compiler works it out.

You write lifetimes only when the compiler can't tell how references are related, for example when a function takes two references and returns one.

An annotation **describes** a relationship. It never makes data live longer.
