# Caching (and Redis)

## Definition

A **cache** is a faster, smaller store holding copies of data that is expensive to fetch or compute. It trades **freshness and extra complexity** for **latency and reduced load** on the source of truth. It works because access is skewed: a small hot subset of data gets most of the reads (locality).

**Redis** is an in-memory data store commonly used as a cache. It's also a general-purpose store with data structures (strings, hashes, lists, sets, sorted sets), TTLs, optional persistence and pub/sub. Memory is orders of magnitude faster than disk or network round-trips to a database, which is where the speed comes from.

## Where caches live

| Layer | Closeness | Tradeoff |
| --- | --- | --- |
| Client/browser | Closest, zero network | Hard to invalidate; you don't control it |
| CDN/edge | Near the user | Best for static or public content; poor for personalised data |
| In-process (app memory) | No network hop | Duplicated per instance, so copies diverge; lost on restart |
| Distributed (Redis-style) | One network hop | Shared and consistent across instances; extra component to run |
| Database internal | Automatic | Little control |

## Read/write strategies

| Strategy | How it works | Pros | Cons |
| --- | --- | --- | --- |
| **Cache-aside (lazy)** | App checks cache; on a miss, reads the DB and populates the cache | Simple; only caches what's requested; cache failure isn't fatal | Miss is slow; stale data possible; app owns the logic |
| **Read-through** | Cache itself loads from the DB on a miss | Cleaner app code | Cache must know how to load |
| **Write-through** | Writes go to cache and DB synchronously | Cache is always fresh | Slower writes; caches data that may never be read |
| **Write-back (behind)** | Write to cache, flush to DB later | Fast writes, batching | Data loss risk if the cache dies before flush |

## Invalidation and eviction

- **Invalidation**: removing or updating entries when the source changes. Hard because the cache and the source are two copies with no automatic link.
  - **TTL (time-to-live)**: entries expire after a set time. Simple, bounded staleness.
  - **Explicit invalidation**: delete or update on write. Fresher, but you must find every affected key.
- **Eviction**: what to drop when memory is full. **LRU** (least recently used), **LFU** (least frequently used), or FIFO. LRU is the usual default.

## Failure modes

- **Cache stampede (thundering herd)**: a hot key expires and many requests hit the DB at once. Mitigate with request coalescing/locking, jittered TTLs, or refreshing before expiry.
- **Cache penetration**: requests for keys that never exist always miss and hit the DB. Mitigate by caching negative results or using a Bloom filter.
- **Cold start**: an empty cache means the DB takes full load. Mitigate by pre-warming.
- **Stale reads / inconsistency**: a race between DB write and cache update can leave old data cached.
- **Cache as a hard dependency**: if the system can't survive without the cache, it's no longer an optimisation but a single point of failure.

## Pros / cons

**Pros:** much lower latency, offloads the database, absorbs read spikes, cheap way to scale reads.

**Cons:** staleness, invalidation complexity, extra infrastructure, memory cost, and failure modes that appear only under load.

## When to cache (and not)

- Good: read-heavy, expensive to compute, tolerant of slight staleness, skewed access.
- Poor: write-heavy, data that must always be exact, low hit rate (uniform access), or data that's already cheap to fetch.

## Redis specifically

- **Single-threaded command execution**: simple and fast, with atomic operations without locking. Scale out by **sharding** (cluster) and **replication**.
- **Persistence is optional** (snapshots or an append log). Treat it as a cache unless you've deliberately configured durability.
- **Rich structures** let you do more than key-value caching: counters (rate limiting), sorted sets (leaderboards), pub/sub, locks, queues.
- **Tradeoff**: memory is expensive, and the dataset must fit in RAM (or be sharded).

**Insight:** caching is a **consistency tradeoff disguised as a performance fix**. Every cache is a second copy of the truth; the real design question is how stale you can tolerate and how you'll keep the copies in sync. Measure the hit rate first. A cache with a low hit rate only adds latency and complexity.

## Quiz

1. Why does caching work at all (what property of access patterns)?
2. Describe cache-aside. What happens on a miss?
3. Write-through vs write-back: what does each trade?
4. Why is invalidation considered hard?
5. TTL vs explicit invalidation: pros and cons of each.
6. What is a cache stampede and how do you mitigate it?
7. What is cache penetration and how do you mitigate it?
8. In-process cache vs distributed cache: when would you pick each?
9. Why can a cache become a single point of failure?
10. Give two uses of Redis beyond plain key-value caching, and name the tradeoff of keeping data in memory.