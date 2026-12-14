# 🍔 Food Delivery System (DoorDash / Zomato) - System Design

> 🛵 **Swiggy-style additions:** blocks with this marker extend the original notes with how hyperlocal delivery apps like Swiggy and Zomato are publicly described (talks, engineering blogs, and how the product behaves). They are **not** from Swiggy's internal docs; exact internal service names, tech stack and numbers are unverified, so treat them as a plausible design, not a replica. The original notes and the 🆕 suggestions below are unchanged.

## TL;DR

- **What:** A three-sided marketplace (customer, restaurant, driver): browse restaurants, order, get matched with a driver, track live.
- **Components:** API Gateway; Catalog, Order and Delivery services; PostgreSQL (Catalog DB, Order DB, Delivery DB); Redis (cart, locks, driver geo-index); Kafka.
- **Hard problem 1, read-heavy browsing:** serve from Catalog DB, keep cart clicks in Redis instead of SQL.
- **Hard problem 2, slow downstream services at checkout:** Order Service publishes `OrderCreated` to Kafka and returns immediately.
- **Hard problem 3, nearest-driver matching:** Redis `GEOADD` / `GEORADIUS` over live driver locations.
- 🛵 **Hard problem 4, who can order from where (serviceability):** only show restaurants that are open, within a dynamic delivery radius, and have delivery-partner supply; cached per geo cell.
- 🛵 **Hard problem 5, matching delivery partners well, not just nearest:** dispatch timed to the food-ready estimate, assignment solved in small time windows across all pending orders, and nearby orders batched.
- 🛵 **Hard problem 6, a trustworthy ETA:** prep time + partner travel + waiting + last mile, recomputed on every event.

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
> **Functional**
> - Browse nearby restaurants and menus.
> - Build a cart and check out with payment.
> - Restaurant is notified and accepts the order.
> - A nearby driver is matched; the customer tracks the driver live.
>
> **Non-Functional**
> - Browsing p99 < 200 ms; cart updates p99 < 50 ms.
> - Checkout is strongly consistent (no lost or duplicated orders).
> - Availability 99.95%; browsing stays up even if Delivery Service is degraded.
> - Driver location freshness < 5 s.
>
> **Out of Scope:** ratings and reviews, promotions and coupons, restaurant onboarding, driver payouts, ML ETA prediction.

> 🛵 **Swiggy-style additions**
>
> **Functional**
> - Search restaurants **and dishes** (typo tolerant), filtered to what is deliverable to the user's address.
> - Restaurants **accept or reject** an order, update item availability, and mark food **ready**.
> - Delivery partners (DEs) receive offers, pick up, deliver, and the customer sees a live ETA and map position.
> - Cancellations and refunds when a restaurant rejects or no partner is found.
>
> **Non-Functional**
> - Order-to-doorstep promise honoured (typically 30-40 min); ETA error small and biased to **under-promise**.
> - Partner **idle/wait time at the restaurant** minimised; food delivered hot.
> - Graceful behaviour when supply is short (rain, peak, late night): fewer restaurants listed, higher fees, longer ETAs, not failed checkouts.
> - ML ETA modelling is treated at a high level here (inputs and where it plugs in), not model internals.

---

## 2. Capacity & Scale Estimations

> 🆕 **Suggested (not from original notes):**
> - **DAU:** 5M users; 1 order per 10 DAU → 500K orders/day.
> - **Order write QPS:** $\frac{500\text{K}}{86{,}400} \approx 6\text{ orders/s}$ average; lunch/dinner peak ≈ 10× → ~60 orders/s.
> - **Browse read QPS:** 5M × 20 browse requests = 100M/day → $\approx 1{,}150\text{ QPS}$ avg, peak 5× ≈ 6K QPS.
> - **Driver location writes:** 200K active drivers × 1 update / 4 s = **50K writes/s** (this dominates; absorbed by Redis, not SQL).
> - **Storage:** order ≈ 1.5 KB with items → $500\text{K} \times 1.5\text{ KB} \times 365 \approx 275\text{ GB/year}$. Catalog: 500K restaurants × 50 items × 0.5 KB ≈ 12.5 GB.
> - **Redis geo set:** 200K drivers × ~100 B ≈ 20 MB (trivial).
>
> 🛵 **Swiggy-style additions**
> - **Dispatch batches:** per city zone, collect pending orders and free partners every ~5-10 s. With 60 orders/s peak across ~100 zones, each zone sees well under 1 order/s, so each batch is tens of orders and hundreds of partners: small enough to solve in milliseconds.
> - **Restaurant app traffic:** each order generates ~5 restaurant-side events (sent, accepted, preparing, ready, handed over); at 60 orders/s that is ~300 events/s, tiny next to location traffic.
> - **Tracking reads:** customers poll every ~5-10 s while an order is active: ~100K active orders × 0.15 QPS ≈ **15K reads/s**, served from Redis, not SQL.
> - **Natural shard key = city / zone.** Orders, restaurants and partners are local, so (unlike [ticketing](ticketing.md), where everyone competes for one event's seats) geography shards cleanly and keeps blast radius small.

---

## 3. Core Entities & Data Model

The data models below come from the original notes (Low-Level Design Details).

### 3.1 Catalog Domain (Read-Heavy)

**Database Entities (PostgreSQL):**

- **Restaurant:** `id`, `name`, `latitude`, `longitude`, `is_active`
- **MenuItem:** `id`, `restaurant_id`, `name`, `price`, `is_available`

### 3.2 Order Domain (Write-Heavy & Transactional)

**Database Entities (PostgreSQL):**

- **Order:** `id`, `user_id`, `restaurant_id`, `total_amount`, `status` (`CREATED`, `ACCEPTED`, `PREPARING`, `OUT_FOR_DELIVERY`)
- **OrderItem:** `id`, `order_id`, `menu_item_id`, `quantity`, `price_at_checkout`

**Redis Usage:**

- **Cart State:** `HSET cart:{user_id} {item_id} {quantity}`
- **Concurrency Control:** Distributed locks via `SET lock:order:{order_id} NX EX 10` to prevent race conditions during status updates.

### 3.3 Delivery Domain (Streaming & Geospatial)

**Database Entities (PostgreSQL):**

- **Driver:** `id`, `name`, `status` (`OFFLINE`, `IDLE`, `ON_TRIP`)
- **Delivery:** `id`, `order_id`, `driver_id`, `pickup_time`, `dropoff_time`

**Redis Usage (Geospatial):**

- **Driver Locations:** `GEOADD driver:locations {long} {lat} {driver_id}` (Allows lightning-fast `GEORADIUS` queries to find the nearest driver when an order is ready).

> 🆕 **Suggested (not from original notes):** key types and indexes.
> ```sql
> CREATE TABLE restaurants (id UUID PRIMARY KEY, name TEXT NOT NULL, latitude DOUBLE PRECISION, longitude DOUBLE PRECISION, is_active BOOLEAN DEFAULT TRUE);
> CREATE TABLE menu_items (id UUID PRIMARY KEY, restaurant_id UUID REFERENCES restaurants(id), name TEXT, price NUMERIC(8,2), is_available BOOLEAN DEFAULT TRUE);
> CREATE INDEX idx_menu_restaurant ON menu_items(restaurant_id);
> CREATE TABLE orders (id UUID PRIMARY KEY, user_id UUID NOT NULL, restaurant_id UUID NOT NULL, total_amount NUMERIC(10,2), status VARCHAR(24) NOT NULL, created_at TIMESTAMPTZ DEFAULT now());
> CREATE INDEX idx_orders_user ON orders(user_id, created_at DESC);
> ```
> Use PostGIS (`GIST` index on a `geography` column) or a geohash column for `nearby` queries if the catalog is not served from a cache.

> 🛵 **Swiggy-style additions: more entities and the order state machine**
>
> | Entity | Fields / notes |
> | :--- | :--- |
> | **ServiceZone** | `zone_id`, city, polygon / H3 or geohash cells, `base_radius_km`, `is_enabled` (can be switched off when supply is short) |
> | **RestaurantStatus** | `restaurant_id`, `is_open`, `accepting_orders`, `current_load` (orders in prep), `prep_time_estimate_s`, `last_heartbeat_at` |
> | **Order** (extended) | adds `zone_id`, `delivery_address`, `promised_eta_at`, `payment_status`, `restaurant_accept_deadline_at` |
> | **OrderEvent** | append-only: `order_id`, `from_status`, `to_status`, `actor` (customer / restaurant / partner / system), `at` |
> | **DeliveryPartner (DE)** | `de_id`, `status` (`OFFLINE`, `FREE`, `ASSIGNED`, `AT_RESTAURANT`, `DELIVERING`), `zone_id`, `last_ping_at`, active `batch_id` |
> | **Batch** | `batch_id`, `de_id`, ordered list of pickups and drop-offs |
> | **Offer** | `order_or_batch_id`, `de_id`, `expires_at`, outcome (`ACCEPTED` / `REJECTED` / `TIMED_OUT`) |
>
> **Order state machine** (extends the original `CREATED, ACCEPTED, PREPARING, OUT_FOR_DELIVERY`):
> ```
> CREATED -> PAID -> SENT_TO_RESTAURANT -> ACCEPTED -> PREPARING -> READY -> PICKED_UP -> DELIVERED
>                         |                   |
>                         +-> REJECTED / TIMED_OUT ----> CANCELLED (refund)
> ```
> Every transition is a **conditional update** so concurrent actors cannot corrupt state, and each one writes an `OrderEvent` row in the same transaction:
> ```sql
> UPDATE orders SET status = 'ACCEPTED' WHERE order_id = :id AND status = 'SENT_TO_RESTAURANT';  -- 0 rows => stale/duplicate
> ```

---

## 4. API Design

**Catalog Domain**

- `GET /restaurants/nearby?lat={x}&long={y}`
- `GET /restaurants/{id}/menu`

**Order Domain**

- `POST /cart/add` (Payload: `item_id`, `quantity`)
- `POST /order/checkout` (Payload: `user_id`, `restaurant_id`, `payment_info`)
- `PATCH /order/{id}/status` (Payload: `new_status`)

**Delivery Domain**

- `PUT /driver/location` (Payload: `driver_id`, `lat`, `long`)
- `GET /order/{id}/track`

> 🆕 **Suggested (not from original notes):** example payloads and status codes.
>
> `POST /order/checkout` with header `Idempotency-Key: 7f3c...` (prevents a double-tap creating two orders):
> ```json
> { "restaurant_id": "r_102", "payment_method_id": "pm_card_visa", "delivery_address_id": "addr_55" }
> ```
> `201 Created`:
> ```json
> { "order_id": "ord_9912", "status": "CREATED", "total_amount": 24.50 }
> ```
> Errors: `400` empty cart, `402` payment declined, `409` duplicate idempotency key with different body, `422` restaurant closed.
>
> `GET /order/{id}/track` → `200`:
> ```json
> { "order_id": "ord_9912", "status": "OUT_FOR_DELIVERY", "driver": { "lat": 12.9716, "long": 77.5946 }, "eta_seconds": 540 }
> ```
> `PUT /driver/location` → `204 No Content` (fire-and-forget, high frequency).

> 🛵 **Swiggy-style additions**
>
> **Discovery**
> - `GET /search?q=biryani&lat=&long=` → restaurants and dishes, already filtered to deliverable ones.
> - `GET /restaurants/nearby?lat=&long=` now returns only serviceable, open restaurants with a per-restaurant ETA.
>
> **Restaurant app**
> - `POST /restaurant/orders/{id}/accept` (body `{ "prep_time_minutes": 15 }`) / `.../reject`
> - `POST /restaurant/orders/{id}/ready` ("food ready" button; triggers dispatch re-evaluation)
> - `PATCH /restaurant/items/{id}` `{ "is_available": false }` (out of stock) and `PATCH /restaurant/status` (busy / closed)
>
> **Delivery partner app**
> - `PUT /de/location` (every ~3-5 s, fire-and-forget) and `PUT /de/status`
> - `POST /de/offers/{id}/accept` or `/reject`
> - `POST /de/orders/{id}/picked-up` and `/delivered`
>
> **Customer tracking:** `GET /order/{id}/track` returns status, partner position and a refreshed ETA; the app polls every ~5-10 s (or opens an SSE stream). Checkout keeps `Idempotency-Key`.

---

## 5. Architecture & Diagrams

> 🖼️ **Architecture Diagram:** *Screenshot 2026-09-17 at 8.57.49 AM*
>
> `TODO: add diagram` — this screenshot is not in the repository (`images/` only contains the Amazon diagrams). Add it as `images/food-delivery-architecture.png` and embed with `![Architecture](../images/food-delivery-architecture.png)`.

> 🆕 **Suggested (not from original notes):** Mermaid built from the services and stores in the flows below.

```mermaid
flowchart LR
    Client[Client] --> GW[API Gateway]
    GW --> CAT[Catalog Service]
    GW --> ORD[Order Service]
    GW --> DEL[Delivery Service]
    CAT --> CDB[("Catalog DB<br/>PostgreSQL")]
    ORD --> R[("Redis<br/>cart + locks")]
    ORD --> ODB[("Order DB<br/>PostgreSQL")]
    ORD -- "OrderCreated" --> K[["Kafka Broker"]]
    K --> CAT
    K --> DEL
    DEL --> RG[("Redis<br/>geo index")]
    DEL --> DDB[("Delivery DB<br/>PostgreSQL")]
    DEL -- "DriverAssigned" --> K
```

> 🛵 **Swiggy-style additions: fuller architecture** (built from the public description of hyperlocal delivery; the original diagram above is unchanged)

```mermaid
flowchart LR
    C[Customer App] --> GW[API Gateway]
    RA[Restaurant App] --> GW
    DA[Delivery Partner App] --> GW

    GW --> DISC[Discovery / Search Service]
    DISC --> SRV[Serviceability Service]
    DISC --> ES[("Elasticsearch<br/>restaurants + dishes")]
    SRV --> LC[("Listing cache<br/>Redis, per geo cell")]
    CDB[("Catalog DB")] -. "CDC" .-> ES
    CDB -. "invalidate" .-> LC

    GW --> CART[("Redis<br/>cart")]
    GW --> ORD[Order Service<br/>state machine]
    ORD --> ODB[("Order DB<br/>PostgreSQL + order_events")]
    ORD --> PAY[Payment Service]
    PAY --> PG["Payment gateway"]
    ORD -- "OrderPaid / transitions" --> K[["Kafka<br/>key = order_id"]]

    K --> RS[Restaurant Service]
    RS --> RA
    K --> DISP[Dispatch Service<br/>windowed assignment + batching]
    K --> NOTIF[Notification Service]
    K --> ETA[ETA / Prep-time Service]

    GW --> LOC[Partner Location Service]
    LOC --> GEO[("Redis geo + heartbeat<br/>sharded by city")]
    DISP --> GEO
    DISP --> OFF[("Offers<br/>Redis, TTL")]
    DISP --> DA
    ETA --> GEO
    ETA --> MAPS["Routing / maps API"]
    GW --> TRK[Tracking API]
    TRK --> GEO
    TRK --> ETA
```

Gateway and LB background: [load balancing & gateways](../fundamentals/load-balancing-gateways.md). Search background: [Elasticsearch](../databases/elasticsearch.md).

---

## 6. Core Flows

### Flow 1: Browsing and Building the Cart (The Read Path)

This flow is all about low latency and handling massive amounts of read traffic.

1. **Browsing:** The user opens the app to find food. The `Client` sends a request to the `API Gateway` (e.g., "Find restaurants near me").
2. **Routing:** The Gateway routes this to the `Catalog Service`.
3. **Fetching:** The `Catalog Service` queries the `Catalog DB` to retrieve active restaurants and menus, returning the data to the user.
4. **Adding to Cart:** As the user selects items, the Client sends "Add to Cart" requests through the Gateway to the `Order Service`.
5. **Transient Storage:** Instead of hitting a heavy SQL database for every single button click, the `Order Service` instantly saves these cart updates into `Redis`. This keeps the app feeling blazing fast and protects your relational database from unnecessary write load.

### Flow 2: Checkout and Order Creation (The Write Path)

This is the most critical transactional flow. It must be highly reliable and strictly consistent.

1. **Placing the Order:** The user clicks "Checkout". The request hits the `Order Service`.
2. **Validation & Commitment:** The `Order Service` pulls the final cart from `Redis`, calculates the total, and processes payment. It then securely writes the final, immutable order record to the `Order DB` with a status of `CREATED`.
3. **Event Publishing:** This is where the decoupled architecture kicks in. Instead of the Order Service synchronously calling the Restaurant and Delivery services (which would cause a massive bottleneck if one of them is slow), the `Order Service` acts as a producer. It publishes an `OrderCreated` event to the `Kafka Broker` and immediately returns a "Success" response to the user.

### Flow 3: Fulfillment and Tracking (The Event-Driven Path)

This flow demonstrates how background systems react to the user's order without slowing down the main application.

1. **Restaurant Notification:** The `Catalog Service` (or a dedicated restaurant tablet API) is a consumer listening to Kafka. It picks up the `OrderCreated` event and alerts the kitchen to start cooking.
2. **Driver Matching:** Simultaneously, the `Delivery Service` consumes that same Kafka event. It queries `Redis` (using its Geospatial indexes) to find the exact coordinates of the nearest active drivers and pings their apps with a delivery offer.
3. **Driver Assignment:** A driver accepts the trip. The `Delivery Service` records this match in the `Delivery DB` and publishes a `DriverAssigned` event back to Kafka.
4. **Live Tracking:** As the driver moves, their app continuously blasts coordinate updates to the `Delivery Service`, which updates `Redis`. The customer's app queries the `Delivery Service` to see the car moving on the map in real-time.

> 🛵 **Swiggy-style additions: flows**
>
> ### Flow 0: Discovery (what the user is allowed to see)
> 1. App sends the saved address (lat/long) → **Serviceability Service** maps it to a `zone_id` and a geo cell.
> 2. It reads the cached **list of restaurants for that cell** (precomputed from the catalog, refreshed every minute or on change), then filters live: open, `accepting_orders`, within that restaurant's current delivery radius, and the zone has partner supply.
> 3. Ranking (relevance, rating, ETA, promotions) is applied on the filtered list; search goes to Elasticsearch with a geo filter and the same serviceability check.
>
> ### Flow 4: Restaurant acceptance and preparation
> 1. After payment succeeds, Order Service sets `SENT_TO_RESTAURANT` and emits an event; the Restaurant Service pushes it to the restaurant app (push plus a WebSocket / polling fallback; a call or SMS fallback if the app is silent).
> 2. The restaurant **accepts** (optionally adjusting prep time) or **rejects**. A deadline timer is set at send time; if it passes, the order moves to `TIMED_OUT`, the customer is refunded and offered alternatives.
> 3. On accept, the ETA service computes `food_ready_at = accepted_at + predicted_prep_time`.
> 4. The restaurant marks **ready** (or the system infers it); this corrects the estimate and feeds the model.
>
> ### Flow 5: Dispatch (timing, assignment, batching)
> 1. Dispatch does **not** assign at checkout. For each accepted order it computes a dispatch time: `food_ready_at − (partner travel time to the restaurant + buffer)`, so the partner arrives about when the food is ready.
> 2. Every ~5-10 s per zone, Dispatch takes the orders that are now due and all free (or soon-free) partners, scores each pair by cost (pickup travel time, expected wait at restaurant, delay to the customer promise, detour if batched) and solves the **assignment** across the whole set.
> 3. Compatible orders (pickups within ~1-2 km, drop-offs in a similar direction, extra delay under a threshold) are **batched** into one partner's route.
> 4. An **offer** is sent to the chosen partner with a short TTL (`SET offer:{id}:{de} EX 20`). Accept → `ASSIGNED`; reject or timeout → the order re-enters the next window.
> 5. Partner pings `AT_RESTAURANT`, `picked-up`, `delivered`; each is a state transition with an event.
>
> ### Flow 6: Live tracking and ETA
> 1. Partner location pings (3-5 s) go to the Location Service → Redis geo + `last_ping_at`, and onto Kafka for analytics.
> 2. Customer app polls `GET /order/{id}/track`; the Tracking API returns the partner's position and an ETA recomputed from current status, remaining distance and traffic.

---

## 7. Deep Dives, Fault Tolerance & Scale

From the original notes:

- **Decoupling via Kafka:** the Order Service never calls Restaurant or Delivery synchronously, so a slow consumer cannot stall checkout.
- **Race conditions on status updates:** `SET lock:order:{order_id} NX EX 10` (distributed lock with 10 s expiry).
- **Cart off SQL:** cart clicks go to Redis hashes to protect the relational DB from write load.

> 🆕 **Suggested (not from original notes):**
> - **Order write atomicity (dual-write problem):** writing `Order DB` then publishing to Kafka can lose the event if the process crashes in between. Use the **transactional outbox**: insert the order and an `outbox` row in one transaction; a relay publishes the outbox to Kafka.
> - **Idempotent consumers:** consumers dedupe on `order_id`; Kafka delivery is at-least-once.
> - **Driver offer timeout:** offer to the nearest driver for 15 s; on no answer, offer to the next. Track offers in Redis with `SET offer:{order_id}:{driver_id} EX 15`.
> - **Driver location TTL:** keep the geo set fresh with a companion `driver:heartbeat:{id}` key (TTL 30 s); drivers without a heartbeat are removed (`ZREM`), otherwise `GEORADIUS` returns offline drivers.
> - **Hot Redis geo key:** shard `driver:locations` by city/geohash prefix so one key never exceeds one node.
> - **Cart persistence:** Redis cart keys get a 24 h TTL; losing a cart on Redis failure is acceptable.
> - **Payment failure:** if payment fails before the order is written, no order exists; if the order write fails after charging, refund via compensating action.
> - **Observability:** order-created-to-driver-assigned latency, Kafka consumer lag, Redis geo query p99.
> - See [message queues](../fundamentals/message-queues.md), [caching](../fundamentals/caching.md).

> 🛵 **Swiggy-style additions: deep dives**
>
> **7.1 Serviceability and demand shaping**
> - Delivery radius is **dynamic**, not fixed: shrink it (and hide far restaurants) when partners are scarce, when it rains, or at peak. This protects ETAs instead of accepting orders that will be late.
> - Per-restaurant **load control**: if `current_load` exceeds kitchen capacity, raise `prep_time_estimate_s`, show "busy", or pause new orders.
> - Levers when supply is short, in order: longer ETA, higher delivery fee (surge-style), smaller radius, pause a zone (`is_enabled = false`).
> - Cache restaurant lists **per geo cell** (geohash / H3), TTL ~1 min; invalidate on menu or status change. Filter open / busy at read time so the cache can be coarse.
>
> **7.2 Why not "nearest driver first"?**
> - Greedy nearest assignment is locally good and globally bad: it can strand an order whose only nearby partner was just taken.
> - A **windowed batch assignment** over all pending orders and free partners (min-cost matching or a heuristic) lowers total pickup distance and waiting, at the cost of a few seconds of added latency.
> - **Timing matters as much as distance:** assigning too early leaves the partner idle at the restaurant (cost, congestion); too late lets food go cold. Re-run when the prep estimate changes or the restaurant presses "ready".
> - **Batching** raises partner productivity but must respect a max added delay per order and food compatibility (hot with cold).
>
> **7.3 ETA**
> - `ETA = restaurant prep + partner travel to restaurant + wait at restaurant + travel to customer + buffer`.
> - Prep time comes from a model per restaurant, time of day and **current kitchen load**; travel times from a routing/maps service with traffic. Both are only inputs here.
> - Show a slightly conservative number; recompute on every transition, and alert operations when the live ETA drifts past the promise.
>
> **7.4 Reliability**
> - **Per-order ordering:** key Kafka by `order_id` so one order's events are processed in sequence; consumers are idempotent on `(order_id, to_status)`.
> - **Outbox** for the order write + Kafka publish (see the 🆕 note above).
> - **Restaurant silent:** deadline timer → retry channel (push → call) → auto-cancel + refund.
> - **Partner goes offline:** no ping for ~30 s removes them from the geo set; an assigned order is re-queued with priority.
> - **No partner found:** keep the order in the window loop, widen the search radius, raise the incentive, and notify the customer if the promise will slip; cancel and refund after a limit.
> - **Payment:** authorize at checkout, capture on delivery (or on restaurant accept), refund via compensation on cancel. Use idempotency keys and a webhook handler keyed by `order_id`.
> - **Blast radius:** shard stores and queues by city / zone, so one city's incident doesn't take down the rest.
>
> **7.5 What is intentionally not done**
> - No synchronous calls from checkout to restaurant or dispatch (Kafka decouples them).
> - No SQL writes on cart clicks or location pings.
> - No global geo key: one Redis geo set per city / zone.

---

## 8. Trade-off Matrix

> 🆕 **Suggested (not from original notes):**

| Domain | Chosen | Alternatives | Why chosen / why alternatives lose |
| :--- | :--- | :--- | :--- |
| Catalog, Orders, Delivery records | **PostgreSQL** | DynamoDB, MongoDB | Orders need ACID and joins (order to items); data volume (hundreds of GB) fits one sharded relational setup. NoSQL gives no benefit at this size. |
| Cart | **Redis hash** | SQL row per cart | Per-click writes would hammer SQL; carts are disposable so durability is not needed. |
| Driver locations | **Redis GEO** | PostGIS, DynamoDB | 50K writes/s of throwaway data; PostGIS write amplification is too high; DynamoDB has no native radius query. |
| Order to fulfillment | **Kafka events** | Synchronous REST | Sync calls couple checkout latency to the slowest service; Kafka buffers and replays. |
| Status-update safety | **Redis lock (`NX EX`)** | DB `SELECT ... FOR UPDATE` | Lock is cheap and short-lived; row locks would hold DB connections. Fall back to a row version column if stricter safety is needed. |
| 🛵 Restaurant discovery | **Elasticsearch + per-cell listing cache, live serviceability filter** | Query SQL with a radius on every request | Radius SQL on every browse (~6K QPS peak) is wasteful; coarse cached lists plus a cheap live filter are fast and fresh enough. |
| 🛵 Delivery radius | **Dynamic (load / weather / supply)** | Fixed radius | Fixed radius accepts orders that will be late when supply drops. |
| 🛵 Partner assignment | **Windowed batch matching + timed dispatch** | Nearest driver at order time | Greedy nearest ignores global cost and food-ready timing, causing waiting and cold food. |
| 🛵 Order status | **State machine with conditional updates + `order_events`** | Free-form status field | Concurrent actors (customer, restaurant, partner, system) need guarded transitions and an audit trail for refunds. |
| 🛵 Tracking | **Poll Redis every 5-10 s (or SSE)** | Push every ping over WebSockets to all customers | Polling is cheap and simple at ~15K reads/s; WebSockets add connection state for little visible gain. |
| 🛵 Sharding | **By city / zone** | By user or order id | Everything is geographically local, so city shards keep queries and failures contained. |
