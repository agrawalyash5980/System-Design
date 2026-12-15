# How the Web Works

Every request in a distributed system rides on a stack of protocols. Their costs (round trips, handshakes, ordering guarantees) set the floor for latency and shape many design decisions.

## The protocol stack

| Layer | Purpose | Examples |
|---|---|---|
| Application | What the data means | HTTP, gRPC, WebSocket, DNS, SMTP |
| Security | Encryption and authentication | TLS |
| Transport | Delivery between processes on two hosts | TCP, UDP, QUIC |
| Network | Routing packets between hosts | IP (IPv4, IPv6) |
| Link | Moving frames across one physical link | Ethernet, Wi-Fi |

Each layer wraps the one above it. An HTTP request is wrapped in TLS records, carried in TCP segments, inside IP packets, inside Ethernet frames.

## What happens when you open a URL

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as DNS resolver
    participant S as Server
    B->>R: 1. Resolve example.com
    R-->>B: 203.0.113.10
    B->>S: 2. TCP handshake (SYN, SYN-ACK, ACK)
    B->>S: 3. TLS handshake
    B->>S: 4. HTTP GET /
    S-->>B: 5. HTTP 200 + HTML
    Note over B: 6. Parse HTML, fetch CSS/JS/images<br/>(more requests, often reusing the connection)
```

1. **DNS lookup:** turn the hostname into an IP address.
2. **TCP connection:** a three-way handshake establishes a reliable connection.
3. **TLS handshake:** agree on keys and verify the server's certificate.
4. **HTTP request:** send the method, path, headers, and body.
5. **HTTP response:** status code, headers, and body.
6. **Rendering:** the browser parses the page and requests its sub-resources.

On a fresh connection with TLS 1.3 over TCP, the first byte of the response arrives after about **3 round trips** (TCP, TLS, request), plus DNS if it isn't cached. On a 100 ms intercontinental link, that's 300+ ms before any content arrives. That's why connection reuse, CDNs, and newer protocols matter.

## DNS

The **Domain Name System** maps human-readable names to IP addresses. It is a distributed, hierarchical, heavily cached database.

### Resolution

```mermaid
sequenceDiagram
    participant C as Client
    participant Rec as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as Authoritative server<br/>for example.com
    C->>Rec: www.example.com?
    Rec->>Root: www.example.com?
    Root-->>Rec: ask the .com servers
    Rec->>TLD: www.example.com?
    TLD-->>Rec: ask example.com's name servers
    Rec->>Auth: www.example.com?
    Auth-->>Rec: 203.0.113.10 (TTL 300)
    Rec-->>C: 203.0.113.10
```

- The **recursive resolver** (run by an ISP, a company, or a public service) does the work of walking the hierarchy and caches the answers.
- **Root servers** point to the servers for each top-level domain (`.com`, `.org`, `.uk`).
- **TLD servers** point to the authoritative name servers for each domain.
- **Authoritative servers** hold the actual records for a domain.

Caching happens at every level: in the browser, the operating system, and the resolver. Most lookups never leave the resolver.

### Record types

| Record | Maps | Use |
|---|---|---|
| A | name → IPv4 address | The basic lookup |
| AAAA | name → IPv6 address | The basic lookup for IPv6 |
| CNAME | name → another name | Aliases, such as `www` → a CDN hostname |
| MX | domain → mail servers | Email delivery |
| NS | domain → name servers | Delegation to authoritative servers |
| TXT | name → text | Domain verification, SPF/DKIM email policies |
| SRV | service → host and port | Service discovery in some systems |
| CAA | domain → allowed certificate authorities | Restricting who can issue TLS certificates |

### TTL

Every record has a **time to live**: how long resolvers may cache it.

- **Long TTLs** (hours): fewer lookups and faster responses, but changes propagate slowly.
- **Short TTLs** (seconds to minutes): fast failover and migrations, but more DNS traffic.

A common practice is to lower the TTL well before a planned change, then raise it afterward. Some clients and resolvers ignore TTLs and cache longer, so DNS-based failover is never instant.

### DNS as a traffic-routing tool

- **Round-robin DNS:** return several IP addresses and let clients pick. Simple, but it has no health awareness, and caching makes the distribution uneven.
- **GeoDNS / latency-based routing:** answer with the IP of the region closest to the user.
- **Weighted routing:** send a percentage of users to each target, for gradual migrations.
- **Health-checked failover:** stop returning the IPs of an unhealthy region.

DNS runs mostly over UDP port 53, falling back to TCP for large responses. DNS is a critical dependency: if it fails, nothing can be reached by name.

## TCP and UDP

### TCP

The **Transmission Control Protocol** provides a reliable, ordered byte stream between two processes.

- **Connection setup:** a three-way handshake (SYN → SYN-ACK → ACK) costs one round trip before data can flow.
- **Reliability:** lost segments are detected and retransmitted.
- **Ordering:** data arrives in the order it was sent.
- **Flow control:** the receiver advertises how much it can accept, so a fast sender doesn't overwhelm a slow receiver.
- **Congestion control:** the sender starts slowly and adjusts its rate to avoid overloading the network (slow start, then probing for more bandwidth and backing off on loss).

Costs:
- **Handshake latency** on every new connection.
- **Slow start:** a new connection can't use its full bandwidth immediately, which hurts short transfers.
- **Head-of-line blocking:** one lost packet stalls all data behind it until it is retransmitted, even data unrelated to the lost packet.

Because connection setup is expensive, systems **reuse connections**: HTTP keep-alive, connection pools for databases and internal services, and long-lived multiplexed connections.

### UDP

The **User Datagram Protocol** sends independent packets (datagrams) with no connection, no delivery guarantee, and no ordering.

- No handshake, so the first packet carries data.
- No retransmission: lost packets stay lost unless the application handles it.
- Low overhead and low latency.

### When to use which

| Use TCP when… | Use UDP when… |
|---|---|
| Every byte must arrive, in order | Late data is worse than lost data |
| Web pages, APIs, file transfer, databases, email | Live voice/video, online games, DNS queries, metrics |
| You want the transport to handle reliability | You want custom reliability on top (as QUIC does) |

## HTTP

The **Hypertext Transfer Protocol** is a request-response protocol: a client sends a request, and the server returns a response.

### Methods

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Read a resource | Yes | Yes |
| HEAD | Like GET, headers only | Yes | Yes |
| POST | Create a resource or trigger an action | No | No |
| PUT | Replace a resource entirely | No | Yes |
| PATCH | Modify part of a resource | No | Not guaranteed |
| DELETE | Remove a resource | No | Yes |
| OPTIONS | Ask which methods are allowed (used by CORS) | Yes | Yes |

- **Safe:** doesn't change server state.
- **Idempotent:** doing it once or many times has the same effect. This matters for retries: idempotent requests can be retried safely after a timeout; non-idempotent ones need extra protection, such as idempotency keys (see [API styles](02-api-styles.md)).

### Status codes

| Range | Meaning | Common codes |
|---|---|---|
| 1xx | Informational | 101 Switching Protocols (WebSocket upgrade) |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests |
| 5xx | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

The 4xx/5xx split matters operationally: 5xx errors count against a service's availability; 4xx errors usually don't. Retrying a 4xx rarely helps; retrying a 503 or 504 often does.

### Important headers

| Header | Purpose |
|---|---|
| `Host` | Which site is being requested; lets one IP serve many domains |
| `Content-Type` / `Accept` | Format of the body / formats the client accepts |
| `Authorization` | Credentials, such as a bearer token |
| `Cache-Control`, `ETag`, `Last-Modified` | Caching rules and validation (see [CDNs](06-cdns.md)) |
| `Cookie` / `Set-Cookie` | Client-side state |
| `Content-Encoding` | Compression (gzip, Brotli) |
| `Connection: keep-alive` | Reuse the TCP connection |

### HTTP versions

```mermaid
flowchart TB
    subgraph H1["HTTP/1.1"]
        direction LR
        A1[TCP conn 1] --- R1[req → resp → req → resp]
        A2[TCP conn 2] --- R2[req → resp]
        A3["… up to ~6 per host"]
    end
    subgraph H2["HTTP/2"]
        direction LR
        B1[One TCP conn] --- S1[stream 1, stream 2, stream 3 … interleaved]
    end
    subgraph H3["HTTP/3"]
        direction LR
        C1["One QUIC conn (UDP)"] --- T1[independent streams: a loss stalls only its own stream]
    end
```

| | HTTP/1.1 (1997) | HTTP/2 (2015) | HTTP/3 (2022) |
|---|---|---|---|
| Transport | TCP | TCP | QUIC over UDP |
| Format | Text | Binary frames | Binary frames |
| Concurrency | One request at a time per connection; browsers open ~6 connections per host | Many streams multiplexed over one connection | Many streams over one connection |
| Header compression | None | HPACK | QPACK |
| Head-of-line blocking | At the HTTP level | Removed at HTTP level; still present at TCP level | Removed: each stream recovers from loss independently |
| Connection setup with TLS | TCP + TLS (2 RTT with TLS 1.3) | Same as 1.1 | Combined transport and TLS handshake (1 RTT; 0-RTT on resumption) |
| Network changes (Wi-Fi → cellular) | Connection breaks | Connection breaks | Connection survives (connection IDs instead of IP/port) |

- **HTTP/1.1** added persistent connections, but a connection still handles one request at a time. Workarounds like domain sharding, bundling files, and image sprites existed to get around that.
- **HTTP/2** multiplexes many requests over one TCP connection, which made those workarounds unnecessary. But a single lost TCP packet stalls every stream, so on lossy networks it can do worse than several HTTP/1.1 connections.
- **HTTP/3** runs on **QUIC**, a transport built on UDP that implements reliability, congestion control, and encryption per stream. It fixes transport-level head-of-line blocking, speeds up connection setup, and handles mobile network changes well.

All three versions share the same semantics: methods, status codes, and headers are the same. Only the wire format and transport differ.

## TLS

**Transport Layer Security** provides three things:
- **Encryption:** eavesdroppers can't read the traffic.
- **Integrity:** tampering is detected.
- **Authentication:** the client verifies it's talking to the real server, using a certificate signed by a trusted certificate authority (CA).

### The TLS 1.3 handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (supported ciphers, key share)
    S-->>C: ServerHello (chosen cipher, key share),<br/>certificate, Finished
    Note over C: Verify certificate chain,<br/>derive session keys
    C->>S: Finished + first encrypted request
```

- **TLS 1.3** needs **1 round trip** before application data can flow. TLS 1.2 needed 2.
- **Session resumption** lets a returning client skip parts of the handshake. TLS 1.3 also supports **0-RTT** data on resumption, at the cost of possible replay attacks, so it should only carry idempotent requests.
- Key exchange uses ephemeral keys, giving **forward secrecy**: stealing the server's private key later doesn't decrypt past traffic.

### Where TLS terminates

**TLS termination** is the point where encrypted traffic is decrypted.

| Option | How it works | Trade-offs |
|---|---|---|
| At the load balancer or proxy | The edge decrypts; traffic to backends is plaintext | Simple, offloads CPU work, lets the proxy inspect and route on HTTP content. Internal traffic is unencrypted. |
| Re-encryption | The edge decrypts, inspects, and re-encrypts to backends | Encrypted end to end, at extra CPU cost and certificate management |
| Passthrough | The load balancer forwards encrypted bytes untouched; backends decrypt | Backends hold the keys; the load balancer can only route on L4 information |
| Mutual TLS (mTLS) | Both sides present certificates | Strong service-to-service authentication; common in service meshes and zero-trust networks |

## Putting the numbers together

| Step | Cost (round trips) |
|---|---|
| DNS lookup (uncached) | 1 or more |
| TCP handshake | 1 |
| TLS 1.3 handshake | 1 |
| HTTP request/response | 1 |
| **Total, new HTTPS connection over TCP** | **~3, plus DNS** |
| **Total, new HTTP/3 connection** | **~2, plus DNS** |
| **Reused connection** | **1** |

Ways to reduce these costs:
- **Reuse connections** (keep-alive, connection pools, HTTP/2 multiplexing).
- **Move servers closer to users** so each round trip is shorter (CDNs, edge locations, multiple regions).
- **Cache DNS**, and use DNS prefetching and preconnect hints in browsers.
- **Use TLS 1.3 and HTTP/3** where possible.
- **Cut the number of sequential requests** a page or API call needs.
