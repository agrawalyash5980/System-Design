# Proxies and API Gateways

A **proxy** is an intermediary that sits between a client and a server and relays traffic between them. Which side it serves, and what it does along the way, determines what kind of proxy it is.

## Forward proxy

A **forward proxy** acts on behalf of **clients**. Clients send their requests to it, and it reaches out to the internet for them. Servers see the proxy, not the original client.

```mermaid
flowchart LR
    subgraph Private network
        C1[Client]
        C2[Client]
        C3[Client]
    end
    C1 --> FP[Forward proxy]
    C2 --> FP
    C3 --> FP
    FP --> I((Internet))
    I --> S1[Server A]
    I --> S2[Server B]
```

Uses:
- **Access control and filtering:** a company restricts which sites employees can reach.
- **Egress control:** servers in a private network reach the internet only through an approved proxy that logs and filters their traffic.
- **Caching:** shared content is fetched once for many clients.
- **Privacy:** hide client IP addresses from servers (VPNs work similarly).
- **Getting around restrictions:** accessing content blocked on the client's network.

## Reverse proxy

A **reverse proxy** acts on behalf of **servers**. Clients think they're talking to the server, but they reach the proxy, which forwards requests to backends hidden behind it.

```mermaid
flowchart LR
    C1[Client] --> I((Internet))
    C2[Client] --> I
    I --> RP[Reverse proxy]
    subgraph Private network
        RP --> S1[App server]
        RP --> S2[App server]
        RP --> S3[Static files]
    end
```

Uses:
- **Load balancing** across backend servers (see [Load balancing](04-load-balancing.md)).
- **TLS termination:** handle HTTPS in one place.
- **Caching** responses, and serving static files directly.
- **Compression** (gzip, Brotli) of responses.
- **Security:** hide backend addresses and topology, absorb malformed traffic, and run a web application firewall (WAF).
- **Buffering slow clients:** the proxy receives a slow upload or sends a slow download, so app servers aren't held up.
- **A single entry point** for many backend services.

Common reverse proxies: NGINX, HAProxy, Envoy, Traefik, Caddy. CDNs act as large, distributed reverse proxies (see [CDNs](06-cdns.md)).

### Forward vs reverse

| | Forward proxy | Reverse proxy |
|---|---|---|
| Acts for | Clients | Servers |
| Who configures it | The client side (or its network) | The server side |
| Hides | Client identity from servers | Server identity and topology from clients |
| Typical purpose | Control, filter, or anonymize outgoing traffic | Protect, scale, and speed up services |

## Sidecar proxies and service meshes

In a microservice system, each service instance can get its own proxy running alongside it, called a **sidecar**. All traffic in and out of the service goes through it.

```mermaid
flowchart LR
    subgraph Pod A
        A[Service A] <--> PA[Sidecar proxy]
    end
    subgraph Pod B
        PB[Sidecar proxy] <--> B[Service B]
    end
    PA <-->|mTLS| PB
    CP[Control plane] -.config.-> PA
    CP -.config.-> PB
```

The set of sidecars plus a **control plane** that configures them is a **service mesh** (for example Istio or Linkerd). The mesh handles, without changes to application code:
- Mutual TLS between services
- Client-side load balancing and service discovery
- Retries, timeouts, and circuit breaking
- Metrics and distributed tracing for every call
- Traffic shifting for canary releases

The cost is extra latency per hop, more resources, and significant operational complexity.

## API gateway

An **API gateway** is a reverse proxy specialized for APIs. It is the single entry point for external clients into a set of backend services and handles cross-cutting concerns so each service doesn't have to.

```mermaid
flowchart LR
    W[Web app] --> GW[API gateway]
    M[Mobile app] --> GW
    P[Partner] --> GW
    GW -- "/users" --> US[User service]
    GW -- "/orders" --> OS[Order service]
    GW -- "/payments" --> PS[Payment service]
    GW -.-> AUTH[Auth service]
```

### Responsibilities

| Concern | What the gateway does |
|---|---|
| **Routing** | Maps external paths and versions to internal services |
| **Authentication** | Validates API keys, OAuth tokens, or JWTs once at the edge, then passes verified identity to services |
| **Authorization** | Coarse checks, such as whether this client may call this endpoint |
| **Rate limiting and quotas** | Per client, per API key, or per plan (see section 7) |
| **Request and response transformation** | Rewrites headers, reshapes payloads, translates protocols (such as REST outside to gRPC inside) |
| **Aggregation** | Combines several backend calls into one response for the client |
| **Caching** | Caches responses for common requests |
| **Observability** | Logs, metrics, and tracing for every request, in one place |
| **Versioning and lifecycle** | Runs several API versions side by side; handles deprecation |
| **Developer features** | API keys, usage analytics, developer portals (for public APIs) |

Examples: Kong, AWS API Gateway, Apigee, Tyk, and Envoy-based gateways.

### Backend for frontend (BFF)

Different clients need different things: a mobile app wants small payloads and few round trips; a web dashboard wants rich data. The **BFF** pattern gives each client type its own gateway, owned by the team that builds that client.

```mermaid
flowchart LR
    W[Web app] --> BW[Web BFF]
    M[Mobile app] --> BM[Mobile BFF]
    BW --> US[User service]
    BW --> OS[Order service]
    BM --> US
    BM --> OS
```

This keeps one shared gateway from becoming a tangle of client-specific logic. The cost is more components to run, and some duplication between BFFs.

### Pitfalls

- **Single point of failure and bottleneck:** every request passes through the gateway, so it must be highly available and scaled horizontally.
- **Added latency:** an extra network hop and processing on every request.
- **Business logic creeping in:** the gateway should handle cross-cutting concerns, not domain rules. A gateway that knows too much becomes a bottleneck for every team, sometimes called a **"god gateway"**.
- **Coupling deploys:** if every API change needs a gateway change, teams lose independence.

## Load balancer vs reverse proxy vs API gateway

The three overlap heavily, and one product (NGINX, Envoy) can play all three roles. The difference is mostly emphasis.

| | Load balancer | Reverse proxy | API gateway |
|---|---|---|---|
| Main job | Spread traffic across identical servers | Front servers: security, TLS, caching, routing | Manage APIs: auth, rate limits, routing to many services |
| Layer | L4 or L7 | L7 | L7 |
| Awareness | Servers and their health | HTTP requests | API consumers, keys, plans, versions |
| Typical position | In front of a pool of identical servers | At the edge of a site or service | At the edge of a set of microservices |

A typical layout puts them in sequence:

```mermaid
flowchart LR
    C[Clients] --> CDN[CDN]
    CDN --> LB[L4 load balancer]
    LB --> GW[API gateway instances]
    GW --> S1[Service A instances]
    GW --> S2[Service B instances]
```
