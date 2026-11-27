# Transactional Outbox

## The problem: dual write

A service must **update its database** and **publish a message** (e.g. "OrderPlaced"). These are two separate systems, so there is no shared transaction:

- DB commits, publish fails → downstream never learns (**lost event**).
- Publish succeeds, DB rolls back → downstream acts on something that never happened (**phantom event**).
- Reordering, retries or crashes between the two steps make this unavoidable. You can't make two independent systems atomic with try/catch.

## The pattern

Make it **one local transaction** by writing the event to the same database as the state change.

1. In a single DB transaction: update business data **and** insert a row into an **outbox table**.
2. A separate **relay** reads unpublished outbox rows and publishes them to the broker.
3. After a successful publish, the row is marked as sent (or deleted).

The DB's atomicity guarantees that either both the state change and the event exist, or neither does. The publish step becomes a **retryable, asynchronous** concern.

## Relay strategies

|  | Polling | Log tailing (CDC) |
| --- | --- | --- |
| How | Periodically query for unsent rows | Read the DB's transaction log for outbox inserts |
| ✅ | Simple, no special infra | Low latency, no query load, preserves commit order |
| ❌ | Latency = poll interval, extra DB load, ordering needs care | More infrastructure, DB-specific, operational complexity |

*CDC (change data capture)* = streaming a DB's committed changes out of its transaction log.

## Delivery guarantees

- The relay can crash after publishing but before marking the row sent → it republishes → **at-least-once** delivery.
- So **consumers must be idempotent**. Include a unique event ID so they can deduplicate (an *inbox table* of processed IDs is the mirror pattern).
- Ordering: preserve per-entity order by publishing in outbox sequence and partitioning by entity key. Parallel relays can break order.

## Tradeoffs

- ✅ Atomic state+event without distributed transactions (2PC), no lost events, the broker can be down without blocking writes, simple reasoning, auditable
- ❌ Extra table and relay component to run, added latency (the event is async), at-least-once so consumers need idempotency, outbox growth needs cleanup, ties you to a DB that supports transactions, polling adds load

## Design considerations

- **Cleanup**: delete or archive sent rows (or partition by time), or the table grows forever and slows the relay.
- **Event payload**: store the serialized event (or enough to build it). Version the schema.
- **Single relay vs many**: multiple relays need locking (e.g. claim rows) to avoid duplicates or reordering.
- **Monitoring**: alert on outbox age or backlog, since this is your "events are stuck" signal.
- **Don't store large payloads**: reference them instead.
- **Alternatives**: *event sourcing* (the log is the state, so no dual write at all), *listen-to-yourself* (publish first, then consume your own event to update the DB), or 2PC (rarely worth it).

## When to use

- ✅ Event-driven microservices, sagas, any "change state and notify others reliably" flow, CDC-style integration
- ❌ Fire-and-forget notifications where loss is acceptable, or a system with no transactional DB

## Insight

The outbox turns an **impossible atomic operation across two systems** into **one atomic operation plus one retryable operation**. You swap "exactly-once" for "at-least-once plus idempotency", which is achievable.

## Quiz

1. What is the dual-write problem? Give both failure modes.
2. Why can't try/catch or retries alone solve it?
3. What two writes occur in the single local transaction?
4. What does the relay do, and why is it a separate step?
5. Compare polling vs log tailing for the relay.
6. Why does the outbox give at-least-once rather than exactly-once delivery?
7. What must consumers do because of that, and how?
8. How might outbox ordering break, and how do you preserve it?
9. Why does the outbox table need cleanup?
10. How does the outbox let the service keep accepting writes while the broker is down?