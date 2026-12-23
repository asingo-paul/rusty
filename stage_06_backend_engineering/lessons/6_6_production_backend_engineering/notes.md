# 6.6 Production backend engineering: notes

Read each part, then write your own example in the matching numbered file.

## Application configuration

Load settings into one typed struct at start-up and stop with a clear message if something is missing. Order: defaults, then file, then environment.

_Practise in [01_application_configuration.rs](01_application_configuration.rs)_

## Logging

Record events with levels: error, warn, info, debug, trace. Write to standard output and let the platform collect it.

_Practise in [02_logging.rs](02_logging.rs)_

## Structured logging

Log fields instead of sentences: `info!(user_id = 7, "login")`. Fields can be searched and counted.

_Practise in [03_structured_logging.rs](03_structured_logging.rs)_

## Tracing

The `tracing` crate adds *spans*, which cover a period such as one request. Every event inside carries the request's details.

_Practise in [04_tracing.rs](04_tracing.rs)_

## Health checks

An address that reports the service's state. *Liveness*: is the process working? *Readiness*: can it take traffic, including its database? Keep them separate.

_Practise in [05_health_checks.rs](05_health_checks.rs)_

## Metrics

Numbers over time: request count, error rate and duration. Look at percentiles such as p95, because an average hides slow requests.

_Practise in [06_metrics.rs](06_metrics.rs)_

## Graceful shutdown

On SIGTERM, stop accepting new work, finish what is running within a time limit, then close connections. Axum offers `with_graceful_shutdown`.

_Practise in [07_graceful_shutdown.rs](07_graceful_shutdown.rs)_

## Background workers

Move slow work such as emails out of the request. Store the job, answer quickly, and process it separately, with retries.

_Practise in [08_background_workers.rs](08_background_workers.rs)_

## Caching

Keep results that are expensive to produce. Decide how long they may be out of date and what removes them. Measure first.

_Practise in [09_caching.rs](09_caching.rs)_

## Redis fundamentals

A fast in-memory data store with expiry times. Used for caches, sessions, rate limits and queues. Don't make it the only copy of important data unless you have planned for loss.

_Practise in [10_redis_fundamentals.rs](10_redis_fundamentals.rs)_

## API documentation

Explain each address, its inputs, its outputs and its errors, with examples. Keep it next to the code so that it stays correct.

_Practise in [11_api_documentation.rs](11_api_documentation.rs)_

## OpenAPI

A standard machine-readable description of an HTTP API. Tools can create documentation pages and clients from it. In Rust, `utoipa` is one option.

_Practise in [12_openapi.rs](12_openapi.rs)_

## Integration testing

Start the real app with a test database and send real requests. Give each test its own data, and test failures as well as success.

_Practise in [13_integration_testing.rs](13_integration_testing.rs)_

## Common mistakes

- Adding Redis before a real need has been measured.
- Logging so much that the important lines are lost.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
