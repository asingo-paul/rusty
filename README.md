# Rust learning workspace

My path from beginner to independent Rust engineer. The full curriculum is in [guide.md](guide.md).

## The stages

| Stage | Target | By the end I can |
|---|---|---|
| [1. Programming Fundamentals and Rust Introduction](stage_01_fundamentals/goals.md) | Weeks 1–3 | Write small terminal programs |
| [2. Ownership, Borrowing and Memory Management](stage_02_ownership_and_memory/goals.md) | Around week 3 | Predict what the borrow checker will accept |
| [3. Data Structures and Rust Programming Patterns](stage_03_data_structures_and_patterns/goals.md) | Weeks 4–6 | Build multi-file applications that handle errors |
| [4. Advanced Language Fundamentals](stage_04_advanced_language_fundamentals/goals.md) | Weeks 6–7 | Design a tested, reusable library |
| [5. Memory, Concurrency and Asynchronous Programming](stage_05_memory_concurrency_async/goals.md) | Weeks 8–10 | Run work concurrently and safely |
| [6. Backend Engineering with Rust](stage_06_backend_engineering/goals.md) | Weeks 11–13 | Build and deploy a backend API |
| [7. Systems Programming and Hardware Integration](stage_07_systems_and_embedded/goals.md) | Week 14 onward | Talk to devices and work with raw bytes |
| [8. Performance, Architecture and Engineering Mastery](stage_08_performance_and_architecture/goals.md) | Beyond week 16 | Measure, design and operate a full system |

Alongside the stages: [algorithms](dsa/), [interview preparation](interview_prep/) and [progress tracking](00_progress/progress_tracker.md).

## How to work through a stage

1. Read `goals.md` to see what is expected.
2. For each lesson, read `notes.md` and the official documentation, then write code in the numbered files.
3. Do the exercises, then fill in "My own notes" at the end of `notes.md`.
4. Answer `quiz.md` without looking, and repeat it on revision days.
5. Build the projects from their `README.md` briefs.
6. Pass the exit assessment before moving on.

## Running code

- **Lesson file:** `rustc 02_let.rs && ./02_let`
- **Project:** run `cargo init` once in its folder (`cargo init --lib` if there is no `src/main.rs`), then `cargo run` or `cargo test`

Record mistakes in the [mistakes log](00_progress/mistakes_log.md).
