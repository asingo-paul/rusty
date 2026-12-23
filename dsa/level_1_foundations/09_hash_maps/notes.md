# Hash maps

## The idea

A hash function turns a key into a position, so a value can be found without searching everything. Two keys sharing a position (a *collision*) are handled by the map.

## Cost

Insert, find and remove O(1) on average, O(n) at worst. Space O(n).

## Think of it when

You think "have I seen this before?" or need counts, groups or quick lookup.

## Common mistakes

Relying on order, or searching twice where the `entry` API does it once.

## Practice

Write the idea itself in [implementation.rs](implementation.rs), then solve:

1. Two numbers that sum to a target: [problem_01.rs](problem_01.rs)
2. Count the words in a text: [problem_02.rs](problem_02.rs)
3. Group words that are anagrams: [problem_03.rs](problem_03.rs)

For each one, write down its time and space cost, and test the empty case, one item and duplicates.
