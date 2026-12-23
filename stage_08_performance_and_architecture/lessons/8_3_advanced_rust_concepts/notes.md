# 8.3 Advanced Rust concepts: notes

Read each part, then write your own example in the matching numbered file.

## Procedural macros

Rust code that receives code and returns code while compiling. They live in their own crate with `proc-macro = true`, and usually use `syn` and `quote`.

_Practise in [01_procedural_macros.rs](01_procedural_macros.rs)_

## Declarative macros

Match patterns of code and expand to other code. `vec!` and `println!` are used like this. Good for removing repetition that functions can't.

_Practise in [02_declarative_macros.rs](02_declarative_macros.rs)_

## `Macro_rules!`

`macro_rules! name { ($x:expr) => { ... }; }`. `$x:expr` captures an expression, and `$( ... ),*` repeats. See the result with `cargo expand`.

_Practise in [03_macro_rules.rs](03_macro_rules.rs)_

## Attribute macros

Applied with `#[name]` and able to **replace** the item they stand on. `#[tokio::main]` is one.

_Practise in [04_attribute_macros.rs](04_attribute_macros.rs)_

## Derive macros

`#[derive(Name)]` **adds** code, usually a trait implementation, and leaves the original unchanged. `serde` uses this.

_Practise in [05_derive_macros.rs](05_derive_macros.rs)_

## Advanced traits

Includes supertraits (`trait A: B`), blanket implementations (`impl<T: Display> MyTrait for T`), associated constants, and extension traits that add methods to other types.

_Practise in [06_advanced_traits.rs](06_advanced_traits.rs)_

## Higher-ranked trait bounds

`for<'a> Fn(&'a str) -> &'a str` means the closure works for **every** lifetime. The compiler usually fills this in for you.

_Practise in [07_higher_ranked_trait_bounds.rs](07_higher_ranked_trait_bounds.rs)_

## Associated types

A type chosen by the implementer, such as `Item` in `Iterator`. Each implementation has exactly one. A generic parameter allows several.

_Practise in [08_associated_types.rs](08_associated_types.rs)_

## Generic associated types

Associated types with their own parameters, such as `type Item<'a> where Self: 'a;`. They let a trait return data borrowed from itself.

_Practise in [09_generic_associated_types.rs](09_generic_associated_types.rs)_

## Trait coherence

For each type and trait there may be only one implementation, so the meaning never depends on which crates are used.

_Practise in [10_trait_coherence.rs](10_trait_coherence.rs)_

## Orphan rules

You may implement a trait only if the trait or the type is local to your crate. The usual way round is a newtype wrapper.

_Practise in [11_orphan_rules.rs](11_orphan_rules.rs)_

## Advanced lifetimes

*Variance* says when one lifetime can replace another. `&'a T` accepts longer lifetimes; `&mut T` requires exactly the same `T`.

_Practise in [12_advanced_lifetimes.rs](12_advanced_lifetimes.rs)_

## Type-level programming

Let types carry rules. In the *typestate* pattern, `Connection<Closed>` has no `send` method, so misuse doesn't compile.

_Practise in [13_type_level_programming.rs](13_type_level_programming.rs)_

## PhantomData

A zero-size field that tells the compiler to act as if the type held a `T`. Used for typestate markers, units and wrappers around raw pointers.

_Practise in [14_phantomdata.rs](14_phantomdata.rs)_

## Pin and self-referential structures

A struct with a reference into itself breaks when it moves. `Pin` prevents the move. In practice, store indexes or offsets instead, or use a proven crate.

_Practise in [15_pin_and_self_referential_structures.rs](15_pin_and_self_referential_structures.rs)_

## Common mistakes

- Writing a macro where a function or generic would do.
- Making types so clever that the error messages can't be understood.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
