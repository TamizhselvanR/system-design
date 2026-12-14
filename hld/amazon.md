# E-Commerce Platform (Amazon / eBay) System Design

This document details the end-to-end system design for a massive-scale e-commerce platform (like Amazon or eBay) following the **Hello Interview System Design Framework**. It captures every architectural decision, flow, data model, API contract, and deep-dive trade-off directly from the video walkthrough.

## TL;DR

- **What:** A 10M-DAU e-commerce platform: search, cart, checkout, payment, inventory.
- **Components:** Gateway, Product / Cart / Order / Inventory / Payment services; Elasticsearch, Redis, DynamoDB, Cassandra, PostgreSQL, Kafka, Stripe.
- **Hard problem 1, overselling:** reserve stock with Cassandra LWT (conditional update), then permanently deduct after payment.
- **Hard problem 2, double charges:** client-generated `Idempotency-Key` checked before calling Stripe.
- **Hard problem 3, checkout spikes:** publish `OrderPaid` to Kafka; workers do the ACID PostgreSQL commit asynchronously.
- **Polyglot persistence:** each domain gets the store that fits its access pattern (see Section 8).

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

### 1.1 Functional Requirements
* **User Authentication:** Secure customer login, registration, and stateless session management via JWT.
* **Product Catalog & Search:** Browse product categories, view metadata, and execute full-text / fuzzy search with attribute filtering.
* **Shopping Cart Persistence:** Add, update, and persist items in an active shopping cart across user sessions and devices.
* **Order Management:** Place orders, view historical transactions, and track order fulfillment states.
* **External Payment Integration:** Securely process payments via an external provider (Stripe) with zero duplicate charges.
* **Real-Time Inventory Tracking:** Accurate, real-time stock checks and inventory reservation to prevent overselling.

### 1.2 Non-Functional Requirements
* **High Scalability:** 
  * Baseline support for **10 Million Daily Active Users (DAU)**.
  * Elastic tolerance for massive traffic surges (e.g., Black Friday, Cyber Monday, Prime Day flash sales).
* **Low Latency:** Sub-200ms page load times and sub-100ms API response times for read-heavy catalog paths.
* **High Availability (99.99%):** The browsing and cart-addition experience must remain available even if downstream fulfillment or payment subsystems experience transient degraded performance.
* **Strict Consistency where it matters:** 
  * Strong consistency for inventory deduction and financial transactions.
  * Eventual consistency for search catalog indexing and product metadata caching.

### 1.3 Out of Scope
* Customer reviews, ratings, and Q&A systems.
* Multi-channel merchant / third-party seller onboarding portal.
* Downstream warehouse logistics, routing algorithms, and customer email/SMS notifications.

---

## 2. Capacity & Scale Estimations

* **Traffic Profile:**
  * **DAU:** 10,000,000 users/day
  * **Read-to-Write Ratio:** ~100:1 (Heavy browsing vs. purchasing)
  * **Average Browsing Actions per User:** ~30 product views/day
  * **Average Total Read Requests:** $\approx 300\text{M requests/day}$
  * **Average Read QPS:** $\frac{300\text{M}}{86,400\text{ s}} \approx 3,500\text{ QPS}$
  * **Peak Read QPS (Black Friday $5\times$ surge):** $\approx 17,500 - 20,000\text{ QPS}$
  * **Peak Checkout / Write QPS:** $\approx 500 - 1,000\text{ QPS}$

> 🆕 **Suggested (not from original notes):**
> * Orders/day: assume 2% of DAU purchase → $10\text{M} \times 0.02 = 200\text{K orders/day}$; avg $\frac{200\text{K}}{86{,}400} \approx 2.3\text{ orders/s}$, peak (10× for flash sale) $\approx 25\text{ orders/s}$. The 500-1,000 write QPS above includes cart writes.
> * Storage: orders ≈ 2 KB incl. items → $200\text{K} \times 2\text{ KB} \times 365 \approx 146\text{ GB/year}$. Product catalog: 100M products × 5 KB ≈ 500 GB.
> * Bandwidth: peak 20K read QPS × ~10 KB JSON ≈ 200 MB/s ($\approx 1.6\text{ Gbps}$) at the API edge; images served from a CDN.

* **Latency SLA:**
  * Product details & Search: $< 200\text{ ms}$ (p99)
  * Cart operations: $< 50\text{ ms}$ (p99)
  * Payment & Order placement initiation: $< 1.5\text{ s}$

---

## 3. Core Entities & Data Model

The platform leverages **Polyglot Persistence**, using specialized databases optimized for each domain's write throughput, query semantics, and consistency guarantees:

```
+-----------------------------------------------------------------------------------------+
|                                    Polyglot Storage                                     |
+-----------------------------+-----------------------+-----------------------------------+
| Component / Data Tier       | Storage Engine        | Primary Purpose & Trade-off       |
+-----------------------------+-----------------------+-----------------------------------+
| Product Metadata Search     | Elasticsearch         | Inverted index, tokenized search  |
| Product Metadata Cache      | Redis (5m TTL)        | Sub-millisecond read throughput   |
| Inventory Database          | Cassandra             | High-throughput writes & LWT      |
| Cart Database               | DynamoDB              | Scalable NoSQL session store      |
| Cart Cache                  | Redis (24h TTL)       | Fast cart reads/updates           |
| Order Database              | PostgreSQL (ACID)     | Financial transactions & safety   |
| Event Bus                   | Apache Kafka          | High-throughput event buffering   |
+-----------------------------+-----------------------+-----------------------------------+
```

### 3.1 Entity Definitions & Relational Schemas

#### User Entity
* `user_id` (UUID, Primary Key)
* `email` (VARCHAR, Unique)
* `password_hash` (VARCHAR)
* `first_name`, `last_name` (VARCHAR)
* `created_at` (TIMESTAMP)

#### Product & Inventory Entities (Decoupled)
To prevent heavy catalog browsing from locking stock rows, **Product Metadata** and **Inventory Counts** are strictly separated into dedicated services and storage tiers:

* **Product Metadata (Product Service $\rightarrow$ Elasticsearch & Redis):**
  * `product_id` (UUID, Primary Key)
  * `title` (VARCHAR)
  * `description` (TEXT)
  * `category_id` (UUID)
  * `price` (DECIMAL(10,2))
  * `image_urls` (ARRAY / JSON)
  * `attributes` (JSONB) — size, color, brand, specs
  * `created_at`, `updated_at` (TIMESTAMP)

* **Inventory (Inventory Service $\rightarrow$ Cassandra Table):**
  * Keyed by `product_id`. Optimized for high concurrent increments/decrements with Paxos-backed **Lightweight Transactions (LWT)**.
  ```sql
  CREATE TABLE inventory_by_product (
      product_id UUID,
      available_stock INT,
      reserved_stock INT,
      PRIMARY KEY (product_id)
  );
  ```

#### Cart & CartItem Entities
* **Shopping Cart (Cart Service $\rightarrow$ DynamoDB & Redis):**
  * `user_id` (Partition Key, String)
  * `updated_at` (Timestamp)
  * `items` (List of Objects):
    * `product_id` (String)
    * `quantity` (Number)
    * `price_at_addition` (Number)

#### Order, OrderItem & Payment Entities (PostgreSQL)
Stored in relational PostgreSQL to enforce absolute referential integrity, constraints, and audit-proof financial records:

```sql
CREATE TABLE orders (
    order_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL,
    status VARCHAR(32) NOT NULL DEFAULT 'PENDING', -- PENDING, PAID, FULFILLED, CANCELLED
    shipping_address JSONB NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    order_item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
    product_id UUID NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL
);

CREATE TABLE payments (
    payment_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(order_id),
    stripe_payment_intent_id VARCHAR(128) UNIQUE NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    status VARCHAR(32) NOT NULL, -- SUCCEEDED, FAILED, REFUNDED
    idempotency_key VARCHAR(128) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

---

## 4. API Design

All endpoints communicate over HTTPS with stateless JWT authorization passed in the `Authorization: Bearer <token>` header.

### 4.1 Authentication
* `POST /auth/login`
  * **Request:**
    ```json
    {
      "email": "customer@example.com",
      "password": "securePassword123"
    }
    ```
  * **Response (200 OK):**
    ```json
    {
      "access_token": "eyJhbGciOiJIUzI1NiIs...",
      "token_type": "Bearer",
      "expires_in": 86400
    }
    ```

### 4.2 Product Search & Browsing
* `GET /products`
  * **Query Parameters:** `q` (query string), `category`, `min_price`, `max_price`, `page`, `limit`
  * **Response (200 OK):**
    ```json
    {
      "page": 1,
      "limit": 20,
      "total": 1420,
      "products": [
        {
          "product_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
          "title": "Wireless Noise-Canceling Headphones",
          "price": 199.99,
          "in_stock": true,
          "image_url": "https://cdn.example.com/items/headphone.jpg"
        }
      ]
    }
    ```

### 4.3 Cart Management
* `POST /cart/items`
  * **Headers:** `Authorization: Bearer <JWT>`
  * **Request:**
    ```json
    {
      "product_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "quantity": 2
    }
    ```
  * **Response (200 OK):**
    ```json
    {
      "message": "Item added to cart",
      "cart_total_items": 2
    }
    ```

### 4.4 Order Placement & Payment
* `POST /orders`
  * **Description:** Initiates an order, reserves the required inventory via Inventory Service, and returns a provisional `order_id`.
  * **Request:**
    ```json
    {
      "shipping_address_id": "addr_99182"
    }
    ```
  * **Response (201 Created):**
    ```json
    {
      "order_id": "ord_88192aef",
      "total_amount": 399.98,
      "status": "PENDING"
    }
    ```

* `POST /orders/{id}/pay`
  * **Headers:** `Idempotency-Key: <unique_uuid>`
  * **Request:**
    ```json
    {
      "payment_method_id": "pm_card_visa",
      "currency": "USD"
    }
    ```
  * **Response (200 OK):**
    ```json
    {
      "payment_status": "SUCCEEDED",
      "order_id": "ord_88192aef",
      "transaction_id": "pi_3L8Z012eZvKYlo2C1g9g"
    }
    ```

---

## 5. Architecture & Diagrams

### 5.1 Architecture Diagram (From Video)

The diagram below corresponds directly to the complete architecture presented in the video:

![Complete Architecture](../images/amazon-architecture.png)

```mermaid
flowchart LR
    Client[Client App] --> GW[Gateway]
    GW --> PS[Product Service]
    GW --> CS[Cart Service]
    GW --> OS[Order Service]
    PS --> ES[("Product Metadata<br/>Elasticsearch")]
    PS --> PC[("Product Cache<br/>Redis")]
    PS --> INV[Inventory Service]
    CS --> INV
    CS --> CDB[("Cart Database<br/>DynamoDB")]
    CS --> CC[("Cart Cache<br/>Redis")]
    OS --> INV
    OS --> CDB
    OS --> CC
    INV --> IDB[("Inventory Database<br/>Cassandra")]
    OS --> PAY[Payment Service]
    PAY --> Stripe["Third Party Payments Provider<br/>Stripe"]
    PAY --> K[["Kafka"]]
    K --> W[Workers]
    W --> ODB[("Order Database<br/>PostgreSQL")]
    W --> INV
```

### 5.2 Flow Diagram (From Video)

The second diagram labels the edges of each flow (cache TTLs, LWT, ACID commit):

![System Flow Diagram](../images/amazon-flow-diagram.png)

---

## 6. Core Flows

### Flow 1: Product Browsing & Search
1. The **Client App** sends an HTTPS search/browse request to the **Gateway**.
2. The Gateway authenticates the request and routes it to the **Product Service**.
3. **Query Resolution:**
   * Full-text search and complex attribute filters query **Product Metadata (Elastic Search)**.
   * Product details and metadata are checked against **Product Cache (Redis)** configured with a **5-minute TTL** (eliminating repeated primary database queries for popular hot items).
   * Real-time stock availability is verified by querying the **Inventory Service**, which accesses the **Inventory Database (Cassandra)** using **Lightweight Transactions (LWT)** to ensure buyers never see stale zero-inventory states.

### Flow 2: Cart Management
1. The **Client App** sends an "Add to Cart" or "Update Item" request via the **Gateway** to the **Cart Service**.
2. **Stock Verification:** The Cart Service queries the **Inventory Service** (Cassandra) to confirm the requested item quantity is currently available before adding it to the cart.
3. **Multi-tier Cart Storage:**
   * Active, frequently modified shopping carts are cached in **Cart Cache (Redis)** with a sliding **24-hour TTL** for sub-millisecond read/write access.
   * Carts are persisted to **Cart Database (DynamoDB)** (partitioned by `user_id`) to provide infinite horizontal auto-scaling write performance and durability across browser restarts or device switching.

### Flow 3: Checkout & Order Placement (Critical Path)
1. The **Client App** clicks checkout, triggering the **Order Service** via the **Gateway**.
2. **Cart Retrieval:** The Order Service retrieves the active items and quantities from **Cart Database (DynamoDB)** and **Cart Cache (Redis)**.
3. **Stock Reservation:** The Order Service calls the **Inventory Service** to issue a conditional reservation against the **Inventory Database (Cassandra)** (incrementing `reserved_stock` and checking `available_stock - reserved_stock >= requested_quantity`).
4. **Payment Processing:** The Order Service invokes the **Payment Service**, which calls the external **Third Party Payments Provider (Stripe)** using a client-supplied `Idempotency-Key` to safely charge the user.
5. **Event Decoupling:** Upon receiving synchronous success from Stripe, the Payment Service publishes an `OrderPaid` event onto **Kafka** and immediately responds to the user with an order confirmation.
6. **Asynchronous Finalization:**
   * Downstream **Workers** pull the `OrderPaid` event from **Kafka**.
   * The Workers initiate an ACID transaction in **Order Database (PostgreSQL)** to commit the immutable order records in `orders` and `order_items`, and log the payment transaction in `payments`.
   * The Workers invoke the **Inventory Service** to permanently deduct inventory in the **Inventory Database (Cassandra)** (decrementing both `available_stock` and `reserved_stock`).

---

## 7. Deep Dives, Fault Tolerance & Scale

### 7.1 Fault Tolerance & Resiliency
* **Circuit Breakers (e.g., Resilience4j / Envoy):**
  * External third-party payment gateways (Stripe) or downstream services can encounter degradation.
  * A circuit breaker trips if failure rates cross a defined threshold (e.g., $> 50\%$ over a 10-second window), failing fast immediately rather than exhausting thread pools and cascading outages to the API Gateway.
* **Payment Idempotency Keys:**
  * Network dropouts during mobile checkout often prompt users to tap "Submit" multiple times.
  * Every checkout request carries a client-generated UUID as an `Idempotency-Key`.
  * The payment layer verifies against Redis/PostgreSQL before invoking Stripe; subsequent duplicate requests return the cached result of the original transaction without double-charging.

### 7.2 Security & Compliance
* **PCI-DSS Compliance Offloading:**
  * No raw credit card numbers or CVVs touch the platform's application servers or databases.
  * Card collection is tokenized directly on the client side via Stripe Elements/SDKs, transferring compliance burden directly to Stripe.
* **Transport & Session Security:**
  * Mandatory TLS 1.3 encryption across all client-to-gateway and internal service-to-service links.
  * Stateless, short-lived JWTs (JSON Web Tokens) signed by a centralized Auth authority, verified at the API Gateway without database hits.

### 7.3 Observability & Telemetry
* **Metrics & Monitoring:** **Prometheus** scrapes operational metrics (QPS, p50/p95/p99 latencies, error codes, connection pool saturation), visualized in **Datadog / Grafana** dashboards.
* **Centralized Logging:** Microservices output structured JSON logs, ingested via Logstash/FluentBit into an **ELK stack** (Elasticsearch, Logstash, Kibana) for distributed trace analysis and debugging.
* **Incident Alerting:** Real-time alert definitions trigger automated **PagerDuty** rotations whenever SLA breaches occur (e.g., checkout error rate $> 0.5\%$, Kafka consumer lag $> 5000$).

---

## 8. Trade-off Matrix

| Domain | Technology Chosen | Alternatives Considered | Trade-Off Rationale |
| :--- | :--- | :--- | :--- |
| **Search** | **Elasticsearch** | PostgreSQL `ILIKE`, Algolia | Elasticsearch provides native fuzzy matching, tokenization, and horizontal sharding, offloading text search from transactional databases. |
| **Inventory** | **Cassandra (LWT)** | Redis, MySQL Locking | Cassandra delivers high write throughput during flash sales; Lightweight Transactions (Paxos) allow atomic conditional updates without locking entire tables. |
| **Cart** | **DynamoDB + Redis** | PostgreSQL, MySQL | Redis gives $< 5\text{ms}$ cart response times; DynamoDB scales write throughput linearly for millions of active shopping carts without connection pool bottlenecks. |
| **Orders** | **PostgreSQL** | DynamoDB, Cassandra | Orders require strict ACID guarantees, foreign keys, and multi-table transactional consistency that NoSQL cannot guarantee out of the box. |
| **Fulfillment** | **Kafka + Workers** | Synchronous REST Calls | Decouples payment confirmation from slow database commits and warehouse notifications; buffers high-load spikes during Black Friday. |
