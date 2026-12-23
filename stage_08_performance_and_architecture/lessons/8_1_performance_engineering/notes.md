# 8.1 Performance engineering: notes

Read each part, then write your own example in the matching numbered file.

## Profiling

Measuring where a program spends time or memory. Guesses are often wrong, so profile before you change anything. Always use a release build.

_Practise in [01_profiling.rs](01_profiling.rs)_

## Benchmarking

Measuring speed in a repeatable way. Compare before and after on the same quiet machine with realistic data, and look at the variation as well as the average.

_Practise in [02_benchmarking.rs](02_benchmarking.rs)_

## Criterion.rs

A crate for benchmarks. It repeats runs, uses statistics and shows whether a change is real. Use `black_box` so the compiler doesn't remove the work.

_Practise in [03_criterion_rs.rs](03_criterion_rs.rs)_

## Memory profiling

Shows what allocates and how memory grows. Tools: `heaptrack`, the `dhat` crate, Valgrind's Massif. Steady growth suggests a leak or an unlimited cache.

_Practise in [04_memory_profiling.rs](04_memory_profiling.rs)_

## CPU profiling

Shows which functions use the CPU. On Linux use `perf` or `cargo flamegraph`. In a flame graph, **width** is time; look for wide blocks. Keep debug symbols in the profile.

_Practise in [05_cpu_profiling.rs](05_cpu_profiling.rs)_

## Allocation optimization

Reuse buffers with `clear()`, set the capacity in advance, and avoid creating `String` values in hot loops.

_Practise in [06_allocation_optimization.rs](06_allocation_optimization.rs)_

## Cache locality

The CPU loads memory in blocks, usually 64 bytes. Data side by side is quick to read, so a `Vec` often beats a linked list even where theory suggests otherwise.

_Practise in [07_cache_locality.rs](07_cache_locality.rs)_

## Zero-copy programming

Use data where it is instead of copying: borrow slices of the input, or use `Bytes` for shared buffers. The price is lifetimes, or keeping the whole buffer alive.

_Practise in [08_zero_copy_programming.rs](08_zero_copy_programming.rs)_

## Avoiding unnecessary allocations

Take `&str` instead of `String`, use iterators without collecting in between, and use `Cow` when a copy is needed only sometimes.

_Practise in [09_avoiding_unnecessary_allocations.rs](09_avoiding_unnecessary_allocations.rs)_

## Efficient data structures

Match the structure to the use: `Vec` for order, `HashMap` for lookup, `BTreeMap` for sorted keys, `VecDeque` for queues, `BinaryHeap` for priorities.

_Practise in [10_efficient_data_structures.rs](10_efficient_data_structures.rs)_

## Performance trade-offs

Faster code may be harder to read, use more memory or respond less evenly. Set a target, stop when you reach it, and write down why.

_Practise in [11_performance_trade_offs.rs](11_performance_trade_offs.rs)_

## Common mistakes

- Measuring a debug build.
- Keeping a complicated optimisation that made no measurable difference.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
