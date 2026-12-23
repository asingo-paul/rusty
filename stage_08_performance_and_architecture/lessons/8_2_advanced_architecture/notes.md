# 8.2 Advanced architecture: notes

Read each part, then write your own example in the matching numbered file.

## Clean architecture

Keep business rules at the centre, independent of the web framework and database. Dependencies point inward. Useful for complex systems, heavy for small ones.

_Practise in [01_clean_architecture.rs](01_clean_architecture.rs)_

## Domain-driven design

Build the code around the language of the business. Main ideas: entities, value objects, aggregates (a group changed together) and bounded contexts (where a word has one meaning).

_Practise in [02_domain_driven_design.rs](02_domain_driven_design.rs)_

## Dependency injection

Give a component what it needs instead of letting it create it. In Rust: pass values to `new`, using generics or `Arc<dyn Trait>`. No framework is needed.

_Practise in [03_dependency_injection.rs](03_dependency_injection.rs)_

## Repository pattern

An interface for loading and saving domain objects. It hides SQL from the business rules. Avoid it if it only repeats the database library.

_Practise in [04_repository_pattern.rs](04_repository_pattern.rs)_

## Service layer

Holds the application's operations, such as "assign asset", and coordinates rules, storage and transactions. Handlers call it.

_Practise in [05_service_layer.rs](05_service_layer.rs)_

## Event-driven architecture

Parts publish events such as "OrderPaid" and others react. This loosens the connections, but the overall flow is harder to follow, and data becomes consistent later instead of at once.

_Practise in [06_event_driven_architecture.rs](06_event_driven_architecture.rs)_

## Message queues

Hold messages between producers and consumers, smooth out peaks and survive restarts. Most deliver **at least once**, so handle duplicates. Send repeated failures to a dead-letter queue.

_Practise in [07_message_queues.rs](07_message_queues.rs)_

## Microservices

Separate services with their own data and deployment. They help large teams, but add network failures and operational work. Start with a well-structured single application.

_Practise in [08_microservices.rs](08_microservices.rs)_

## Distributed systems

Several machines working together. Messages can be lost or late, clocks differ, and parts fail separately. During a network split you must choose between consistency and availability (CAP).

_Practise in [09_distributed_systems.rs](09_distributed_systems.rs)_

## Fault tolerance

Continue in a useful way when something breaks: timeouts, copies, fallbacks, and separate limits so one failure doesn't use up everything.

_Practise in [10_fault_tolerance.rs](10_fault_tolerance.rs)_

## Idempotency

Doing it twice has the same effect as once. Give each request a unique key, store it with the result, and return the stored result for a repeat.

_Practise in [11_idempotency.rs](11_idempotency.rs)_

## Retry mechanisms

Retry only temporary failures and only operations that are safe to repeat. Wait longer each time, add randomness (*jitter*), and limit the number of attempts.

_Practise in [12_retry_mechanisms.rs](12_retry_mechanisms.rs)_

## Circuit breakers

After repeated failures, stop calling a broken service for a while, then test it carefully. States: closed, open and half-open.

_Practise in [13_circuit_breakers.rs](13_circuit_breakers.rs)_

## Common mistakes

- Copying the architecture of a very large company for a small project.
- Retrying immediately and without limit, which makes an outage worse.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
