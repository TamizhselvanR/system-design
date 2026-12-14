# ⚖️ Load Balancing & API Gateways Cheat Sheet

## TL;DR

- Algorithms: round robin, weighted, least connections, IP hash, least response time, resource-based, geographic, consistent hashing.
- **Consistent hashing** keeps the same client on the same node and remaps few keys when the pool changes.
- An **API gateway** is the single front door: routing, SSL termination, JWT/API-key checks, rate limiting, response aggregation. Keep business logic out of it.
- Typical flow: external L4/L7 load balancer → gateways → service registry → backend servers.
- **L4** routes by IP/port (fast); **L7** inspects URLs, headers, cookies.

**Contents**

- [Load Balancing Algorithms](#load-balancing-algorithms)
- [Consistent Hashing](#consistent-hashing)
- [API Gateways](#api-gateways)
- [Layer 4 vs 7](#layer-4-vs-7)

## Load Balancing Algorithms

Strategies to distribute incoming network traffic across multiple backend servers to ensure reliability and performance.

- **Round Robin:** Distributes requests sequentially across servers in rotation.
- **Weighted Round Robin:** Assigns capacity-based weights; servers with higher weights get more requests.
- **Least Connections:** Routes traffic to the server with the fewest active connections.
- **Weighted Least Connections:** Combines current active connections with server capacity weights.
- **Least Response Time:** Targets the server with the fastest response time and fewest connections.
- **IP Hash:** Uses the client's IP address to route to the same server, ensuring session persistence.
- **Random:** Distributes requests randomly; simple but potentially uneven.
- **Least Bandwidth:** Routes to the server currently serving the least traffic in Mbps.
- **Resource-Based (Adaptive):** Monitors real-time server resources (CPU, RAM) to route to the least loaded instance.
- **Consistent Hashing:** Hashes a key (user ID, IP, headers) onto a ring so the same client always reaches the same server, and adding/removing a server only remaps a small fraction of keys. See below.
- **Geographic:** Routes users to the data center physically closest to them to reduce latency.

## Consistent Hashing

Plain `hash(key) % N` remaps nearly *all* keys when a server is added or removed, causing cache stampedes. Consistent hashing places servers and keys on a ring ($0$ to $2^{32}-1$), assigns each key to the first server clockwise, and uses **virtual nodes** to even out load. Adding or removing a node remaps only about $K/N$ keys. Used by caching clusters (Redis/Memcached) and NoSQL stores (Cassandra, DynamoDB).

Full explanation, vnode math, add/remove walkthrough, code sketch and interview Q&A: [Consistent Hashing](consistent-hashing.md). Using it for gateway routing: [see below](#advanced-load-balancing-consistent-hashing).

## API Gateways

An API Gateway is the **single entry point ("front door")** for all client requests entering a microservices architecture. It decouples the client from knowing the exact IP/locations of your backend services.

**Key Responsibilities:**

- **Routing:** Forwarding `/payments` to the Payment Service.
- **Security:** SSL termination, validating JWTs/API Keys.
- **Protection:** Rate limiting and throttling.
- **Response Aggregation:** (BFF Pattern) Hitting 3 microservices and merging the responses into one payload for the client.

**Anti-Pattern:**

- **Never put business logic in the Gateway.** Keep it thin and generic.

### The Golden Architecture Flow

This is the standard approach for a highly scalable, modern backend:

1. **Client:** Makes a request to `api.myapp.com`.
2. **External Load Balancer (Layer 4/7):** Receives the massive public traffic wave and distributes it across a cluster of identical API Gateways.
3. **API Gateway (e.g., NGINX, Kong):** Validates security and limits. It then acts as an **Internal Load Balancer**. Instead of sending traffic to another standalone load balancer, it queries a **Service Registry** to find the IPs of the target backend servers (e.g., 5 User Service servers).
4. **Backend Servers:** The Gateway connects directly to the chosen server to execute the request.

### Advanced Load Balancing: Consistent Hashing

Instead of standard "Round Robin" (which cycles evenly through servers), the API Gateway can use **Consistent Hashing** to pick the backend server (how the ring works: [Consistent Hashing](consistent-hashing.md)).

- **How it Works:** The Gateway hashes a specific attribute (like `User-ID`, `IP Address`, or `Session-ID`) to determine the routing.
- **The Result:** User A will *always* be routed to Server #3. User B will *always* be routed to Server #1.
- **When to Use It:**
  - **Local Caching:** Keeping a user pinned to a server that already has their heavy data cached in RAM.
  - **Stateful Connections:** WebSockets for live chat or real-time gaming where the active session lives on a specific node.
  - **Scaling Gracefully:** When a new server is added to the cluster, consistent hashing ensures only a tiny fraction of users are reassigned, preventing a total cache wipeout.

## Layer 4 vs 7

- **Layer 4 (Transport):** Fast and basic. Routes based only on IP and Port without looking at the actual data.
- **Layer 7 (Application):** Smart and content-aware. Inspects URLs, headers, and cookies to make advanced routing decisions.

Algorithms: see [Load Balancing Algorithms](#load-balancing-algorithms) at the top of this file.
