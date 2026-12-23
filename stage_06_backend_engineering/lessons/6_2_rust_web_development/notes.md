# 6.2 Rust web development: notes

Read each part, then write your own example in the matching numbered file.

## Axum

A web framework built on Tokio, Tower and Hyper. You connect routes to async functions. It uses types instead of special macros for most things.

_Practise in [01_axum.rs](01_axum.rs)_

## Routing

Connect a path and method to a function: `Router::new().route("/items/{id}", get(show))`. Axum 0.8 uses `{id}`; older examples show `:id`. `nest` groups routes.

_Practise in [02_routing.rs](02_routing.rs)_

## Handlers

An async function that takes extractors and returns something that can become a response. Keep it thin: read input, call your logic, return the result.

_Practise in [03_handlers.rs](03_handlers.rs)_

## Extractors

Parameters that read parts of the request: `Path`, `Query`, `Json`, `State`. The one that reads the body must come last.

_Practise in [04_extractors.rs](04_extractors.rs)_

## Middleware

Code that runs around handlers, for logging, authentication or timeouts. Add it with `.layer(...)`. The order of layers matters.

_Practise in [05_middleware.rs](05_middleware.rs)_

## Request validation

Check input before using it: lengths, ranges, formats. Deserialising proves the shape, not the meaning. Return all problems together where possible.

_Practise in [06_request_validation.rs](06_request_validation.rs)_

## JSON responses

Return `Json(value)` with a type that has `Serialize`. Use separate response types so that fields such as a password hash can't leak.

_Practise in [07_json_responses.rs](07_json_responses.rs)_

## Error responses

Create one error type and implement `IntoResponse` for it, mapping each case to a status and a JSON body. Handlers can then use `?`.

_Practise in [08_error_responses.rs](08_error_responses.rs)_

## Application state

Shared things such as the connection pool go in a state struct, given with `.with_state(...)` and read with `State`. It must be `Clone`; pools already are cheap to clone.

_Practise in [09_application_state.rs](09_application_state.rs)_

## Async handlers

Handlers run on the async runtime, so don't block inside them. If you get a confusing trait error, try `#[debug_handler]` from Axum's macros.

_Practise in [10_async_handlers.rs](10_async_handlers.rs)_

## Tower

A library of reusable parts around a simple idea: a *service* takes a request and returns a response later. A *layer* wraps a service to add behaviour.

_Practise in [11_tower.rs](11_tower.rs)_

## Tower HTTP

Ready-made HTTP middleware: tracing, CORS, compression, timeouts, body-size limits. Look here before writing your own.

_Practise in [12_tower_http.rs](12_tower_http.rs)_

## Common mistakes

- Putting SQL and business rules directly into handlers.
- Returning database error messages to the client.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
