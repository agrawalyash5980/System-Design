# API Styles

An **API** (application programming interface) is the contract between a client and a service: what can be asked for, in what format, and what comes back. The three dominant styles for network APIs are **REST**, **gRPC**, and **GraphQL**. They differ in how they model operations, how data is encoded, and who decides the shape of a response.

## REST

**REST** (Representational State Transfer) models an API as a set of **resources** identified by URLs, manipulated with standard HTTP methods.

```
GET    /users/42            → read user 42
POST   /users               → create a user
PUT    /users/42            → replace user 42
PATCH  /users/42            → update some fields of user 42
DELETE /users/42            → delete user 42
GET    /users/42/orders     → list user 42's orders
```

Core principles:
- **Resources and URLs:** nouns in the path, actions expressed by the HTTP method.
- **Statelessness:** each request carries everything needed to process it. The server keeps no client session between requests, which makes horizontal scaling easy.
- **Standard HTTP semantics:** status codes, methods, and caching headers mean what HTTP says they mean.
- **Representations:** a resource can be returned in different formats, most often JSON.

| Strengths | Weaknesses |
|---|---|
| Simple and universally understood | **Over-fetching:** endpoints return fixed shapes, often more than the client needs |
| Works in every language, browser, and tool (curl, browsers) | **Under-fetching:** a screen may need several round trips (user, then orders, then items) |
| HTTP caching works out of the box for GET requests | No built-in schema or type checking (OpenAPI adds one) |
| Easy to debug: human-readable JSON | JSON is verbose and slower to parse than binary formats |

**Best for:** public APIs, web and mobile backends, CRUD-style services.

## gRPC

**gRPC** is a remote procedure call (RPC) framework. Instead of resources, it models an API as **functions** a client calls on a server as if they were local. It uses **Protocol Buffers** (protobuf) for the schema and binary encoding, and **HTTP/2** as the transport.

```protobuf
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListOrders (ListOrdersRequest) returns (stream Order);
}

message GetUserRequest {
  int64 id = 1;
}

message User {
  int64 id = 1;
  string name = 2;
  string email = 3;
}
```

From this definition, gRPC generates typed client and server code in many languages.

### Call types

| Type | Shape | Example |
|---|---|---|
| Unary | One request → one response | Get a user |
| Server streaming | One request → stream of responses | Subscribe to price updates |
| Client streaming | Stream of requests → one response | Upload a file in chunks |
| Bidirectional streaming | Both sides stream independently | Chat, real-time collaboration |

| Strengths | Weaknesses |
|---|---|
| Compact binary encoding: smaller payloads, faster parsing than JSON | Browsers can't call gRPC directly; they need gRPC-Web and a proxy |
| Strict, typed contracts with generated code | Binary payloads are hard to read and debug by hand |
| Streaming in both directions | HTTP caching and CDNs don't apply naturally |
| HTTP/2 multiplexing over long-lived connections | Schema changes need discipline (see below) |
| Built-in deadlines, cancellation, and metadata | Some load balancers need L7 support, because many calls share one connection |

Protobuf schemas evolve safely if you follow its rules: add new fields with new numbers, never reuse or renumber a field, and treat all fields as optional. Old and new clients can then talk to each other.

**Best for:** internal service-to-service communication, low-latency and high-throughput systems, polyglot microservices, and streaming.

## GraphQL

**GraphQL** is a query language for APIs. The server publishes a **schema** of types and relationships; the client sends a query describing **exactly the data it wants**, usually to a single endpoint.

```graphql
query {
  user(id: 42) {
    name
    orders(last: 3) {
      id
      total
      items { productName }
    }
  }
}
```

The response mirrors the query's shape, with only the requested fields. Writes are done with **mutations**, and real-time updates with **subscriptions** (usually over WebSockets).

| Strengths | Weaknesses |
|---|---|
| No over- or under-fetching: one request, exactly the needed fields | **HTTP caching is hard:** queries are usually POSTs to one URL |
| Strongly typed schema that clients can introspect | **N+1 queries:** naive resolvers query the database once per item; fixed with batching (the DataLoader pattern) |
| One API serves many clients (web, mobile, partners) with different needs | **Expensive queries:** a client can request deeply nested data; servers need depth limits, complexity scoring, or persisted queries |
| Fields can be added without versioning, and old ones deprecated | More server complexity: resolvers, schema management, query cost analysis |
| Can combine many backend services behind one graph | Errors often come back with status 200 and an `errors` array, which complicates monitoring |

**Best for:** client-facing APIs with many different screens or clients, apps with deeply related data, and aggregating several backend services.

## Comparison

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Model | Resources | Procedures | Graph of types, queried |
| Transport | HTTP/1.1 or later | HTTP/2 | Usually HTTP (subscriptions over WebSocket) |
| Encoding | Usually JSON | Protobuf (binary) | JSON |
| Schema | Optional (OpenAPI) | Required (.proto) | Required (SDL) |
| Who shapes the response | Server | Server | Client |
| Streaming | No (use SSE or WebSocket alongside) | Yes, both directions | Subscriptions |
| HTTP caching | Natural for GET | No | Hard |
| Browser support | Native | Through gRPC-Web | Native |
| Typical use | Public and web APIs | Internal microservices | Client-facing aggregation |

A common combination: **gRPC between internal services**, with **REST or GraphQL at the edge** for browsers, mobile apps, and third parties.

Other styles worth knowing:
- **SOAP:** an older XML-based RPC protocol with strict contracts, still found in enterprise and finance systems.
- **Webhooks:** the server calls the client's URL when an event happens. See [Real-time communication](03-real-time-communication.md).
- **Asynchronous messaging:** services communicate through queues or event streams instead of direct calls. See section 6.

## API design concerns

These apply whichever style you choose.

### Versioning

APIs change, and clients can't all upgrade at once.

| Approach | Example | Notes |
|---|---|---|
| URL path | `/v1/users`, `/v2/users` | Most explicit and common |
| Header | `Accept: application/vnd.example.v2+json` | Keeps URLs clean, but is less visible |
| Query parameter | `/users?version=2` | Simple, but easy to forget |
| Evolve without versions | Only add fields; never remove or change meaning | The norm for GraphQL and protobuf |

The safest rule: **additive changes only**. New optional fields and new endpoints don't break existing clients. Removing or renaming fields, or changing their meaning, does.

### Pagination

Large collections must be returned in pages.

| Method | How it works | Trade-offs |
|---|---|---|
| **Offset** | `?limit=20&offset=40` | Simple, and allows jumping to any page. Slow for deep pages (the database still scans skipped rows), and items shift if data changes between requests. |
| **Cursor (keyset)** | `?limit=20&after=<opaque cursor>`, where the cursor encodes the last item's sort key | Fast at any depth and stable under inserts. Can't jump to an arbitrary page. |

Cursor pagination is the better default for large or frequently changing data, such as feeds and timelines.

### Idempotency

Networks fail, and clients retry. If a `POST /payments` times out, the client can't tell whether the payment happened. Retrying blindly could charge twice.

The fix is an **idempotency key**: the client generates a unique ID per logical operation and sends it with the request (often as an `Idempotency-Key` header). The server stores the key with the result; if the same key arrives again, it returns the stored result instead of repeating the operation.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant DB as Store
    C->>S: POST /payments (Idempotency-Key: abc123)
    S->>DB: key abc123 seen? No → process, save result
    S--xC: response lost (timeout)
    C->>S: retry POST /payments (Idempotency-Key: abc123)
    S->>DB: key abc123 seen? Yes
    S-->>C: return saved result (no second charge)
```

### Errors

Use consistent, machine-readable errors:
- The right status code (for REST) or status (for gRPC).
- A stable error code that clients can branch on, plus a human-readable message.
- Details that help fix the problem, such as which field failed validation.

### Other concerns

- **Authentication and authorization:** API keys, OAuth 2.0 tokens, mTLS (see section 8).
- **Rate limiting:** cap requests per client and return `429 Too Many Requests` with a `Retry-After` header (see section 7).
- **Timeouts and deadlines:** every call should have one, and deadlines should propagate to downstream calls.
- **Backward compatibility:** treat a published API as a promise. Deprecate with notice before removing anything.
- **Documentation:** OpenAPI for REST, `.proto` files for gRPC, and the introspected schema for GraphQL.
