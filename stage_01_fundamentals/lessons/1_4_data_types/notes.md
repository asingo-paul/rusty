# 1.4 Data types: notes

Read each part, then write your own example in the matching numbered file.

## Integers

Whole numbers. The default is `i32`. The number in the name is the size in bits: 8, 16, 32, 64 or 128. `isize` and `usize` match the machine; `usize` is used for indexes.

_Practise in [01_integers.rs](01_integers.rs)_

## Signed and unsigned integers

`i` types hold negative numbers and `u` types don't. `u8` holds 0 to 255 and `i8` holds -128 to 127. Overflow panics in debug builds and wraps in release builds by default, so use `checked_add` when it matters.

_Practise in [02_signed_and_unsigned_integers.rs](02_signed_and_unsigned_integers.rs)_

## Floating-point numbers

`f64` is the default and `f32` is smaller and less precise. Decimals such as 0.1 can't be stored exactly, so avoid `==` on calculated floats and don't use floats for money.

_Practise in [03_floating_point_numbers.rs](03_floating_point_numbers.rs)_

## Boolean values

`bool` is `true` or `false`. Conditions must be a `bool`; Rust doesn't treat 0 or an empty string as false.

_Practise in [04_boolean_values.rs](04_boolean_values.rs)_

## Characters

`char` uses single quotes and holds one Unicode scalar value, such as `'a'` or `'é'`. It is always 4 bytes. Text uses double quotes.

_Practise in [05_characters.rs](05_characters.rs)_

## Tuples

A tuple groups a fixed number of values of possibly different types: `let p = ("Ana", 30);`. Read them with `p.0`, or unpack them with `let (name, age) = p;`. The empty tuple `()` means "no useful value".

_Practise in [06_tuples.rs](06_tuples.rs)_

## Arrays

An array has a fixed length and one type: `let a = [1, 2, 3];` or `[0; 5]` for five zeros. The length is part of the type: `[i32; 3]`. Reading past the end panics instead of reading random memory.

_Practise in [07_arrays.rs](07_arrays.rs)_

## Type inference

The compiler works out types from the value and from how you use it. The type is still fixed at compile time.

_Practise in [08_type_inference.rs](08_type_inference.rs)_

## Explicit type annotations

Write a type when the compiler can't decide, for example `let n: i32 = "42".parse().unwrap();`, or when it helps the reader. A suffix also works: `10u8`.

_Practise in [09_explicit_type_annotations.rs](09_explicit_type_annotations.rs)_

## Type conversion

Rust never converts number types silently. Use `i64::from(x)` when it always fits, `u8::try_from(x)` when it might not, and `as` with care, because it can cut off or change the value.

_Practise in [10_type_conversion.rs](10_type_conversion.rs)_

## Common mistakes

- Using `as` where a failed conversion should be reported.
- Subtracting unsigned numbers when the result could go below zero.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
