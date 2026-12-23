# Time complexity

Time complexity counts how the number of steps depends on the input size.

How to find it: steps after each other are **added**, and loops inside each other are **multiplied**. Halving the problem each time gives log n. For recursion, multiply the number of calls by the work in each.

Look for hidden loops: `contains` on a vector, `insert(0, x)`, `clone()` and string joining all take O(n).

*Amortised* means averaged over many operations: `Vec::push` is O(1) amortised, although a few pushes copy everything.
