# Stage 1: Programming Fundamentals and Rust Introduction

**Objective:** Understand the language, its syntax, basic programming concepts and how Rust applications execute.  
**Target:** Weeks 1–3 (a target, not a deadline)

## What to expect

You learn to read and write basic Rust, and to treat the compiler as a helper. Nothing here is unique to Rust except its strictness: values don't change unless you say so, and types must match exactly.

**Likely sticking point:** Integer types that don't mix, and the difference between an expression and a statement (one semicolon changes the result).

## What you should be able to do

### [1.1 Introduction to Rust](lessons/1_1_introduction_to_rust/)

- [ ] Explain in your own words why Rust exists and what memory safety means
- [ ] Compare Rust with C, C++, Go and Python, including where Rust is a poor choice

### [1.2 Development environment](lessons/1_2_development_environment/)

- [ ] Create, build, run, format and lint a project from the terminal
- [ ] Say what `Cargo.toml` and `Cargo.lock` are each for
- [ ] Read a compiler error and find the line and the reason

### [1.3 Variables and constants](lessons/1_3_variables_and_constants/)

- [ ] Choose correctly between `let`, `let mut`, `const` and shadowing
- [ ] Predict where a variable stops being usable

### [1.4 Data types](lessons/1_4_data_types/)

- [ ] Pick a suitable number type and say what range it holds
- [ ] Convert between types and know when a conversion can lose data

### [1.5 Operators](lessons/1_5_operators/)

- [ ] Predict the result of integer division and remainder
- [ ] Combine conditions without relying on guesswork about precedence

### [1.6 Functions](lessons/1_6_functions/)

- [ ] Split a program into small functions with typed parameters and returns
- [ ] Explain why a trailing semicolon can change what a function returns

### [1.7 Control flow](lessons/1_7_control_flow/)

- [ ] Choose the right loop for a problem
- [ ] Use `match` for several cases and labels to leave nested loops

## What you will build

1. [Calculator](projects/p01_calculator/README.md): A terminal calculator that takes two numbers and an operation.
2. [Temperature converter](projects/p02_temperature_converter/README.md): Converts temperatures between Celsius, Fahrenheit and Kelvin.
3. [Number guessing game](projects/p03_number_guessing_game/README.md): The computer picks a secret number and the user guesses it.
4. [Simple employee information system](projects/p04_simple_employee_information_system/README.md): Holds a few employees and shows information about them.
5. [Personal engineering profile CLI](projects/p05_personal_engineering_profile_cli/README.md): A small command-line profile of you as an engineer.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Build a command-line application using variables, functions, conditions, loops and appropriate data types without following a tutorial.
