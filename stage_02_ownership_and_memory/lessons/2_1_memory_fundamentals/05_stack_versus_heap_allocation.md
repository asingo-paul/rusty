# Stack versus heap allocation

| | Stack | Heap |
|---|---|---|
| Size | Known at compile time | Can be decided or grow at run time |
| Speed | Very fast | Slower to allocate |
| Freed | When the function returns | When the owner is dropped |
| Examples | `i32`, `bool`, arrays, references | The contents of `String`, `Vec`, `Box` |

Example: `let s = String::from("hi");` puts a pointer, length and capacity on the stack, while the two bytes of text are on the heap.

Moving `s` copies only the small stack part, never the text.
