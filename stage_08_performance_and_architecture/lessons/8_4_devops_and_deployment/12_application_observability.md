# Application observability

Observability means being able to answer new questions about a running system from its outputs.

Three sources: **metrics** (how much, how often), **logs** (what happened) and **traces** (the path of one request and where time went).

OpenTelemetry is the common standard. In Rust it connects to the `tracing` crate.
