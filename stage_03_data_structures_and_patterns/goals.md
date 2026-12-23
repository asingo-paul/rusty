# Stage 3: Data Structures and Rust Programming Patterns

**Objective:** Become comfortable organizing information and building useful applications.  
**Target:** Weeks 4–6 (a target, not a deadline)

## What to expect

You stop writing single-file exercises and start modelling real things: items, students, expenses. Your programs begin to handle bad input instead of crashing.

**Likely sticking point:** Moving values out of a `match` or a vector by accident, and choosing between `Option` and `Result`.

## What you should be able to do

### [3.1 Structs](lessons/3_1_structs/)

- [ ] Model a real thing as a struct with methods
- [ ] Choose between `self`, `&self` and `&mut self`

### [3.2 Enums](lessons/3_2_enums/)

- [ ] Use an enum so that invalid states can't be written
- [ ] Handle every case with `match`, and shorten simple ones with `if let` or `let else`

### [3.3 Collections](lessons/3_3_collections/)

- [ ] Choose between `Vec`, `HashMap` and `HashSet`
- [ ] Update a collection in place without borrow errors

### [3.4 Error handling](lessons/3_4_error_handling/)

- [ ] Decide between `Option`, `Result` and `panic!`
- [ ] Pass errors upward with `?` and give the user a helpful message

### [3.5 Modules and packages](lessons/3_5_modules_and_packages/)

- [ ] Split a program across files and expose only what is needed
- [ ] Add an outside crate and explain package versus crate versus module

## What you will build

1. [Inventory management CLI](projects/p01_inventory_management_cli/README.md): Tracks stock for a small shop.
2. [Student records system](projects/p02_student_records_system/README.md): Manages students and their grades.
3. [Expense tracker](projects/p03_expense_tracker/README.md): Records spending and shows where the money goes.
4. [File-based contact management system](projects/p04_file_based_contact_management_system/README.md): The Stage 2 contact manager, now saved to disk.
5. [Multi-module command-line application](projects/p05_multi_module_command_line_application/README.md): A command-line tool with subcommands such as add, list and remove.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Create a multi-file Rust application using structs, enums, collections, modules and proper error handling.
