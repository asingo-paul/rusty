# CI/CD

**Continuous integration** builds and tests every change automatically. **Continuous delivery** keeps the software ready to release; continuous *deployment* releases it automatically.

A typical Rust pipeline: format check, Clippy, tests, release build, image, deploy.

Small, frequent releases are easier to check and to undo. Always know how to roll back.
