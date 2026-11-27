# Sync vs async communication

## Definitions

- **Synchronous**: the caller sends a request and **blocks waiting** for the response (request/response, e.g. HTTP or RPC). Caller and callee must both be up at the same moment.
- **Asynchronous**: the caller sends a message and **continues without waiting**. A broker (queue or log) holds the message until the consumer is ready. Any reply arrives later or never.

## Comparison

|  | Sync | Async |
| --- | --- | --- |
| Coupling | Temporal: the callee must be available now | Decoupled in time; the producer doesn't know who consumes |
| Latency seen by caller | Sum of the whole call chain | Just the cost of enqueueing |
| Failure behaviour | Failures propagate up the chain (cascading) | Broker buffers; failures are absorbed and retried |
| Consistency | Simple: you know the result immediately | Eventual; the result arrives later |
| Complexity | Low; easy to reason about and debug | Higher: ordering, duplicates, retries, tracing |
| Load handling | Spikes hit the callee directly | Queue smooths spikes (load levelling) |
| Extra component | None | Broker to run, scale and monitor |

## Sync

**Pros:** simple mental model, immediate result and errors, easy debugging, natural fit when the caller needs the answer to proceed.

**Cons:** availability multiplies down the chain (A→B→C each at 99.9% is less than 99.9%), latency adds up, a slow dependency exhausts caller threads/connections, and spikes propagate.

## Async

**Pros:** resilience (the consumer can be down temporarily), spike absorption, independent scaling of producers and consumers, easy fan-out to many consumers.

**Cons:** you must handle at-least-once delivery (consumers need **idempotency**), ordering is limited, there's no immediate result (the UX must tolerate "processing"), end-to-end flows are harder to trace, and failed messages need a dead-letter strategy.

  -  **At-least-once delivery**: the broker guarantees every message is delivered one or more times. It never loses one, but it may redeliver (e.g. when an ack is lost), so duplicates are possible.
  - **Idempotency**: performing an operation multiple times has the same effect as performing it once, so a duplicate message is harmless.

## Related terms

- **Queue (point-to-point)**: each message is consumed by one worker, which suits work distribution.
- **Pub/sub (topic)**: each message goes to every subscriber, which suits event notification.
- **Delivery guarantees**: at-most-once (may lose), at-least-once (may duplicate), exactly-once (in practice, at-least-once plus idempotent consumers).
- **Backpressure**: a mechanism for slowing producers when consumers can't keep up. Queues otherwise just grow without bound.
- **Commands vs events**: a command ("do X") is directed at one recipient and expects action. An event ("X happened") is broadcast, and the producer doesn't care who reacts.

## Choosing

- Use **sync** when the caller needs the result to continue (reads, validation, anything user-facing and immediate).
- Use **async** when work is slow, can be deferred, needs fan-out, or must survive downstream outages.
- Most systems mix both: sync at the edge, async between internal steps.

**Insight:** async doesn't remove coupling, it changes its kind. You trade runtime (temporal) coupling for **contract coupling** (the message schema) and give up immediate consistency in return for resilience.

## Quiz

1. What does "synchronous" mean for the caller, and what does the callee have to guarantee?
2. Why does a chain of sync calls reduce overall availability?
3. How does a queue protect a consumer from traffic spikes?
4. Why must async consumers usually be idempotent?
5. Queue vs pub/sub: when would you pick each?
6. What is backpressure and why is it needed with queues?
7. Command vs event: what's the difference in who knows about whom?
8. Name two costs async introduces that sync doesn't.
9. A user submits a form and needs an immediate confirmation, but a PDF must be generated. How would you split sync vs async?
10. Async is described as trading temporal coupling for contract coupling. Explain.