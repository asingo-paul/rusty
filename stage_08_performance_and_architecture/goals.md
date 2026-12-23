# Stage 8: Performance, Architecture and Engineering Mastery

**Objective:** Move beyond writing working programs and learn to write reliable, efficient and maintainable systems.  
**Target:** Beyond week 16 (a target, not a deadline)

## What to expect

You stop asking "does it work?" and start asking "how fast, how reliable, and how will someone else maintain it?" You need finished projects to improve, so don't jump here early.

**Likely sticking point:** Optimising before measuring, and adding architecture a small project doesn't need.

## What you should be able to do

### [8.1 Performance engineering](lessons/8_1_performance_engineering/)

- [ ] Measure before and after every optimisation
- [ ] Find a hot spot with a profiler and explain the fix

### [8.2 Advanced architecture](lessons/8_2_advanced_architecture/)

- [ ] Choose an architecture and name what it costs
- [ ] Make an operation safe to retry

### [8.3 Advanced Rust concepts](lessons/8_3_advanced_rust_concepts/)

- [ ] Write a declarative macro and a simple derive macro
- [ ] Explain the orphan rule, associated types and `PhantomData`

### [8.4 DevOps and deployment](lessons/8_4_devops_and_deployment/)

- [ ] Ship a release build in a container through CI
- [ ] Notice and investigate a failure in a deployed service

### [8.5 Open-source engineering](lessons/8_5_open_source_engineering/)

- [ ] Find your way around an unfamiliar codebase
- [ ] Submit a small, well-described contribution and respond to review

## What you will build

1. [High-performance API service](projects/p01_high_performance_api_service/README.md): An API you make faster with evidence.
2. [Distributed job processing system](projects/p02_distributed_job_processing_system/README.md): Jobs shared across several worker processes.
3. [Rust-based monitoring agent](projects/p03_rust_based_monitoring_agent/README.md): An agent that reports the health of a machine.
4. [Production-style IoT backend](projects/p04_production_style_iot_backend/README.md): A backend that receives telemetry from many devices.
5. [Open-source Rust contribution](projects/p05_open_source_rust_contribution/README.md): A real contribution to a project you don't own.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Design, build, test, benchmark, document and deploy a complete engineering system. Defend your architecture and technical trade-offs in an interview.
