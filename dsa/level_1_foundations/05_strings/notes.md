# Strings

## The idea

Text is a sequence of UTF-8 bytes. Turn it into `chars()` for general text, or `as_bytes()` when it is known to be ASCII.

## Cost

Walking through is O(n); adding to the end is O(1) amortised per byte; comparing is O(n).

## Think of it when

Counting, searching, comparing or changing text.

## Common mistakes

Treating bytes as characters, or building a string by repeatedly making new ones, which takes O(n²).

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Check whether text is a palindrome: [problem_01.rs](problem_01.rs)
2. Check whether two words are anagrams: [problem_02.rs](problem_02.rs)
3. Find the first letter that doesn't repeat: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
