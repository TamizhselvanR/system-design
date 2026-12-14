# 🌐 Networking Fundamentals & Protocols Cheat Sheet

## TL;DR

- HTTPS = HTTP over **TLS** (port 443); TLS 1.3 needs one round trip (1-RTT) before data flows.
- **gRPC** (HTTP/2 + Protocol Buffers) is fast and typed, but harder to debug and needs L7 or client-side load balancing.
- **WebSockets** = full-duplex, no auto-reconnect; **SSE** = server-to-client text stream with auto-reconnect.
- **CDNs** cache content at edge nodes near users; know how to purge or invalidate.
- **JWT**: signed, not encrypted; validate at the gateway and pass trusted headers downstream.

**Contents**

- [HTTP vs. HTTPS & The TLS Handshake](#http-vs-https--the-tls-handshake)
- [gRPC & Protocol Buffers](#grpc--protocol-buffers)
- [Real-Time Communication: WebSockets vs. SSE](#real-time-communication-websockets-vs-sse)
- [Content Delivery Networks (CDNs) & Edge Computing](#content-delivery-networks-cdns--edge-computing)
- [HMAC: Why Need HMAC When We Have HTTPS?](#hmac-why-need-hmac-when-we-have-https)
- [REST API Semantics](#rest-api-semantics)
- [JWT (JSON Web Tokens) Authentication](#jwt-json-web-tokens-authentication)
- [JWT Offloading at the API Gateway](#jwt-offloading-at-the-api-gateway)

## HTTP vs. HTTPS & The TLS Handshake

- **HTTP (HyperText Transfer Protocol):** Sends data in plaintext over port 80. Vulnerable to interception, eavesdropping, and tampering.
- **HTTPS (HTTP Secure):** HTTP wrapped in **TLS (Transport Layer Security)** over port 443. Provides encryption, integrity, and authenticity.

### How the TLS Handshake Works (TLS 1.3)

The TLS handshake establishes a secure, encrypted communication channel *before* any HTTP data is sent. Optimized to **1-RTT (Round Trip Time)** in modern TLS 1.3:

1. **Client Hello:** The client sends a hello message with its supported cryptographic algorithms (ciphers) and a random number.
2. **Server Hello & Certificate:** The server responds, selects a cipher, and sends its **Digital Certificate** (containing its public key) issued by a trusted Certificate Authority (CA).
3. **Key Exchange & Authentication:**
   - The client verifies the server’s certificate against its local trusted root CAs.
   - Both sides perform an asymmetric key exchange (like ECDHE) to compute a **shared secret** without ever sending it over the wire.
4. **Finished:** Both sides derive fast **symmetric session keys** from the shared secret and confirm that encryption is active. All subsequent HTTP traffic is encrypted using these symmetric keys.

HTTPS is the non-negotiable standard for web engineering. By layering TLS 1.3 over TCP, it guarantees confidentiality via symmetric encryption, integrity via cryptographic hashing, and authenticity via CA-signed certificates—all while minimizing handshake latency to a single round trip.

## gRPC & Protocol Buffers

- **What it is:** A high-performance, open-source Remote Procedure Call (RPC) framework developed by Google for low-latency, high-throughput microservice communication.
- **Protocol Buffers (Protobuf):** Uses `.proto` files to serialize data into a compact, typed binary format rather than bulky JSON. Fields are identified by unique integer tags, ensuring seamless backward and forward compatibility as long as existing tags are never changed or reused.
- **Built on HTTP/2:** Leverages binary framing and **multiplexing**, allowing multiple concurrent requests and responses to flow over a *single* long-lived TCP connection without head-of-line blocking.
- **Four Streaming Types:** Supports Unary, Server Streaming, Client Streaming, and Full-Duplex Bidirectional Streaming natively.

*(Note: Questions regarding why gRPC is faster and how schema compatibility works are already detailed in the core explanation above and omitted here.)*

### Advanced Interview Questions & Answers (Uncovered Topics)

#### 1. What are the main disadvantages or trade-offs of using gRPC compared to REST?

- **Answer:**
  - **Not Human-Readable:** Protobuf is binary, making debugging via browser network tools impossible without specialized proxies or reflection tools.
  - **Browser Support Limitations:** Browsers cannot natively speak the raw HTTP/2 framing required by gRPC without using an intermediate proxy layer like **gRPC-Web**.
  - **Tight Coupling:** Sharing `.proto` contract files creates a tighter dependency between microservices compared to decoupled JSON REST schemas.

#### 2. When would you choose gRPC over REST, and vice-versa?

- **Answer:**
  - **Choose gRPC for:** Internal microservice-to-microservice communication requiring maximum throughput, strict contract safety, and advanced real-time streaming patterns.
  - **Choose REST for:** Public-facing APIs consumed by external third-party developers, browsers, or mobile clients where human readability, ecosystem tooling, and standard HTTP caching are critical.

#### 3. How does gRPC handle connection management and load balancing, and why do traditional L4 load balancers fail?

- **Answer:**
  - Because gRPC maintains a single, persistent HTTP/2 connection, traditional Layer 4 (TCP) load balancers fail because they distribute *connections* rather than individual *requests* (all subsequent RPC calls would pin to the same single backend pod).
  - To solve this, gRPC requires **client-side load balancing** or specialized Layer 7 proxies (like Envoy or Linkerd) that can inspect HTTP/2 frames and route individual RPC calls dynamically.

## Real-Time Communication: WebSockets vs. SSE

**Core Concept:** Standard HTTP polling is inefficient for real-time data. WebSockets and Server-Sent Events (SSE) maintain persistent client-server connections, but serve fundamentally different architectural needs.

### 1. WebSockets (The Two-Way Street)

- **The Concept:** A full-duplex, bi-directional communication channel over a single, long-lived TCP connection.
- **Pros:** Extremely low latency. Supports both text and binary data (audio/video).
- **Cons:** Harder to scale (requires custom load balancer configs to keep connections alive) and lacks built-in auto-reconnect (you must write the retry logic).
- **Implementation Note:** Uses `ws://` or `wss://` protocol via `new WebSocket()`.

### 2. Server-Sent Events / SSE (The Broadcast Tower)

- **The Concept:** A uni-directional stream (Server $\rightarrow$ Client) over a standard, long-lived HTTP connection.
- **Pros:** Very easy to scale (standard HTTP), bypasses strict firewalls, and the browser natively handles automatic reconnections.
- **Cons:** The client cannot push messages back through the stream (must use standard REST API POSTs); only supports UTF-8 text (no binary).
- **Implementation Note:** Uses standard `https://` protocol via `new EventSource()`.

### 3. Comparison & Use Cases

| **Feature** | **WebSockets** | **Server-Sent Events (SSE)** |
| --- | --- | --- |
| **Direction** | Bi-directional (Client $\leftrightarrow$ Server) | Uni-directional (Server $\rightarrow$ Client) |
| **Data Format** | Text & Binary | Text only (UTF-8) |
| **Auto-Reconnect** | No (Requires custom app logic) | Yes (Handled natively by browser) |
| **Best Used For** | Rapid, high-frequency back-and-forth communication. | Read-only dashboards and live event streams. |
| **Classic Examples** | Multiplayer gaming, Live Chat (WhatsApp/Discord), Google Docs collaboration, High-Frequency Trading. | Stock market tickers, Sports scores, Social media feeds, CI/CD live deployment logs. |

### 4. Client-Side API TL;DR

- **WebSocket:** Requires explicit event handlers for receiving (`onmessage`), sending (`send()`), and handling disconnects (`onclose`) to build custom retry logic.
- **SSE (`EventSource`):** Stripped down and simple. You just listen (`onmessage` or custom event listeners). There is no `send()` method, and the browser handles reconnects automatically if the server drops.

## Content Delivery Networks (CDNs) & Edge Computing

- **What it is:** A geographically distributed network of proxy servers (edge nodes) designed to cache content closer to end-users, minimizing latency and offloading traffic from origin servers.
- **Edge Caching & Control:** Controlled via HTTP headers (`Cache-Control`, `stale-while-revalidate`, `ETag`, `CDN-Cache-Control`) to dictate how long resources stay valid at the edge before revalidating.
- **Origin Shielding:** An intermediate caching layer positioned directly in front of the origin server to absorb cache misses and prevent cache stampedes from distributed edge nodes.
- **Edge Computing:** Running serverless code (e.g., Cloudflare Workers, AWS Lambda@Edge) directly at the CDN edge to handle routing, authentication, A/B testing, and dynamic content manipulation before reaching the origin.

*(Note: Basic definition and high-level use cases are covered in the initial network roadmap above.)*

### Advanced Interview Questions & Answers

#### 1. How do you handle real-time cache invalidation or cache purging across a global CDN network with thousands of edge nodes?

- **Answer:**
  - **Purge by URL / Tag:** Most CDNs allow explicit invalidation (purging) via API calls. However, global purges can take seconds to propagate.
  - **Versioning / Content Hashing (Best Practice):** Instead of purging, bake a content hash or version into the asset filename (e.g., `app.v2.8.4.js`). When code changes, the URL changes, forcing edge nodes to fetch the fresh asset instantly while old links safely stay cached.
  - **Stale-While-Revalidate:** Use headers like `Cache-Control: max-age=60, stale-while-revalidate=300`. The CDN serves the stale version instantly while asynchronously fetching a fresh copy in the background, balancing speed and freshness.

#### 2. What is "Origin Shielding" and what specific production failure mode does it prevent?

- **Answer:**
  - **The Problem:** Without shielding, if a popular cache key expires globally, thousands of edge nodes simultaneously experience a cache miss and hammer the origin server at the exact same millisecond (a massive cache stampede/thundering herd), taking down the database.
  - **The Solution (Origin Shielding):** A designated regional caching proxy sits between the CDN edge nodes and the origin. When edge nodes miss, they query the Origin Shield instead of the origin server. The shield aggregates requests, hitting the origin *only once*, and shares that single response with all requesting edge nodes.

#### 3. How do modern Edge Computing platforms (like Cloudflare Workers or AWS Lambda@Edge) change traditional system design?

- **Answer:**
  - They shift logic away from centralized cloud data centers to the closest point of presence (PoP) to the user (often sub-10ms away).
  - **Use Cases:** Performing JWT authentication, geo-based redirection, bot mitigation, and server-side rendering (SSR) modifications at the network edge before the request ever touches your application servers, saving infrastructure cost and latency.

---

## HMAC: Why Need HMAC When We Have HTTPS?

A common trap in system design interviews is confusing **transport security** (protecting data while it moves) with **application authentication** (knowing *who* sent the data).

> **Analogy:**
> 
> - **HTTPS is the armored delivery truck:** It guarantees that nobody can intercept the truck on the highway, peek inside, or alter the packages in transit.
> - **HMAC is the ID badge of the driver:** The armored truck will gladly deliver a package from *anybody* who hires it. HTTPS ensures the package arrives safely, but it doesn't care if a fraudster put the package in the truck.

### Why HTTPS Alone Fails for Webhooks

Webhook endpoints are public URLs on the internet so Stripe, PayPal, and Adyen can send notifications. Anyone can open an encrypted HTTPS connection to your server and send fake payment events.

- **HTTPS/TLS** protects against **Eavesdropping and Tampering in transit** (Man-in-the-Middle attacks).
- **HMAC** protects against **Spoofing and Forgery** (proving identity at the application boundary via a shared secret).

---

## REST API Semantics

REST semantics revolve around treating data as **Resources** (nouns) and using standard **HTTP Methods** (verbs) to perform actions on them.

### Safe vs. Idempotent HTTP Methods

**Safe** = read-only. **Idempotent** = repeating the request leaves the server in the same state as sending it once. `GET`, `PUT` and `DELETE` are idempotent; `POST` is not; `PATCH` depends. Only `GET` is safe.

Full table with best practices: [API Design: HTTP Methods, Safety, and Idempotency](api-design.md#2-http-methods-safety-and-idempotency). To make `POST` safe to retry: [Idempotency Keys](idempotency-distributed-transactions.md#1-idempotency-keys).

### HTTP Status Codes

- **2xx:** `200 OK`, `201 Created` (with `Location` header), `204 No Content`
- **3xx:** `301 Moved Permanently`, `304 Not Modified`
- **4xx:** `400 Bad Request`, `401 Unauthorized` (unauthenticated), `403 Forbidden` (authenticated, but lacking permissions), `404 Not Found`, `409 Conflict`
- **5xx:** `500 Internal Server Error`, `503 Service Unavailable`

---

## JWT (JSON Web Tokens) Authentication

A JWT is `header.payload.signature`. The payload is Base64-encoded, **not encrypted**. Backends verify the signature locally with the issuer's public keys (JWKS), so no call to the identity provider is needed per request.

Token anatomy, the Keycloak/OIDC Authorization Code flow, JWKS caching, token lifespans and revocation trade-offs: [Security & Auth: Keycloak JWT Authentication](security-auth.md#keycloak-jwt-authentication).

---

## JWT Offloading at the API Gateway

Validating JWTs at the API Gateway is the industry-standard pattern for microservices:

1. **CPU Savings:** Offloads intensive cryptographic operations from application nodes to high-performance C/Rust-based proxies (Envoy/Kong/Nginx).
2. **Centralized Enforcement:** Prevents individual microservices from missing claim checks (like `exp`).
3. **Identity Propagation (Header Enrichment):**
   - Gateway cryptographically validates the token.
   - Gateway decodes payload and injects trusted internal header: `X-User-ID: 123` or `X-Merchant-ID: merch_99`.
   - Gateway strips the original token before forwarding traffic to internal microservices.
   - **Security Rule:** Internal services must accept traffic *only* from the Gateway's internal private IP to prevent header spoofing from public internet clients.

## Related

- [CDN deep dive](cdn.md)
- [Load balancing & gateways](load-balancing-gateways.md)
