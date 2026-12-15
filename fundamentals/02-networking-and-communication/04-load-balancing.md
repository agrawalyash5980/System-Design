# Load Balancing

A **load balancer** distributes incoming requests across a pool of servers. It is what makes horizontal scaling work: clients talk to one address, and the load balancer spreads the work behind it.

```mermaid
flowchart LR
    C1[Client] --> LB[Load balancer]
    C2[Client] --> LB
    C3[Client] --> LB
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
    LB -.-x S4[Server 4<br/>unhealthy: removed]
```

What a load balancer provides:
- **Scalability:** add servers behind it without clients noticing.
- **Availability:** detect unhealthy servers and stop sending them traffic.
- **Zero-downtime deploys:** take servers out of rotation, update them, and put them back.
- **A single entry point:** one address, a place to terminate TLS, and a place to enforce policies.

## Layer 4 vs layer 7

Load balancers are classified by the network layer at which they make decisions.

| | Layer 4 (transport) | Layer 7 (application) |
|---|---|---|
| Sees | IP addresses, ports, TCP/UDP | Full HTTP request: URL, headers, cookies, body |
| Routes by | Connection (source/destination IP and port) | Request content: path, host, header, method |
| Speed | Very fast; little processing per packet | Slower; must parse every request |
| TLS | Usually passes it through untouched | Usually terminates it (it must decrypt to read HTTP) |
| Features | Basic distribution, health checks | Path- and host-based routing, header rewriting, retries, caching, compression, authentication, rate limiting |
| Protocols | Any TCP or UDP protocol | HTTP, HTTP/2, gRPC, WebSocket |
| Examples | AWS NLB, Linux IPVS, HAProxy in TCP mode | AWS ALB, NGINX, Envoy, HAProxy in HTTP mode |

Layer 7 can route like this:

```mermaid
flowchart LR
    C[Client] --> L7[L7 load balancer]
    L7 -- "/api/*" --> API[API servers]
    L7 -- "/images/*" --> IMG[Image servers]
    L7 -- "Host: admin.example.com" --> ADM[Admin servers]
```

**Choosing:** use L4 for raw throughput, non-HTTP protocols, or when TLS must stay end to end. Use L7 when routing depends on the request, or when you need its HTTP features. Large systems often use both: an L4 tier in front spreading connections across a fleet of L7 proxies.

One gRPC-specific point: gRPC multiplexes many calls over one long-lived HTTP/2 connection. An L4 balancer assigns the whole connection to one backend, so load ends up uneven. gRPC needs an L7 balancer that spreads individual calls, or client-side balancing.

## Algorithms

### Static algorithms

They don't look at server state.

| Algorithm | How it works | Good for |
|---|---|---|
| **Round robin** | Each server in turn | Identical servers, similar requests |
| **Weighted round robin** | Servers with higher weights get proportionally more requests | Servers of different sizes; gradual rollouts |
| **Random** | Pick a server at random | Simple; evens out at high volume |
| **IP hash** | Hash the client IP to pick a server | Rough stickiness without cookies |
| **Consistent hashing** | Hash a key (user ID, URL) onto a ring of servers; adding or removing a server remaps only a small share of keys | Caches and stateful services where the same key should land on the same server (see section 3) |

### Dynamic algorithms

They use current server state.

| Algorithm | How it works | Good for |
|---|---|---|
| **Least connections** | Send to the server with the fewest active connections | Requests with very different durations; long-lived connections such as WebSockets |
| **Weighted least connections** | Least connections, scaled by server capacity | Mixed server sizes with varying request lengths |
| **Least response time** | Send to the server that's responding fastest | Latency-sensitive workloads |
| **Power of two choices** | Pick two servers at random; send to the less loaded one | Large fleets with many load balancers: almost as good as least connections, without global state or herding |

A pitfall with "least" algorithms: when several load balancers each see the same server as least loaded, they all send to it at once (**herding**). Power of two choices avoids this by adding randomness.

## Health checks

The load balancer must know which servers can take traffic.

- **Active health checks:** the load balancer probes each server periodically, for example `GET /health` every 5 seconds. After N failures in a row the server is marked unhealthy; after M successes it's marked healthy again.
- **Passive health checks:** the load balancer watches real traffic. Servers returning errors or timing out are temporarily ejected (sometimes called **outlier detection**).

Designing health endpoints:
- **Liveness:** is the process running? A failure means restart it.
- **Readiness:** can it serve traffic right now? A failure means stop sending it requests, but don't restart it. For example, a server still warming its cache isn't ready.
- **Be careful with deep checks.** If every server's health check calls the shared database, a database blip marks *every* server unhealthy and takes the whole service down. Health checks should mostly reflect the server's own state.

## Session persistence

**Sticky sessions** (session affinity) send a client to the same server every time, usually with a cookie the load balancer sets, or by hashing the client IP.

They're needed when servers keep per-user state in memory, but they cause uneven load and lose state when a server dies. The better approach is to make servers stateless and keep shared state in an external store (see [Scalability basics](../01-foundations/03-scalability-basics.md)). Stickiness is still useful for some cases, such as in-memory caches local to each server.

## Other load balancer features

| Feature | What it does |
|---|---|
| **TLS termination** | Decrypts HTTPS at the load balancer, so backends don't have to (see [How the web works](01-how-the-web-works.md)) |
| **Connection draining** | When removing a server, stops sending new requests but lets in-flight ones finish |
| **Slow start** | Ramps traffic to a newly added server gradually, so it can warm caches and JIT compilers |
| **Retries** | Retries failed requests on another server; must be limited to idempotent requests and capped to avoid retry storms |
| **Connection pooling** | Keeps open connections to backends and reuses them across client requests |
| **Rate limiting and filtering** | Rejects abusive traffic before it reaches servers |

## Load balancing in layers

Large systems balance load at several levels, each with a different scope.

```mermaid
flowchart TB
    U[Users worldwide] --> GSLB["Global: DNS / anycast<br/>picks a region"]
    GSLB --> R1[Region A]
    GSLB --> R2[Region B]
    R1 --> L4["Regional L4 load balancer<br/>spreads connections"]
    L4 --> P1[L7 proxy]
    L4 --> P2[L7 proxy]
    P1 --> SVC1[Service instances]
    P2 --> SVC1
    SVC1 --> CS["Service-to-service:<br/>client-side LB or sidecar proxy"]
```

### Global server load balancing (GSLB)

Routes users to a region or data center.
- **DNS-based:** the DNS server returns the IP of the nearest or healthiest region (GeoDNS, latency-based routing). Limited by DNS caching.
- **Anycast:** the same IP address is announced from many locations, and internet routing delivers each user to the nearest one. Failover is fast because it doesn't rely on DNS. Widely used by CDNs and DNS providers.

### Client-side load balancing

Instead of going through a central load balancer, the client gets the list of server instances (from service discovery, see section 7) and picks one itself.
- **Pros:** no extra network hop, and no central bottleneck.
- **Cons:** every client needs the balancing logic, in every language used.
- **Service meshes** move this logic into a **sidecar proxy** (such as Envoy) running next to each service instance, which gets client-side balancing without changing application code.

## Keeping the load balancer available

A single load balancer is a single point of failure.

- **Active-passive pair:** two load balancers share a **floating (virtual) IP**. The standby monitors the active one with heartbeats (for example using VRRP, through tools like keepalived) and takes over the IP if the active one fails.
- **Active-active:** several load balancers serve traffic at once, with DNS or anycast spreading clients across them.
- **Managed cloud load balancers** are themselves distributed across availability zones; the provider handles their redundancy.

## Hardware vs software

| | Hardware appliances | Software load balancers |
|---|---|---|
| Examples | F5 BIG-IP, Citrix ADC | NGINX, HAProxy, Envoy, Traefik; cloud services such as AWS ELB and Google Cloud Load Balancing |
| Performance | Very high, with specialized chips | High on commodity servers, scaled out horizontally |
| Cost | Expensive up front | Cheap or pay-as-you-go |
| Flexibility | Vendor-specific | Programmable, automatable, cloud-native |

Most modern systems use software or managed cloud load balancers.
