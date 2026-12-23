# Common compiler errors

Run `rustc --explain E0382` for the full explanation of any code.

| Code | Meaning | Usual fix |
|---|---|---|
| E0382 | A moved value was used | Borrow with `&`, or change the order. Clone only if you need two copies |
| E0499 | Two mutable borrows at once | End the first before starting the second |
| E0502 | Shared and mutable borrow overlap | Finish reading before changing |
| E0505 | Moved while borrowed | Let the borrow end first |
| E0507 | Moved out of a reference | Borrow, clone, or use `take()` |
| E0384 | Assigned twice to an immutable variable | Add `mut` if the change is intended |
| E0596 | Mutable borrow of something immutable | Declare it `mut`, or take `&mut` |
| E0597 | The value doesn't live long enough | Move the owner to a wider scope, or return owned data |
| E0106 | Missing lifetime | Add an annotation, or return an owned type |
| E0308 | Types don't match | Compare "expected" with "found"; look for a stray semicolon |
| E0277 | A required trait is missing | Implement or derive it, or add a bound |
| E0599 | Method not found | Check the type, and whether the trait is imported |
| E0425 | Name not found | Check spelling, scope and `use` |
| E0432 | Import not found | Check the path, the `mod` line and dependencies |
| E0603 | The item is private | Add `pub`, or use the public interface |
| E0004 | `match` doesn't cover every case | Add the missing cases |
| E0373 | A closure may outlive borrowed data | Use `move` |

**Method:** read the first error, find the exact spot, say what was expected and what was found, change one thing, check again.

## Errors I met

| Code | My situation | What fixed it |
|---|---|---|
| | | |
