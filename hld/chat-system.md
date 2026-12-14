# 💬 Chat System (WhatsApp) - System Design

> ℹ️ Aligned to the Hello Interview breakdown: [Design WhatsApp](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp). Scope, numbers and technology choices follow that page.
> 💡 Blocks marked **Note (my addition)** are ideas I judged better than or on par with the source; everything else mirrors it.

## TL;DR

- **What:** Real-time chat for 1:1 and group chats (2 to 100 users) with offline delivery for 30 days and media.
- **Components:** L4 load balancer, Chat Servers holding WebSockets, sharded Redis Pub/Sub, DynamoDB (Chat, ChatParticipant, Message, Inbox, Clients), blob storage with pre-signed URLs.
- **Hard problem 1, billions of connections:** a recipient may be connected to any chat server, so route with **Redis Pub/Sub sharded by user ID** (chat-level channels for large groups).
- **Hard problem 2, no lost messages:** Pub/Sub is at-most-once, so write the message to the recipient's **Inbox first**; the client acks, then the Inbox entry is deleted.
- **Hard problem 3, dead connections and gaps:** application heartbeats every 10-30 s and per-user sequence numbers piggybacked on heartbeats.

## Table of Contents

1. [Requirements & Scope](#1-requirements--scope)
2. [Capacity & Scale Estimations](#2-capacity--scale-estimations)
3. [Core Entities & Data Model](#3-core-entities--data-model)
4. [API Design](#4-api-design)
5. [Architecture & Diagrams](#5-architecture--diagrams)
6. [Core Flows](#6-core-flows)
7. [Deep Dives, Fault Tolerance & Scale](#7-deep-dives-fault-tolerance--scale)
8. [Trade-off Matrix](#8-trade-off-matrix)

---

## 1. Requirements & Scope

### Functional (core)
- Group chats with **up to 100 participants**.
- Send and receive messages.
- Receive messages sent while offline, for **up to 30 days**.
- Send and receive media.

### Non-Functional
- **Low latency (< 500 ms)** for available users.
- **Guaranteed deliverability.**
- Scale to **billions of users** with high throughput.
- Store messages on central servers **only as long as needed**.
- Resilience to individual component failures.

### Out of Scope
- Audio/video calls, business interactions, registration and profile management.

---

## 2. Capacity & Scale Estimations

| Metric | Calculation | Result |
| :--- | :--- | :--- |
| Active users | assumption from the source | **200M** |
| Messages/day | 200M × 20 | **4B/day** |
| Avg message QPS | 4B / 86,400 | **≈ 40K/s** |
| Writes with group fan-out and Inbox copies | 40K × avg recipients | **≈ 100K writes/s** (DynamoDB scales horizontally) |
| Kafka-topic-per-user (rejected) | ~50 KB overhead per topic × 1B users | **~50 TB** of overhead |
| Devices per account | product limit | **~3 clients** |
| Retention | inbox and media TTL | **30 days** |

---

## 3. Core Entities & Data Model

**Entities:** Users, Chats (2 to 100 users), Messages, Clients (one user may have several devices).

### DynamoDB tables
```
Chat              PK: chatId                       attrs: name, createdAt
ChatParticipant   PK: chatId   SK: participantId   GSI: participantId -> chatId   (find a user's chats)
Message           PK: messageId                    attrs: chatId, senderId, body/media_ref, createdAt
Inbox             PK: clientId (per device)  SK: messageId   TTL: 30 days   (undelivered messages)
Clients           PK: userId   SK: clientId        (max ~3 per user)
```
Media metadata is stored in the message as an opaque reference; blobs live in object storage with a 30-day TTL. See [DynamoDB](../databases/dynamodb.md).

### Redis
- Sharded Pub/Sub: one channel per connected user (`user:{userId}`); large chats use a chat-level channel.
- `INCR` counters for sequence numbers.

---

## 4. API Design

Transport: **bidirectional WebSocket over TLS** (not REST), because messages flow often in both directions. The recipient acks each delivered command so the server knows when delivery is complete.

### Client → server
- `createChat(participants[], name)` → chat id.
- `sendMessage(chatId, message, attachments?)` → `SUCCESS | FAILURE` with a message id.
- `createAttachment(...)` → later replaced by a request for an upload target (pre-signed URL).
- `modifyChatParticipants(chatId, userId, ADD | REMOVE)`.

### Server → client
- `chatUpdate`, `newMessage`.

Example frames:
```json
{ "type": "sendMessage", "chatId": "c_9981", "message": "hello", "attachments": [] }
{ "type": "newMessage", "chatId": "c_9981", "messageId": "m_1901", "senderId": "u_42", "body": "hello", "ts": 1762081200 }
{ "type": "ack", "messageId": "m_1901" }
```

> 💡 **Note (my addition):** include a client-generated `clientMsgId` in `sendMessage` and dedupe on `(chatId, clientMsgId)`. A client that retries after a lost reply then never creates a duplicate message. Complements the source's ack-based design without changing it.

---

## 5. Architecture & Diagrams

> The source page's final "Adding clients" diagram is not stored in this repo. Its labels match this flowchart: Client over WebSocket → **L4 Load Balancer** → **Chat Server** → Database tables **Chat, ChatParticipant, Messages, Inbox, Clients**, with **Redis Pub/Sub** linking Chat Servers to each other's clients. The blob-storage path comes from the separate "Use Presigned URLs" diagram on the same page.

```mermaid
flowchart LR
    A[Sender Client] -- "WebSocket / TLS" --> LB["L4 Load Balancer"]
    B[Recipient Client]

    subgraph CHAT["Chat servers (scaled horizontally)"]
        direction TB
        CS1[Chat Server 1]
        CS2[Chat Server 2]
    end

    LB --> CS1
    LB --> CS2
    CS1 --> DB[("Database (DynamoDB)<br/>Chat, ChatParticipant,<br/>Messages, Inbox, Clients")]
    CS2 --> DB
    CS1 -- "publish to user channel" --> PS[("Redis Pub/Sub<br/>sharded")]
    PS -- "subscribed channel" --> CS2
    CS2 -- "WebSocket / TLS" --> B

    A -- "pre-signed upload" --> S3[("Blob storage, 30-day TTL<br/>(separate diagram in source)")]
    B -- "pre-signed download" --> S3
```

Background: [networking](../fundamentals/networking.md), [load balancing & gateways](../fundamentals/load-balancing-gateways.md), [message queues](../fundamentals/message-queues.md).

---

## 6. Core Flows

### Flow 1: Create a chat
Client sends `createChat` over the WebSocket → Chat Server writes the **Chat** row and **ChatParticipant** rows to DynamoDB → returns the chat id. The GSI (participantId → chatId) lists a user's chats.

### Flow 2: Send a message
1. Sender client `sendMessage`.
2. Chat Server writes the message to the **Message** table and one **Inbox** entry per recipient client (durable first), returns SUCCESS to the sender.
3. Chat Server publishes the message to each recipient's Pub/Sub channel. Whichever chat server holds that recipient's WebSocket (subscribed to the channel) pushes `newMessage`.
4. The recipient client acks; the Inbox entry is deleted.

### Flow 3: Offline recipient
No server is subscribed, so the message simply stays in the Inbox. When the client connects it drains its Inbox (up to the 30-day TTL) and acks each message.

### Flow 4: Media
Client asks for an upload target → uploads directly to blob storage via a **pre-signed URL** → sends the blob URL as an opaque reference in `sendMessage`. Recipients download via a pre-signed URL. Blobs expire after 30 days.

### Flow 5: Multiple devices
Fan out to every client of a user; each client has its own Inbox. Limit about 3 clients per account.

---

## 7. Deep Dives, Fault Tolerance & Scale

### 7.1 Scaling to billions of connections
Naive horizontal scaling fails: the server that accepts a message may not hold connections to every recipient.
- **Kafka topic per user:** rejected, ~50 KB overhead per topic (~50 TB for 1B users).
- **Consistent hashing of chat servers** (registry in ZooKeeper/etcd): works, but complicates connection migration and scaling.
- **Chosen: Redis Pub/Sub.** Each chat server subscribes to channels for its connected users. Messages are published to the recipient's channel. Pub/Sub is **at-most-once**, so durability comes from the Inbox written first. Redis is sharded by user ID.
- **Partitioning:** partition by user for mostly 1:1 traffic; above roughly **25 users** in a chat, use **chat-level channels**, a hybrid adaptive approach.

### 7.2 Multiple devices
Clients table keyed by user; Inbox per client; fan out to all clients; cap at about 3.

### 7.3 Dead WebSocket connections
TCP keepalive takes minutes, too slow. Use **application-level heartbeats every 10-30 s** with a ~5 s pong timeout, detecting dead connections within ~15 s. Server-side ack timeouts with retries are a good fallback.

### 7.4 Pub/Sub message loss
- Periodic client polling (good).
- Per-chat sequence numbers with gap detection (Redis `INCR`), though gaps only show when the next message arrives.
- **Best:** a per-user global sequence number piggybacked on heartbeats, with polling as a backstop.

### 7.5 Ordering
Strict ordering is not guaranteed. Chat servers stamp messages with NTP-synced receive times; clients display in that order, accepting occasional "pop-in".

> 💡 **Note (my addition, on par):** if strict order matters, assign a per-chat sequence number with `INCR seq:{chatId}` at write time and sort by it. It costs one Redis call per message and a hot key for very active chats, which is why the source's timestamps are a reasonable default for chats this size (≤ 100 users).

### 7.6 Last seen
Writing on every heartbeat causes massive write amplification. **Store only the last disconnect time per user**, with conditional writes so older timestamps never overwrite newer ones. Clients ask via Pub/Sub: if the target is connected the answer is "online", otherwise show the last disconnect time.

### 7.7 Push notifications for offline users
> 💡 **Note (my addition):** for a backgrounded app with no socket, also send a content-free push via APNs/FCM so the user knows to reconnect and drain the Inbox. The source scopes this out; it is a small, low-risk addition.

### 7.8 Security and limits
TLS on all connections; short-lived credentials for pre-signed URLs; rate limit senders per [rate limiting](../fundamentals/rate-limiting.md). See [security & auth](../fundamentals/security-auth.md).

---

## 8. Trade-off Matrix

| Decision | Chosen | Alternatives | Why alternatives lose |
| :--- | :--- | :--- | :--- |
| Client transport | **WebSocket over TLS** | Long polling, REST | Messages flow both ways often; polling adds latency and wasted requests. |
| Load balancer | **L4** | L7 | WebSockets need no L7 routing features; L4 is cheaper and faster. |
| Cross-server routing | **Sharded Redis Pub/Sub** | Kafka topic per user; consistent-hashed chat servers | Per-user Kafka topics cost ~50 TB overhead; consistent hashing makes connection migration and scaling hard. |
| Durability | **Inbox written before delivery** | Pub/Sub alone | Pub/Sub is at-most-once; Inbox makes delivery guaranteed. |
| Storage | **DynamoDB** with TTL | Postgres, Cassandra | ~100K writes/s with simple key access; TTL handles the 30-day expiry natively. |
| Media | **Pre-signed URLs to blob storage** | Blobs in DB; proxy through chat servers | DB blobs are slow and costly; proxying wastes chat-server bandwidth. |
| Liveness | **App heartbeats (10-30 s)** | TCP keepalive | Keepalive takes minutes to notice a dead peer. |
