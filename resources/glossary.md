# Glossary

| Term | Meaning |
|---|---|
| **ABI** | Machine-level agreement on how functions are called |
| **Associated function** | A function in an `impl` block without `self`, such as `String::new` |
| **Async** | Style in which a task pauses while waiting, so others can run |
| **Atomic** | An operation that can't be seen half finished |
| **Binary crate** | A crate that builds a program |
| **Binding** | The connection between a name and a value, made with `let` |
| **Borrow** | Use of a value through a reference, without owning it |
| **Borrow checker** | The part of the compiler that enforces borrowing rules |
| **Clone** | An explicit duplicate of a value |
| **Closure** | An unnamed function that can use surrounding variables |
| **Coercion** | An automatic type conversion, such as `&String` to `&str` |
| **Copy** | Trait for simple values that are duplicated on assignment |
| **Crate** | The unit the compiler builds: a program or library |
| **Deadlock** | Tasks waiting for each other forever |
| **Dereference** | Following a reference to its value, with `*` |
| **Derive** | Letting the compiler write a trait implementation |
| **Drop** | Cleaning up a value when its owner ends |
| **Edition** | An opt-in set of language changes, such as 2024 |
| **Enum** | A type that is one of several variants |
| **Expression** | Code that produces a value |
| **FFI** | Calling between Rust and other languages |
| **Future** | A value representing work that finishes later |
| **Generic** | Code that works for many types |
| **Heap** | Memory for data that grows or outlives a function |
| **Idempotent** | Having the same effect once or many times |
| **Immutable** | Can't be changed |
| **Interior mutability** | Changing data through a shared reference, with run-time or other checks |
| **Iterator** | Something that produces values one at a time |
| **Lifetime** | The part of a program in which a reference is valid |
| **Macro** | Code that writes code, called with `!` |
| **Module** | A named group of code |
| **Monomorphization** | Making a specific copy of generic code for each type |
| **Move** | Transfer of ownership |
| **Mutex** | A lock that allows one user at a time |
| **Newtype** | A struct wrapping one value to give it its own type |
| **Package** | One or more crates with a `Cargo.toml` |
| **Panic** | A controlled stop because of a bug |
| **Pattern** | A shape that values are compared with, as in `match` |
| **Reference** | A borrowed pointer that is always valid |
| **Runtime** | The part that runs async tasks, such as Tokio |
| **Scope** | The part of the code where a name is valid |
| **Shadowing** | Declaring a new variable with an existing name |
| **Slice** | A borrowed view of part of a sequence |
| **Stack** | Fast memory for function calls |
| **Statement** | Code that does something and gives no useful value |
| **Trait** | Behaviour that types can share |
| **Trait object** | A value used through `dyn Trait`, with its type hidden |
| **Undefined behaviour** | Breaking rules the compiler relies on; anything may happen |
| **Unsafe** | Code whose correctness the programmer must guarantee |
| **Workspace** | Several packages sharing one lock file and build folder |
