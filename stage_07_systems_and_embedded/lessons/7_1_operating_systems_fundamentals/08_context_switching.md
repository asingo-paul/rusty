# Context switching

A context switch means the CPU stops one thread, saves its state, and loads another.

The direct cost is small, but caches must refill afterwards. Thousands of threads switching all the time waste a lot of CPU time.

Switching between async tasks happens inside the program and is usually cheaper, which is one reason async suits many connections.
