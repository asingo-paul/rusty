# Docker

Docker packs a program with everything it needs into an **image**. A running image is a **container**. Containers share the host's kernel, so they are lighter than virtual machines.

For Rust, use a *multi-stage* build: compile in a full Rust image, then copy only the binary into a small one.

Copy the dependency files first so they are cached, run as a non-root user, and never put secrets in an image.
