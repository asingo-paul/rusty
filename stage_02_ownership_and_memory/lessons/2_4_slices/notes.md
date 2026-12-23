# 2.4 Slices: notes

Read each part, then write your own example in the matching numbered file.

## String slices

`&s[0..5]` is a view of part of a string, with type `&str`. The positions are **bytes** and must fall on character boundaries, or the program panics.

_Practise in [01_string_slices.rs](01_string_slices.rs)_

## Array slices

`&a[1..3]` is a view of part of an array or vector, with type `&[T]`. It uses the original data, without copying.

_Practise in [02_array_slices.rs](02_array_slices.rs)_

## Slice references

A slice reference stores a pointer and a length. Functions taking `&[i32]` accept both arrays and vectors.

_Practise in [03_slice_references.rs](03_slice_references.rs)_

## Range syntax

`a..b` excludes the end, `a..=b` includes it, `..b` starts at the beginning, `a..` goes to the end, and `..` is everything.

_Practise in [04_range_syntax.rs](04_range_syntax.rs)_

## Borrowing slices

A slice borrows the original, so the original can't be changed while the slice is in use. `&mut v[..]` gives a slice you can write through.

_Practise in [05_borrowing_slices.rs](05_borrowing_slices.rs)_

## Common mistakes

- Assuming a string range counts characters.
- Clearing a string while a slice of it is still in use.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
