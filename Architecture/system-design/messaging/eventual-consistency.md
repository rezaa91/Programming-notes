# Eventual Consistency

## Core idea

If no new writes occur, all replicas **eventually converge** to the same value. Until then, different readers may see different values. You trade **immediate agreement** for **availability and low latency**.

## Why it exists

- **CAP theorem**: during a network **partition** (nodes can't talk to each other), you choose between **consistency** (refuse or err) and **availability** (answer, possibly stale).
- Even without partitions, **PACELC** says there's a latency-vs-consistency tradeoff. Waiting for every replica to agree costs round trips.
- Eventual consistency is the "answer fast now, reconcile later" end of that choice.

## Consistency spectrum (strong → weak)

| Model | Guarantee |
| --- | --- |
| **Linearizable** | Behaves as if there is one copy. Every read sees the latest write. |
| **Sequential** | All nodes see operations in the same order, though not necessarily real-time. |
| **Causal** | If B depends on A, everyone sees A before B. Unrelated writes may differ. |
| **Read-your-writes** | You always see your own writes. |
| **Monotonic reads** | You never see data go "backwards" in time. |
| **Eventual** | Only guarantee: convergence, someday. |

Weaker models are cheaper and faster. Many systems add the middle guarantees (session guarantees) on top of eventual to avoid the worst surprises.

## How convergence happens

- **Anti-entropy / background sync**: nodes periodically compare and repair differences (e.g. Merkle trees: hashes of data ranges, so you compare cheaply and sync only the mismatches).
- **Read repair**: when a read finds stale replicas, fix them.
- **Hinted handoff**: a node holds writes for a down peer and replays them later.
- **Async replication / event propagation**: the usual source of lag.

## Conflict resolution (concurrent writes to the same data)

- **Last-write-wins (LWW)**: highest timestamp wins. Simple, but silently **loses data**, and clocks drift.
- **Version vectors**: track causality to *detect* true concurrency, then let the app or user merge.
- **CRDTs** (conflict-free replicated data types): data structures designed so merges are automatically correct and order-independent (counters, sets). Powerful but limited in shape.
- **Application-level merge**: domain rules (e.g. union of shopping carts).

## Quorums (tunable consistency)

With N replicas, write to W and read from R. If **R + W > N**, reads overlap the latest write (strong-ish). Lower R or W gives speed and availability, with staleness.

## Tradeoffs

- ✅ High availability, low latency, partition tolerance, horizontal scale, works across regions
- ❌ Stale reads, anomalies (lost updates, reordering), conflict handling pushed to the app, harder reasoning and testing, hard to enforce **invariants** (e.g. "balance never negative", "username unique")

## Designing with it

- **Identify what truly needs strong consistency** (money, inventory limits, uniqueness) and what doesn't (likes, feeds, analytics). Mix models.
- **Make operations idempotent and commutative** where possible, so order and duplicates don't matter.
- **Show UX that hides lag**: optimistic UI, "pending" states.
- **Read-your-writes** via routing the user's reads to the leader or a session token.
- **Compensating actions** (sagas) instead of distributed transactions for multi-service workflows.
- **Measure staleness**: track replication lag and convergence time, and set a tolerable bound.
- **Avoid the "check then act" pattern** across replicas (race conditions). Use conditional writes or a single authority.

## When to use

- ✅ Social feeds, counters, caches, search indexes, DNS, catalogues, multi-region active-active, shopping carts
- ❌ Financial ledgers, seat booking, stock decrement, anything with hard uniqueness or no-overdraw rules

## Insight

Eventual consistency isn't "inconsistent". It's **consistency postponed**. The real design question is *which invariants can tolerate a delay, and how wrong can a reader be for how long?*

## Quiz

1. What is the only guarantee eventual consistency makes?
2. How does CAP justify choosing eventual consistency?
3. Order these from strongest to weakest: eventual, linearizable, causal, read-your-writes.
4. Why is last-write-wins risky?
5. What is a CRDT, and what's its limitation?
6. With N=3, what R and W give overlap guarantees, and why?
7. What is read repair vs anti-entropy?
8. Why are uniqueness constraints hard under eventual consistency?
9. Give one case where eventual is fine and one where it isn't, and justify each.
10. How can you give users read-your-writes on an eventually consistent system?