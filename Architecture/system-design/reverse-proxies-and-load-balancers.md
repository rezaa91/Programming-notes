## Reverse proxies and load balancers

**Reverse proxy**: a server in front of your backends. Clients talk only to it, and it forwards requests on. Typical jobs: TLS termination, caching, compression, auth, rate limiting, routing by path or host, and hiding the topology.

**Load balancer**: distributes requests across multiple instances of the same service, for scale and availability. It health-checks nodes and removes dead ones.

They overlap, since a load balancer is a reverse proxy with a spreading job. The difference is intent: a proxy *mediates* traffic, a balancer *distributes* it. An API gateway is a reverse proxy that fronts many *different* services.

### Layers of operation

The "L" refers to OSI network layers.

- **L4 (transport)**: sees only IPs and ports (TCP/UDP). It picks a backend per *connection* and forwards packets without parsing content. It's fast and cheap but content-blind.
- **L7 (application)**: terminates the connection and reads the protocol (usually HTTP). It sees headers, paths and cookies, and routes per *request*. It can rewrite, authenticate, cache and retry, at the cost of more CPU and latency.

|  | L4 | L7 |
| --- | --- | --- |
| Sees | IPs, ports | Headers, paths, cookies |
| Cost | Cheap, very fast | More CPU, must parse |
| Routing | By connection | By content |
| Features | Few | Rewrites, auth, caching, retries |
| Fits | Raw throughput, non-HTTP | Content-aware routing |

They are often layered: L4 in front of a fleet of L7.

### Balancing algorithms

- **Round robin**: simple, ignores load differences.
- **Least connections**: adapts to slow requests; needs connection tracking.
- **Hashing**: gives affinity and cache locality, but is uneven under key skew and painful when nodes change (consistent hashing mitigates this).
- **Weighted**: handles heterogeneous nodes.

### Pros

- Horizontal scaling behind one stable address
- Failure hiding via health checks, and zero-downtime deploys
- Centralised cross-cutting concerns
- Private backends

### Cons

- Potential **single point of failure**, so it needs redundancy, which adds coordination
- Extra hop adds latency
- Another component to configure, scale and observe
- Central logic can become a bottleneck or accumulate business logic
- Shallow or over-aggressive health checks cause misrouting or flapping

### Insight

The balancer must itself scale, so you layer them: DNS or anycast → balancers → servers. Balancing only works freely when backends are interchangeable, which is why statelessness matters.

### Quiz

1. What is the conceptual difference between a reverse proxy and a load balancer?
2. What does an L4 balancer see versus an L7 balancer?
3. What can L7 do that L4 cannot, and what does it cost?
4. Why might you put L4 in front of L7?
5. Why is a load balancer a single point of failure, and how is that mitigated?
6. When does least-connections beat round robin?
7. Why does statelessness make balancing easier?
8. Name three concerns centralised at a reverse proxy and one risk of doing so.
