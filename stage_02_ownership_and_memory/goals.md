# Stage 2: Ownership, Borrowing and Memory Management

**Objective:** Understand the most important mental model in Rust.  
**Target:** Around week 3 (a target, not a deadline)

## What to expect

This is the stage that makes Rust different from other languages. Expect the compiler to reject code that looks fine to you. That is normal, and it stops once you can see who owns each value.

**Likely sticking point:** "Value used after move" and "cannot borrow as mutable" errors. Draw who owns what before changing the code.

## What you should be able to do

### [2.1 Memory fundamentals](lessons/2_1_memory_fundamentals/)

- [ ] Draw what is on the stack and what is on the heap for a small program
- [ ] Describe a memory leak, dangling pointer, double free and use-after-free

### [2.2 Ownership](lessons/2_2_ownership/)

- [ ] State the ownership rules from memory
- [ ] Predict whether an assignment moves or copies
- [ ] Say when a value is dropped

### [2.3 Borrowing](lessons/2_3_borrowing/)

- [ ] Choose between passing a value, `&T` and `&mut T`
- [ ] Explain why shared and mutable borrows can't overlap

### [2.4 Slices](lessons/2_4_slices/)

- [ ] Take part of a string or array without copying it
- [ ] Explain why a slice keeps the original borrowed

### [2.5 Strings](lessons/2_5_strings/)

- [ ] Explain `String` versus `&str` and choose the right one for a parameter
- [ ] Explain why `s[0]` doesn't work on text

## What you will build

1. [Text analyzer](projects/p01_text_analyzer/README.md): Reports statistics about a piece of text.
2. [File content reader](projects/p02_file_content_reader/README.md): Reads a file and displays it.
3. [String manipulation tool](projects/p03_string_manipulation_tool/README.md): A set of text operations the user can choose from.
4. [Contact manager](projects/p04_contact_manager/README.md): Stores contacts in memory while the program runs.
5. [Simple memory-safe data processor](projects/p05_simple_memory_safe_data_processor/README.md): Processes a list of records through several steps.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Explain ownership, borrowing, moving, copying and references. Given unfamiliar code, predict whether it compiles and explain why.
