# Message Queues vs Event Streaming

## Core idea

Both move messages between producers and consumers asynchronously. The difference is what a message *is* after it's consumed.

- **Message queue**: a **task buffer**. A message is a unit of work. Once a consumer processes and acknowledges it, it is **deleted**.
- **Event stream (log)**: an **append-only, ordered record of facts**. Consumers track their own position (an *offset*), and events are **retained**, not deleted on read.

## How each works

|  | Queue | Event stream |
| --- | --- | --- |
| Storage model | Transient buffer | Durable, ordered log |
| After consumption | Removed | Retained (time- or size-based) |
| Who tracks progress | Broker (per message ack) | Consumer (offset into log) |
| Multiple consumers | Compete for messages (each message goes to one worker) | Each consumer group reads the whole log independently |
| Replay | No | Yes, rewind the offset |
| Ordering | Often best-effort, or per queue | Guaranteed **within a partition** |
| Scaling | Add competing consumers | Partition the log, one consumer per partition per group |
| Routing | Rich (topics, filters, priorities, delays) | Simple (topic and partition key) |
| Mental model | "Do this job" | "This happened" |

## Key concepts

- **Competing consumers**: N workers pull from one queue, so work is load-balanced.
- **Pub/sub**: one message is copied to many subscribers. Queues can do this via fan-out. Streams do it natively via consumer groups.
- **Acknowledgement and redelivery**: unacked messages are redelivered, so you get **at-least-once** delivery. Consumers must be **idempotent** (safe to process twice).
- **Dead-letter queue (DLQ)**: where messages go after repeated failures, so one poison message doesn't block everything.
- **Partitioning**: the stream is split by key. Order is preserved only within a partition, so all events for one entity (e.g. one order) go to the same partition.
- **Consumer lag**: how far a consumer's offset is behind the log head. This is the key health metric.
- **Backpressure**: a queue growing unboundedly means producers outpace consumers.

|  | Push | Pull |
| --- | --- | --- |
| Who initiates | Broker sends to the consumer | Consumer asks the broker |
| Typical fit | Queue brokers (RabbitMQ delivers to subscribers; webhooks) | Streams (Kafka consumers poll from an offset) |
| ✅ | Low latency, no polling waste | Consumer controls its own pace (**natural backpressure**), easy batching and replay |
| ❌ | Can overwhelm slow consumers (needs prefetch limits or flow control) | Polling latency or idle cost (mitigated by long-polling) |

## Delivery semantics

- **At-most-once**: may lose messages, never duplicates.
- **At-least-once**: never loses, may duplicate. This is the practical default.
- **Exactly-once**: really "at-least-once plus idempotent or transactional processing". It is expensive and limited in scope, so design for idempotency instead.

## Tradeoffs

**Queues**

- ✅ Simple model, per-message retry/delay/priority, easy work distribution, low operational weight
- ❌ No replay, so a bug that consumed bad data can't be re-run. Ordering is weak under parallel consumers. Each new consumer type needs its own queue.

**Event streams**

- ✅ Replay (rebuild state, backfill new consumers, fix bugs by reprocessing), high throughput, many independent consumers, strong per-key ordering, a natural audit log
- ❌ More operational complexity (partitions, offsets, retention). Per-message retry is awkward because a failed message blocks its partition ("head-of-line blocking"). Parallelism is capped by partition count. Rebalancing consumers causes pauses.

## When to use which

- **Queue**: background jobs, email sending, image processing, request smoothing (load levelling), task distribution, anything where "do it once and forget".
- **Stream**: event-driven architectures, change data capture (replicating DB changes to other systems), analytics pipelines, event sourcing, multiple services needing the same data, and when you need replay.
- **Both together** is common: stream as the system-wide record, queues for per-service work.

## Design considerations

- **Idempotency keys** on consumers because duplicates will happen.
- **Ordering vs parallelism**: more ordering means less concurrency. Choose the partition key carefully (the same hotspot problem as sharding).
- **Retention policy**: for streams, it decides how far back replay can go.
- **Poison messages**: need a DLQ or skip strategy.
- **Schema evolution**: events live long, so use versioned, backward-compatible schemas.
- **Outbox pattern**: write the event to the DB in the same transaction as the state change, then publish it. This avoids "DB updated but message lost" (the dual-write problem).
- **Message size**: pass references to large payloads (e.g. object storage keys), not the payload itself.

## Insight

A queue answers "who should do this work?" and a stream answers "what happened, and who wants to know?" Deleting on consume makes a queue a **work distributor**. Retaining makes a stream a **source of truth** that consumers can replay.

## Quiz

1. What happens to a message in a queue after it's acknowledged, and how does that differ from a stream?
2. Why can an event stream be replayed but a queue generally can't?
3. Explain competing consumers vs consumer groups.
4. In a stream, where is ordering guaranteed, and what does that imply for choosing a partition key?
5. Why is at-least-once delivery the practical default, and what must consumers do about it?
6. What is head-of-line blocking in a partitioned stream, and why is it less of an issue in a queue?
7. What problem does a dead-letter queue solve?
8. What is the dual-write problem, and how does the outbox pattern fix it?
9. A new service needs all historical order events to build its own data store. Queue or stream, and why?
10. You need to send 1M emails with per-message retries and delays. Which fits better and why?