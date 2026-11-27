### API gateway

A reverse proxy specialised for API traffic. It's the single entry point to *many different services*, applying generic policy before forwarding. It's an L7 component, and usually a configured infrastructure product (self-hosted or managed) rather than code you write.

**Typical responsibilities**

- Authentication (who are you?)
- Per-client rate limiting and quotas
- Routing to the right service, plus versioning
- Request/response transformation and protocol translation
- Light aggregation of calls (limited)

**Where it sits among its neighbours**

- **Reverse proxy**: generic mediation (TLS, caching, routing). The gateway is a reverse proxy plus API management.
- **Load balancer**: spreads traffic across *copies of one service*. The gateway fronts *different services*. They stack: gateway → balancer per service.

**Pros**

- One place for cross-cutting concerns, so services stay simpler
- Stable public contract that hides internal service boundaries
- Fewer client round trips via aggregation

**Cons**

- Single point of failure and a potential bottleneck
- Extra latency on every call
- Risk of becoming a "smart pipe" that accumulates business logic, which couples teams and recreates a distributed monolith
- Central ownership can slow independent team releases

### Related patterns (often confused with a gateway)

**BFF (backend for frontend)**

- A *backend service you write*, one per client type (e.g. mobile, web). It calls several services and shapes the responses into exactly what its client needs.
- It's not a gateway. A gateway applies *policy* and has no knowledge of client needs. A BFF applies *client-specific logic*.
- **Trade-off**: a better client fit and independent evolution per client, but duplicated logic across BFFs and more services to run.
- **Typical placement**:
  ```
  client → API gateway (auth, limits, routing) → BFF (shape/aggregate) → services
  ```
  The gateway is shared by all clients, with one BFF per client type behind it. If there's no gateway, the BFF is the edge and carries the policy concerns itself.

**Service mesh**

- Infrastructure for *service-to-service* traffic, typically via a sidecar proxy beside each service. It handles mutual TLS, retries, timeouts, circuit breaking, traffic splitting and observability, without touching application code.
- **Trade-off**: consistent internal policy and visibility, but significant operational complexity and per-hop latency. Usually not worth it until you have many services.

**Traffic direction**

- **North-south**: external client → your system
- **East-west**: service → service inside your system

|  | API gateway | BFF | Service mesh |
| --- | --- | --- | --- |
| Nature | Configured infrastructure | Application you write | Infrastructure (sidecars) |
| Traffic | North-south | North-south | East-west |
| Scope | All clients | One client type | All internal calls |
| Purpose | Policy and routing | Client-specific shaping | Reliability, security and observability between services |

They're complementary, and a large system might use a gateway at the edge, BFFs behind it, and a mesh internally.

### Insight

Keep the gateway thin: cross-cutting policy only. Client-specific shaping belongs in a BFF, and domain logic belongs in services. Coarse authentication fits at the gateway, but fine-grained authorisation ("can you edit *this* record?") belongs in the service.

### Quiz

1. How does an API gateway differ from a load balancer?
2. Name three concerns a gateway centralises.
3. How can a gateway become a distributed-monolith risk?
4. What is the difference between north-south and east-west traffic, and which tool suits each?
5. What is a BFF, and why isn't it just a gateway?
6. Where does a BFF typically sit relative to a gateway?
7. What does a BFF trade away for a better client fit?
8. Why should authorisation decisions about specific records stay in services rather than the gateway?