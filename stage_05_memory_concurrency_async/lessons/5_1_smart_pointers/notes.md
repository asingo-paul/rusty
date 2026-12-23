# 5.1 Smart pointers: notes

Read each part, then write your own example in the matching numbered file.

## What are smart pointers?

See [01_what_are_smart_pointers.md](01_what_are_smart_pointers.md).

## `Box<T>`

One owner, data on the heap. Use it for recursive types, large values you want to move cheaply, and trait objects: `Box<dyn Trait>`.

_Practise in [02_box.rs](02_box.rs)_

## `Rc<T>`

Several owners within **one thread**. `Rc::clone(&a)` adds an owner without copying the data. The content is read-only.

_Practise in [03_rc.rs](03_rc.rs)_

## `Arc<T>`

Like `Rc`, but the count is safe to change from several threads. It costs slightly more. It shares ownership, but doesn't by itself allow changes.

_Practise in [04_arc.rs](04_arc.rs)_

## `RefCell<T>`

Checks the borrowing rules at **run time**, in one thread. `borrow()` reads and `borrow_mut()` writes. Breaking the rules panics.

_Practise in [05_refcell.rs](05_refcell.rs)_

## `Cell<T>`

Lets you replace a value through a shared reference with `get` and `set`. It never gives out references to the inside, and `get` needs a `Copy` type.

_Practise in [06_cell.rs](06_cell.rs)_

## `Mutex<T>`

Only one thread at a time can access the data. `lock()` returns a guard, and the lock is released when the guard is dropped.

_Practise in [07_mutex.rs](07_mutex.rs)_

## `RwLock<T>`

Many readers **or** one writer. It helps when reads are frequent and hold the lock for a while; otherwise a `Mutex` is often as good.

_Practise in [08_rwlock.rs](08_rwlock.rs)_

## Interior mutability

Changing data behind a shared reference, with the safety check moved to run time. `Cell`, `RefCell`, `Mutex` and atomics all do this.

_Practise in [09_interior_mutability.rs](09_interior_mutability.rs)_

## Reference counting

A counter of owners sits next to the data. Each clone adds one, each drop removes one, and the data is freed at zero.

_Practise in [10_reference_counting.rs](10_reference_counting.rs)_

## Shared ownership

Several parts of a program keep a value alive together. Prefer one clear owner; share only when no single owner makes sense.

_Practise in [11_shared_ownership.rs](11_shared_ownership.rs)_

## Weak references

`Weak` points to the data without keeping it alive. `upgrade()` returns `Some` if it still exists. Use it for a child pointing to its parent.

_Practise in [12_weak_references.rs](12_weak_references.rs)_

## Reference cycles

Two `Rc` values that own each other never reach zero, so they leak. Make one direction `Weak`.

_Practise in [13_reference_cycles.rs](13_reference_cycles.rs)_

## Common mistakes

- Reaching for `Rc<RefCell<T>>` before trying a simpler ownership design.
- Using `Rc` with threads. It isn't `Send`; use `Arc`.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
