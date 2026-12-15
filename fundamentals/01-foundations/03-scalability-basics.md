# Scalability Basics

**Scalability** is a system's ability to handle more load (users, requests, data) by adding resources, without a redesign and without performance falling apart.

Scalability is not the same as performance:
- A **performance** problem means the system is slow for a single user.
- A **scalability** problem means the system is fast for one user but slow, or broken, under heavy load.

## Describing load

Before scaling anything, you need to know what "load" means for this system. Typical load parameters:
- Requests per second
- Ratio of reads to writes
- Number of concurrent users or connections
- Amount of data stored
- Size of the working set (the data accessed frequently)
- Fan-out: how much work one request triggers (for example, one post delivered to 1 million followers)

Different systems hit different limits. A chat system is limited by concurrent connections; an analytics system by data volume; a social feed by fan-out.

## Measuring performance under load

- **Throughput:** work completed per unit of time (requests/s, MB/s).
- **Latency:** time to complete one request.

Average latency hides problems, so latency is described with **percentiles**:

| Percentile | Meaning |
|---|---|
| p50 (median) | Half of requests are faster than this. |
| p95 | 95% of requests are faster; 1 in 20 is slower. |
| p99 | 1 in 100 requests is slower. |
| p99.9 | 1 in 1,000 requests is slower. |

**Tail latency** (p99 and above) matters more than it looks. If a page load fans out to 100 backend calls, the chance that at least one hits the p99 is 1 − 0.99¹⁰⁰ ≈ 63%. At scale, the tail becomes the typical experience.

## Vertical vs horizontal scaling

```mermaid
flowchart LR
    subgraph Vertical["Vertical scaling (scale up)"]
        direction TB
        V1["Server<br/>4 CPU, 16 GB"] --> V2["Bigger server<br/>64 CPU, 512 GB"]
    end
    subgraph Horizontal["Horizontal scaling (scale out)"]
        direction TB
        H0[Load balancer] --> H1[Server]
        H0 --> H2[Server]
        H0 --> H3[Server]
        H0 --> H4[Server]
    end
```

### Vertical scaling (scale up)

Add more power to one machine: more CPU, RAM, faster disks.

| Pros | Cons |
|---|---|
| No code changes | Hard ceiling: the largest machine available |
| No distributed-systems complexity | Cost grows faster than capacity at the high end |
| Strong consistency is easy (one machine) | Still a single point of failure |
| Low latency (no network hops) | Upgrades often require downtime |

### Horizontal scaling (scale out)

Add more machines and spread the load across them.

| Pros | Cons |
|---|---|
| Practically no ceiling | Requires load balancing and coordination |
| Commodity hardware is cheap | Data must be partitioned or replicated |
| Redundancy: one machine failing isn't fatal | Network calls add latency and new failure modes |
| Capacity can be added or removed on demand | Consistency becomes hard |

### In practice

Most systems use both. Scaling up is the right first move because it's simple, and modern machines are very large. Scaling out becomes necessary when a single machine can't handle the load, or when availability requires redundancy. Stateless tiers (web and app servers) scale out easily. Stateful tiers (databases) are usually scaled up for as long as possible, then scaled out with replication and sharding.

## Stateless vs stateful services

The key to horizontal scaling is **statelessness**.

- A **stateful** server keeps client-specific data, such as a login session, in its own memory or disk. Requests from that client must keep going to that server.
- A **stateless** server keeps nothing between requests. Any server can handle any request, because all shared state lives elsewhere (a database, a cache, or the request itself).

```mermaid
flowchart TB
    subgraph Stateful
        direction LR
        U1[User A] --> SA[Server 1<br/>holds A's session]
        U2[User B] --> SB[Server 2<br/>holds B's session]
    end
    subgraph Stateless
        direction LR
        U3[User A] --> LB[Load balancer]
        U4[User B] --> LB
        LB --> S1[Server 1]
        LB --> S2[Server 2]
        S1 --> R[(Shared session store)]
        S2 --> R
    end
```

Stateless servers can be added, removed, or replaced at any time, and the load balancer can send each request anywhere.

### Where session state goes

| Approach | How it works | Trade-offs |
|---|---|---|
| **Sticky sessions** | The load balancer routes a user to the same server every time. | Simple, but uneven load, and sessions are lost when that server dies. Keeps the server stateful. |
| **Shared session store** | Sessions live in Redis, Memcached, or a database. | Servers become stateless. Adds a network hop and a dependency that must itself be highly available. |
| **Client-side tokens** | Session data is signed and stored in the client, such as a JWT in a cookie. | No server storage, but tokens are hard to revoke before they expire, and they add size to every request. |

## How a system typically grows

Most systems evolve through similar stages. Each stage removes the bottleneck of the one before.

```mermaid
flowchart TB
    S1["1. Single server<br/>app + DB on one box"] --> S2["2. Separate database<br/>app and DB scale independently"]
    S2 --> S3["3. Load balancer + multiple app servers<br/>stateless app tier"]
    S3 --> S4["4. Cache + read replicas<br/>offload reads from the primary DB"]
    S4 --> S5["5. CDN<br/>static content served near users"]
    S5 --> S6["6. Message queues + workers<br/>slow work done asynchronously"]
    S6 --> S7["7. Database sharding<br/>writes spread across many DBs"]
    S7 --> S8["8. Split into services, multiple regions<br/>independent scaling and fault isolation"]
```

1. **Single server.** Web app and database on one machine. Fine for early stages.
2. **Separate database.** The database moves to its own machine so each tier can be sized independently.
3. **Load balancer and multiple app servers.** App servers are made stateless and replicated behind a [load balancer](../02-networking-and-communication/04-load-balancing.md). This also removes the app tier as a single point of failure.
4. **Cache and read replicas.** Most traffic is reads. A cache serves hot data from memory, and read replicas copy the primary database to spread read queries. Writes still go to one primary.
5. **CDN.** Images, scripts, video, and other static assets are served from edge locations near users. See [CDNs](../02-networking-and-communication/06-cdns.md).
6. **Queues and workers.** Slow tasks (sending email, processing video, generating reports) move off the request path into background workers fed by a message queue.
7. **Sharding.** When write volume or data size outgrows one primary database, data is partitioned across several databases by some key.
8. **Services and multiple regions.** The application is split into independently deployed services, and the system runs in several regions for latency and disaster tolerance.

Not every system needs every stage. Each one adds operational complexity, so a stage should be added when the bottleneck it solves actually appears.

## The scale cube

The scale cube (from *The Art of Scalability*) names three independent ways to scale out:

| Axis | Technique | Example |
|---|---|---|
| **X-axis: clone** | Run identical copies behind a load balancer. | 20 identical app servers. |
| **Y-axis: split by function** | Break the system into services by responsibility. | Separate user, payment, and search services. |
| **Z-axis: split by data** | Each copy handles a subset of the data. | Users A–M on shard 1, N–Z on shard 2. |

Large systems usually combine all three: functional services (Y), each cloned (X), each with partitioned data (Z).

## Scaling the data tier

App servers are easy to scale; data is hard, because it has state and must stay correct. The main techniques, each covered in detail later:

| Technique | Helps with | Covered in |
|---|---|---|
| Indexing and query optimization | Slow queries | Section 3 |
| Caching | Read load and latency | Section 4 |
| Read replicas | Read load | Section 3 |
| Sharding / partitioning | Write load and data size | Section 3 |
| Denormalization | Expensive joins on read | Section 3 |
| Choosing a different storage model | Access patterns a relational database handles poorly | Section 3 |

## Limits to scaling out

Adding machines doesn't scale perfectly:

- **Amdahl's law.** If part of the work is serial, that part caps the speedup. If 5% of the work can't be parallelized, the maximum speedup is 20× no matter how many machines you add.
- **Coordination overhead.** Machines must talk to each other: locks, consensus, replication. Past a point, adding nodes can make things slower (the Universal Scalability Law models this).
- **Hot spots.** If one key (a celebrity account, a viral post) gets a large share of traffic, the machine that owns it saturates however many machines exist.
- **Shared dependencies.** A horizontally scaled tier still hits the limits of whatever it depends on, such as a single database primary.

## Elasticity

**Elasticity** is scaling automatically with demand: adding capacity when load rises and removing it when load falls. Cloud autoscaling groups and container orchestrators do this based on metrics such as CPU use or request rate. It requires stateless services, fast startup, and a way to drain in-flight requests before shutting a machine down.
