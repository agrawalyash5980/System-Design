# CDNs

A **content delivery network (CDN)** is a geographically distributed network of servers that caches content close to users. Instead of every request traveling to your origin servers, most are served by a nearby **edge server**.

```mermaid
flowchart TB
    O[(Origin servers<br/>e.g. one region)]
    E1[Edge PoP<br/>Tokyo] --> O
    E2[Edge PoP<br/>Frankfurt] --> O
    E3[Edge PoP<br/>São Paulo] --> O
    U1[Users in Japan] --> E1
    U2[Users in Europe] --> E2
    U3[Users in Brazil] --> E3
```

A CDN location is called a **point of presence (PoP)**. Large CDNs have hundreds of PoPs worldwide.

## Why use a CDN

| Benefit | Why |
|---|---|
| **Lower latency** | Round trips to a nearby edge take a few milliseconds instead of 100+ ms across continents (see [Back-of-envelope estimation](../01-foundations/02-back-of-envelope-estimation.md)) |
| **Less load on the origin** | A high cache hit ratio means the origin serves only a small share of requests |
| **Lower bandwidth cost** | Egress from a CDN is often cheaper than from the origin, and much of it never touches the origin at all |
| **Availability** | Edges can keep serving cached content when the origin is down |
| **Absorbing spikes and attacks** | The CDN's huge capacity absorbs traffic surges and DDoS attacks |
| **Faster connections** | TLS and TCP handshakes happen with the nearby edge, so they're cheap |

## What a CDN serves

- **Static assets:** images, CSS, JavaScript, fonts. The classic use.
- **Large files:** software downloads, game patches.
- **Video streaming:** video is split into small segments (HLS, DASH), and each segment is cached like a file.
- **Cacheable API responses:** product catalogs, public content, anything identical for many users.
- **Dynamic content:** even uncacheable responses benefit, because the CDN keeps warm, optimized connections from edge to origin over its own backbone ("dynamic site acceleration").

## How users reach the nearest edge

- **DNS-based routing:** your domain is a CNAME to the CDN's hostname. The CDN's DNS answers with the IP of a nearby, healthy PoP.
- **Anycast:** every PoP announces the same IP address, and internet routing delivers each user to the closest one.

Many CDNs combine both.

## Pull vs push

### Pull CDN

The edge fetches content from the origin the first time it's requested, then caches it.

```mermaid
sequenceDiagram
    participant U as User
    participant E as Edge
    participant O as Origin
    U->>E: GET /logo.png
    Note over E: cache miss
    E->>O: GET /logo.png
    O-->>E: 200 + Cache-Control: max-age=86400
    E-->>U: 200 (and store in cache)
    U->>E: GET /logo.png (another user)
    Note over E: cache hit
    E-->>U: 200 from cache
```

### Push CDN

You upload content to the CDN ahead of time, and the CDN serves it without contacting an origin.

| | Pull | Push |
|---|---|---|
| Setup | Point the CDN at your origin | Upload content to the CDN |
| First request | Slow (cache miss goes to origin) | Fast (already there) |
| Storage | Only what's actually requested | Everything you upload |
| Keeping content current | Handled by TTLs and invalidation | You must upload changes yourself |
| Best for | Sites with lots of content, or content that changes | Large files that rarely change; small sites with predictable content |

Pull is the most common model.

## Caching behavior

The origin controls caching with HTTP headers.

| Header | Meaning |
|---|---|
| `Cache-Control: max-age=3600` | Anyone may cache this for an hour |
| `Cache-Control: s-maxage=86400` | Shared caches (CDNs) may cache for a day; overrides `max-age` for them |
| `Cache-Control: no-cache` | May store, but must revalidate with the origin before each use |
| `Cache-Control: no-store` | Never store (sensitive data) |
| `Cache-Control: private` | Only the user's browser may cache it, not the CDN |
| `Cache-Control: stale-while-revalidate=60` | Serve a stale copy for up to 60 s while fetching a fresh one in the background |
| `ETag` / `Last-Modified` | Version identifiers for revalidation; if unchanged, the origin answers `304 Not Modified` with no body |
| `Vary: Accept-Encoding` | Store separate copies per value of this request header |

### The cache key

The **cache key** decides which requests count as "the same". By default it's usually the host and the full URL, including the query string.

- Extra, irrelevant query parameters (tracking tags) create duplicate cache entries and lower the hit ratio. CDNs can be configured to ignore them.
- `Vary` headers multiply cache entries. `Vary: User-Agent` can fragment the cache into thousands of copies.
- Personalized content (anything that depends on cookies or the logged-in user) must not be cached as shared content, or one user may see another's data.

## Invalidation

Cached content eventually goes out of date. Ways to handle that:

| Method | How it works | Trade-offs |
|---|---|---|
| **TTL expiry** | Content expires after its `max-age` | Simple, but content can be stale until it expires |
| **Purge / invalidate** | Tell the CDN to drop specific URLs, paths, or tagged groups | Immediate-ish (seconds to minutes to propagate to every PoP); purging everything causes an origin traffic spike |
| **Versioned URLs** (cache busting) | Put a version or content hash in the filename: `app.3f9a2c.js` | Best for static assets: cache them "forever" (`max-age=31536000, immutable`); a new deploy just references new filenames |

A common setup:
- HTML: short TTL or `no-cache`, so new deploys show up quickly.
- CSS, JS, images: versioned filenames with very long TTLs.

## Origin protection: tiered caching

With hundreds of PoPs, a popular object that misses everywhere at once sends hundreds of requests to the origin. **Tiered caching** (an **origin shield**) adds a middle layer: edge PoPs fetch from a regional shield cache, and only the shield talks to the origin.

```mermaid
flowchart LR
    E1[Edge] --> SH[Shield / regional tier]
    E2[Edge] --> SH
    E3[Edge] --> SH
    E4[Edge] --> SH
    SH --> O[(Origin)]
```

CDNs also collapse simultaneous misses for the same object into one origin request (**request coalescing**), which protects against cache stampedes (see section 4).

## Edge features beyond caching

| Feature | What it does |
|---|---|
| **DDoS protection** | Absorbs volumetric attacks across the CDN's capacity |
| **Web application firewall (WAF)** | Blocks common attacks such as SQL injection and cross-site scripting |
| **Bot management** | Detects and filters automated traffic |
| **TLS at the edge** | Certificate management and TLS termination close to users |
| **Image optimization** | Resizes, compresses, and converts images (to WebP or AVIF) on the fly |
| **Signed URLs / tokens** | Restrict access to private content for a limited time |
| **Edge compute** | Runs small functions at the edge: redirects, A/B tests, authentication checks, personalization, request rewriting |

## Metrics and costs

- **Cache hit ratio:** the share of requests served from cache. It's the key metric; static assets often reach 95%+.
- **Origin offload:** the share of bytes not served by the origin.
- **Costs:** usually per GB delivered (cheaper at volume and varying by region), plus per-request fees, plus features like WAF and edge compute.

## Drawbacks

- **Stale content** if TTLs and invalidation aren't planned carefully.
- **Risk of caching private data** through misconfigured cache headers or keys.
- **Another dependency:** a CDN outage or bad configuration can take down every site behind it.
- **Debugging is harder:** behavior differs per PoP, and requests may never reach your logs.
