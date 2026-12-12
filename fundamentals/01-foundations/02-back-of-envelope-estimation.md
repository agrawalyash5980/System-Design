# Back-of-Envelope Estimation

Back-of-envelope estimation means using rough arithmetic to size a system before designing it: how many requests per second, how much storage, how much bandwidth, how many machines. The goal is the right **order of magnitude**, not a precise number. Being off by 2× rarely changes a design; being off by 100× changes everything.

Estimates answer questions like:
- Does this fit on one machine, or does it need to be distributed?
- Is the workload read-heavy or write-heavy?
- Will the data fit in memory, on one disk, or only across a cluster?
- Is the bottleneck CPU, memory, disk, or network?

## Powers of two

Data sizes are measured in powers of two, but powers of ten are close enough for estimates.

| Power | Exact value | Approximate | Name |
|---|---|---|---|
| 2¹⁰ | 1,024 | 1 thousand | 1 KB (kilobyte) |
| 2²⁰ | 1,048,576 | 1 million | 1 MB (megabyte) |
| 2³⁰ | 1,073,741,824 | 1 billion | 1 GB (gigabyte) |
| 2⁴⁰ | ~1.1 × 10¹² | 1 trillion | 1 TB (terabyte) |
| 2⁵⁰ | ~1.1 × 10¹⁵ | 1 quadrillion | 1 PB (petabyte) |

Useful consequences:
- 1 million users × 1 KB each = 1 GB
- 1 billion users × 1 KB each = 1 TB
- 1 billion items × 1 MB each = 1 PB

### Common data sizes

| Item | Rough size |
|---|---|
| ASCII character | 1 byte |
| Integer (int32) / long (int64) | 4 / 8 bytes |
| UUID | 16 bytes (binary), 36 bytes (string) |
| Timestamp | 8 bytes |
| Short text record (a tweet with metadata) | ~0.5–1 KB |
| Web page HTML | ~50–100 KB |
| Compressed photo | ~200 KB – 2 MB |
| 1 minute of compressed HD video | ~50–100 MB |

## Latency numbers

These figures are approximate, and actual values depend on hardware. What matters is the **ratios** between them.

| Operation | Approximate time |
|---|---|
| L1 cache reference | 1 ns |
| L2 cache reference | 4 ns |
| Mutex lock/unlock (uncontended) | 20 ns |
| Main memory reference | 100 ns |
| Compress 1 KB (fast codec such as Snappy or LZ4) | 2 µs |
| Read 1 MB sequentially from memory | 5–10 µs |
| Read 4 KB randomly from SSD | 20–100 µs |
| Round trip within the same data center | 500 µs |
| Read 1 MB sequentially from SSD | 0.2–1 ms |
| Spinning disk seek | 5–10 ms |
| Read 1 MB sequentially from spinning disk | 5–20 ms |
| Round trip between continents (e.g. US ↔ Europe) | 70–150 ms |

Takeaways:
- **Memory is fast, disk is slow, and the network sits in between.** Main memory is roughly 100–1,000× faster than SSD for random access.
- **Sequential beats random**, especially on spinning disks. Many storage engines (log-structured stores, Kafka) are designed around sequential writes.
- **A data-center round trip costs ~0.5 ms.** A request that makes 20 sequential calls to other services spends ~10 ms just on network hops, which is why fan-out is parallelized and chatty APIs are avoided.
- **Crossing continents costs ~100 ms**, which can't be engineered away because of the speed of light. Serving users from a nearby region (CDNs, multi-region deployments) is the only fix.
- **Compress before sending** over the network when the payload is large: compression is cheap compared with network transfer.

## Time conversions

| Period | Seconds | Rounded for estimates |
|---|---|---|
| 1 minute | 60 | |
| 1 hour | 3,600 | |
| 1 day | 86,400 | ~10⁵ |
| 1 month | ~2.6 million | ~2.5 × 10⁶ |
| 1 year | ~31.5 million | ~3 × 10⁷ |

Shortcuts that follow from 1 day ≈ 10⁵ seconds:

| Per day | Per second (average) |
|---|---|
| 1 million | ~12 |
| 10 million | ~120 |
| 100 million | ~1,200 |
| 1 billion | ~12,000 |

## Throughput rules of thumb

Rough per-machine capacities for planning. Real numbers depend heavily on the workload.

| Component | Rough capacity |
|---|---|
| Web/app server (simple requests) | 1,000–10,000 requests/s |
| Relational database (single node, indexed queries) | 1,000–10,000 queries/s; much lower for complex queries |
| In-memory cache (Redis or Memcached node) | 100,000+ operations/s |
| Message broker partition (Kafka) | tens of MB/s |
| Network interface | 1–25 Gbps (roughly 125 MB/s – 3 GB/s) |

## The estimation method

1. **Start from users.** Monthly active users (MAU) → daily active users (DAU).
2. **Turn activity into requests.** Actions per user per day × DAU → requests per day → requests per second (QPS).
3. **Split reads and writes.** Most systems are read-heavy, often 10:1 to 100:1.
4. **Account for peaks.** Peak traffic is commonly 2–10× the average.
5. **Estimate storage.** Writes per day × size per write × retention period. Multiply by the replication factor.
6. **Estimate bandwidth.** QPS × payload size, separately for ingress (incoming) and egress (outgoing).
7. **Estimate machines.** Peak load ÷ capacity per machine, plus headroom.
8. **State your assumptions** so they can be checked and changed.

## Worked example: a microblogging service

**Assumptions**
- 300 million MAU, 50% active daily → **150 million DAU**
- Each user posts 2 posts per day on average
- Each user reads 100 posts per day
- A post is ~1 KB including metadata
- 10% of posts include an image of ~500 KB
- Data is kept for 5 years and replicated 3×

**Write traffic**
- 150 M × 2 = 300 M posts/day
- 300 M ÷ 10⁵ s ≈ **3,000 writes/s** on average
- Peak at 3× → **~10,000 writes/s**

**Read traffic**
- 150 M × 100 = 15 billion post reads/day
- 15 × 10⁹ ÷ 10⁵ ≈ **150,000 reads/s** on average, ~500,000/s at peak
- Read:write ratio of 50:1 → strongly read-heavy, so caching matters a lot.

**Storage**
- Text: 300 M × 1 KB = 300 GB/day
- Images: 30 M × 500 KB = 15 TB/day
- Per year: ~110 TB text + ~5.5 PB images
- 5 years with 3× replication: ~1.6 PB text + **~80 PB images**
- Images dominate storage, so they belong in object storage with a CDN in front. Text metadata belongs in a database.

**Bandwidth**
- Ingress: 3,000 writes/s × 1 KB + (300 images/s × 500 KB) ≈ 3 MB/s + 150 MB/s ≈ **~150 MB/s**
- Egress: assume 20% of the 150,000 reads/s load an image → 30,000 × 500 KB ≈ **15 GB/s** for images, mostly served by the CDN.

**Machines (rough)**
- 500,000 peak reads/s ÷ ~5,000 per app server ≈ 100 app servers, before caching and headroom.
- Hot posts fit comfortably in a cache cluster: even 1 day of text (300 GB) fits in memory across a handful of cache nodes.

**What the numbers say about the design**
- One database can't absorb 500,000 reads/s, so the design needs caching and read replicas.
- 80 PB of images rules out storing media in the database.
- Image egress is enormous, so a CDN is required, not optional.

## Common mistakes

- **Chasing precision.** Round aggressively: 86,400 becomes 10⁵, 3.65 becomes 4.
- **Forgetting peaks.** Systems must be sized for peak, not average.
- **Forgetting replication and overhead.** Replicas, indexes, and backups often multiply raw storage by 3–5×.
- **Mixing up bits and bytes.** Network speeds are usually quoted in bits per second; 1 Gbps ≈ 125 MB/s.
- **Not writing assumptions down.** Without them, nobody can check or adjust the estimate.
