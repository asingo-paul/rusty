# 4.5 Iterators: notes

Read each part, then write your own example in the matching numbered file.

## What are iterators?

See [01_what_are_iterators.md](01_what_are_iterators.md).

## Iterator trait

The trait has one required method: `fn next(&mut self) -> Option<Self::Item>`. `None` means finished.

_Practise in [02_iterator_trait.rs](02_iterator_trait.rs)_

## `iter()`

`v.iter()` gives `&T`. The collection stays usable.

_Practise in [03_iter.rs](03_iter.rs)_

## `iter_mut()`

`v.iter_mut()` gives `&mut T`, so you can change the items in place.

_Practise in [04_iter_mut.rs](04_iter_mut.rs)_

## `into_iter()`

`v.into_iter()` on a vector gives owned `T` values and consumes the vector.

_Practise in [05_into_iter.rs](05_into_iter.rs)_

## `map()`

Changes each item: `.map(|x| x * 2)`. It does nothing until the iterator is consumed.

_Practise in [06_map.rs](06_map.rs)_

## `filter()`

Keeps items for which the closure returns true. The closure receives a reference: `.filter(|x| **x > 0)` when iterating with `iter()`.

_Practise in [07_filter.rs](07_filter.rs)_

## `fold()`

Combines everything into one value: `.fold(0, |sum, x| sum + x)`. For simple cases use `sum`, `count`, `min` or `max`.

_Practise in [08_fold.rs](08_fold.rs)_

## `collect()`

Builds a collection. Name the type: `let v: Vec<i32> = it.collect();`. It can also gather into a `Result<Vec<_>, _>`, stopping at the first error.

_Practise in [09_collect.rs](09_collect.rs)_

## `enumerate()`

Adds a position: `for (i, x) in v.iter().enumerate()`, starting at 0.

_Practise in [10_enumerate.rs](10_enumerate.rs)_

## `zip()`

Pairs two iterators and stops when the shorter one ends.

_Practise in [11_zip.rs](11_zip.rs)_

## Custom iterators

Implement `Iterator` for your own type by writing `next`. You then get `map`, `filter` and the others for free.

_Practise in [12_custom_iterators.rs](12_custom_iterators.rs)_

## Lazy evaluation

Steps such as `map` only describe the work. A *consumer* such as `collect`, `sum` or `for` runs it. This even allows endless iterators with `take(n)`.

_Practise in [13_lazy_evaluation.rs](13_lazy_evaluation.rs)_

## Common mistakes

- Collecting into a vector in the middle of a chain without needing it.
- Writing a long, unreadable chain where a loop is clearer.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
