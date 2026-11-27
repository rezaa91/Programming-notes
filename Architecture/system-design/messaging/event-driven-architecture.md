# Event-Driven Architecture (EDA)

## Core idea

Components communicate by **publishing events** (facts about something that happened) rather than calling each other directly. Interested components **react**. The producer doesn't know who consumes, so coupling is inverted: consumers depend on the event, not on the producer's API.

## Key terms

- **Event**: an immutable fact in the past tense ("OrderPlaced").
- **Producer / consumer**: emits / reacts.
- **Broker / channel**: infrastructure that carries events (queue or stream).
- **Command vs event**: a command is a *request* to do something, aimed at one receiver ("PlaceOrder"). An event is a *notification* that something happened, with any number of receivers.

## Event styles

| Style | Payload | Tradeoff |
| --- | --- | --- |
| **Event notification** | Minimal (ID + type) | Small and decoupled, but consumers call back for data (re-couples) |
| **Event-carried state transfer** | Full relevant state | Consumers need no callbacks and can keep local copies, but events are larger and data is duplicated and can go stale |
| **Event sourcing** | Events *are* the stored state | Full history and replay, but complex (see below) |

## Coordination patterns

- **Choreography**: each service reacts to events and emits its own. No central controller. Loosely coupled, but the overall flow is implicit and hard to see or debug.
- **Orchestration**: a central coordinator tells services what to do next. The flow is explicit and easy to follow, but there's a central dependency and more coupling.

## Related patterns

- **Event sourcing**: store the sequence of events and derive current state by replaying. Gives an audit trail and time travel, but has query and schema-evolution complexity.
- **CQRS**: separate the write model from read models, which are often built from events. Readers are optimised independently, but you accept eventual consistency.
- **Saga**: multi-service workflow via events and compensations.
- **Outbox**: reliable publishing alongside DB writes.

## Tradeoffs

- ✅ Loose coupling, independent deploy and scale, easy to add consumers without touching producers, resilience (a consumer outage doesn't fail the producer), natural audit and replay (with streams), absorbs load spikes
- ❌ **Eventual consistency**, hard to trace the flow ("what happens when X?"), debugging and testing across async hops, duplicate and out-of-order events, schema evolution and contract management, operational overhead (broker, monitoring), risk of hidden coupling and "event spaghetti"

## Design considerations

- **Idempotent consumers** (at-least-once is the norm).
- **Ordering**: only per partition or key, so design around it.
- **Schema governance**: versioned, backward-compatible, with a registry.
- **Correlation IDs** and distributed tracing, or the flow is invisible.
- **Name events as business facts**, not as CRUD or technical noise ("OrderShipped", not "RowUpdated").
- **Don't use events for everything**: queries and "need an answer now" interactions suit synchronous calls.
- **DLQs and retry policy** for failures.
- **Avoid chatty chains** where events trigger events trigger events with no owner.

## When to use

- ✅ Many services reacting to the same business facts, integration across teams, workflows tolerant of delay, audit and replay needs, spiky workloads, real-time pipelines
- ❌ Simple CRUD apps, flows needing immediate, strongly consistent answers, small teams where the added indirection costs more than it saves

## Insight

EDA trades **temporal and structural coupling** (caller waits on callee, caller knows callee) for **semantic coupling** (everyone must agree on what events mean). The cost moves from runtime failure to **design discipline and observability**.

## Quiz

1. How do an event and a command differ?
2. What is the main coupling benefit of EDA, and what coupling remains?
3. Compare event notification vs event-carried state transfer.
4. Choreography vs orchestration: when would you pick each?
5. What is event sourcing, and what are its main costs?
6. How does CQRS relate to EDA, and what consistency does it imply?
7. Why must consumers be idempotent?
8. Why is debugging harder, and what mitigates it?
9. Name two situations where EDA is a poor fit.
10. Why name events as business facts rather than data changes?