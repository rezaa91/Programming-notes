# Replication and Read Replicas

## What it is

**Replication** keeps copies of the same data on multiple nodes. A **read replica** is a copy that serves reads only; writes go to a single **primary** (leader), which ships its changes to the replicas via a log of changes.

## Why replicate

- **Read scaling**: spread read load across copies.
- **Availability**: a copy can be promoted if the primary dies (**failover**).
- **Durability**: data survives a node or disk loss.
- **Locality**: place copies near users to cut latency.
- **Isolation**: run heavy analytics or reports on a replica, not the primary.

## Topologies

| Model | Writes go to | Pros | Cons |
| --- | --- | --- | --- |
| Single-leader | One primary | Simple, no write conflicts | Write throughput capped at one node; failover needed |
| Multi-leader | Several primaries | Local writes in each region, tolerates region loss | **Write conflicts** need resolving; complex |
| Leaderless (quorum) | Any node | No failover, highly available | Weaker consistency, conflict handling, read repair |

## Sync vs async replication

|  | Synchronous | Asynchronous |
| --- | --- | --- |
| Primary waits for replica ack? | Yes | No |
| Write latency | Higher; stalls if a replica is slow or down | Low |
| Data loss on primary crash | None (replica has it) | Possible (unreplicated tail) |
| Replica freshness | Up to date | **Lags** behind |

Common compromise is **semi-sync**: wait for one replica, the rest async. It guarantees at least one up-to-date copy without stalling on every node.

## Replication lag and its anomalies

Async replicas are **eventually consistent**. This causes:

- **Read-your-writes violation**: you save something, then read from a stale replica and it's missing.
- **Monotonic read violation**: one read hits a fresh replica, the next a staler one, so data appears to go back in time.
- **Causality violation**: you see a reply before the message it answers.

Mitigations:

- Route a user's reads to the primary for a short window after they write.
- Pin a user or session to one replica.
- Track the replication position (log offset) and only read from a replica that has caught up to it.
- Send critical reads (e.g. balance checks before a payment) to the primary.

## Failover

Promoting a replica when the primary dies is the hard part:

- **Detection**: a timeout trades speed against false alarms (a slow primary is not a dead one).
- **Data loss**: with async replication the promoted replica may lack the latest writes.
- **Split brain**: the old primary returns and both accept writes. Prevent it with fencing or consensus-based leader election.
- **Client rerouting**: apps must discover the new primary.

## Replication methods

- **Statement-based**: ships the SQL itself. Compact, but non-deterministic functions break it.
- **Log shipping (physical)**: ships storage-level changes. Exact, but tied to the engine version.
- **Logical (row-based)**: ships row changes. Flexible, works across versions and for change capture.

## Tradeoffs

**Pros**:

- read scaling, availability, durability, cheap geographic reach.

**Cons**:

- Doesn't scale writes (single-leader).
- Stale reads, which make application logic harder.
- Operational burden: failover, lag monitoring, extra cost.
- Large writes or a slow replica can make lag grow.

## When to use what

- Read-heavy workload, tolerant of slight staleness → read replicas.
- Strong consistency needed on every read → read the primary, or use sync replication.
- Write throughput is the bottleneck → replication won't help; look at **partitioning (sharding)**.
- Multi-region writes → multi-leader, accepting conflict handling.

## Insight

Replication converts a **write-path guarantee** (durability, consistency) into a **read-path scaling and availability gain**. Every replica you read from is a place where staleness can leak into your app. You're choosing where to pay: in latency (sync) or in consistency (async).

## Quiz

1. What is the difference between a primary and a read replica?
2. Name three reasons to replicate besides read scaling.
3. What is the downside of synchronous replication? What does semi-sync do about it?
4. A user updates their profile and sees the old version on refresh. What is this called, and how would you mitigate it?
5. What is a monotonic read violation?
6. What is split brain and how can it be prevented?
7. Why can failover lose data under async replication?
8. Why does multi-leader replication need conflict resolution, while single-leader doesn't?
9. Will adding read replicas help a write-bound system? What would?
10. Compare statement-based and logical replication. Why is the latter more robust?