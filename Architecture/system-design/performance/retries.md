# Retries and Exponential Backoff

## The problem

Many failures are **transient**: a dropped packet, a brief leader election, a momentary overload. Retrying often succeeds, which raises availability cheaply. But naive retries can turn a small blip into an outage.

## Retry basics

- Re-issue a failed operation after a delay, up to a limit.
- Only worth it when the failure is plausibly temporary.

| Retry | Don't retry |
| --- | --- |
| Timeouts, connection resets, 503, 429 (after the server's wait hint) | 4xx validation or auth errors, 404, business rule rejections |
| Idempotent operations | Non-idempotent operations without an idempotency key |

## Backoff strategies

| Strategy | Delay pattern | Notes |
| --- | --- | --- |
| Immediate | 0, 0, 0 | Hammers a struggling service; rarely appropriate |
| Fixed | 1s, 1s, 1s | Simple, but clients stay synchronised |
| Linear | 1s, 2s, 3s | Gentler growth |
| **Exponential** | 1s, 2s, 4s, 8s... (`base × 2^attempt`) | Gives the dependency progressively more room to recover |
| Exponential + cap | Same, with a max (e.g. 30s) | Stops delays growing absurdly |

## Why jitter matters

Jitter is deliberate randomness added to a delay, so that many clients don't act at the same instant. Without jitter, all clients that failed together retry together, so you get **synchronised waves** (a thundering herd) that re-crush the recovering service.

Jitter randomises the delay:

- **Full jitter**: `delay = random(0, min(cap, base × 2^attempt))`. Spreads load the most; the usual recommendation.
- **Equal jitter**: half fixed, half random.
- **Decorrelated jitter**: next delay is random based on the previous one.

Backoff reduces *frequency*; jitter reduces *correlation*. You need both.

## Retry amplification

Layered retries multiply. If 3 layers each retry 3 times, one user request becomes 3³ = 27 calls to the bottom service, exactly when it is weakest.

Mitigations:

- **Retry at one layer only** (usually the closest to the failure, or the edge).
- **Retry budgets**: cap retries as a fraction of total traffic (e.g. 10%), so retries can't dominate load.
- Propagate **deadlines**, so deeper layers stop when the caller has already given up.

## Key requirements

- **Idempotency**: a timeout doesn't tell you whether the first attempt succeeded. A retry may duplicate the effect, so use idempotency keys or naturally idempotent operations.
- **Max attempts and total deadline**: bound both count and elapsed time.
- **Honour server hints** (`Retry-After`).
- **Distinguish error types**: classify retryable vs permanent.

## Trade-offs

- ✅ Masks transient faults, improves success rate, simple.
- ❌ Increases load during failure, adds latency (tail latency especially), can hide real problems, causes duplicates without idempotency.
- ❌ Retrying a persistent failure is wasted work. That's where the **circuit breaker** takes over.

## Async/messaging context

- Failed message processing is retried with delays (delay queues, retry topics), then moved to a DLQ after N attempts.
- Retry ordering can break ordered processing: one retrying message blocks (head-of-line) or gets reordered.

## Example

```ts
async function withRetry<T>(op: () => Promise<T>, { attempts = 4, baseMs = 100, capMs = 5000 } = {}) {
  for (let attempt = 0; ; attempt++) {
    try {
      return await op();
    } catch (error) {
      if (attempt + 1 >= attempts || !isRetryable(error)) throw error;
      const ceiling = Math.min(capMs, baseMs * 2 ** attempt);
      await sleep(Math.random() * ceiling); // full jitter
    }
  }
}
```

## Design considerations

- Compose: `retry( breaker( timeout( call ) ) )`, with "circuit open" treated as non-retryable.
- Make timeouts shorter than the overall deadline so retries fit in it.
- Monitor retry rate; a rising one is an early warning of a degrading dependency.

**Insight:** Retries trade extra load for higher success rate. They help only when failures are transient and independent, and they hurt when failures are caused by overload. Backoff, jitter and budgets exist to keep the cure from becoming the disease.

## Quiz

1. Which failures are worth retrying and which aren't?
2. Why is immediate retry dangerous?
3. What does exponential backoff do, and why cap it?
4. What problem does jitter solve that backoff alone doesn't?
5. Explain retry amplification across 3 layers with 3 retries each.
6. Why does a timeout make idempotency essential?
7. What is a retry budget?
8. How do retries and circuit breakers complement each other?
9. How should the retry delay relate to the overall request deadline?
10. What goes wrong with retries on an ordered message stream?