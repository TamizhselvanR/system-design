# 🚗 Ride Hailing (Uber) - System Design

> ℹ️ Aligned to the Hello Interview breakdown: [Design Uber](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber). Scope, numbers and technology choices follow that page.
> 💡 Blocks marked **Note (my addition)** are ideas I judged better than or on par with the source; everything else mirrors it.

## TL;DR

- **What:** Riders get a fare estimate, request a ride, and are matched with a nearby available driver who accepts or declines.
- **Components:** API Gateway, Ride Service, Location Service, Ride Matching Service, Notification Service (APNs/FCM), third-party Mapping API, Redis (geo + locks), Kafka/SQS queue, Temporal/Step Functions, PostgreSQL/DynamoDB.
- **Hard problem 1, ~2M location writes/s and proximity search:** in-memory geospatial store (Redis `GEOADD`/`GEOSEARCH`) with stale-entry cleanup (~30 s).
- **Hard problem 2, never assigning one driver two rides:** distributed lock in Redis keyed by driver ID with a 10 s TTL matching the acceptance window.
- **Hard problem 3, surviving 100K-request bursts and crashes:** queue requests (offsets committed only after a match), durable execution for driver timeouts, geographic sharding.
- **Also covered, trip history:** "list my rides" needs an index by rider (composite index + keyset pagination in PostgreSQL, or a GSI if rides live in DynamoDB); see 7.8.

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
1. Riders enter pickup and destination and get a **fare estimate**.
2. Riders **request a ride** based on that estimate.
3. The system **matches** the rider with a nearby, available driver.
4. Drivers **accept or decline** and navigate to pickup and drop-off.

### Non-Functional
- Matching completes **within about 1 minute**, or fails.
- **Strong consistency:** a driver is never assigned two rides at once.
- High throughput at peaks, e.g. **100K requests from one location**.

### Out of Scope
- Ratings, scheduled rides, ride categories, security/compliance, failover, monitoring, CI/CD.

---

## 2. Capacity & Scale Estimations

| Metric | Calculation | Result |
| :--- | :--- | :--- |
| Drivers | source assumption | **~10M** |
| Location update interval | driver app | **~5 s** |
| Location writes | 10M / 5 s | **≈ 2M writes/s** |
| Stale location threshold | cleanup of old timestamps | **~30 s** |
| Driver acceptance window | lock TTL | **10 s** |
| Match deadline | functional goal | **< 1 min** |
| Peak burst | one location | **100K requests** |
| DynamoDB on-demand cost for 2M writes/s | per the source | **> $200K/day** (why a DB is the wrong store for live locations) |

---

## 3. Core Entities & Data Model

**Entities:** Rider, Driver (profile, vehicle, availability), Fare (estimate, ETA, pickup, destination), Ride (lifecycle, participants, route, timestamps), Location (driver coordinates + last-update time).

### Durable data (PostgreSQL)
```sql
CREATE TABLE fares  (fare_id UUID PRIMARY KEY, rider_id UUID, pickup POINT, destination POINT, estimate NUMERIC(8,2), eta_seconds INT, created_at TIMESTAMPTZ);
CREATE TABLE rides  (ride_id UUID PRIMARY KEY, fare_id UUID REFERENCES fares, rider_id UUID NOT NULL, driver_id UUID,
                     status VARCHAR(16) NOT NULL,  -- REQUESTED, MATCHED, IN_PROGRESS, COMPLETED, CANCELLED
                     created_at TIMESTAMPTZ DEFAULT now());
CREATE TABLE drivers (driver_id UUID PRIMARY KEY, name TEXT, vehicle JSONB, status VARCHAR(12)); -- OFFLINE | AVAILABLE | IN_RIDE
```
See [SQL notes](../databases/sql.md) and [SQL vs NoSQL master](../databases/master.md).

### Live location (Redis, in memory)
`GEOADD drivers:locations {lng} {lat} {driver_id}` plus a companion timestamp per driver for cleanup of entries older than ~30 s.

> 💡 **Note (my addition, better):** add a partial unique index so the database itself guarantees one active ride per driver, independent of Redis lock correctness:
> ```sql
> CREATE UNIQUE INDEX uq_driver_active_ride ON rides(driver_id) WHERE status IN ('MATCHED','IN_PROGRESS');
> ```
> Redis locks can expire at the wrong moment (pause, clock drift); a DB constraint is a cheap last line of defense for the "never two rides" requirement.

> 💡 **Note (my addition, on par):** the rides table is keyed by `ride_id`, so "show my past rides" needs its own index, otherwise it is a full table scan:
> ```sql
> CREATE INDEX idx_rides_rider_created  ON rides (rider_id,  created_at DESC);
> CREATE INDEX idx_rides_driver_created ON rides (driver_id, created_at DESC);
> ```
> Receipts are a snapshot of the fare and route at completion; store them on the ride row or a `receipts` table so later fare-rule changes never alter an old receipt. See 7.8 for pagination and the DynamoDB variant.

---

## 4. API Design

The server derives the user id (from session/JWT), timestamps and fare amounts; it never trusts client-supplied values.

- `POST /fare` — body `{ "pickup": {lat,lng}, "destination": {lat,lng} }` → `200` `{ "fareId": "f_1", "estimate": 18.40, "etaSeconds": 420 }`.
- `POST /rides` — body `{ "fareId": "f_1" }` → `202` `{ "rideId": "r_9", "status": "REQUESTED" }`.
- `POST /drivers/location` — body `{ "lat": 12.97, "lng": 77.59 }`; driver id from the JWT → `204`.
- `PATCH /rides/{rideId}` — body `{ "action": "accept" | "deny" }` (driver) → `200` with pickup coordinates; `409` if the offer expired.

- `GET /rides?limit=20&cursor=<opaque>` — rider's past rides, newest first → `200` `{ "rides": [{rideId, date, fare, pickup, destination, status}], "nextCursor": "..." }`. Cursor, not page number (see 7.8).

> 💡 **Note (my addition, on par):** accept `Idempotency-Key` on `POST /rides` so a retried request after a network drop does not create a second ride for the same rider.

---

## 5. Architecture & Diagrams

> The source page's "Uber Final" diagram is not stored in this repo. The flowchart below is rebuilt from that diagram's labels: Rider and Driver clients → API Gateway (with load balancer) → **Ride Service** (`getFareEstimate()` → 3rd-party mapping API; DB with Fare, Ride, Rider, Driver) → **Match Queue** → **Ride Matching Service**; drivers send `updateLocation()` to the **Location Service** and **Location DB** (current lat/long); the matcher fetches the closest drivers, checks a **distributed lock** ("does this driver already have an outstanding request?"), and sends the offer through the **Notification Service** (APNs / FCM). Temporal / Step Functions (dashed) is the later driver-timeout deep dive.

```mermaid
flowchart LR
    R[Rider Client] --> GW["API Gateway<br/>(+ load balancer)"]
    D[Driver Client] --> GW

    GW -- "getFareEstimate()" --> RS[Ride Service]
    RS --> MAP["3rd-party Mapping API"]
    RS --> DB[("DB: Fare, Ride, Rider, Driver")]
    RS -- "ride request" --> Q[["Match Queue<br/>(partitioned by region)"]]
    Q --> RMS[Ride Matching Service]

    GW -- "updateLocation()" --> LS[Location Service]
    LS --> LDB[("Location DB<br/>Redis GEOADD / GEOSEARCH,<br/>drivers' current lat/long")]
    RMS -- "fetch closest drivers" --> LS
    RMS -- "is driver already<br/>offered a ride?" --> LOCK[("Distributed lock<br/>TTL 10 s")]
    RMS -- "send driver notification" --> NS["Notification Service<br/>(APNs, FCM)"]
    NS --> D
    RMS -.-> WF["Temporal / Step Functions<br/>driver-timeout workflow"]
    WF -.-> NS
```

Background: [load balancing & gateways](../fundamentals/load-balancing-gateways.md), [message queues](../fundamentals/message-queues.md).

---

## 6. Core Flows

### Flow 1: Fare estimate
Rider client → API Gateway → Ride Service → third-party Mapping API (distance, ETA) → store the **Fare** → return the estimate.

### Flow 2: Request a ride
Rider sends `POST /rides` with the `fareId`. Ride Service creates a **Ride** (`REQUESTED`) and enqueues the request for matching.

### Flow 3: Matching
1. Ride Matching Service consumes the request from the queue.
2. It runs `GEOSEARCH` in Redis for nearby drivers, filtered to available ones.
3. For the best candidate it takes the **Redis lock** for that driver (10 s TTL); if it can't, it tries the next driver.
4. Notification Service pushes the request to the driver via **APNs/FCM**.
5. Driver accepts via `PATCH /rides/{id}`; Ride Service marks the ride `MATCHED` and returns pickup coordinates.
6. If the driver declines or the TTL expires, the lock is released and the next driver is tried (workflow handles the timeout, see 7.5).

### Flow 4: Driver location updates
Driver app posts location every ~5 s → Location Service `GEOADD`s it in Redis (no SQL write) → a cleanup process removes entries whose timestamp is older than ~30 s.

### Flow 5: Navigation
After acceptance the driver navigates to the pickup and the drop-off; the ride moves through `IN_PROGRESS` and `COMPLETED`.

---

## 7. Deep Dives, Fault Tolerance & Scale

### 7.1 Location writes and proximity search (~2M writes/s)
Naive DB writes and full scans fail; B-trees handle 2D data poorly. Batching fixes write volume but adds staleness. **Chosen:** an in-memory geospatial store, **Redis `GEOADD`/`GEOSEARCH`** (geohash-based sorted sets), with periodic cleanup of drivers whose timestamps exceed ~30 s. RDB/AOF persistence and Sentinel limit data loss; recovery takes about one update cycle. Alternatives: quad-trees, or PostGIS on PostgreSQL.

> 💡 **Note (my addition, on par):** for very dense cities, shard the geo key by city or grid cell (e.g. H3 hexagons, one set per cell) so a single Redis key does not absorb all writes for a metro area.

### 7.2 Reducing location update load
**Adaptive update intervals:** the driver app pings less often when stationary or slow and more often when moving fast or turning (client-side logic).

### 7.3 Preventing double assignment
- Application-level locks fail (no coordination, orphaned locks).
- A DB status flag works but needs a cron job to clean up expired locks.
- **Chosen:** a **Redis distributed lock keyed by driver ID, 10 s TTL**, matching the acceptance window; it expires automatically if the driver does not respond.

### 7.4 Surviving peak demand and crashes
A first-come-first-served direct path drops requests when overloaded or when a matching instance crashes. **Chosen:** a message queue (Kafka, SQS, or managed MSK) with **offsets committed only after a match is found**, so a crashed instance's work is picked up by another. **Partition queues by region.** A priority queue can avoid FIFO head-of-line blocking.

### 7.5 Unresponsive drivers
Delay queues can trigger the next driver after the timeout, but cancellation and races get complicated. **Chosen:** **durable execution** (Temporal or AWS Step Functions): the workflow handles timeouts, retries and fallback and survives crashes.

### 7.6 Scaling
Vertical scaling is expensive, has a ceiling, and is not fault-tolerant. **Chosen:** **geographic sharding** with read replicas (also lowers latency). Scatter-gather is only needed for queries on shard boundaries. Use consistent hashing and replication.

### 7.8 Trip history (list a rider's rides)
> 💡 **Note (my addition):** the source design stops at matching; history and receipts are a normal product requirement, and a classic key-design trap.

Fetching one ride by `ride_id` is a point lookup. **"My rides" has no `ride_id` to start from**, so it needs an index by rider.

| Store | How "my rides" works |
| :--- | :--- |
| **PostgreSQL (as designed)** | Composite index `(rider_id, created_at DESC)` + **keyset pagination**: `WHERE rider_id = ? AND (created_at, ride_id) < (?, ?) ORDER BY created_at DESC, ride_id DESC LIMIT 20`. Cost is constant at any depth, unlike `OFFSET`. |
| **DynamoDB (if rides move there at scale)** | Base table `PK = ride_id`, `SK = timestamp`. Add a **GSI** `PK = rider_id`, `SK = start_time`, projecting only what the list screen shows (`INCLUDE fare, pickup, drop, status`) so it is one query with no base-table read. Without the GSI the only option is a `Scan`. |

- **Cursor, not page number:** the client sends the last seen `(created_at, ride_id)`; the server returns the next 20 plus a new cursor.
- **GSI trade-offs:** eventually consistent (a just-finished ride may lag in the list), extra write cost and storage per ride, and the index is on disk, not RAM. See the [DynamoDB cheat sheet](../databases/dynamodb.md).
- **Hot keys:** a fleet or business account with millions of rides makes one `rider_id` hot; bucket it (`rider_id#2026-11`).
- **Cache** the recent-trips screen (last ~20 rides per user) in Redis; invalidate on ride completion.
- **How Uber does it (public blog posts, may be dated):** trips lived in Schemaless, a MySQL-based append-only store sharded by trip ID, with separate **index tables sharded by the indexed field** (rider or driver) updated asynchronously, the same idea as a GSI. Later evolved into Docstore.

### 7.7 Failure summary
| Failure | Behaviour |
| :--- | :--- |
| Matching instance crashes | Offset not committed; another instance re-consumes the request. |
| Driver doesn't answer | Lock TTL (10 s) lapses; workflow offers the ride to the next driver. |
| Redis geo store lost | Repopulates within about one update cycle (~5 s) from driver pings. |

---

## 8. Trade-off Matrix

| Decision | Chosen | Alternatives | Why alternatives lose |
| :--- | :--- | :--- | :--- |
| Live locations | **Redis GEO (in memory)** | DynamoDB / SQL, quad-tree, PostGIS | 2M writes/s costs >$200K/day on DynamoDB and overwhelms disk-backed indexes; quad-trees and PostGIS are viable but heavier to operate. |
| Driver lock | **Redis lock, 10 s TTL** | App-level lock; DB status flag + cron | App locks orphan; DB flag needs cleanup jobs and is slower. |
| Request intake | **Queue with commit-after-match** | Direct first-come-first-served | Direct path drops requests under overload and on crashes. |
| Driver timeout | **Temporal / Step Functions** | Delay queues | Delay queues make cancellation and races complicated. |
| Scaling | **Geo sharding + replicas** | Vertical scaling | Expensive, capped, single point of failure. |
| Location traffic | **Adaptive intervals** | Fixed 5 s pings | Cuts update volume when drivers are idle or slow. |
| Trip history | **Index on `(rider_id, created_at)` + keyset pagination** | `Scan`; DynamoDB base table without a GSI; `OFFSET` paging | Scan reads the whole table; a GSI works but adds eventual consistency, write cost and storage; `OFFSET` slows with depth. |
