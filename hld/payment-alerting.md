# 🚨 Payment Alerting System - System Design

## TL;DR

- **What:** A stream-processing alert engine downstream of payments: 2,000 TPS evaluated against ~100,000 user rules (failure-rate spikes, auth-rate drops) over 5 min to 24 h sliding windows.
- **Components:** Kafka (`normalized-events`, `rule-updates`, `triggered-alerts`), Stream Alert Evaluator fleet, Redis Cluster (ZSET windows + state), PostgreSQL (rules, incidents), Notification Dispatch Service.
- **Hard problem 1, hot partitions:** partition by compound key `merchant_id + transaction_id`, not `merchant_id`.
- **Hard problem 2, race-free sliding window and alert spam:** one atomic Redis Lua script (evict, add, compute, edge-triggered state).
- **Hard problem 3, at-least-once without double counting:** manual offset commit after Lua success; ZSET members unique by `transaction_id`.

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

### 1.1 Problem Statement

**Real-Time Payment Alerting & Anomaly Detection**

Design a stream-processing alerting engine that sits downstream from a payment ingestion pipeline. The system must evaluate a continuous stream of normalized transaction events (up to 2,000 TPS) against tens of thousands of user-configured rules (e.g., authorization rate drops, failure spikes). It must calculate ratios over sliding time windows, accurately track incident states to prevent alert fatigue, and guarantee at-least-once delivery of notifications to external channels (Slack, Email, SMS).

### 1.2 Clarifications & System Requirements

- **Scale:** 2,000 merchants; \~100,000 active rules.
- **Throughput:** Peak 2,000 events/sec.
- **Evaluation Windows:** User-configurable sliding windows ranging from 5 minutes to 24 hours.
- **Rule Complexity:** Must support absolute counts and ratios (e.g., Failure Rate > 85%) combined with Minimum Volume thresholds (e.g., > 50 transactions).
- **Notification UX:** Edge-triggered state alerting. The system must alert on the initial breach, remain silent during ongoing continuous breaches to prevent spam, and automatically send a "Recovered" alert when the metrics return to normal.
- **Delivery Guarantees:** Strict at-least-once processing; no dropped alerts during worker crashes, and no double-counting of retried Kafka events.

> 🆕 **Suggested (not from original notes):** alert latency p99 < 5 s from event to Slack message; availability 99.9% for evaluation. **Out of scope:** the payment ingestion pipeline itself, rule-authoring UI, ML anomaly detection, alert on-call escalation policies.

---

## 2. Capacity & Scale Estimations

> 🆕 **Suggested (not from original notes):**
> - **Event rate:** 2,000 events/s peak; avg assumed 1,000/s → 86.4M events/day.
> - **Rule evaluations:** if each event matches ~5 rules for its merchant → 10,000 Lua calls/s at peak. Redis handles >100K ops/s per node, so a 3-6 shard cluster is comfortable.
> - **Window memory (worst case):** a 24 h window at 2,000 events/s for one mega-merchant = 172.8M ZSET members × ~60 B ≈ **10 GB** for one key (this is why long windows need bucketing, see Section 7). Typical merchant: 1M events/day × 60 B = 60 MB.
> - **Total Redis memory:** windows are shared by (merchant, window size), not per rule. 2,000 merchants × 3 distinct windows × ~100 MB ≈ **600 GB worst case** with raw ZSETs; with time-bucketed counters for windows over 1 h this drops to well under 50 GB.
> - **Kafka:** 2,000 msg/s × 500 B = 1 MB/s; 24 partitions give headroom for 12 consumers.
> - **Alerts:** <100/min typical; trivial.

---

## 3. Core Entities & Data Model

### Storage Design

- **PostgreSQL (OLTP):** Acts as the durable Source of Truth for rule configurations and a historical log of all fired alerts/incidents.
- **Redis (In-Memory Data Grid):** \* **Rules Cache:** A separate Redis logical database (or cluster) serving as a fallback for worker in-memory caches.
  - **Window State (ZSET):** Stores sliding window data using `ZREMRANGEBYSCORE` for chronological eviction.
  - **Incident State (KV):** Stores the edge-triggered state tracking (`ALARM`).

> 🆕 **Suggested (not from original notes):**
> ```sql
> CREATE TABLE rules (
>   rule_id UUID PRIMARY KEY, merchant_id BIGINT NOT NULL, metric VARCHAR(32),  -- FAILURE_RATE, AUTH_RATE, COUNT
>   threshold NUMERIC(5,2), min_volume INT, window_seconds INT CHECK (window_seconds BETWEEN 300 AND 86400),
>   channels JSONB, enabled BOOLEAN DEFAULT TRUE, updated_at TIMESTAMPTZ DEFAULT now());
> CREATE INDEX idx_rules_merchant ON rules(merchant_id) WHERE enabled;
> CREATE TABLE incidents (
>   incident_id UUID PRIMARY KEY, rule_id UUID REFERENCES rules, started_at TIMESTAMPTZ, resolved_at TIMESTAMPTZ,
>   peak_ratio NUMERIC(5,2));
> ```
> Redis keys: `win:{merchant}:{rule}:total` (ZSET, score = event time, member = `transaction_id`), `win:{merchant}:{rule}:failed` (ZSET), `state:{merchant}:{rule}` (string `ALARM`). The `{merchant}` hash tag keeps a rule's three keys on one cluster slot, which the multi-key Lua script requires.

---

## 4. API Design

The original notes describe the event-driven pipeline rather than REST endpoints (Kafka topics `normalized-events`, `rule-updates`, `triggered-alerts`).

> 🆕 **Suggested (not from original notes):**
>
> Rule management API: `POST /v1/rules` (header `Idempotency-Key`), `PUT /v1/rules/{id}`, `DELETE /v1/rules/{id}`, `GET /v1/merchants/{mid}/incidents`.
> ```json
> { "merchant_id": 77, "metric": "FAILURE_RATE", "threshold": 85, "min_volume": 50, "window_seconds": 300, "channels": ["slack:#payments"] }
> ```
> `201 Created` `{ "rule_id": "..." }`; `400` invalid window; `409` duplicate rule. After commit to PostgreSQL the API publishes to `rule-updates`.
>
> Kafka event `normalized-events`:
> ```json
> { "transaction_id": "t_1", "merchant_id": 77, "status": "FAILED", "amount": 42.1, "ts": 1762081200 }
> ```
> `triggered-alerts` payload: `{ "rule_id": "...", "type": "FIRE_ALERT", "ratio": 90.0, "window_total": 1200, "ts": 1762081201 }`.

---

## 5. Architecture & Diagrams

> 🖼️ **Architecture Diagram:** *Screenshot 2026-06-05 at 2.44.11 AM*
>
> `TODO: add diagram` — this screenshot is not in the repository. Add it as `images/payment-alerting-architecture.png` and embed with `![Architecture](../images/payment-alerting-architecture.png)`.

```mermaid
flowchart TD
    KafkaEvents["Kafka: normalized-events"]
    RuleUpdates["Kafka: rule-updates"]
    RulesDB[("PostgreSQL: Rules Source of Truth")]
    RedisState[("Redis Cluster: ZSET Windows and State")]
    subgraph SPL ["Stream Processing Layer"]
        AlertEval["Stream Alert Evaluator Fleet"]
    end
    KafkaAlerts["Kafka: triggered-alerts"]
    NotifWorker["Notification Dispatch Service"]
    ExtProviders["Slack / Email / Webhooks"]

    RuleUpdates -- "1. Invalidate/Update Cache" --> AlertEval
    AlertEval -- "2. Fallback Fetch" --> RulesDB
    KafkaEvents -- "3. Consumes stream" --> AlertEval
    AlertEval -- "4. Atomic Eval Lua Script" --> RedisState
    AlertEval -- "5. Publishes State Transition" --> KafkaAlerts
    KafkaAlerts -- "6. Consumes alert" --> NotifWorker
    NotifWorker -- "7. Dispatches" --> ExtProviders
```

*(This is your original diagram source, moved from a plain `txt` block into a rendered `mermaid` block with labels quoted.)*

---

## 6. Core Flows

### Flow Walkthrough

1. **Rule Caching:** The `AlertEval` worker fleet maintains an in-memory cache of all active rules. It subscribes to a `rule-updates` Kafka topic to receive real-time, event-driven cache updates from the UI/API, eliminating database polling.
2. **Stream Ingestion:** Workers consume transactions from the `normalized-events` Kafka topic.
3. **Atomic State Evaluation:** For every event, the worker executes a single Redis Lua Script. This script cleans the sliding window, adds the new event, calculates the ratio, checks the current incident state (`OK` vs `ALARM`), and determines if an alert must be fired.
4. **Decoupled Dispatch:** If an alert is triggered, the worker publishes a payload to `triggered-alerts`. A separate Notification Service handles external API retries (Slack, SendGrid), ensuring third-party downtime does not block the real-time stream processor.

### Flow: Sliding Window Scenarios & Lua Scripts

To ensure zero race conditions, absolute mathematical accuracy, and zero network-latency bottlenecks, the entire four-step evaluation process (Evict -> Add -> Calculate -> State Check) is encapsulated in a single, atomic Lua script executed natively inside Redis.

### The Core Lua Script

This script takes the incoming event and evaluates the state transition. It returns one of three actions to the worker: `FIRE_ALERT`, `FIRE_RECOVERY`, or `DO_NOTHING`.

```lua
-- Keys Passed from Worker
local key_window_total = KEYS[1]
local key_window_failed = KEYS[2]
local key_state = KEYS[3]

-- Arguments Passed from Worker
local current_time = tonumber(ARGV[1])
local window_start_time = tonumber(ARGV[2]) -- (current_time - window_size_in_seconds)
local transaction_id = ARGV[3]
local transaction_status = ARGV[4]
local rule_threshold = tonumber(ARGV[5])
local min_volume = tonumber(ARGV[6])

-- STEP 1: Slide the Window (Evict data older than the lookback window)
redis.call('ZREMRANGEBYSCORE', key_window_total, '-inf', window_start_time)
redis.call('ZREMRANGEBYSCORE', key_window_failed, '-inf', window_start_time)

-- STEP 2: Add the New Event (Idempotent by transaction_id)
redis.call('ZADD', key_window_total, current_time, transaction_id)
if transaction_status == 'FAILED' then
    redis.call('ZADD', key_window_failed, current_time, transaction_id)
end

-- STEP 3: Evaluate the Math
local total_count = redis.call('ZCARD', key_window_total)
local failed_count = redis.call('ZCARD', key_window_failed)
local current_ratio = 0

if total_count > 0 then
    current_ratio = (failed_count / total_count) * 100
end

-- STEP 4: Edge-Triggered State Tracking
local current_state = redis.call('GET', key_state) or "OK"
local required_action = "DO_NOTHING"

-- Logic Branch A: Threshold is currently breached
if total_count >= min_volume and current_ratio >= rule_threshold then
    if current_state == "OK" then
        -- Edge Crossed: System just broke.
        redis.call('SET', key_state, "ALARM")
        required_action = "FIRE_ALERT"
    end
    -- If state is already ALARM, we do nothing (prevents bombardment)

-- Logic Branch B: System is healthy
else
    if current_state == "ALARM" then
        -- Edge Crossed: System just recovered.
        redis.call('DEL', key_state)
        required_action = "FIRE_RECOVERY"
    end
    -- If state is already OK, we do nothing.
end

return required_action
```

### Scenario Breakdown

**Scenario A: Standard Ingestion (No Breach)**

- **Condition:** A normal transaction arrives. Failure rate is at 5%, threshold is 85%.
- **Execution:** The Lua script evicts old data, adds the new transaction to `key_window_total`. The math calculates 5%. The script checks `key_state`, sees it is `OK`, and falls into the healthy branch.
- **Result:** Returns `DO_NOTHING`.

**Scenario B: The Initial Incident (The Breach)**

- **Condition:** A massive gateway failure occurs. The new event pushes the sliding window ratio to 90%.
- **Execution:** The math calculates 90%. The script checks `key_state` and sees `OK`. It changes the state via `SET state ALARM`.
- **Result:** Returns `FIRE_ALERT`. The worker publishes to the Kafka alerts topic.

**Scenario C: Ongoing Outage (Preventing Bombardment)**

- **Condition:** Five minutes later, the gateway is still down. A new failed transaction pushes the ratio to 92%.
- **Execution:** The math calculates 92%. The script checks `key_state` and sees `ALARM`. It recognizes the merchant has already been notified of this continuous incident.
- **Result:** Returns `DO_NOTHING`. The worker commits the Kafka offset and stays silent.

**Scenario D: The Recovery (Incident Resolved)**

- **Condition:** The gateway comes back online. Successful transactions flood in. The old failures slide out of the window (`ZREMRANGEBYSCORE` removes them). The ratio drops to 12%.
- **Execution:** The math calculates 12%. The script checks `key_state` and sees `ALARM`. It recognizes the metrics have returned to a healthy state. It executes `DEL key_state` to wipe the alarm.
- **Result:** Returns `FIRE_RECOVERY`. The worker sends a message to Slack/Email stating: *"Incident Resolved: Failure rates have returned to normal."*

---

## 7. Deep Dives, Fault Tolerance & Scale

### Multi-Tenancy & The Hot Partition Problem

- **The Trap:** Partitioning the `normalized-events` topic strictly by `merchant_id` causes "Hot Partitions." Massive merchants will overwhelm a single worker, while other workers sit idle, delaying alerts for small merchants.
- **The Resolution:** The ingestion pipeline partitions data using a **Compound Key:** `merchant_id + transaction_id`. This sprays high-volume traffic evenly across all partitions, allowing the entire worker fleet to process the mega-merchant in parallel. Strict chronological ordering is preserved at the individual transaction level, which is all the alerting math requires.

### Fault Tolerance & Delivery Guarantees

- **Preventing Dropped Events:** Kafka auto-commit is disabled. The `AlertEval` worker only commits the Kafka offset *after* it receives a successful execution confirmation from the Redis Lua script.
- **Preventing Double-Counting:** Because Redis Sorted Sets (ZSETs) enforce unique members, if a worker crashes mid-process and Kafka re-delivers the event, the Redis `ZADD` ignores the duplicate `transaction_id`. The math remains perfectly uncorrupted.

> 🆕 **Suggested (not from original notes):**
> - **Late/out-of-order events:** `ZADD` uses event time as score, so late events slot into the right place; events older than the window are evicted on the next call.
> - **Crash after Lua but before publish:** the state is already `ALARM`, so redelivery returns `DO_NOTHING` and the first `FIRE_ALERT` is lost. Fix: make the alert durable first (e.g. write an outbox row, or have the script return the action and publish before committing the offset and treat `ALARM` with no matching incident row as unsent), accept duplicate alerts (at-least-once), and dedupe in the Notification Service on `rule_id + incident_id`.
> - **Memory for 24 h windows:** use per-minute bucket counters (`HINCRBY`) for windows longer than 1 h; ZSET only for short windows (<= 1 h). 24 h of minute buckets is 1,440 fields per key.
> - **Redis Cluster slots:** hash tags (`{merchant}`) so the Lua script's three keys co-locate; a mega-merchant lives on one shard, bounded by per-shard memory, so bucket counters again.
> - **Redis failover:** replica promotion can lose the last writes; the window self-heals as new events arrive, and a brief false OK is acceptable.
> - **Notification retries:** exponential backoff with jitter, DLQ after N tries, provider circuit breaker.
> - **Observability:** Kafka consumer lag (alert if > 10K), Lua execution p99, alerts fired/min, notification failure rate.
> - See [message queues](../fundamentals/message-queues.md), [rate limiting](../fundamentals/rate-limiting.md).

---

## 8. Trade-off Matrix

> 🆕 **Suggested (not from original notes):**

| Domain | Chosen | Alternatives | Why chosen / why alternatives lose |
| :--- | :--- | :--- | :--- |
| Window state | **Redis ZSET + Lua** | Flink/Kafka Streams state stores, SQL window queries | 2,000 TPS is small enough for Redis; a Flink cluster is heavy to operate; SQL window queries per event cannot meet seconds-level latency. Flink wins only at 100K+ TPS. |
| Atomicity | **Single Lua script** | `MULTI/EXEC`, application-side read-modify-write | MULTI cannot branch on intermediate values; client-side logic races between workers and adds round trips. |
| Partition key | **`merchant_id + transaction_id`** | `merchant_id` only | Per-merchant keys create hot partitions; ordering across a merchant is not needed. |
| Rules | **PostgreSQL + in-memory cache fed by Kafka** | Poll DB, Redis only | Polling adds latency and load; pushing updates keeps evaluation fast; Redis-only loses durability. |
| Notification | **Separate service via Kafka** | Calling Slack inline | Third-party downtime would stall the evaluator and cause lag. |
