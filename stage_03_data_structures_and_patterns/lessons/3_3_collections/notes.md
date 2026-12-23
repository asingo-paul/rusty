# 3.3 Collections: notes

Read each part, then write your own example in the matching numbered file.

## Vectors

`Vec<T>` is a growable list of one type, stored side by side on the heap. It is the default choice for a list.

_Practise in [01_vectors.rs](01_vectors.rs)_

## Creating vectors

`Vec::new()`, `vec![1, 2, 3]`, or `Vec::with_capacity(100)` when you know roughly how many items will come.

_Practise in [02_creating_vectors.rs](02_creating_vectors.rs)_

## Updating vectors

`push` adds to the end, `pop` removes the last and returns an `Option`, `insert` and `remove` shift the rest and are slower.

_Practise in [03_updating_vectors.rs](03_updating_vectors.rs)_

## Accessing elements

`v[i]` panics if the index doesn't exist. `v.get(i)` returns an `Option`, so use it for uncertain indexes.

_Practise in [04_accessing_elements.rs](04_accessing_elements.rs)_

## Iterating through vectors

`for x in &v` reads, `for x in &mut v` changes with `*x += 1`, and `for x in v` consumes the vector.

_Practise in [05_iterating_through_vectors.rs](05_iterating_through_vectors.rs)_

## HashMap

`HashMap<K, V>` finds a value by its key quickly on average. Import it from `std::collections`. The order of its items isn't defined.

_Practise in [06_hashmap.rs](06_hashmap.rs)_

## Keys and values

Keys are unique and must implement `Eq` and `Hash`. `insert` with an existing key replaces the value. `get` returns an `Option`.

_Practise in [07_keys_and_values.rs](07_keys_and_values.rs)_

## Updating hash maps

The entry API updates or creates in one step: `*map.entry(word).or_insert(0) += 1;`.

_Practise in [08_updating_hash_maps.rs](08_updating_hash_maps.rs)_

## HashSet

`HashSet<T>` stores unique values and answers "is it in there?" quickly. It supports union, intersection and difference.

_Practise in [09_hashset.rs](09_hashset.rs)_

## Collection ownership

A collection owns its items. Pushing a `String` moves it in, and dropping the collection drops everything inside.

_Practise in [10_collection_ownership.rs](10_collection_ownership.rs)_

## Common mistakes

- Removing items from a vector while looping by index. Use `retain`.
- Relying on the order of a `HashMap`.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
