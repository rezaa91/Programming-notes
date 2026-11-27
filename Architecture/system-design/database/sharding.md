# Sharding and Partitioning

## What it is

**Partitioning** splits one dataset into smaller pieces. **Sharding** is partitioning where the pieces live on *different nodes*, so each node holds only a subset of the data. Where replication copies the same data, sharding divides different data.

- **Partitioning (single node)**: splits a large table into segments for manageability and faster scans, e.g. dropping old data by dropping a segment.
- **Sharding (multi-node)**: splits data so write and storage capacity scale beyond one machine.

## Why shard

- **Write scaling**: each shard takes a share of writes (replication can't do this).
- **Storage scaling**: the dataset exceeds one node's disk or memory.
- **Smaller working sets**: indexes and caches fit better per node.
- **Fault isolation**: one shard failing affects only part of the data.

## Vertical vs horizontal partitioning

|  | Vertical | Horizontal |
| --- | --- | --- |
| Splits | Columns (or tables) | Rows |
| Use | Separate hot and cold columns; split by domain | Spread volume across nodes |
| Limit | Doesn't scale one huge table | Needs a partition key |

## Partitioning strategies

| Strategy | How | Pros | Cons |
| --- | --- | --- | --- |
| Range | Key ranges (e.g. A–F, date ranges) | Efficient range scans; easy to archive old data | **Hotspots** (e.g. all new writes hit the latest range) |
| Hash | Hash of key mod N | Even distribution | Range queries scatter across all shards |
| Directory / lookup | A lookup table maps key → shard | Flexible placement | Lookup is a bottleneck and single point of failure |
| Consistent hashing | Keys and nodes on a ring | Adding or removing a node moves only a fraction of keys | Needs virtual nodes for balance; more complex |

Plain `hash mod N` reshuffles almost every key when N changes. Consistent hashing exists to avoid that.

## Choosing the shard key

The most important decision, and hard to change later. A good key has:

- **High cardinality**: many distinct values.
- **Even distribution**: no shard is much hotter than others.
- **Query alignment**: most queries include the key, so they hit one shard.
- **Stability**: values rarely change (changing it means moving the row).

Bad keys cause **hotspots**: a skewed key (one huge tenant, a celebrity user) or a monotonically increasing key (timestamps) concentrates load on one shard.

## Problems sharding introduces

- **Cross-shard queries**: scatter-gather across all shards is slow and fragile when the query lacks the key.
- **Cross-shard joins**: expensive or unsupported; you denormalise or join in the application.
- **Distributed transactions**: atomicity across shards needs two-phase commit or sagas, both costly.
- **Global constraints**: uniqueness, foreign keys and auto-increment IDs no longer work simply (use globally unique ID schemes).
- **Rebalancing**: moving data as it grows or skews, ideally online, without downtime.
- **Operational cost**: backups, schema migrations, monitoring and routing all multiply by shard count.
- **Routing**: something (client library, proxy, or the database) must know which shard owns a key.

## Rebalancing approaches

- **Fixed number of partitions**: create many more partitions than nodes up front, and move whole partitions between nodes. Simple, but the count is fixed.
- **Dynamic splitting**: split a partition when it grows too big. Adapts, but is more complex.
- **Consistent hashing with virtual nodes**: smooth redistribution.

## Tradeoffs

**Pros**: horizontal write and storage scaling, fault isolation, smaller indexes.

**Cons**: heavy complexity, no cheap cross-shard queries or transactions, shard key lock-in, resharding pain, operational burden.

## When to use

- Exhaust cheaper options first: indexing, query tuning, caching, vertical scaling, read replicas, archiving old data.
- Shard when **writes or data volume** exceed what one node can handle.
- Natural fits: multi-tenant data (shard by tenant), user-owned data (shard by user).
- Poor fits: data with heavy cross-entity queries or joins.
- Combine with replication: each shard usually has its own replicas.

## Insight

Sharding **trades query flexibility for scale**. A single node lets you ask any question about any data; a sharded system makes the *shard key* the privileged access path, and everything else becomes expensive. You are designing around the queries you will run, so choose the key by the access pattern, not the data's shape.

## Quiz

1. What is the difference between partitioning and sharding?
2. How does sharding differ from replication in what problem it solves?
3. Compare range and hash partitioning. When would you pick each?
4. Why is `hash mod N` a poor choice when nodes are added? How does consistent hashing help?
5. What makes a good shard key? Give two properties.
6. What is a hotspot and what commonly causes one?
7. Why are cross-shard joins and transactions problematic?
8. A query doesn't include the shard key. What happens, and why is it costly?
9. Name three things you should try before sharding.
10. Why do sharded systems usually also use replication?