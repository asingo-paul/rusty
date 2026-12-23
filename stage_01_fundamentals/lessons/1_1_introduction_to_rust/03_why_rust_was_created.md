# Why Rust was created

Systems programmers used to face a choice: C and C++ gave control but made memory bugs easy, while garbage-collected languages were safer but gave up some control and predictability.

Rust was created to remove that choice. Mozilla also wanted to use many CPU cores in browser code without data races.

**Remember:** the goal was safety *and* speed *and* safe concurrency, in one language.
