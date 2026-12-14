# ⚡ Quick Commerce (10-Minute Delivery) - System Design

## TL;DR

- **What:** Grocery delivery in ~10 minutes from nearby "dark stores" (warehouses with no walk-in customers).
- **Components:** Geo-mapping (Redis `GEOSEARCH`), Inventory Service + Elasticsearch search, Order Service, Dark Store Service (picking), Delivery Service, PostgreSQL, Redis, Kafka.
- **Hard problem 1, what the user can see:** geofence maps each user to exactly one dark store; search is filtered by `store_id` and `stock > 0`.
- **Hard problem 2, last-item race:** atomic conditional `UPDATE ... WHERE available > 0` (plus Redis lock or row lock) before charging.
- **Hard problem 3, the 10-minute clock:** event-driven picking (`OrderPaid` on Kafka) and drivers pre-positioned at the store.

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

> 🆕 **Suggested (not from original notes):**
>
> **Functional:** location-based store assignment; search products in the assigned store; cart with temporary stock reservation; checkout and payment; picker workflow; driver assignment.
>
> **Non-Functional:** no overselling (strong consistency on stock); search p99 < 150 ms; checkout p99 < 1 s; order-to-doorstep ≤ 10 min, with pick-and-pack ≤ 2 min; 99.95% availability.
>
> **Out of Scope:** supplier replenishment and purchasing, pricing and promotions engine, returns, picker shift scheduling.

---

## 2. Capacity & Scale Estimations

> 🆕 **Suggested (not from original notes):**
> - **Footprint:** 500 dark stores, 10K SKUs each; 1M DAU; 3 orders/day per 10 DAU ≈ 300K orders/day.
> - **Order QPS:** $\frac{300\text{K}}{86{,}400} \approx 3.5\text{ /s}$ average; evening peak 10× ≈ 35 orders/s total, but only ~0.07 orders/s per store average, ~1 /s per busy store. Hot-SKU contention (milk, eggs) is the real bottleneck, not total QPS.
> - **Search QPS:** 1M × 10 searches = 10M/day → ~115 QPS avg, ~1K QPS peak.
> - **Inventory rows:** 500 stores × 10K SKUs = **5M rows** × ~64 B ≈ 320 MB (fits in one PostgreSQL primary, shard by `store_id` later).
> - **Order storage:** 300K × 1 KB × 365 ≈ 110 GB/year.
> - **Latency budget (10 min):** order+payment 15 s, pick-and-pack 120 s, rider handoff 60 s, ride ≤ 5 min.

---

## 3. Core Entities & Data Model

**Database Entities (PostgreSQL):**

- **DarkStore:** `id`, `name`, `geofence_polygon`
- **Product:** `id`, `sku_code`, `name`, `barcode`
- **StoreInventory (The critical mapping table):** `store_id`, `product_id`, `available_quantity`, `reserved_quantity`

### Database Reasoning (Why and For What?)

- **Elasticsearch (Product Search):**
  - *Why:* Users make typos ("mlik", "briyani"). Relational databases are terrible at fuzzy text search. Elasticsearch is optimized for typo-tolerance and lightning-fast text filtering.
- **PostgreSQL / MySQL (Inventory & Orders):**
  - *Why:* **ACID Compliance is non-negotiable.** The `InventoryDB` tracks exactly how many items are on shelves. The `OrderDB` tracks financial transactions. If you use a NoSQL database here, you risk eventual consistency causing overselling.
- **Redis (Cart, Locks, and Geo-Mapping):**
  - *Why:* Extreme speed. Redis holds the user's cart. You also use Redis Geospatial (`GEOSEARCH`) to instantly map a user's latitude/longitude to the nearest Dark Store. Most importantly, you use Redis distributed locks to prevent race conditions when two users try to buy the last item at the exact same millisecond.

> 🆕 **Suggested (not from original notes):** key definitions.
> ```sql
> CREATE TABLE store_inventory (
>   store_id UUID, product_id UUID,
>   available_quantity INT NOT NULL CHECK (available_quantity >= 0),
>   reserved_quantity  INT NOT NULL DEFAULT 0 CHECK (reserved_quantity >= 0),
>   PRIMARY KEY (store_id, product_id)
> );
> CREATE TABLE orders (order_id UUID PRIMARY KEY, user_id UUID, store_id UUID, total NUMERIC(10,2),
>   status VARCHAR(20), created_at TIMESTAMPTZ DEFAULT now());
> CREATE TABLE order_items (order_id UUID REFERENCES orders, product_id UUID, qty INT, unit_price NUMERIC(8,2),
>   PRIMARY KEY (order_id, product_id));
> ```
> The `CHECK (>= 0)` constraint is a last line of defense against overselling even if application logic has a bug. Redis: `GEOADD stores {lng} {lat} {store_id}` for store centers; carts as `HSET cart:{user_id}`.

---

## 4. API Design

**Critical APIs:**

- `GET /catalog/search?q=milk&lat={x}&long={y}`
- `POST /cart/reserve` (Temporarily reserves stock for 3 minutes while the user pays)
- `POST /checkout/process`

> 🆕 **Suggested (not from original notes):**
>
> `POST /cart/reserve` → `200`:
> ```json
> { "reservation_id": "rsv_71", "store_id": "st_12", "expires_at": "2026-11-02T10:03:00Z", "items": [{ "product_id": "p_9", "qty": 2 }] }
> ```
> `409 Conflict` `{ "error": "OUT_OF_STOCK", "product_id": "p_9" }` when stock is gone.
>
> `POST /checkout/process`, header `Idempotency-Key: <uuid>`; body `{ "reservation_id": "rsv_71", "payment_method_id": "pm_1" }` → `201 { "order_id": "o_5", "status": "PAID", "eta_minutes": 9 }`. Errors: `410 Gone` reservation expired, `402` payment failed.

---

## 5. Architecture & Diagrams

> 🖼️ **Architecture Diagram:** *Screenshot 2026-09-17 at 9.29.32 AM*
>
> `TODO: add diagram` — this screenshot is not in the repository. Add it as `images/quick-commerce-architecture.png` and embed with `![Architecture](../images/quick-commerce-architecture.png)`.

> 🆕 **Suggested (not from original notes):** Mermaid from the services and stores in the flow.

```mermaid
flowchart LR
    App[Customer App] --> GW[API Gateway]
    GW --> GEO[("Redis<br/>GEOSEARCH + cart + locks")]
    GW --> INV[Inventory Service]
    GW --> ORD[Order Service]
    INV --> ES[("Elasticsearch<br/>search by store_id")]
    INV --> IDB[("Inventory DB<br/>PostgreSQL")]
    ORD --> IDB
    ORD --> ODB[("Order DB<br/>PostgreSQL")]
    ORD -- "OrderPaid" --> K[["Kafka"]]
    K --> DSS[Dark Store Service]
    K --> DEL[Delivery Service]
    DSS --> Picker[Picker device]
    DEL --> Driver[Driver app]
```

> 📎 **Reference: Hello Interview "Gopuff" breakdown** ([Design a Local Delivery Service Like Gopuff](https://www.hellointerview.com/learn/system-design/problem-breakdowns/gopuff)). It is the closest published design (items in nearby distribution centers, delivery within about an hour), but it is a different system from the dark-store design above: no picking or rider handoff, availability is the **union across nearby DCs**, and orders are one ACID transaction. The flowchart is rebuilt from its "Initial Solution" and "Final Nearby Service" diagram labels.

```mermaid
flowchart LR
    U[User] --> API["API"]
    API -- "availability(location)" --> AV[Availability Service]
    AV -- "nearby DCs?" --> NS[Nearby Service]
    NS --> DCT[("DistributionCenter table<br/>(cached in memory)")]
    NS -- "prefiltered candidates" --> TT["Travel Time API"]
    AV -- "[(ITEM, DC)] -> { ITEM: QTY }" --> INV[("Inventory table<br/>read replicas + partitioned by region")]
    API -- "place order" --> OS[Orders Service]
    OS -- "one SERIALIZABLE transaction" --> PG[("Postgres leader<br/>Inventory + Orders + OrderItems")]
```

---

## 6. Core Flows

### High-Level Design (HLD) Flow

1. **Geo-Fencing (The Entry Point):** When the user opens the app, their GPS coordinates are sent to the system. The system uses a geospatial query to map the user to **one specific Dark Store** polygon. The user will *only* see inventory available in that specific store.
2. **Browsing & Search:** The user searches for "Milk". The `Inventory Service` queries Elasticsearch, filtering specifically for `store_id: XYZ` and `stock > 0`.
3. **The Checkout Race:** The user hits Checkout. The `Order Service` MUST perform an **Atomic Inventory Decrement**. It locks the item, deducts the stock, and creates the order. If the stock is 0, the transaction fails immediately.
4. **The Fulfillment Sprint (Event-Driven):** The order is saved to the SQL database, and an `OrderPaid` event is pushed to **Kafka**.
5. **Picking & Packing:** The `Dark Store Service` consumes the event. A picker inside the warehouse gets a notification on their device with an optimized walking route. They scan the milk (verifying the barcode) and bag it in under 2 minutes.
6. **Delivery:** The `Delivery Service` already knows drivers are waiting outside the dark store. It assigns the trip, and the driver leaves.

---

## 7. Deep Dives, Fault Tolerance & Scale

### Handling the Inventory Race Condition (The LLD Deep Dive)

1. When User A clicks checkout, do not just run an `UPDATE` query.
2. Use a Redis Lock or a Database Row Lock (`SELECT ... FOR UPDATE`).
3. Safely decrement:

```sql
UPDATE StoreInventory 
SET available = available - 1, reserved = reserved + 1 
WHERE store_id = X AND product_id = Y AND available > 0;
```

4. If that query returns 0 rows updated, it means the stock is gone, and you throw an "Out of Stock" error to the user before charging their card.

> 🆕 **Suggested (not from original notes):**
> - **Reservation expiry:** reservations last 3 min. A sweeper (or Redis key `rsv:{id}` with `EX 180` plus keyspace-notification) releases stock: `available += n, reserved -= n`. Without it, abandoned carts lock stock forever.
> - **Single-statement atomicity:** the conditional `UPDATE` alone is already atomic in PostgreSQL (row lock taken implicitly). The Redis lock is only needed if the flow spans multiple statements.
> - **Hot-SKU contention:** 1,000 users fighting for 10 cartons of milk serialise on one row. Mitigate by splitting the counter into N buckets per hot SKU (`store_id, product_id, bucket`) or admission-controlling through a per-SKU Redis queue.
> - **Elasticsearch staleness:** stock in the index lags by seconds; treat it as a hint only, and the DB `UPDATE` is the source of truth.
> - **Geofence lookup:** store polygons are static; cache the point-in-polygon result per ~100 m geohash cell for 1 h.
> - **Picker/driver failures:** if the Dark Store Service consumer crashes, Kafka redelivers; picking tasks are idempotent by `order_id`. If no driver is free, the order waits in a queue and the ETA shown to the user is recomputed.
> - **Payment after reserve:** reserve, then charge, then confirm; on charge failure, release the reservation.
> - **From the Hello Interview Gopuff breakdown (similar problem, not identical):**
>   - **Nearby lookup that respects drive time:** straight-line distance (Euclidean / Haversine) ignores traffic, rivers and borders, and calling a travel-time API for every DC is too many calls. Sync DC locations into memory every ~5 min, **prefilter** to a fixed radius (~60 miles, the most optimistic one-hour drive), then send only those candidates to the travel-time API. Dark stores in this design use a geofence instead, but the same prefilter-then-refine idea applies to rider ETA.
>   - **One ACID transaction for orders:** check stock, mark units ordered, and insert the order and its items in a single `SERIALIZABLE` Postgres transaction on the leader; if any item is unavailable the whole order fails. Simpler and safer than a distributed lock across separate stores (which needs sweeper jobs and risks deadlocks), at the cost of coupling inventory and orders.
>   - **Availability read scale:** 10M orders/day is ~100 orders/s; with ~10 page views per purchase and a 5% purchase rate that is ~20K availability queries/s. Use a short-TTL (~1 min) cache-aside Redis in front, or better, **read replicas with inventory partitioned by region** (e.g. first 3 digits of the zip code) so a query touches 1-2 partitions. Reads tolerate slight staleness; orders go to the leader.
> - See [caching](../fundamentals/caching.md), [message queues](../fundamentals/message-queues.md).

---

## 8. Trade-off Matrix

> 🆕 **Suggested (not from original notes):** built on the reasoning from your notes.

| Domain | Chosen | Alternatives | Why chosen / why alternatives lose |
| :--- | :--- | :--- | :--- |
| Inventory + Orders | **PostgreSQL (ACID)** | DynamoDB, Cassandra | Eventual consistency risks overselling; 5M inventory rows are small enough for one primary. |
| Search | **Elasticsearch** | PostgreSQL `LIKE`/`pg_trgm`, Algolia | Typo tolerance at scale; `pg_trgm` is slower on large catalogs; Algolia costs more per query. |
| Cart, geo-mapping | **Redis** | SQL, in-app memory | Sub-ms; `GEOSEARCH` is built in; SQL writes for every cart click are wasteful. |
| Last-item race | **Atomic conditional UPDATE (+ lock)** | Optimistic version check, queue per SKU | Single statement, no retries; optimistic loops thrash on hot SKUs; per-SKU queues add latency (use only for extreme hot items). |
| Fulfillment | **Kafka events** | Direct service calls | Decouples checkout from picker/driver slowness; replayable. |
