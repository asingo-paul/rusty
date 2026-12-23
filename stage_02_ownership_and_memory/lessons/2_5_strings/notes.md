# 2.5 Strings: notes

Read each part, then write your own example in the matching numbered file.

## String

`String` owns growable text on the heap. Create it with `String::from("hi")`, `"hi".to_string()` or `String::new()`.

_Practise in [01_string.rs](01_string.rs)_

## &str

`&str` is a borrowed view of text. It is the usual choice for parameters, because a `&String` converts to it automatically.

_Practise in [02_str_slice.rs](02_str_slice.rs)_

## String literals

Text in double quotes in your code. Its type is `&'static str`, because it is stored in the program itself and is available for the whole run.

_Practise in [03_string_literals.rs](03_string_literals.rs)_

## UTF-8 encoding

Rust text is always valid UTF-8. One character takes 1 to 4 bytes, so `"é".len()` is 2. `len()` counts bytes.

_Practise in [04_utf_8_encoding.rs](04_utf_8_encoding.rs)_

## String indexing restrictions

`s[0]` isn't allowed, because a byte position isn't necessarily a character. Use `s.chars().nth(0)` or iterate with `chars()` or `bytes()`.

_Practise in [05_string_indexing_restrictions.rs](05_string_indexing_restrictions.rs)_

## String concatenation

`push_str` and `push` add to a `String`. `a + &b` takes ownership of `a`. `format!("{a} {b}")` is clear and takes ownership of nothing.

_Practise in [06_string_concatenation.rs](06_string_concatenation.rs)_

## String formatting

`{}` is for users and `{:?}` is for debugging. `{:.2}` gives two decimals and `{:>8}` aligns right in a width of 8.

_Practise in [07_string_formatting.rs](07_string_formatting.rs)_

## String manipulation

Common methods: `trim`, `to_lowercase`, `replace`, `split`, `lines`, `contains`, `parse`. Most return a new value or a view and don't change the original.

_Practise in [08_string_manipulation.rs](08_string_manipulation.rs)_

## Common mistakes

- Using `len()` as a character count.
- Writing `&String` as a parameter type instead of `&str`.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
