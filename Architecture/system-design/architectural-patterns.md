# Architectural Patterns

## Monolith

One codebase, one deployable, usually one database. Boundaries are informal.

- **Pros:** Simplest to build, test, debug, and deploy. In-process calls are fast and can share transactions. Refactoring across the whole system is cheap.
- **Cons:** Without discipline it becomes a "big ball of mud" with tight coupling. The whole thing scales and deploys as one unit. Builds and tests slow down as it grows, and one bad change can take down everything.
- **Fits:** Small teams, early products, unclear domain boundaries.


## Modular monolith

Still one deployable, but internally split into modules with **explicit public interfaces** and enforced boundaries. Modules ideally own their own data and don't reach into each other's internals.

- **Pros:** Keeps monolith simplicity (single deploy, in-process calls, easy transactions) while giving you structure. Boundaries are cheap to move while you're still learning the domain. It is also a good stepping stone: a well-bounded module can later be extracted.
- **Cons:** Boundaries are only as strong as your tooling and discipline, since nothing physically stops someone bypassing them. It still scales and deploys as one unit. Needs upfront design effort.
- **Fits:** Most teams. It's the usual sensible default.

## Microservices

Independently deployable services, each owning its data, communicating over the network.

- **Pros:** Independent deploys and scaling per service. Strong, physically enforced boundaries. Fault isolation. Teams can work autonomously, and technology choices can vary per service.
- **Cons:** You take on distributed-systems problems:
  - Network failures and latency.
  - No cross-service transactions, so you get eventual consistency and sagas.
    - **Eventual consistency:** data across services may briefly disagree, but will converge to the same state once updates settle.


    - **Saga:** a multi-service operation done as a chain of local transactions, where a failure triggers compensating steps (e.g. "release stock") to undo earlier ones, since no cross-service rollback exists.
  - Harder debugging, which needs tracing and observability.
  - Versioning of contracts between services.
  - Heavy operational overhead.

  Wrong boundaries are expensive to fix, because changes now cross service and team lines.

- **Fits:** Large organisations with many teams, clear stable domains, and genuinely different scaling or availability needs.

## Key tradeoffs

| Concern | Monolith | Modular monolith | Microservices |
| --- | --- | --- | --- |
| Boundary strength | Weak | Medium (enforced by code) | Strong (enforced by network) |
| Operational complexity | Low | Low | High |
| Independent deploy/scale | No | No | Yes |
| Data consistency | Easy (transactions) | Easy-ish | Hard (eventual) |
| Cost of wrong boundary | Low | Low–medium | High |
| Team autonomy | Low | Medium | High |



**Insight:** Microservices mostly solve an *organisational* scaling problem (many teams stepping on each other), not a technical one. The cost is paid in distributed-systems complexity. A modular monolith captures much of the structural benefit without that cost.

## Quiz

1. What is the main difference between a monolith and a modular monolith?
2. Which of the three has the lowest cost when you discover you drew a boundary in the wrong place, and why?
3. Why are cross-service transactions problematic in microservices, and what do you typically accept instead?
4. Name three operational burdens microservices introduce that a monolith doesn't.
5. Why is a modular monolith considered a good stepping stone towards microservices?
6. What kind of problem do microservices primarily solve: technical, organisational, or both? Explain.
7. A modular monolith's boundaries are enforced by what, and what is the weakness of that approach compared to microservices?
8. Give two situations where microservices are justified, and two where they're premature.
