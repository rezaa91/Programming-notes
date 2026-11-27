# Rate Limiting

## The problem

Without limits, one client (buggy, malicious or just popular) can consume shared capacity and degrade service for everyone. Rate limiting caps how much work a client may request in a given period, **protecting the server and keeping usage fair**.

## Why do it

- **Protect capacity**: stops overload and cascading failure.
- **Fairness**: one noisy tenant can't starve others.
- **Abuse prevention**: brute-force logins, scraping, DoS.
- **Cost control**: caps paid downstream calls.
- **Monetisation**: tiered plans (free vs paid quotas).


## What you limit by (the key)

| Key | Notes |
| --- | --- |
| IP address | Easy, but NAT and shared IPs punish innocents; attackers rotate IPs |
| User / API key | Accurate and fair; requires authentication first |
| Tenant/org | Fairness between customers |
| Endpoint | Expensive routes get tighter limits |
| Global | Protects the whole system regardless of who |

Often layered: per-user limit and a global limit.

## Algorithms

| Algorithm | How it works | Pros | Cons |
| --- | --- | --- | --- |
| **Fixed window** | Count requests per time bucket (e.g. 100/min), reset at the boundary | Simple, cheap | **Boundary burst**: 100 at 0:59 and 100 at 1:00 is 200 in 2s |
| **Sliding window log** | Store each request timestamp, count those in the last N seconds | Exact | Memory heavy |
| **Sliding window counter** | Weighted blend of current and previous window counts | Cheap, smooth approximation | Approximate |
| **Token bucket** | Bucket refills at a steady rate up to a capacity; each request takes a token | Allows **bursts** up to capacity, simple, common | Two parameters to tune |
| **Leaky bucket** | Requests enter a queue drained at a constant rate | **Smooth output rate**, shapes traffic | Bursts queue (latency) or get dropped |

Token bucket vs leaky bucket: token bucket permits bursts and then limits the average rate. Leaky bucket enforces a steady outflow.

## Where to enforce

- **Edge/gateway/proxy**: central, protects everything behind it, no code in each service.
- **In the service**: has business context (per-plan, per-operation cost).
- **Client side**: polite self-throttling to avoid being limited.
- Layering both is common: coarse at the edge, fine-grained in the service.

## Distributed rate limiting

With many instances, local counters are wrong (each allows the full limit).

- **Central store** (shared fast store with atomic increment): accurate, but an extra hop, and the store is a dependency and hot spot.
- **Local limits with a share of the total** (limit ÷ instances): no hop, but uneven traffic leaves some capacity unused.
- **Sync periodically / approximate**: cheap, slightly over or under the limit.
- Decide **fail open vs fail closed** if the limiter's store is down. Open keeps availability; closed keeps protection.

## What happens when limited

- Reject quickly with **429 Too Many Requests** plus `Retry-After` and limit headers (remaining, reset time), so clients can back off properly (ties to retry and backoff).
- **Queue/delay** (throttling): smooths bursts but adds latency.
- **Shed low-priority work first.**

## Rate limiting vs related ideas

|  | Purpose |
| --- | --- |
| Rate limiting | Cap per-client request rate (policy, fairness) |
| Load shedding | Drop work when the *system* is overloaded, whoever sent it |
| Backpressure | Tell upstream to slow down |
| Circuit breaker | Caller stops calling an unhealthy dependency |
| Quota | Longer-term allowance (per day/month) |

## Pros/cons

- ✅ Protects stability, fair, cheap to reject early, predictable cost.
- ❌ Legitimate bursts get blocked, so limits need tuning.
- ❌ Distributed accuracy costs latency or complexity.
- ❌ IP-based limits misfire; attackers distribute across many keys.
- ❌ Clients that retry aggressively on 429 make things worse, so they must back off.

## Design considerations

- Pick limits from measured capacity and real usage, not guesses.
- Limit expensive operations by **cost** (weighted), not just count.
- Return clear headers so clients self-regulate.
- Reject as early as possible, before expensive work (auth, DB).
- Log and monitor limit hits; they reveal abusers and under-sized limits.
- Allow burst headroom for legitimate spikes.

**Insight:** A rate limiter is a **policy about fairness at the edge**, while breakers and load shedding are **self-protection** based on health. The limiter decides who may use capacity; the others react to whether capacity is actually left.

## Quiz

1. Why rate limit, and what can go wrong without it?
2. Compare fixed window and sliding window. What is the boundary burst?
3. Token bucket vs leaky bucket: behaviour difference?
4. Why is IP a weak limiting key?
5. Why do local per-instance counters break in a multi-instance deployment? Name two fixes.
6. Fail open vs fail closed when the limiter's store is down: trade-offs?
7. What should a 429 response include, and why?
8. Rate limiting vs load shedding: difference?
9. Why limit by cost rather than request count for some endpoints?
10. How should a client behave on receiving a 429?