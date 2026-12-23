# Cross-compilation

Building on one platform for another, for example on a PC for a Raspberry Pi.

Add the target with `rustup target add aarch64-unknown-linux-gnu`. You also need a matching linker; the `cross` tool supplies one through containers.

C libraries make this harder. A `musl` target can give a static binary that runs on almost any Linux of that architecture.
