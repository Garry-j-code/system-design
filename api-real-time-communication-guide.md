# API & Real-Time Communication Methods: Complete Reference Guide

A concise, practical handbook covering the six core communication patterns used in modern system design: **REST**, **GraphQL**, **gRPC**, **Long Polling**, **Server-Sent Events (SSE)**, and **WebSockets**.

---

## Quick Decision Matrix

| Method | Direction | Transport / Format | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **REST** | Request → Response | HTTP/1.1+ / JSON | Public APIs, CRUD services, partner integrations |
| **GraphQL** | Request → Response (+ Subscriptions) | HTTP (`POST /graphql`) / JSON | Complex web & mobile UIs, Backend-for-Frontend (BFF) |
| **gRPC** | Unary & Bidirectional Streaming | HTTP/2 / Binary (Protobuf) | High-speed internal microservice-to-microservice calls |
| **Long Polling** | Client-initiated (simulated push) | HTTP / JSON or Text | Low-frequency updates, Amazon SQS consumers, fallbacks |
| **Server-Sent Events (SSE)** | Server → Client (one-way stream) | Persistent HTTP / Text | Live feeds, notifications, LLM token streaming |
| **WebSockets** | Bidirectional (full-duplex) | Upgraded TCP (`ws://`, `wss://`) | Chat apps, multiplayer games, collaborative editing |

---

## 1. REST API (Representational State Transfer)

REST is the industry default for web and public APIs. It models data as **resources** identified by URLs (nouns, e.g., `/orders/123`) and uses **HTTP verbs** to specify the action.

### Core HTTP Verbs

| Verb | Action | Request Body? | Safe? | Idempotent? | Missing Resource Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`GET`** | Read a resource | No | Yes | Yes | `404 Not Found` |
| **`POST`** | Create a new resource | Yes | No | No | Creates new resource (`201 Created`) |
| **`PUT`** | **Replace** entire resource | Yes | No | Yes | Creates it (`201`) if upsert allowed, else `404` |
| **`PATCH`** | **Partially update** fields | Yes | No | Usually No* | `404 Not Found` |
| **`DELETE`** | Remove a resource | Optional | No | Yes | `404 Not Found` (final state still deleted) |

*\*`PATCH` is idempotent if setting a fixed value (`{"status": "shipped"}`), but not if applying a relative change (`{"balance": "+10"}`).*

### Key Concepts
* **`PUT` vs. `PATCH`:** `PUT` replaces the entire object (omitted fields are wiped/nullified). `PATCH` updates only the fields provided.
* **Safe vs. Idempotent:**
  * *Safe* = does not modify server state (`GET`, `HEAD`).
  * *Idempotent* = sending the same request 1 time or 10 times produces the exact same server state (`GET`, `PUT`, `DELETE`). Because `POST` is **not** idempotent, payment/order APIs use **Idempotency Keys** to prevent duplicate charges on retries.
* **Other useful verbs:** `HEAD` (same as `GET` without the response body) and `OPTIONS` (used for CORS preflight checks).

### Pros & Cons
* **Pros:** Universally understood, native browser support, built-in HTTP/CDN caching via unique URLs.
* **Cons:** Can suffer from **over-fetching** (returning unused fields) and **under-fetching** (requiring multiple round trips for nested data).

---

## 2. GraphQL

GraphQL is a query language and server-side runtime that exposes a **single endpoint** (usually `POST /graphql`) and lets the client request the **exact shape of data** it needs in one round trip.

### The 3 Core Building Blocks

#### 1. Schema (Written by Backend)
Defines types (nodes) and relationships (edges) as a strict contract:
```graphql
type User {
  id: ID!
  name: String!
  email: String!
  orders: [Order!]!   # Connects User to Order
}

type Order {
  id: ID!
  total: Float!
  status: String!
}

type Query {
  user(id: ID!): User
}
```
* **Operations:** `Query` (reads), `Mutation` (writes), `Subscription` (real-time over WebSockets).

#### 2. Query (Written by Frontend)
```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    name
    orders {
      total
    }
  }
}
```
The response mirrors the query's exact structure—`email`, `id`, and `status` are omitted.

#### 3. Resolvers (Written by Backend)
Resolvers execute top-down and pass the parent's output into child resolvers via the `parent` argument:
```javascript
const resolvers = {
  Query: {
    user: (parent, args) => db.users.findById(args.id)
  },
  User: {
    // `parent` is the User object returned by Query.user
    orders: (parent, args, context) => context.loaders.ordersByUser.load(parent.id)
  }
};
```
*(Simple scalar fields like `User.name` are handled automatically by GraphQL's default resolver.)*

### Production Essentials
* **Solving the N+1 Problem with DataLoader:** Fetching 50 users and their `orders` can accidentally trigger 1 + 50 DB queries. **DataLoader** collects all 50 IDs in the same event-loop tick and batches them into a single `WHERE user_id IN (...)` query. Always instantiate DataLoaders **per-request in `context`** so data is never leaked across users.
* **GraphQL Codegen:** A build-time CLI tool that reads your schema (and frontend queries) to generate **type contracts on both sides**—typed query hooks/responses on the frontend, and typed resolver signatures on the backend—giving end-to-end compile-time safety.
* **Trade-offs:** Harder HTTP/CDN caching (everything hits `POST /graphql`), and requires query depth/complexity limits to prevent abusive nested queries.

---

## 3. gRPC (gRPC Remote Procedure Call)

gRPC is a high-performance, open-source RPC framework built by Google that lets Service A call a method on Service B across a network as if it were a local function call.

### Core Pillars
1. **Protocol Buffers (Protobuf):** You define service methods and message schemas in a language-neutral `.proto` file. Data is serialized as **compact binary** (much smaller and faster than JSON).
2. **HTTP/2:** Supports **multiplexing** (many concurrent calls over one TCP connection), header compression, and native streaming (**Unary**, **Server Streaming**, **Client Streaming**, and **Bidirectional Streaming**).

### Example `.proto` Contract
```protobuf
syntax = "proto3";

service InventoryService {
  rpc ReserveStock (ItemRequest) returns (ItemResponse);
}

message ItemRequest {
  string item_id = 1;
  int32 quantity = 2;
}

message ItemResponse {
  bool success = 1;
}
```

### The Build & Runtime Workflow (`protoc`)
1. Store the `.proto` file in a **shared repository** (or the server's repo).
2. At **build/development time**, both services run the **`protoc`** compiler on the `.proto` file:
   * **Service A (Client, e.g., C++):** `protoc` generates a **client stub** (`stub->ReserveStock(req)`).
   * **Service B (Server, e.g., Python):** `protoc` generates a **server base class** (or **interface** in Go / **trait** in Rust).
3. In Service B, you **inherit/implement** the generated server class in a separate file (never edit generated files directly) and put your business logic inside it.
4. At **runtime**, Service A's C++ stub serializes the request to Protobuf binary and sends it over HTTP/2 to Service B's Python server—complete language independence with strict type safety.

### Pros & Cons
* **Pros:** Extremely low latency, small binary payloads, strict cross-language contracts, native streaming, built-in deadlines/cancellation.
* **Cons:** Not human-readable without tooling; limited native browser support (requires a proxy like gRPC-Web).

---

## 4. Long Polling

Long polling simulates real-time server push over standard HTTP without needing protocol upgrades.

### How It Works
1. Client sends an HTTP request: `GET /messages?since=104`.
2. If no new data exists, the server **holds the connection open** instead of replying immediately.
3. When new data arrives (or a server timeout, e.g., 30s, expires), the server sends the response and closes the request.
4. Client immediately sends a new HTTP request to wait for the next event.

### Handling Server Failures & Timeouts
* **Client-side timeout:** Set slightly longer than the server's hold time (e.g., 35s client timeout vs. 30s server timeout) to detect silent network drops / half-open TCP connections.
* **Exponential backoff with jitter:** On errors (`502`, `504`, timeout), wait progressively longer (1s → 2s → 4s + random jitter) before reconnecting to avoid a thundering herd.
* **Cursor/offset tracking:** Pass `?since=<last_id>` on every request so events aren't missed during the brief reconnect gap.

**Real-world example:** **Amazon SQS** uses long polling (`WaitTimeSeconds` up to 20s) so workers don't waste money and CPU hammering the queue with empty requests.

---

## 5. Server-Sent Events (SSE)

SSE is a lightweight, standard HTTP mechanism for **one-way, continuous streaming from the server to the client**.

### How It Works
1. Client opens a persistent HTTP connection using the browser's native `EventSource` API (e.g., `new EventSource('/stream')`).
2. Server responds with the header `Content-Type: text/event-stream` and keeps the HTTP connection open.
3. Whenever new data is ready, the server writes plain-text chunks formatted with `data:` lines:
   ```text
   id: 42
   event: price_update
   data: {"symbol": "AAPL", "price": 215.40}

   ```
4. If the connection drops, the browser's `EventSource` **automatically reconnects** and sends a `Last-Event-ID` header so the server can resume from where it left off.

### Pros & Cons
* **Pros:** Simpler than WebSockets, works over plain HTTP/2, automatic reconnection and event IDs built in, firewall-friendly.
* **Cons:** Strictly **one-way** (server → client only); text-only (binary must be base64-encoded).
* **Best for:** LLM token streaming (like ChatGPT/Gemini responses), live news/stock tickers, real-time notifications.

---

## 6. WebSockets

WebSockets (`ws://` / `wss://`) provide a **persistent, full-duplex (two-way)** communication channel over a single TCP connection with minimal framing overhead (2–14 bytes per message).

### How a Connection Is Made (The HTTP Upgrade Handshake)
1. **TCP/TLS Setup:** Client opens a normal TCP (and TLS for `wss://`) connection.
2. **Client sends HTTP `Upgrade` request:**
   ```http
   GET /chat HTTP/1.1
   Host: example.com
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
   Sec-WebSocket-Version: 13
   ```
3. **Server responds with `101 Switching Protocols`:**
   ```http
   HTTP/1.1 101 Switching Protocols
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
   ```
4. **Full-Duplex Frames:** HTTP ends. Both client and server can now push text or binary frames independently at any time until either side sends a **Close frame**.

### Production Nuances
* **Heartbeats (`Ping` / `Pong`):** Servers periodically send `Ping` control frames; if a client fails to reply with `Pong`, the server terminates the dead/half-open socket.
* **Stateful Horizontal Scaling:** Because each user holds an open socket to a specific server instance, routing a message from User A (on Server 1) to User B (on Server 2) requires a shared pub/sub backplane like **Redis Pub/Sub** or **Kafka**.

---

## The Modern Hybrid Architecture

Large-scale production systems rarely pick just one protocol—they combine them by layer:

1. **External / Public APIs → REST** (universal compatibility, CDN caching).
2. **Complex Web & Mobile Frontends → GraphQL** (single round trip, no over-fetching, typed via Codegen).
3. **Internal Microservices → gRPC** (fast binary Protobuf over HTTP/2, strict `.proto` contracts).
4. **Real-Time Features → SSE** (for one-way server streams) or **WebSockets** (for low-latency two-way interactivity).
