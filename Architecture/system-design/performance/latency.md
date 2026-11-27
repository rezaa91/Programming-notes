## Definitions

- **pN**: the latency value that N% of requests are at or below. Sort all request times; pick the value at that rank.
- **p95 = 300ms**: 95% of requests finished in ≤300ms; 5% were slower (1 in 20).
- **p99 = 1s**: 1% were slower than 1s (1 in 100).
- **p50 (median)**: the typical request. p99.9 means 1 in 1000.

## Why they matter

- Averages are dragged around by outliers and hide them. A mean of 100ms can coexist with 1% of users waiting 5s.
- Latency distributions are **long-tailed**, not bell-shaped, so the mean describes almost nobody.
- Tail users are often your **heaviest users**: they make more requests, so they are more likely to hit a slow one.

## Why the tail is slow

- Queueing behind other requests, GC pauses, cache misses, lock contention.
- Noisy neighbours, retries, cold starts, slow disk or network hops.
- Cold paths: rare inputs, big payloads.

## Tail amplification

- If a page makes N parallel calls and each has a 1% chance of being slow, P(at least one slow) = 1 − 0.99^N.
  - N=100 → ~63% of page loads hit a slow call.
- The component's p99 becomes the whole request's *typical* case. This is why fan-out systems target p99.9 on components.

## p95 vs p99: which to use?

|  | p95 | p99 / p99.9 |
| --- | --- | --- |
| Shows | Common bad-ish experience | Worst realistic experience |
| Stability | More stable, less noisy | Noisy, needs lots of samples |
| Cost to improve | Moderate | High (over-provisioning, hedging) |
| Use for | General SLOs | Fan-out, critical or high-value paths |

## Pitfalls

- **Never average percentiles** across hosts or time windows. Merge raw data or use histograms/sketches (HDR histogram, t-digest).
- **Low sample counts**: p99 of 50 requests is basically the max.
- **Coordinated omission**: load testers that wait for a slow response before sending the next request under-record the tail.
- **Window size**: short windows are noisy, long windows hide spikes.
- Bucketed histograms give approximate percentiles; bucket boundaries bound your accuracy.

## Taming the tail

- Hedged requests (send a second request after a delay, take the first reply).
- Timeouts plus bounded retries, load shedding, and headroom (lower utilisation).
- Isolate slow work (bulkheads), and cache or precompute.

## Design considerations

- Set SLOs as "p99 < X ms over 30 days" and pair them with an error budget.
- Pick the percentile by blast radius: user-facing fan-out gets p99+, internal batch gets p95 or less.
- Chasing p99.9 has diminishing returns. Stop when cost exceeds the user-visible benefit.

**Insight:** A percentile is a promise about a *fraction of users*. p99 asks "how bad is it for the unluckiest 1%?", and fan-out turns that 1% into most of your traffic.

## Quiz

1. What does "p95 = 300ms" mean precisely?
2. Why can a healthy-looking average hide a bad user experience?
3. Why are latency distributions long-tailed?
4. A page fans out to 50 calls, each with 1% slow probability. Roughly what fraction of page loads see a slow call?
5. Why can't you average p99s from multiple servers? What do you do instead?
6. Why is p99 from 40 samples unreliable?
7. What is coordinated omission?
8. Name two techniques for reducing tail latency.
9. When would you set an SLO on p99 rather than p95?
10. Why are tail users often your most valuable or heaviest users?