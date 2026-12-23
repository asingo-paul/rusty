# 7.3 Low-level Rust: notes

Read each part, then write your own example in the matching numbered file.

## Raw pointers

`*const T` and `*mut T` are addresses without guarantees: they may be null, dangling or misaligned. Creating one is safe; reading through it isn't.

_Practise in [01_raw_pointers.rs](01_raw_pointers.rs)_

## Unsafe Rust

`unsafe` allows five more things: dereference raw pointers, call unsafe functions, access mutable statics, implement unsafe traits and read union fields. All other checks stay on.

_Practise in [02_unsafe_rust.rs](02_unsafe_rust.rs)_

## Unsafe functions

`unsafe fn` means the **caller** must keep certain promises. Write them under a `# Safety` heading in the documentation.

_Practise in [03_unsafe_functions.rs](03_unsafe_functions.rs)_

## Unsafe blocks

`unsafe { }` means **you** have checked the promises. Keep it small and add a `// SAFETY:` comment saying why it is correct.

_Practise in [04_unsafe_blocks.rs](04_unsafe_blocks.rs)_

## Static variables

`static NAME: T` lives for the whole program at one address. Avoid `static mut`; use atomics, `Mutex` or `OnceLock`.

_Practise in [05_static_variables.rs](05_static_variables.rs)_

## FFI

Foreign Function Interface: calling code in other languages, or being called by them. The compiler can't check the other side, so these calls are unsafe unless marked otherwise.

_Practise in [06_ffi.rs](06_ffi.rs)_

## C interoperability

Declare C functions in `unsafe extern "C" { }` (2024 edition). C text ends with a zero byte, so convert with `CString` and `CStr`. `bindgen` can generate declarations.

_Practise in [07_c_interoperability.rs](07_c_interoperability.rs)_

## repr(C)

`#[repr(C)]` lays out a struct as C does. Needed when both languages use the same struct.

_Practise in [08_repr_c.rs](08_repr_c.rs)_

## ABI basics

The machine-level agreement on how functions are called and data is passed. `extern "C"` selects the C agreement. Rust's own ABI isn't stable.

_Practise in [09_abi_basics.rs](09_abi_basics.rs)_

## Memory layout

Size, alignment and padding decide where fields sit. Never read network bytes by casting them to a struct; parse field by field.

_Practise in [10_memory_layout.rs](10_memory_layout.rs)_

## Bitwise operations

`&` tests or clears bits, `|` sets them, `^` flips them, `!` inverts and `<<` `>>` shift. Set bit 3 with `x | (1 << 3)`.

_Practise in [11_bitwise_operations.rs](11_bitwise_operations.rs)_

## Binary data processing

Read numbers with a clear byte order: `u16::from_be_bytes([a, b])`. Network protocols are usually big-endian; most PCs are little-endian. Check the length first.

_Practise in [12_binary_data_processing.rs](12_binary_data_processing.rs)_

## Common mistakes

- Using `unsafe` to get around a borrow error.
- Forgetting who must free memory that crosses the C boundary.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
