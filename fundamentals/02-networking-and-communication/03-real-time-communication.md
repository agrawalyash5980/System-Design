# Real-Time Communication

Plain HTTP is **client-initiated**: the server can only respond when asked. Many features need the server to push data as soon as it exists: chat messages, notifications, live scores, stock prices, collaborative editing, ride tracking. This page covers the techniques for that, from simplest to most capable.

## Short polling

The client asks for updates on a fixed interval.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    loop every N seconds
        C->>S: Anything new?
        S-->>C: No
    end
    C->>S: Anything new?
    S-->>C: Yes: here's a message
```

| Pros | Cons |
|---|---|
| Trivial to build; works everywhere | Most requests return nothing, wasting bandwidth and server capacity |
| Stateless; scales like any HTTP endpoint | Latency up to one full interval |
| | Shortening the interval improves latency but multiplies load |

**Use when:** updates are infrequent, a delay of seconds or minutes is fine, and simplicity matters more than efficiency (checking a job's status, for example).

## Long polling

The client sends a request, and the server **holds it open** until there is data or a timeout passes. As soon as the client receives a response, it sends the next request.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Anything new?
    Note over S: hold request open…
    S-->>C: Yes: message 1
    C->>S: Anything new?
    Note over S: hold… (timeout after ~30 s)
    S-->>C: No (timeout)
    C->>S: Anything new?
```

| Pros | Cons |
|---|---|
| Near-instant delivery | Each held request ties up a connection on the server |
| Plain HTTP; works through proxies and firewalls | A new request after every message adds overhead |
| Far fewer empty responses than short polling | Messages arriving between requests must be buffered on the server |
| | Ordering and duplicate delivery need care across reconnects |

**Use when:** you need near-real-time updates but can't use WebSockets or SSE, for example because of restrictive network infrastructure.

## Server-Sent Events (SSE)

The client opens one long-lived HTTP request, and the server **streams events** down it as they happen. It is a standard browser API (`EventSource`).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /events (Accept: text/event-stream)
    S-->>C: event: score, data: 1-0
    S-->>C: event: score, data: 2-0
    S-->>C: event: score, data: 2-1
    Note over C,S: connection stays open
```

The wire format is plain text:

```
id: 17
event: score
data: {"home": 2, "away": 1}

```

| Pros | Cons |
|---|---|
| Simple: regular HTTP, text-based | **One-way only:** server to client; the client sends data with separate requests |
| Automatic reconnection built into browsers | Text only (binary must be encoded, such as base64) |
| Resumes after a drop: the browser sends the last event ID it received (`Last-Event-ID`) | Over HTTP/1.1, browsers allow only ~6 connections per host, shared by all tabs (HTTP/2 removes this limit) |
| Works with existing HTTP infrastructure, authentication, and HTTP/2 | Some proxies buffer responses and need configuring not to |

**Use when:** updates flow mostly from server to client: notifications, live feeds, dashboards, progress updates, and streaming responses from AI models.

## WebSockets

A WebSocket is a **persistent, full-duplex** connection: both sides can send messages at any time. It starts as an HTTP request that is "upgraded" to the WebSocket protocol, then carries lightweight framed messages over the same TCP connection.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /chat (Upgrade: websocket)
    S-->>C: 101 Switching Protocols
    Note over C,S: full-duplex connection
    C->>S: "hello"
    S-->>C: "hi there"
    S-->>C: "Alice is typing…"
    C->>S: ping
    S-->>C: pong
```

| Pros | Cons |
|---|---|
| True two-way communication with low latency | **Stateful:** each connection is pinned to one server, which complicates scaling and deploys |
| Very low per-message overhead (a few bytes of framing) | No built-in reconnection, resumption, or delivery guarantees; you build them |
| Text and binary messages | Some proxies and corporate firewalls interfere |
| Supported in all modern browsers | Standard HTTP tooling (caching, many load balancer features) doesn't apply after the upgrade |

**Use when:** both sides send frequently and latency matters: chat, multiplayer games, collaborative editing, trading terminals.

## Other techniques

### WebRTC

**WebRTC** enables **peer-to-peer** audio, video, and data between browsers, usually over UDP.
- A **signaling server** (often over WebSocket) helps peers exchange connection details.
- **STUN** servers help peers discover their public addresses; **TURN** servers relay traffic when a direct connection is impossible.
- Used for video calls, voice chat, and low-latency data such as screen sharing. Group calls usually route through a server (an SFU, or selective forwarding unit) rather than connecting every pair of peers.

### Webhooks

A **webhook** is server-to-server push: when an event happens, the provider sends an HTTP POST to a URL the consumer registered.

```mermaid
sequenceDiagram
    participant P as Provider (e.g. payment service)
    participant C as Consumer's server
    Note over P: payment succeeds
    P->>C: POST /webhooks/payments {event}
    C-->>P: 200 OK
    Note over P: on failure: retry with backoff
```

Design concerns:
- **Verify authenticity:** sign payloads (such as an HMAC header) so consumers can reject forged calls.
- **Retries:** providers retry failed deliveries, so consumers will see duplicates. Handlers must be **idempotent**, usually by deduplicating on an event ID.
- **Ordering:** events can arrive out of order. Include timestamps or versions, or have the consumer fetch the current state.
- **Respond fast:** acknowledge immediately and do the real work asynchronously, or the provider may time out and retry.

## Comparison

| | Short polling | Long polling | SSE | WebSocket |
|---|---|---|---|---|
| Direction | Client pulls | Client pulls (server holds) | Server → client | Both ways |
| Latency | Up to one interval | Near real time | Real time | Real time |
| Connection | New request each time | New request after each response | One long-lived HTTP response | One persistent upgraded connection |
| Server overhead | High (many empty requests) | Medium | Low | Low per message; one open connection per client |
| Reconnection | N/A | Manual | Automatic, with resume | Manual |
| Binary data | Yes | Yes | No | Yes |
| Complexity | Lowest | Low | Low | Highest |

A practical way to choose:
1. Updates rare and delay acceptable → **short polling**.
2. Server pushes, client rarely sends → **SSE**.
3. Both sides send often with low latency → **WebSocket**.
4. Peer-to-peer media → **WebRTC**.
5. Notifying another server → **webhooks**.

## Scaling persistent connections

SSE and WebSockets keep a connection open per client. With millions of users, that brings problems ordinary request-response services don't have.

### Architecture

Connection handling is usually split from business logic, with a pub/sub layer in between.

```mermaid
flowchart LR
    U1[Users] --> LB[Load balancer]
    LB --> G1[Connection server 1]
    LB --> G2[Connection server 2]
    LB --> G3[Connection server 3]
    G1 <--> PS[[Pub/sub backplane<br/>e.g. Redis, Kafka]]
    G2 <--> PS
    G3 <--> PS
    APP[Application services] --> PS
    G1 -.register user → server.-> REG[(Connection registry)]
    G2 -.-> REG
    G3 -.-> REG
```

- **Connection servers** (gateways) hold the open connections and do little else.
- **Application services** decide what to send and to whom, without holding connections.
- A **pub/sub backplane** carries messages to whichever connection server holds the recipient's connection. Alternatively, a **connection registry** records which server each user is connected to, so messages can be routed directly.

### Challenges

| Challenge | Approach |
|---|---|
| **Many open connections per server** | Use event-driven servers (epoll-based, async I/O). A tuned server can hold hundreds of thousands of idle connections; memory per connection becomes the limit. Raise OS file-descriptor limits. |
| **Finding the right server** | Pub/sub fan-out, or a registry mapping user → server. |
| **Detecting dead connections** | Heartbeats (ping/pong) every 15–60 seconds. Many networks drop idle connections silently. |
| **Deploys and server restarts** | Drain gradually: stop accepting new connections, then close existing ones over time so clients reconnect elsewhere. |
| **Reconnect storms** | After an outage, millions of clients reconnect at once. Clients should reconnect with **exponential backoff and random jitter**. |
| **Missed messages during a disconnect** | Give messages sequence numbers or IDs; on reconnect, the client says the last one it received and the server replays from there. |
| **Load balancing** | Load balancers must support long-lived connections and upgrades. Balance on connection count rather than request count. |
| **Presence ("who's online")** | Track connection state with heartbeats and expiry, usually in a fast store like Redis; tolerate brief inaccuracy. |
