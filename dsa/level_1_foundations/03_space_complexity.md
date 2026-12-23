# Space complexity

Space complexity counts the **extra** memory an algorithm needs, usually without the input itself.

Two variables are O(1), a copy of the input is O(n), and an n by n table is O(n²). Recursion uses stack space for each open call, so a depth of n costs O(n).

Time and space can often be traded: a `HashMap` uses O(n) memory to turn an O(n²) search into O(n). Say both numbers in an interview.
