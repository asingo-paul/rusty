# Rust cheat sheet

## Commands

| Command | Purpose |
|---|---|
| `cargo check` | Find errors quickly |
| `cargo run` / `cargo run --release` | Run / run optimised |
| `cargo test name` | Run matching tests |
| `cargo fmt` and `cargo clippy` | Format and lint |
| `cargo add name` | Add a dependency |
| `cargo doc --open` | Read documentation |

## Which parameter type?

| The function | Take |
|---|---|
| Reads text | `&str` |
| Reads a list | `&[T]` |
| Reads a value | `&T` |
| Changes a value | `&mut T` |
| Keeps or consumes it | `T` |

## Which pointer?

| Need | Use |
|---|---|
| One owner on the heap | `Box<T>` |
| Several owners, one thread | `Rc<T>` |
| Several owners, several threads | `Arc<T>` |
| Change shared data, one thread | `RefCell<T>` or `Cell<T>` |
| Change shared data, several threads | `Mutex<T>` or `RwLock<T>` |
| Refer without keeping alive | `Weak<T>` |

## Which collection?

| Need | Use |
|---|---|
| A list | `Vec<T>` |
| Find by key | `HashMap<K, V>` |
| Sorted keys | `BTreeMap<K, V>` |
| Unique values | `HashSet<T>` |
| A queue | `VecDeque<T>` |
| Largest first | `BinaryHeap<T>` |

## Option and Result

| Want | Use |
|---|---|
| Return early on failure | `?` |
| A default | `unwrap_or(x)`, `unwrap_or_default()` |
| Change the value inside | `map` |
| Chain another step that can fail | `and_then` |
| Option to Result | `ok_or(error)` |
| Change the error | `map_err` |

## Iterators

| Call | Gives |
|---|---|
| `v.iter()` | `&T` |
| `v.iter_mut()` | `&mut T` |
| `v.into_iter()` | `T` (for a `Vec`) |

## Printing

`{}` normal, `{:?}` debug, `{:#?}` debug over several lines, `{:.2}` two decimals, `{:>8}` right-aligned, `{:08b}` binary, `{:#x}` hexadecimal.
