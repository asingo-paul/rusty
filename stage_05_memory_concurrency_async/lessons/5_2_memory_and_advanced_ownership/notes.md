# 5.2 Memory and advanced ownership: notes

Read each part, then write your own example in the matching numbered file.

## Deref trait

Says what `*x` gives for your type. That is how `*my_box` reaches the value inside.

_Practise in [01_deref_trait.rs](01_deref_trait.rs)_

## Deref coercion

The compiler converts references automatically when needed: `&String` to `&str`, `&Box<T>` to `&T`. This is why one `&str` parameter accepts many callers.

_Practise in [02_deref_coercion.rs](02_deref_coercion.rs)_

## Drop trait

Runs clean-up code when a value ends. A struct's own `drop` runs first, then its fields are dropped in declaration order.

_Practise in [03_drop_trait.rs](03_drop_trait.rs)_

## Custom smart pointers

Combine a struct holding the data with `Deref`, `DerefMut` and `Drop`. Writing one is a good way to understand `Box` and lock guards.

_Practise in [04_custom_smart_pointers.rs](04_custom_smart_pointers.rs)_

## Pin

`Pin<P>` promises that the pointed-to value won't be moved in memory again, unless it is `Unpin`. Futures need this because they may refer to their own data.

_Practise in [05_pin.rs](05_pin.rs)_

## Unpin

A marker for types that are fine to move even when pinned. Most types are `Unpin` automatically. The futures made by `async` code generally aren't.

_Practise in [06_unpin.rs](06_unpin.rs)_

## Memory layout

How fields are placed in memory. Rust may reorder struct fields to save space. Use `#[repr(C)]` when the order must be fixed.

_Practise in [07_memory_layout.rs](07_memory_layout.rs)_

## Alignment

Types must start at addresses divisible by their alignment; a `u32` normally needs a multiple of 4. The compiler adds *padding* between fields. Check with `size_of` and `align_of`.

_Practise in [08_alignment.rs](08_alignment.rs)_

## Ownership across structures

Decide for each field whether the struct owns the data (`T`), borrows it (`&'a T`) or shares it (`Arc<T>`). Owning is the simplest default.

_Practise in [09_ownership_across_structures.rs](09_ownership_across_structures.rs)_

## Common mistakes

- Implementing `Deref` to imitate inheritance. Use it for pointer-like types.
- Trying to master `Pin` before writing any async code. A basic idea is enough for now.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
