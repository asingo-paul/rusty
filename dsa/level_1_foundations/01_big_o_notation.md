# Big O notation

Big O describes how the work grows as the input gets larger. It ignores constant factors and smaller terms: `3n + 10` becomes `O(n)`.

| Name | Example | Steps for n = 1,000 |
|---|---|---|
| O(1) | Read `v[i]` | 1 |
| O(log n) | Binary search | about 10 |
| O(n) | Look at every item | 1,000 |
| O(n log n) | Good sorting | about 10,000 |
| O(n²) | Compare every pair | 1,000,000 |
| O(2ⁿ) | Try every subset | beyond counting |

Big O is an upper bound on growth. People normally use it for the worst case, so say which case you mean.

**Check yourself:** why can an O(n²) method beat an O(n log n) method for ten items? (Constant factors matter when n is small.)
