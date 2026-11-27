# Stateless vs Stateful

The core question is **where state lives** between requests: in the component itself, or somewhere else.

## Stateless

Each request carries everything needed to handle it (or fetches it from an external store). The component remembers nothing between requests, so any instance can serve any request.

- **Pros:**
  - Trivial horizontal scaling: add or remove instances freely.
  - Easy failover, since a dead instance loses nothing.
  - Simple load balancing (no routing rules) and simpler deploys and rollbacks.
  - Easier to reason about and test, since behaviour depends only on inputs.
- **Cons:**
  - State doesn't vanish, it moves: to a database, cache, or the client. That adds a network hop per request and a dependency that must itself be scaled.
  - Requests may be larger if the client carries the state (e.g. tokens), and client-held state must be validated or signed because it can't be trusted.
  - The external store becomes the bottleneck and single point of failure.

## Stateful

The component holds state in memory or on local disk and later requests depend on it.

- **Pros:**
  - Fast: local access, no network round trip.
  - Natural fit for things that are inherently stateful (databases, long-lived connections, in-memory processing, sessions with low latency needs).
  - Fewer external dependencies.
- **Cons:**
  - Harder to scale: requests must reach the right instance (sticky routing or partitioning), and adding or removing nodes means moving state around.
  - Failure loses state unless you replicate or persist it, which brings consistency and recovery problems.
  - Deploys and restarts are riskier, and instances aren't interchangeable.

## Aside: sticky sessions

**Pros:**

- Cheap to adopt: no app changes, just a load balancer setting.
- Fast local state access, with no extra network hop.

**Cons:**

- **Uneven load:** busy users pin to one node, so some nodes run hot while others idle.
- **Fragile failover:** if the node dies, its sessions are lost and users get logged out or lose in-progress work.
- **Awkward scaling and deploys:** removing or draining a node strands its users, and new nodes get traffic slowly.
- **Quietly reintroduces state:** you lose the "any instance serves any request" property, which is the whole point of stateless.

**Usually better alternatives:**

- **Externalised session store** (shared cache or database): any instance can serve any request, and failover loses nothing. The cost is a network hop and one more component to scale.
- **Client-held signed or encrypted tokens:** no server-side session state at all. The cost is larger requests and harder revocation.

**When sticky is still fine:**

- Legacy apps you can't change.
- Inherently connection-bound things (e.g. long-lived connections), where affinity is the nature of the workload.
- Where losing a session is cheap.

**Rule of thumb:** treat stickiness as an optimisation (e.g. cache locality) you can lose without breaking correctness, not as something correctness depends on.

## Key tradeoffs

| Concern | Stateless | Stateful |
| --- | --- | --- |
| Scaling out | Easy | Hard |
| Failure recovery | Trivial | Needs replication or recovery |
| Latency | Extra hop for state | Local, fast |
| Load balancing | Any instance | Affinity or partition-aware |
| Instances interchangeable | Yes | No |

## Insight

Statelessness is a **way of pushing the hard problem somewhere else**, not removing it. You concentrate state into a few specialised components (data stores) that are built to handle it well, and keep everything else disposable. Good design minimises *where* state lives rather than eliminating it.

## Quiz

1. What does "stateless" mean for a component, precisely?
2. Why does statelessness make horizontal scaling and failover easier?
3. If a stateless service needs user session data, where can that data live, and what is the cost of each option?
4. Why is client-held state a security concern?
5. Give two reasons some components are inherently stateful.
6. What is sticky routing, and what problem does it create?
7. What happens to state when a stateful node fails, and how is that mitigated?
8. Why is "stateless" better described as moving state than removing it?
9. Why do sticky sessions undermine the benefits of stateless design, and what are two alternatives?