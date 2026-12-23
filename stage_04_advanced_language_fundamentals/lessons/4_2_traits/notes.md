# 4.2 Traits: notes

Read each part, then write your own example in the matching numbered file.

## What are traits?

See [01_what_are_traits.md](01_what_are_traits.md).

## Defining traits

`trait Describe { fn describe(&self) -> String; }` lists the method signatures a type must provide.

_Practise in [02_defining_traits.rs](02_defining_traits.rs)_

## Implementing traits

`impl Describe for User { ... }`. You can only do this if the trait or the type is defined in your crate (the *orphan rule*).

_Practise in [03_implementing_traits.rs](03_implementing_traits.rs)_

## Trait methods

Call them like normal methods. The trait must be in scope, so you sometimes need a `use` for it.

_Practise in [04_trait_methods.rs](04_trait_methods.rs)_

## Default implementations

A trait may include a method body that types can keep or replace. This allows a few required methods to give many for free.

_Practise in [05_default_implementations.rs](05_default_implementations.rs)_

## Trait bounds

`fn show<T: Describe>(x: &T)` or the short form `fn show(x: &impl Describe)` accepts any type with that ability.

_Practise in [06_trait_bounds.rs](06_trait_bounds.rs)_

## Multiple trait bounds

`T: Describe + Clone` needs both. For long lists, use a `where` clause after the signature.

_Practise in [07_multiple_trait_bounds.rs](07_multiple_trait_bounds.rs)_

## Returning types that implement traits

`fn make() -> impl Describe` hides the concrete type, but all paths must return the **same** one.

_Practise in [08_returning_types_that_implement_traits.rs](08_returning_types_that_implement_traits.rs)_

## Trait objects

`Box<dyn Describe>` or `&dyn Describe` can hold different types in one place, such as a `Vec<Box<dyn Describe>>`.

_Practise in [09_trait_objects.rs](09_trait_objects.rs)_

## Dynamic dispatch

With `dyn`, the method is looked up in a table (*vtable*) at run time. This is flexible, with a small cost and fewer optimisations.

_Practise in [10_dynamic_dispatch.rs](10_dynamic_dispatch.rs)_

## Static dispatch

With generics or `impl Trait` in arguments, the method is chosen at compile time. This is the fast, default choice.

_Practise in [11_static_dispatch.rs](11_static_dispatch.rs)_

## Common mistakes

- Using trait objects where a simple enum would be clearer.
- Creating a trait that has only one implementation and no need for more.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
