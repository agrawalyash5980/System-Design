# What Is System Design

System design is the process of deciding a system's components, how they connect, how data moves between them, and how the whole thing behaves under load and under failure, so that it meets a set of requirements.

It operates at a level above code. The questions are less "how do I write this function" and more:

- Where does the data live, and how is it split up?
- What happens when traffic grows 100×?
- What happens when a machine, a data center, or a network link dies?
- Which parts must be fast, and which can be slow?
- Which parts must always be correct, and which can be briefly out of date?

## Requirements

Every design starts from requirements. They come in two kinds.

### Functional requirements

What the system **does**: the features and behaviors a user or client can observe.

For a URL shortener:
- Given a long URL, return a short URL.
- Given a short URL, redirect to the original.
- Optionally: custom aliases, expiration, click analytics.

### Non-functional requirements

How well the system does it: the qualities it must have. These drive most architectural decisions.

| Quality | Question it answers | Covered in |
|---|---|---|
| **Scalability** | Can it handle more users, data, or traffic by adding resources? | [Scalability basics](03-scalability-basics.md) |
| **Availability** | What fraction of the time does it work? | [Availability and reliability](04-availability-and-reliability.md) |
| **Reliability** | Does it keep working correctly when things fail? | [Availability and reliability](04-availability-and-reliability.md) |
| **Latency** | How long does one request take, especially at the tail (p99)? | [Back-of-envelope estimation](02-back-of-envelope-estimation.md) |
| **Throughput** | How many requests or bytes per second can it handle? | [Back-of-envelope estimation](02-back-of-envelope-estimation.md) |
| **Consistency** | Do all readers see the same, latest data? | Section 5 |
| **Durability** | Once data is accepted, is it guaranteed not to be lost? | Section 3 |
| **Security** | Is data protected, and are actions authorized? | Section 8 |
| **Maintainability** | Can engineers understand, change, and operate it? | Section 7 |
| **Cost** | What does it cost to build and run? | Throughout |

Non-functional requirements should be **quantified** wherever possible. "Fast" isn't a requirement; "p99 read latency under 100 ms" is. "Highly available" isn't a requirement; "99.95% monthly availability" is.

## Trade-offs

There's rarely a best design, only designs that fit a given set of requirements better or worse. Almost every decision trades one quality for another:

| Choosing more… | …usually costs |
|---|---|
| Consistency | Availability or latency (see CAP/PACELC in section 5) |
| Availability (more replicas, more regions) | Cost and consistency |
| Low latency (caching, denormalization) | Freshness, storage, and complexity |
| Durability (synchronous replication) | Write latency |
| Flexibility (microservices) | Operational complexity |
| Simplicity (monolith) | Independent scaling and deployment |

A good design states its trade-offs explicitly: what it optimizes for, and what it gives up.

## A repeatable design process

The same sequence of steps works for almost any system. Later case studies in this repo follow it.

```mermaid
flowchart LR
    A[1. Requirements] --> B[2. Estimates]
    B --> C[3. API]
    C --> D[4. Data model]
    D --> E[5. High-level design]
    E --> F[6. Deep dives]
    F --> G[7. Bottlenecks and trade-offs]
    G -.revisit.-> E
```

1. **Requirements.** List functional requirements, then non-functional ones with numbers. Decide what's out of scope.
2. **Estimates.** Size the problem: users, requests per second, read/write ratio, storage growth, bandwidth. This tells you whether one machine is enough or you need thousands. See [Back-of-envelope estimation](02-back-of-envelope-estimation.md).
3. **API.** Define the interface clients use: endpoints or RPCs, inputs, outputs, error cases. This pins down exactly what the system must do.
4. **Data model.** Decide the entities, their relationships, the access patterns, and which kind of storage fits them.
5. **High-level design.** Draw the main components (clients, load balancers, services, databases, caches, queues) and the path of each major request through them.
6. **Deep dives.** Take the hardest or most critical parts and design them in detail, such as sharding strategy, cache invalidation, or how feeds are generated.
7. **Bottlenecks and trade-offs.** Find single points of failure, hot spots, and limits. Explain how the design handles failures and growth, and what it gave up.

The process is iterative. A deep dive often exposes a problem that sends you back to change the high-level design.

## Common building blocks

Most large systems are assembled from a fairly small set of components. Each gets its own topic later in the roadmap.

```mermaid
flowchart LR
    U[Clients] --> DNS[DNS]
    U --> CDN[CDN]
    U --> LB[Load balancer]
    LB --> S1[App server]
    LB --> S2[App server]
    S1 --> C[(Cache)]
    S2 --> C
    S1 --> DB[(Database)]
    S2 --> DB
    S1 --> Q[[Message queue]]
    Q --> W[Workers]
    W --> OBJ[(Object storage)]
```

| Component | Role |
|---|---|
| [DNS](../02-networking-and-communication/01-how-the-web-works.md#dns) | Maps names to IP addresses; can also route users to the nearest region. |
| [CDN](../02-networking-and-communication/06-cdns.md) | Serves static and cacheable content from locations close to users. |
| [Load balancer](../02-networking-and-communication/04-load-balancing.md) | Spreads requests across servers and removes unhealthy ones. |
| Application servers | Run business logic; ideally stateless so they can be added or removed freely. |
| Cache | Keeps frequently read data in memory to cut latency and database load. |
| Database | Durable, queryable storage of record. |
| Message queue | Decouples producers from consumers and absorbs bursts of work. |
| Workers | Process background jobs taken from queues. |
| Object storage | Stores large binary files such as images, video, and backups. |
