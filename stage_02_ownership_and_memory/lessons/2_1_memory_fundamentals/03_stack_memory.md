# Stack memory

The stack stores data for function calls. Each call adds a *frame* with its local variables, and the frame disappears when the function returns. The last one in is the first one out.

It is very fast because adding or removing a frame only moves a pointer.

The size of each value must be known at compile time, and the stack is limited, so very deep recursion causes a **stack overflow**. Each thread has its own stack.
