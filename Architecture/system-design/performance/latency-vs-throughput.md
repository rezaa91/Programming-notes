# Latency vs Throughput

## Definitions

- **Latency**: time for *one* request to complete (ms). Think "how long does one item take?"
- **Throughput**: work completed per unit time (req/s). Think "how many items per second?"
- Pipe analogy: latency is the time a drop takes to traverse the pipe; throughput is the pipe's width × flow rate.

## Relationship

- Not inverse by nature, but they **trade off** under constrained resources.
- Little's Law: `concurrency = throughput × latency`. For a fixed concurrency, lowering latency raises throughput.
- Adding parallelism raises throughput without changing the latency of any single request.
- Past saturation, queues form: throughput plateaus while latency explodes (the "knee" of the curve).

## Latency measurement

- Use **percentiles** (p50/p95/p99), not averages. Averages hide tail behaviour.
- **Tail latency amplification**: if a request fans out to N services, the chance of hitting at least one slow one grows with N. p99 of components becomes the *typical* experience of the whole.
- Latency = service time + **queueing time**. Under load, queueing dominates.

## Levers

| Goal | Techniques | Cost |
| --- | --- | --- |
| Lower latency | Caching, locality (CDN, co-location), fewer hops, async off the critical path, precomputation, faster algorithms | Staleness, complexity, cost |
| Higher throughput | Horizontal scaling, batching, pipelining, parallelism, async/queues, compression | Higher per-item latency (batching), coordination overhead |

## Core trade-offs

- **Batching**: amortises fixed costs (network round-trips, disk syncs) → throughput ↑, but items wait for the batch to fill → latency ↑.
- **Queues/buffering**: smooth bursts, protect throughput, but add waiting time.
- **Parallelism**: throughput ↑, but contention (locks, shared resources) can hurt latency and cap scaling (Amdahl's Law).
- **Replication/consistency**: waiting for more replicas to acknowledge → latency ↑, durability ↑.
- **Utilisation**: running hot maximises throughput per machine, but latency degrades sharply above ~70–80% utilisation. Headroom buys latency.

## Pros/cons of prioritising each

- **Latency-first** (interactive, trading, gaming): snappy UX; but expensive, needs headroom, limited batching.
- **Throughput-first** (batch, ETL, analytics, log pipelines): efficient hardware use, cheaper per item; but individual items are slow.

## Design considerations

- Identify which the user actually *feels* (interactive path = latency; background = throughput).
- Keep the **critical path** short; push the rest async.
- Set SLOs on percentiles, and test under load, not idle.
- Apply backpressure/load shedding so overload degrades gracefully instead of collapsing latency.
- Bottleneck analysis: improving a non-bottleneck changes nothing.

**Insight:** Most "performance" tricks move cost between the two axes. Batching and queues buy throughput with latency; caching and locality buy latency with staleness. Choose by who is waiting: a human (latency) or a pipeline (throughput).

## Quiz

1. Define latency and throughput in one line each.
2. Why do averages mislead for latency? What do you use instead?
3. Why does batching improve throughput but hurt latency?
4. What happens to latency and throughput as a system approaches saturation?
5. Explain tail latency amplification in a service that fans out to 20 backends.
6. Can you raise throughput without improving latency? Give a way.
7. Why does running at ~95% utilisation usually hurt?
8. For a nightly report job vs a checkout button, which metric do you optimise and why?
9. What is backpressure/load shedding, and how does it protect latency?