# Rust versus C, C++, Go and Python

| Language | Memory | Main strength | Main cost |
|---|---|---|---|
| Rust | Ownership, checked by the compiler | Safety with speed | Steeper learning curve, slower compiles |
| C | Manual | Tiny, runs everywhere | Memory bugs are easy to write |
| C++ | Manual plus RAII and smart pointers | Huge ecosystem and control | Complex, and safety is not enforced |
| Go | Garbage collector | Simple, quick to learn, easy concurrency | Less control over memory |
| Python | Garbage collected | Very fast to write, huge libraries | Slow for heavy computation |

Rust is a poor choice for a quick throwaway script. It is a strong one for services, devices and tools that must be fast and dependable.
