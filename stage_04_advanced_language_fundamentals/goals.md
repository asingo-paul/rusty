# Stage 4: Advanced Language Fundamentals

**Objective:** Understand Rust's abstraction mechanisms and write reusable code.  
**Target:** Weeks 6–7 (a target, not a deadline)

## What to expect

You move from writing programs to writing code other programs can reuse. Lifetimes and trait bounds look intimidating; most of the time they only write down rules you already know from Stage 2.

**Likely sticking point:** Lifetimes in structs, and choosing between generics and trait objects.

## What you should be able to do

### [4.1 Generics](lessons/4_1_generics/)

- [ ] Write one function or struct that works for several types
- [ ] Explain what monomorphization costs and gains

### [4.2 Traits](lessons/4_2_traits/)

- [ ] Define a trait and implement it for your own types
- [ ] Explain static versus dynamic dispatch and when to use each

### [4.3 Lifetimes](lessons/4_3_lifetimes/)

- [ ] Read a lifetime annotation aloud and say what it promises
- [ ] Store a reference in a struct, and know when owning the data is simpler

### [4.4 Closures](lessons/4_4_closures/)

- [ ] Pass a closure to a function
- [ ] Tell `Fn`, `FnMut` and `FnOnce` apart by what the closure does with its captures

### [4.5 Iterators](lessons/4_5_iterators/)

- [ ] Replace a manual loop with an iterator chain where it reads better
- [ ] Implement `Iterator` for your own type
- [ ] Explain why nothing happens until the iterator is consumed

### [4.6 Testing](lessons/4_6_testing/)

- [ ] Write unit, integration and documentation tests
- [ ] Test the failure cases as well as the success cases

## What you will build

1. [Reusable validation library](projects/p01_reusable_validation_library/README.md): A library that checks values against rules.
2. [Generic data processing library](projects/p02_generic_data_processing_library/README.md): A library that passes any type of data through a series of steps.
3. [Custom collection implementation](projects/p03_custom_collection_implementation/README.md): Your own collection type, such as a stack, ring buffer or sorted list.
4. [CSV processing application](projects/p04_csv_processing_application/README.md): Reads a CSV file, processes it and writes the result.
5. [Tested Rust utility crate](projects/p05_tested_rust_utility_crate/README.md): A small crate of helpers you would really reuse.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Design a reusable library using traits, generics, lifetimes, iterators and tests.
