# Database query optimisation / performance tuning

## Definition

Making queries do less work (I/O, CPU, network) for the same result. The core loop is **measure → diagnose → change one thing → re-measure**. Optimising from intuition usually targets the wrong thing.

## Where time goes

- **Rows read**: scanning more than needed (missing or unusable index).
- **Data transferred**: unneeded columns or rows.
- **Round trips**: many small queries instead of one.
- **Sorting and joining**: large intermediate results held in memory or spilled to disk.
- **Waiting**: disk I/O, locks, connection exhaustion. Time can be high while CPU is low.

## The diagnostic loop

**1. Find the costly queries.** Use the database's workload statistics (cumulative cache of statements, or periodic historical snapshots). Rank by **total time = per-run cost × frequency**, not the slowest single run.

- *Historical snapshots* let you look at a time window and spot regressions. They need privileged access, may need a licence, and take time to accumulate.
- *Cumulative statement stats* are always available but have no history and are lost on restart or eviction.

**2. Read the execution plan.** The plan is the optimiser's chosen strategy (scans, index use, join method, sorts). Prefer the plan that **actually ran** over an estimate, and compare **estimated vs actual row counts**.

**3. Diagnose by symptom.**

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Full scan on a large table, small fraction wanted | No usable index | Add or fix an index |
| Estimated rows far from actual rows | Stale statistics | Regather statistics |
| Index exists but unused | Function on column, leading wildcard, type mismatch, low selectivity | Rewrite predicate or use a function-based index |
| Costly sort | No index matching the ordering | Index in sort order |
| Many row lookups after index scan | Index isn't covering | Covering index |
| Bad join method or order | Bad estimates | Fix statistics; hints as last resort |
| High time but low CPU and low logical reads | Waiting (I/O, locks, client) | Break time down by wait type |

**4. Change one thing**, re-run, and confirm both the plan *and* the time improved.

## Breaking down time

When elapsed time is high, split it into components before touching the query:

- **CPU high**: computation, expensive functions, sorting or hashing.
- **I/O wait high**: physical reads. Missing index, scattered random reads, cold cache or slow storage.
- **Lock wait high**: concurrency contention, not a plan problem.
- **Everything low**: time is outside the database (network, slow client fetching).

**Consistency check:** a CPU-bound query's time should track its logical reads. If time is high but reads are low, look at waits, not the plan.

## Cost × frequency

Two goals need different targets:

- **Capacity / load**: rank by total time. A cheap statement run millions of times can dominate.
- **Latency**: rank by per-run time on user-facing paths. A rarely run slow query may matter more to users.

A high-frequency, low-cost statement usually signals an **N+1 pattern** or missing cache. The fix is **fewer calls**, not a better plan. Check the plan first (cheap), then reduce calls (batch, join), then cache.

## Common anti-patterns

- **N+1 queries**: one query for a list, then one per item. Use a join or batched lookup.
- **Fetching everything**: unneeded columns block covering indexes and waste transfer.
- **Offset pagination**: deep offsets read and discard all skipped rows. Use **keyset pagination** (filter by last seen key).
- **Functions on indexed columns**: the index can't be used. Rewrite as a range.
- **Implicit type conversion**: mismatched types disable the index.
- **Row-by-row processing**: batch inserts and updates.
- **Filtering in application code**: push filtering into the database.
- **Literal values instead of bind parameters**: forces repeated parsing and floods the plan cache.

## Rules of thumb (starting points, not standards)

**Per-execution time (transactional queries)**

| Range | Verdict |
| --- | --- |
| < 5 ms | Healthy |
| 5-50 ms | Fine; check frequency |
| 50-200 ms | Investigate if user-facing or frequent |
| 200 ms-1 s | Slow; usually missing index, bad plan or too much data |
| > 1 s | Almost always a problem on an interactive path |

## Tradeoffs

- Every optimisation trades something: indexes cost write speed, caching costs freshness, denormalisation costs consistency, replicas cost lag.
- **Optimise the bottleneck only.** A 10x gain on 1% of load is worthless.
- Tune on **realistic data volumes and hardware**. A plan that suits 1,000 rows can fail at 100 million, and test environments can misrepresent production.
- Diagnostic tooling needs **privileged access** and sometimes licences. Plan for who can run it.
- Statistics, data growth and upgrades change plans, so a tuned query can regress later.

**Insight:** tuning is mostly **reducing the data touched**: fewer rows read, fewer columns moved, fewer round trips. Try cheap local fixes (statistics, indexes, rewrites) before architectural ones (caching, replicas, denormalisation). Thresholds mean something only relative to a latency budget and total load.

## Quiz

1. What's the optimisation loop, and why measure before changing?
2. Why rank queries by total time rather than single-run duration?
3. Historical snapshots vs cumulative statement stats: what does each give and lack?
4. What does an execution plan show, and why prefer the plan that actually ran?
5. What does a gap between estimated and actual rows indicate, and how do you fix it?
6. Name two reasons an existing index isn't used.
7. A query has high elapsed time but low CPU and low logical reads. Where do you look?
8. What's the signature of an N+1 problem in workload statistics, and what are the fixes in order?
9. Capacity vs latency: how does each change which query you tune first?
10. Why does offset pagination degrade, and why doesn't keyset?
11. Order by how early you'd try them: caching, adding an index, denormalising, read replicas. Justify.
12. Why can a tuned query become slow again later?
13. Why might tuning results in a test environment mislead you?