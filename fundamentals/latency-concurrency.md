# 🚀 Concurrency, Processes & Tail Latency Cheat Sheet

## TL;DR

- **Process** = isolated memory, heavy; **thread** = shares memory within a process, light. The Python **GIL** limits threads to I/O-bound work.
- Look at **P99 (tail) latency**, not just the average; the slowest calls dominate fan-out requests.
- Time goes to DNS, TCP/TLS handshakes (50-200ms), network, app and DB.
- Reduce latency: avoid chatty APIs (batch), pool connections, compress/trim payloads (or use gRPC), go async and non-blocking.

## Processes vs. Threads & Concurrency

> **Quick Summary**
> 
> - **Process:** An independent program in execution with its own isolated memory space. Heavy overhead.
> - **Thread:** A lightweight unit of execution within a process. Shares memory space with other threads.
> - **Python GIL (Global Interpreter Lock):** A mutex in CPython that allows only one thread to execute Python bytecode at a time, limiting multi-threading to I/O-bound tasks.

### Process vs. Thread Comparison

| **Feature** | **Process** | **Thread** |
| --- | --- | --- |
| **Memory Space** | Isolated. Each process has its own heap, stack, data, and text segments. | Shared. Threads within the same process share heap, data, and text, but have individual stacks. |
| **Creation & Overhead** | Heavyweight. Creating a process requires OS kernel involvement and memory allocation. | Lightweight. Creating a thread is fast and consumes fewer system resources. |
| **Context Switching** | Expensive. Requires flushing CPU caches and switching memory mapping tables. | Cheap. Only involves switching CPU registers and instruction pointers. |
| **Communication** | Complex. Requires Inter-Process Communication (IPC) like pipes, sockets, or shared memory. | Simple & Fast. Threads can read and write directly to shared memory variables (requires synchronization locks). |
| **Fault Isolation** | High. If a process crashes, it does not affect other processes. | Low. If a thread causes a segmentation fault or memory corruption, it crashes the entire process. |

## System Latency & Performance Engineering

**Core Concept:** At high scale, latency is a core product feature. Slow systems feel broken, and cumulative latency bottlenecks cascade into total system outages.

### 1. Average vs. Tail Latency (P99)

- **Average Latency (P50):** Tells you what the *typical* user experiences, but completely hides outliers.
- **Tail Latency (P99):** Tells you the latency experienced by the *slowest 1%* of requests.
- **Why P99 Matters:** If a page makes 5 backend calls, and each has a 99% chance of being fast, the probability that at least one call hits the slow tail path is $1 - (0.99)\^5 \approx 5\\%$. That means 1 in 20 users experiences a severely laggy page.

### 2. Request Lifecycle (Where Does the Time Go?)

- **Network (DNS & Handshake):** DNS lookup, TCP 3-way handshake, TLS cryptographic handshake (can add 50–200ms before your code even runs).
- **Ingress / API Gateway:** Load balancing, routing, JWT validation, and rate-limiting.
- **Application Compute:** Deserializing JSON, executing business logic, orchestrating downstream calls.
- **Storage / DB I/O:** Disk reads, transaction log writes, lock contention, or slow index lookups.
- **Serialization & Return:** Encoding objects back to JSON/Protocol Buffers and sending packets back over the wire.

### 3. Senior-Level Latency Reduction Playbook

- **Fix "Chatty" APIs:**
  - *Problem:* Making sequential network calls (e.g., fetch user -> fetch orders -> fetch items).
  - *Fix:* Use batching, GraphQL, or composite API endpoints to aggregate data server-side in a single network hop.
- **Implement Connection Pooling:**
  - *Problem:* Opening a new TCP or DB connection for every request introduces massive latency.
  - *Fix:* Maintain a pool of pre-established, open connections ready to be reused instantly.
- **Optimize Payloads & Compression:**
  - *Problem:* Bloated JSON payloads force high serialization/deserialization CPU costs.
  - *Fix:* Use gzip/Brotli HTTP compression, trim unused fields, or switch to binary serialization (gRPC / Protocol Buffers) for internal microservices.
- **Use Async & Non-Blocking I/O:**
  - *Problem:* Threads sitting idle waiting for a DB or external API waste CPU resources.
  - *Fix:* Use asynchronous programming (e.g., Python's `asyncio` or Node.js) to release threads to handle other requests while waiting for I/O to complete.

## Related

- [Python GIL & concurrency](../languages/python/02-scope-gil-concurrency.md)
- [JavaScript event loop](../languages/javascript/07-callbacks-and-event-loop.md)
- [Latency numbers cheat sheet](../quick-reference/latency-and-scale-numbers.md)
