# 🎟️ Ticket Booking (Ticketmaster) - System Design

> ℹ️ Aligned to the Hello Interview breakdown: [Design Ticketmaster](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster). Scope, numbers and technology choices follow that page.
> 💡 Blocks marked **Note (my addition)** are ideas I judged better than or on par with the source; everything else mirrors it.

## TL;DR

- **What:** Users browse and search events, see a seat map, reserve seats and pay, with no seat ever sold twice, even when 10M users hit one on-sale.
- **Components:** API Gateway, Event Service, Search Service (Elasticsearch fed by CDC), Booking Service, Redis (seat locks, waiting queue, caches), PostgreSQL (source of truth), Stripe (payments + webhooks), CDN.
- **Hard problem 1, no double booking during checkout:** reserve the seat with a Redis lock (`SET key user NX EX 600`, 10 min TTL); the database stays the source of truth and uses OCC / row locks as the last line of defence.
- **Hard problem 2, 10M users on one event:** cache the read path, scale stateless services horizontally, and put a **virtual waiting room** (Redis sorted set + SSE) in front of booking.
- **Hard problem 3, search under 500 ms:** Elasticsearch (inverted index, fuzzy match) synced from PostgreSQL via CDC, plus result caching and CDN edge caching.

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
- Users can **view events**.
- Users can **search** events.
- Users can **book tickets** to events.

### Non-Functional
- **Availability** for search and viewing; **consistency** for booking (no double booking).
- Scale to popular events: the stated example is **10 million users on one event**.
- Search latency **< 500 ms**.
- Read-heavy: about **100:1** reads to writes.

### Out of Scope
- Viewing past bookings, admins adding events, dynamic pricing; GDPR, regular backups, CI/CD.

---

## 2. Capacity & Scale Estimations

The source gives ratios rather than a full table; these are the numbers to say out loud.

| Metric | Value | Consequence |
| :--- | :--- | :--- |
| Read : write | ~100 : 1 | Cache the view path; the DB write path is small |
| Concurrent users on one hot event | up to **10M** | One event is one hot inventory pool: sharding by event does not spread it. Needs a waiting room |
| Search latency target | < 500 ms | `LIKE '%term%'` full scans are out; use a search index |
| Reservation hold | 10 min | Tickets are locked for the checkout window only |

> 💡 **Note (my addition, on par):** a seat map for a 60,000-seat stadium is ~60K ticket rows per event (one per seat). Ticket storage is tiny (a few MB per event); the problem is **contention**, not volume.

---

## 3. Core Entities & Data Model

**Entities:** Event, User, Performer, Venue, Ticket, Booking.

| Entity | Key fields |
| :--- | :--- |
| **Event** | date, description, type, performer, venue |
| **Performer** | the artist, team or group (kept general) |
| **Venue** | address, capacity, **seat map** (sections, rows, seat numbers, coordinates) |
| **Ticket** | event_id, seat details, price, **status** (`AVAILABLE` / `BOOKED`). One ticket per seat, generated when the event is created |
| **Booking** | user_id, ticket_ids, total price, **status** (`IN_PROGRESS` / `CONFIRMED`). Groups several tickets under one payment |
| **User** | the person interacting |

### 3.1 PostgreSQL (source of truth)
```sql
CREATE TABLE tickets (
  ticket_id  UUID PRIMARY KEY,
  event_id   UUID NOT NULL,
  seat       TEXT NOT NULL,                  -- e.g. section A, row 5, seat 12
  price      NUMERIC(8,2) NOT NULL,
  status     VARCHAR(10) NOT NULL DEFAULT 'AVAILABLE',   -- AVAILABLE | BOOKED
  booking_id UUID NULL,
  version    INT NOT NULL DEFAULT 0,         -- for optimistic concurrency control
  UNIQUE (event_id, seat)
);
CREATE INDEX idx_tickets_event_status ON tickets (event_id, status);

CREATE TABLE bookings (
  booking_id  UUID PRIMARY KEY,
  user_id     UUID NOT NULL,
  event_id    UUID NOT NULL,
  total_price NUMERIC(10,2),
  status      VARCHAR(12) NOT NULL,          -- IN_PROGRESS | CONFIRMED
  created_at  TIMESTAMPTZ DEFAULT now()
);
```
**Why one PostgreSQL database?** Events, tickets and bookings are tightly coupled and need **ACID** transactions, so a shared DB is justified here. MySQL or DynamoDB would also work; PostgreSQL gives row locks and OCC.

### 3.2 Redis
- `ticket:{ticket_id}` → `user_id`, set with `NX EX 600` (the seat lock).
- `queue:{event_id}` (sorted set, scored by arrival time) and `admitted:{event_id}` (set, TTL): the waiting room.
- Cached event / venue / performer objects and search results.

See [SQL notes](../databases/sql.md), [locking examples](../databases/sql-examples/05-locking-concurrency.md) and [SQL vs NoSQL master](../databases/master.md).

---

## 4. API Design

The server derives the user from the session/JWT; it never trusts a client-supplied user id or price.

- `GET /events/{eventId}` → `200` `{ event, venue, performer, tickets: [...] }` (the tickets drive the seat map).
- `GET /events/search?keyword=&start=&end=&pageSize=&page=` → `200` `{ events: [...] }`.
- `POST /bookings/{eventId}` — body `{ "ticketIds": [...] }` → `201` `{ "bookingId": "b_9", "expiresAt": "..." }`; `409` if a seat is already held. This is the **reserve** step; payment details are not sent here.
- Payment is confirmed by **Stripe's webhook**, not by the client calling the API (see Flow 3).

> 💡 **Note (my addition, on par):** the source first sketches one `POST /bookings` that takes payment details, then splits it into reserve and confirm. Present the split version directly: the user learns a seat is theirs *before* typing card details. Also accept an `Idempotency-Key` on `POST /bookings` so a retried request doesn't hold seats twice.

---

## 5. Architecture & Diagrams

> The source page has a "Final Design" diagram (plus booking-flow and virtual-waiting-room diagrams); no image is stored in this repo. The flowchart below is rebuilt from that diagram's labels: Client → CDN → API Gateway → Event / Search / Booking services; an event cache in Redis; Elasticsearch fed by CDC; a virtual waiting room and a `{ticketId: userId}` Redis lock (TTL 10 min) on the booking path; Stripe; one Database holding Event, Venue, Performer, Ticket and Booking.

```mermaid
flowchart LR
    C[Client] --> CDN["CDN"]
    CDN --> GW["API Gateway"]

    GW -- "view(eventId)" --> ES["Event Service"]
    GW -- "GET /search?term&location&type&date" --> SS["Search Service"]
    GW -- "reserve(ticketId, userId)" --> WR["Virtual waiting room<br/>(Redis ZSET + SSE)"]
    WR --> BS["Booking Service"]

    ES --> EC[("Event cache<br/>Redis")]
    ES --> DB[("Database (PostgreSQL)<br/>Event, Venue, Performer,<br/>Ticket, Booking")]

    SS --> ELK[("Elasticsearch<br/>index on name, description, ...")]
    DB -. "CDC" .-> ELK

    BS --> LOCK[("Redis ticket lock<br/>{ticketId: userId}, TTL 10 min")]
    BS --> DB
    BS --> STRIPE["Stripe"]
    STRIPE -- "webhook" --> BS
```

Gateway background: [load balancing & gateways](../fundamentals/load-balancing-gateways.md). Caching: [caching](../fundamentals/caching.md).

---

## 6. Core Flows

### Flow 1: View an event
1. Client `GET /events/{id}` through the gateway.
2. Event Service reads the cached event / venue / performer (read-through Redis); ticket availability comes from the DB (short cache or lock-state overlay, see 7.1).
3. Client renders the seat map from the ticket list.

### Flow 2: Search
1. Client `GET /events/search` (a CDN may answer repeated non-personalized queries).
2. Search Service queries **Elasticsearch** (fuzzy match, filters on date and location).
3. Elasticsearch is kept current from PostgreSQL by **CDC**.

### Flow 3: Book a ticket (reserve, pay, confirm)
1. User picks a seat → `POST /bookings/{eventId}` with the ticket id.
2. Booking Service takes the lock: Redis `SET ticket:{id} {user_id} NX EX 600`. If it fails, return `409` (someone else holds it).
3. Booking Service inserts a `bookings` row with status `IN_PROGRESS` and returns the `bookingId`.
4. Client goes to the payment page. **Stripe.js tokenizes the card in the browser**, so raw card numbers never reach the server (PCI). The server creates a Stripe **PaymentIntent** with `bookingId` in the metadata.
5. If the user leaves, the lock **expires on its own after 10 minutes** and the seat is free again.
6. On success Stripe calls the **webhook**. In one DB transaction the handler marks the ticket `BOOKED` and the booking `CONFIRMED`. The handler must be **idempotent**: use `bookingId` as the key and check current status before updating.

---

## 7. Deep Dives, Fault Tolerance & Scale

### 7.1 Reserving seats during checkout (no double booking)
The goal: hold a seat while the user pays, free it if they abandon, mark it sold on payment.

| Approach | How | Verdict |
| :--- | :--- | :--- |
| **Bad: long DB lock** | `SELECT ... FOR UPDATE` held for the ~5 min checkout | Ties up connections; contention and deadlocks; `lock_timeout` gives errors, not queueing; a crash can leave locks stuck |
| **Good: status + expiry + cron** | States `AVAILABLE / RESERVED / BOOKED`; a cron job resets expired reservations | Cron lag keeps hot seats unavailable; if cron fails, sales stall |
| **Great: implicit status** | Short transaction: reserve if `AVAILABLE` or (`RESERVED` and expired), set expiry to now + 10 min | One winner, expired holds reclaimed on demand. Reads must filter on two fields (compound index or materialized view); the sweep is cosmetic |
| **Great (chosen): Redis lock with TTL** | `SET ticket:{id} {user_id} NX EX 600` | Atomic, auto-expiring, fast under contention |

**Why Redis when PostgreSQL is already strongly consistent?** PostgreSQL has no native row TTL, so expiry would need application logic or a cron. Redis expires keys automatically and handles the contention in memory. The Ticket table then needs only `AVAILABLE / BOOKED`.

**Details**
- The lock value is the **user id**, so confirmation can verify the confirmer is the holder.
- **Multi-seat bookings:** acquire locks one at a time and release any already taken if one fails; a Lua script can do it atomically when the keys share a node.
- **Read path:** a plain set of locked seats keeps ghost entries after expiry. Use a **sorted set per event scored by expiry time** (`ZADD`); the seat map counts only future scores and `ZREMRANGEBYSCORE` trims stale ones. The cost is an extra Redis round trip; the alternative is writing `RESERVED` to the DB and sweeping it.
- **Redis fails:** double booking is still prevented by the DB (OCC or row locks). Users may see an error at payment time, which is better than every seat looking unavailable.
- **Lock expires mid-payment:** OCC at the DB lets only one write win; the loser gets an automatic Stripe refund. Mitigate with a generous TTL and by extending the lock when payment starts.

> 💡 **Note (my addition, better):** make the database refuse a double sale by itself, independent of Redis correctness. The confirm step is a conditional update, and the rows-affected count decides the winner:
> ```sql
> UPDATE tickets
> SET status = 'BOOKED', booking_id = :booking_id, version = version + 1
> WHERE ticket_id = :id AND status = 'AVAILABLE';   -- 0 rows updated => someone else won
> ```
> The `UNIQUE (event_id, seat)` constraint also stops duplicate seat rows. This is the same "database as last line of defence" idea as the partial unique index in [ride hailing](ride-hailing.md).

> 💡 **Note (my addition, on par): `SKIP LOCKED` for "best available".** When the user asks for *any N seats in a section* instead of a specific seat, let concurrent buyers take different free seats instead of queueing:
> ```sql
> BEGIN;
> SELECT ticket_id FROM tickets
> WHERE event_id = :e AND status = 'AVAILABLE'
> ORDER BY seat LIMIT 2
> FOR UPDATE SKIP LOCKED;     -- rows locked by other buyers are skipped
> -- then mark them reserved
> COMMIT;
> ```
> For a **specific** seat, use the conditional `UPDATE` above (skipping would silently hand over a different seat).

> 💡 **Note (my addition, on par): is Redis actually required for the seat lock?** No. Redis is a scale and convenience choice; correctness comes from the database (the conditional `UPDATE` and `UNIQUE (event_id, seat)`). What matters is *how* the DB is used:
>
> | DB approach | Verdict |
> | :--- | :--- |
> | Hold `SELECT ... FOR UPDATE` open for the whole checkout (~5-10 min) | Bad: ties up a connection and transaction per user; crashes leave locks stuck |
> | **Status + `expires_at`** (`AVAILABLE` / `RESERVED` until a time), set in a short transaction | Fine: the "lock" is data, not an open transaction; reclaim expired holds lazily in the query or with a sweeper |
> | Redis `SET key user NX EX 600` | Also fine: auto-expiry, very fast, takes lock traffic off the DB |
>
> **Exact seats vs general admission** (contention, not "seats vs no seats"):
>
> | Model | Contention | Fits |
> | :--- | :--- | :--- |
> | **Exact seats** (one row per seat) | Spread over many rows; buyers collide only on the same seat | DB status + expiry works well |
> | **General admission as one counter row** (`remaining = 120`) | Every buyer serializes on one row (fine up to a few thousand updates/s) | Redis `DECR`, or split the counter into several rows |
> | **General admission as one row per ticket** | Each buyer locks a *different* free row with `FOR UPDATE SKIP LOCKED` (see below) | Plain PostgreSQL |
>
> **Waiting room changes the answer.** If the virtual waiting room (7.3) admits only a few hundred shoppers at a time, booking sees ~100s of concurrent reservations and plain PostgreSQL handles it; no Redis lock is needed. Tune the admitted concurrency from observed DB load (100 users each holding seats for ~10 min caps sales at tens of purchases per minute, so a big venue needs a higher number). Redis is then needed mainly for the **queue itself** (millions of waiting users and their positions), not for locks. A signed **admission token** (issued when admitted, verified by signature and expiry) avoids a store lookup on every booking request.
>
> **Rule of thumb:** a movie show (~200 seats) or a normal concert needs only the DB (status + expiry, or `SKIP LOCKED`); a mega on-sale adds the waiting room and optionally the Redis lock to absorb the burst. Redis does not replace the DB constraint in any case.

### 7.2 Scaling the view API (tens of millions of concurrent requests)
- **Read-through cache** (Redis / Memcached) for event, performer and venue data; key like `event:{id}`. Invalidate on changes (e.g. DB triggers on date or lineup updates). Long TTLs for venue data, short TTLs for availability.
- **Stateless Event Service** behind a load balancer (round robin or least connections); add instances horizontally.
- Challenges: keeping the cache consistent with the DB, and managing large fleets, deploys and rollbacks.
- Pattern: *scaling reads*. See [caching](../fundamentals/caching.md) and [load balancing](../fundamentals/load-balancing-gateways.md).

> 💡 **Note (my addition, on par): sharding by region does not help here.** Quick commerce shards by dark store because each store has its own inventory and only nearby customers compete. A flash sale is millions of people, anywhere, competing for **one event's** seats. Shard by `event_id` so one event's locks and transactions stay on one database; that spreads *different* events across the cluster but not a single hot one. The hot event is handled by the waiting room (7.3), seat holds, caching, and, if needed, splitting a huge venue's inventory into sections so contention spreads across many rows.

### 7.3 Real-time seat map and the virtual waiting room
- **Good: SSE for live seat updates.** The server pushes seat status changes so the client doesn't refresh. It breaks down for huge on-sales where seats vanish instantly.
- **Great (chosen for extreme demand): virtual waiting queue.**
  1. Users entering the booking page join a queue over a persistent **SSE** (or WebSocket) connection. SSE is simpler since only server-to-client updates are needed.
  2. The queue is a **Redis sorted set** scored by timestamp.
  3. Users are dequeued periodically, or as tickets sell, and notified to proceed.
  4. Admitted users go in a Redis set `admitted:{eventId}` with a TTL; **Booking Service rejects reservations from users not admitted**.
  - Challenge: long waits frustrate people; show live position and wait-time estimates.
- Pattern: *real-time updates*. See [networking](../fundamentals/networking.md) for SSE vs WebSockets.

### 7.4 Low-latency search (< 500 ms)
The problem: `LIKE '%term%'` on name or description forces full table scans.
- **Good: indexing and query tuning.** Index name, date, performer and venue location; `EXPLAIN`, avoid `SELECT *`, use `LIMIT`, prefer `UNION` over `OR`. Limits: B-tree indexes handle partial matches poorly, and extra indexes slow writes.
- **Great: DB full-text indexes.** PostgreSQL `tsvector` with a GIN index (or MySQL full-text). Costs: extra storage, slower than plain indexes, more maintenance.
- **Great (recommended): Elasticsearch.** Inverted indexes make word lookups fast; fuzzy matching tolerates typos ("Tayler Swift"). Sync from PostgreSQL via **CDC** (Debezium/Kafka) in near real time. Challenges: keeping the two stores in sync and operating a cluster. See [Elasticsearch](../databases/elasticsearch.md).

> 💡 **Note (my addition, on par):** page through results with [`search_after`](../databases/elasticsearch.md) instead of deep `from/size`.

### 7.5 Caching repeated search queries
- **Good: Redis / Memcached result cache.** Build the key from every parameter that changes results (keyword, start, end, ...), with a TTL (e.g. 24 h). Challenges: invalidation when new events appear, fuzzy-search caching, miss spikes at peak.
- **Great: Elasticsearch caches + CDN edge caching.** Elasticsearch has shard-level query/filter caches and a request cache for full responses. A CDN such as CloudFront can cache results near users, **only for non-personalized searches**. Challenges: consistency with new data, extra infrastructure.

### 7.6 Failure summary
| Failure | Behaviour |
| :--- | :--- |
| User abandons checkout | Redis lock TTL (10 min) expires; seat becomes available again. |
| Redis down | Locks unavailable, but DB OCC / conditional `UPDATE` still blocks double booking; some users see an error at payment. |
| Lock expires during payment | Only one DB write wins; the other buyer is auto-refunded via Stripe. |
| Stripe webhook delivered twice | Handler is idempotent (`bookingId` key + status check); second delivery is a no-op. |
| Elasticsearch lags the DB | Search results briefly stale; booking always checks the DB / lock state. |
| 10M users arrive at once | Waiting room admits users at a controlled rate; Booking Service rejects non-admitted users. |
| Payment succeeded but the DB update fails | Webhook handler returns 5xx (Stripe retries for days) or persists to a durable inbox; idempotent retry confirms the booking later. See below. |
| Webhook never arrives | Reconciliation job finds the succeeded PaymentIntent with no confirmed booking and completes (or refunds) it. |
| Lock expired, payment later succeeds, ticket still free | DB conditional `UPDATE` still succeeds; booking confirmed. |
| Lock expired, ticket already sold to someone else | Update affects 0 rows; refund the first buyer automatically. |

#### Payment succeeded but the booking update failed
The booking row already exists as `IN_PROGRESS` (created at reserve time) and the PaymentIntent carries `bookingId` in its metadata, so recovery is only a status flip (`ticket → BOOKED`, `booking → CONFIRMED`), never rebuilding an order. The money is already taken, so retry the update instead of undoing the payment.

1. **Retry-friendly webhook:** if the DB update fails, return 5xx so Stripe re-delivers (with backoff, for up to about three days). The handler is idempotent (`bookingId` key, check current status first).
2. **Persist before acknowledging:** more robust is to write the raw event to a durable **inbox** table or queue, return 200, and let a worker apply it with retries. Nothing is lost even if the main tables are down.
3. **Reconciliation job:** periodically list recent succeeded PaymentIntents from Stripe and compare them with `bookings`; complete or refund any paid-but-unconfirmed one. Catches missed or dropped webhooks.
4. **Protect the seat meanwhile:** extend the lock when payment starts and do not release it early. If it expires anyway, the DB is the truth: free ticket → confirm; already sold → auto-refund.
5. **Alert** on any payment unmatched after a threshold (say 5 min), or route it to a dead-letter queue.

Rule: never charge before the seat is held, never drop a paid event, and make both outcomes (confirm or refund) retryable and idempotent.

---

## 8. Trade-off Matrix

| Decision | Chosen | Alternatives | Why alternatives lose |
| :--- | :--- | :--- | :--- |
| Source of truth | **PostgreSQL** | DynamoDB, MySQL | Tightly coupled data needs ACID, row locks and OCC. Others would also work but add less. |
| Seat reservation | **Redis lock with TTL** | Long `FOR UPDATE`; status + cron; implicit status | Long locks tie up connections; cron lags; implicit status needs two-field reads. Redis gives auto-expiry and speed. |
| Redis failure | **Fall back to DB OCC** | Trust Redis alone | A lock service must not be the only line of defence against double booking. |
| Last-line guard | **Conditional `UPDATE` + `UNIQUE (event_id, seat)`** | Redis only | Redis locks can expire at the wrong moment; the DB constraint cannot. |
| Search | **Elasticsearch + CDC** | `LIKE` scans, tuned indexes, DB full-text | Typo tolerance and speed; DB options cost more or fit poorly at scale. |
| View scaling | **Read-through cache + stateless services** | Direct DB reads | 100:1 read ratio and tens of millions of requests. |
| Extreme demand | **Virtual waiting room (Redis ZSET + SSE)** | Let everyone hit booking; SSE seat updates only | Everyone-at-once overwhelms the booking path; SSE alone breaks when seats vanish instantly. |
| Payments | **Stripe.js + PaymentIntent + idempotent webhook** | Server handles card data | Browser tokenization keeps raw card numbers off your servers (PCI). |
| Sharding | **By `event_id`** | By region | One event's inventory is global; region sharding doesn't spread a hot event. |
| Seat lock store | **Redis TTL lock (mega on-sale)**, or **DB status + `expires_at`** when a waiting room throttles load | Long-held `FOR UPDATE` | Redis gives auto-expiry and absorbs burst traffic; DB status + expiry is enough for small shows or throttled traffic. A DB lock held through checkout ties up connections and leaks on crashes. |
| Waiting-room store | **Redis sorted set + SSE / signed admission token** | Queue in PostgreSQL | Millions of burst inserts and position updates overwhelm a relational DB; the token avoids a lookup per booking request. |
| Paid but not recorded | **Retrying webhook + durable inbox + reconciliation job** | Fail the request and refund | Money is already taken; retrying a status flip is cheap, and reconciliation catches missed webhooks. |
