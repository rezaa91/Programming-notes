# Scaling

The core question is whether you make one machine **bigger** or add **more machines**.

## Vertical scaling (scale up)

Give a single node more CPU, memory, or disk.

- **Pros:**
  - No application changes, since it's still one node.
  - No distributed-systems problems: no network hops, and consistency and transactions stay simple.
  - Operationally simple.
- **Cons:**
  - Hard ceiling: hardware has limits.
  - Cost grows non-linearly at the high end.
  - Single point of failure.
  - Resizing often means downtime.
- **Fits:** Early stages, stateful components that are hard to distribute, and when simplicity matters more than headroom.

## Horizontal scaling (scale out)

Add more nodes and spread load across them, usually behind a load balancer.

- **Pros:**
  - Effectively no ceiling, and cost scales roughly linearly with commodity hardware.
  - Redundancy: losing one node doesn't take you down.
  - Can scale elastically up and down.
- **Cons:**
  - The application must tolerate it: **statelessness**, or externalised state such as shared sessions.
  - Data is the hard part. Splitting it (sharding) or copying it (replication) brings consistency, rebalancing, and cross-node query problems.
  - More moving parts: load balancing, service discovery, deployment coordination, and observability across nodes.
  - Network latency and partial failures.

## Key tradeoffs

| Concern | Vertical | Horizontal |
| --- | --- | --- |
| Complexity | Low | High |
| Upper limit | Hardware cap | Very high |
| Fault tolerance | Single point of failure | Redundant |
| App changes needed | None | Often significant |
| Data consistency | Easy | Harder |
| Cost curve | Steep at the top | Roughly linear |

## Insight

Stateless components (request handlers) scale horizontally almost for free. **State is what makes horizontal scaling hard**, so the real design work is deciding where state lives. In practice, most systems scale the stateless tier horizontally and scale the data tier vertically for as long as possible, before introducing replication and sharding.

## Quiz

1. What is the fundamental difference between scaling up and scaling out?
2. Why is statelessness important for horizontal scaling?
3. Name two reasons vertical scaling eventually stops working.
4. Why is the data tier usually harder to scale horizontally than the application tier?
5. How does horizontal scaling improve fault tolerance, and what new failure modes does it introduce?
6. Why might a team deliberately choose vertical scaling even when horizontal is possible?
7. What infrastructure does horizontal scaling typically require that vertical doesn't?
8. A system is slow because of one heavy single-threaded process. Which approach helps, and why might the other not?