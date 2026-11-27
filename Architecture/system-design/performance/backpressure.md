# Backpressure

**Definition:** A mechanism by which a slow consumer signals upstream producers to slow down, so load is bounded instead of piling up in unbounded buffers. Without it, a fast producer plus a slow consumer means memory grows, latency climbs (queueing delay), and eventually something crashes.

Core idea: **every pipeline stage has finite capacity, so the pressure must propagate backwards to the source.**

## Mechanisms

| Mechanism | How it works | Notes |
| --- | --- | --- |
| **Blocking** | Producer blocks when the bounded buffer is full | Simple; ties up the producer's thread or connection |
| **Bounded queue + reject** | Full queue returns an error (e.g. 429/503) | Fail fast; caller decides what to do |
| **Pull-based (consumer-driven)** | Consumer requests N items when ready (reactive streams demand, polling a broker) | Natural backpressure; the consumer sets the pace |
| **Credit/window-based** | Receiver grants the sender credits or a window (TCP window, HTTP/2 flow control) | Pressure is propagated at the protocol level |
| **Dropping** | Discard newest or oldest items when full | Lossy; fine for telemetry or video |
| **Sampling/coalescing** | Keep only the latest value or aggregate | Good for state updates (UI, metrics) |
| **Rate adaptation** | Producer reads a lag or queue-depth signal and throttles | Common with brokers and autoscaling |

## Key tradeoffs

- **Block vs reject vs drop:** blocking preserves data but propagates latency and can deadlock. Rejecting pushes the decision to the caller. Dropping protects the system but loses data.
- **Buffer size:** small buffers give fast feedback and low latency but absorb fewer bursts. Large buffers hide the problem, add latency and risk out-of-memory failures. A buffer only smooths *bursts*, not *sustained* overload.
- **Propagation depth:** pressure must travel the whole chain to the real source. Stopping halfway just moves the pile-up.
- **Pull vs push:** pull is simpler to reason about. Push gives lower latency but needs explicit flow control.

## Pros / cons

**Pros:** bounded memory, predictable latency, graceful degradation, no cascading overload, and the system self-regulates.

**Cons:** added complexity, and producers may stall (a risk to availability or throughput). Blocking can cause deadlocks or head-of-line blocking, and dropping loses data. Not every source can be slowed (e.g. user traffic, sensors), so you need shedding there.

## Related concepts

| Concept | Difference |
| --- | --- |
| **Rate limiting** | Fixed policy on the producer side, regardless of consumer health |
| **Backpressure** | Dynamic, driven by the consumer's actual capacity |
| **Load shedding** | Drop excess work when you can't slow the source (the fallback when backpressure can't reach it) |
| **Circuit breaker** | Caller stops calling an unhealthy dependency; reactive, on the caller side |
| **Queues** | Decouple in time, but an *unbounded* queue is backpressure's absence |

## Design considerations

- **Bound everything:** queues, thread pools, connection pools and in-flight requests. Unbounded means a hidden failure.
- Choose behaviour per stage: block, reject, drop or degrade.
- Monitor **queue depth, consumer lag and age of the oldest message**, not just throughput.
- Align timeouts with the buffer: a queue that holds 60s of work behind a 5s timeout wastes effort on requests nobody is waiting for.
- Combine with autoscaling, but note that scaling is slow, so backpressure covers the gap.
- Ensure end-to-end propagation, including to clients (429 plus `Retry-After`, with clients that honour it).
- In streaming/brokers, consumer lag is the signal: scale consumers, pause producers, or accept delay.

**Insight:** An unbounded buffer isn't resilience, it's deferred failure. Backpressure turns "overload" from a crash into a negotiation.

## Quiz

1. What problem does backpressure solve, and what happens without it?
2. Name three ways a system can respond when a consumer is slower than a producer.
3. Why doesn't a larger buffer fix sustained overload?
4. How does backpressure differ from rate limiting?
5. How does pull-based consumption provide backpressure naturally?
6. What's the risk of blocking-based backpressure?
7. When is dropping data an acceptable response?
8. Why must backpressure propagate all the way to the source?
9. What signals would you monitor to detect a lack of backpressure in a queue-based system?
10. When can't you apply backpressure, and what's the fallback?