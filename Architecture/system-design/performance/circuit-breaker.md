## The problem

When a dependency is slow or down, callers keep sending requests anyway. Each one waits for a timeout, holding threads, connections and memory. The caller exhausts its own resources, and the failure **cascades** upstream. Retries make it worse by multiplying load on an already struggling service.

## The idea

Wrap calls to a dependency in a component that tracks recent failures. If the failure rate is too high, **stop calling** and fail immediately ("fail fast"). It's named after an electrical breaker: it trips to prevent damage.

- Protects the **caller** (frees resources) and the **dependency** (gives it room to recover).
- Turns slow failures (timeouts) into fast ones.

## States

| State | Behaviour |
| --- | --- |
| **Closed** | Normal. Calls pass through; failures are counted. |
| **Open** | Tripped. Calls fail instantly without touching the dependency, for a cool-down period. |
| **Half-open** | After the cool-down, allow a few **probe** calls. Success → closed. Failure → open again. |

## Trip conditions

- Failure **rate** over a sliding window (count-based or time-based), usually with a **minimum call volume** so 1 failure out of 2 calls doesn't trip it.
- **Slow-call rate**: slow responses count as failures, which matters because slowness is the usual killer.
- Which errors count: timeouts, 5xx and connection errors, **not** client errors (4xx, validation).

## What to do when open (fallbacks)

- Return a cached or stale value.
- Return a default or degraded response (e.g. omit recommendations).
- Queue the work for later (async).
- Fail with a clear error.

Choose by business tolerance. Some operations (payments) have no safe fallback.

## Related resilience patterns

| Pattern | Role |
| --- | --- |
| **Timeout** | Bounds how long one call can take. The breaker's prerequisite. |
| **Retry + backoff + jitter** | Handles transient faults; must sit *inside* or be aware of the breaker. |
| **Bulkhead** | Isolates resources per dependency so one can't starve the rest. |
| **Rate limiter** | Caps inbound or outbound load. |
| **Load shedding** | Drops excess work when overloaded. |

Breaker vs retry: retries assume the fault is transient, and breakers assume it may persist. Combined: retry a few times, and if failures continue, the breaker opens and retries stop.

## Pros/cons

- ✅ Prevents cascading failure, fast failure, automatic recovery, a natural point for fallbacks.
- ❌ Tuning is hard (thresholds, windows, cool-down). Too sensitive means flapping and false trips. Too lax means it trips too late.
- ❌ Can mask partial outages or reduce availability for healthy requests if misconfigured.
- ❌ Per-instance breakers each learn independently, so a shared view is possible but adds complexity.
- ❌ A degraded fallback path is rarely tested until it's needed.
- ❌ On recovery, probes plus returning traffic can re-overload the dependency. Ramp up gradually.

## Design considerations

- Use **one breaker per dependency (or per endpoint)**, not one global one, so one bad endpoint doesn't block healthy ones.
- Keep it **observable**: emit state changes as metrics and alerts. An open breaker is a signal.
- Set the timeout first, then the breaker. Without timeouts, calls never register as failures quickly.
- Make operations **idempotent** so retries and probes are safe.
- Test it with fault injection (chaos testing).
- A service mesh or gateway can apply this outside the code, giving consistency but less control over fallbacks.

**Insight:** A circuit breaker is **admission control based on observed health**. It accepts a small, immediate loss (rejecting requests) to prevent a large, slow one (total collapse). Without a meaningful fallback, it only makes failure faster.

```typescript
type State = "closed" | "open" | "half-open";

interface Options {
  failureThreshold: number; // consecutive failures before tripping
  cooldownMs: number;       // how long to stay open
}

export class CircuitBreaker {
  private state: State = "closed";
  private failures = 0;
  private openedAt = 0;

  constructor(private readonly options: Options) {}

  async call<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === "open") {
      if (Date.now() - this.openedAt < this.options.cooldownMs) {
        throw new Error("Circuit open: failing fast");
      }
      this.state = "half-open"; // cooldown over: let a probe through
    }

    try {
      const result = await operation();
      this.reset();
      return result;
    } catch (error) {
      this.recordFailure();
      throw error;
    }
  }

  private reset() {
    this.failures = 0;
    this.state = "closed";
  }

  private recordFailure() {
    this.failures++;
    if (this.state === "half-open" || this.failures >= this.options.failureThreshold) {
      this.state = "open";
      this.openedAt = Date.now();
    }
  }
}

// Usage
const breaker = new CircuitBreaker({ failureThreshold: 5, cooldownMs: 10_000 });

async function getRecommendations(userId: string) {
  try {
    return await breaker.call(() => fetchRecommendations(userId)); // has its own timeout
  } catch {
    return []; // degraded response
  }
}
```
## Quiz

1. What problem does a circuit breaker solve that a timeout alone doesn't?
2. Describe the three states and the transitions between them.
3. Why have a minimum call volume before tripping?
4. Why count slow calls as failures?
5. Which errors should not trip the breaker, and why?
6. Name three fallback strategies and when each is appropriate.
7. How do retries and circuit breakers interact badly or well?
8. Why one breaker per dependency rather than one global?
9. What risks arise when the breaker closes again after an outage?
10. How does a bulkhead differ from a circuit breaker?