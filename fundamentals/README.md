# Fundamentals

The sections are ordered so each one builds on the ones before it. Topics that don't link anywhere yet haven't been written.

## 1. [Foundations](01-foundations/README.md)
- [What is system design](01-foundations/01-what-is-system-design.md)
- [Back-of-envelope estimation](01-foundations/02-back-of-envelope-estimation.md)
- [Scalability basics](01-foundations/03-scalability-basics.md)
- [Availability and reliability](01-foundations/04-availability-and-reliability.md)

## 2. [Networking and communication](02-networking-and-communication/README.md)
- [How the web works](02-networking-and-communication/01-how-the-web-works.md): DNS, TCP/UDP, HTTP/1.1, HTTP/2, HTTP/3, TLS
- [API styles](02-networking-and-communication/02-api-styles.md): REST, gRPC, GraphQL
- [Real-time communication](02-networking-and-communication/03-real-time-communication.md): polling, long polling, WebSockets, Server-Sent Events
- [Load balancing](02-networking-and-communication/04-load-balancing.md)
- [Proxies and API gateways](02-networking-and-communication/05-proxies-and-api-gateways.md)
- [CDNs](02-networking-and-communication/06-cdns.md)

## 3. Data storage
- SQL vs NoSQL
- Indexing: B-trees, LSM trees, secondary indexes
- Replication
- Partitioning and sharding
- Consistent hashing
- Transactions: ACID, isolation levels, BASE
- Blob, object, block, and file storage

## 4. Caching
- Cache patterns
- Eviction policies
- Cache problems: stampede, penetration, avalanche, invalidation

## 5. Distributed systems theory
- CAP theorem and PACELC
- Consistency models
- Consensus and leader election
- Time and ordering: clocks, logical clocks, vector clocks
- Quorums

## 6. Asynchronous processing
- Message queues vs pub/sub
- Delivery guarantees and idempotency
- Event-driven architecture: event sourcing, CQRS
- Batch vs stream processing

## 7. Architecture patterns
- Monolith vs microservices
- Service discovery
- Resilience patterns: circuit breakers, retries, bulkheads, timeouts
- Distributed transactions: two-phase commit, sagas
- Rate limiting algorithms

## 8. Operations and cross-cutting concerns
- Observability: logs, metrics, traces
- Security basics
- Unique ID generation
- Bloom filters and other probabilistic data structures
