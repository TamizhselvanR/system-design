# 🛡️ Resilience Patterns Cheat Sheet

## TL;DR

| Pattern | Failure it prevents |
| --- | --- |
| **Timeout** | Threads/connections hanging forever on a slow dependency |
| **Retry + backoff + jitter** | Transient errors; avoids synchronized retry storms |
| **Circuit breaker** | Hammering a dead dependency; cascading failure |
| **Bulkhead** | One slow dependency exhausting shared resources |
| **Load shedding** | Overload collapse; keep serving *some* requests well |
| **Backpressure** | Fast producer overwhelming slow consumer |
| **Graceful degradation** | Total outage when a non-critical feature fails |
| **Health checks** | Routing traffic to dead/unready instances |

Combine them: **timeout → retry (bounded, jittered) → circuit breaker → fallback**.

## Contents
1. [Timeouts](#1-timeouts)
2. [Retries](#2-retries-with-exponential-backoff-and-jitter)
3. [Circuit breaker](#3-circuit-breaker)
4. [Bulkhead](#4-bulkhead)
5. [Load shedding](#5-load-shedding)
6. [Backpressure](#6-backpressure)
7. [Graceful degradation](#7-graceful-degradation)
8. [Health checks](#8-health-checks)
9. [Interview Gotchas](#interview-gotchas)
10. [Related](#related)

## 1. Timeouts

| Rule | Detail |
| --- | --- |
| Always set one | Default "infinite" timeouts in many clients are a latent outage |
| Set per call | Connect timeout (short, ~100 ms-1 s) and read/total timeout (based on p99-p99.9 of the dependency) |
| Budget end to end | Caller timeout must be **greater** than callee's own timeouts plus retries; propagate a deadline downstream |
| Too long | Threads pile up; too short: false failures and retry load |

Prevents: resource exhaustion from slow (not just dead) dependencies.

## 2. Retries with Exponential Backoff and Jitter

```
delay = random(0, min(cap, base * 2^attempt))      # "full jitter"
```

| Aspect | Guidance |
| --- | --- |
| Retry only | Transient errors: timeouts, 503, 429 (respect `Retry-After`), connection resets |
| Never retry | 4xx client errors (400/401/404), non-idempotent calls without an idempotency key |
| Limit | 2-3 attempts, a max total duration, and a retry **budget** (e.g. retries ≤ 10% of traffic) |
| Jitter | Spreads clients so they don't retry in lockstep (thundering herd) |
| Layering | Retry at **one layer** only; retries at every layer multiply (3 layers × 3 tries = 27x load) |

Typical: base 100 ms, cap 10-30 s, full jitter. Prevents: retry storms that turn a blip into an outage. Needs idempotent operations ([idempotency](idempotency-distributed-transactions.md)).

## 3. Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: "failure rate over threshold"
    Open --> HalfOpen: "after cooldown timer"
    HalfOpen --> Closed: "trial calls succeed"
    HalfOpen --> Open: "trial call fails"
```

| State | Behaviour |
| --- | --- |
| **Closed** | Calls pass through; failures are counted in a sliding window |
| **Open** | Calls fail immediately (or hit the fallback) with no load on the dependency |
| **Half-open** | A few trial calls; success closes the breaker, failure reopens it |

Typical config: open when ≥ 50% failures over ≥ 20 calls in 10 s, cooldown 5-30 s, 3-5 trial calls. Count slow calls as failures too. Libraries: Resilience4j, Polly, Envoy outlier detection, Istio. Prevents: cascading failures and giving a struggling service room to recover.

## 4. Bulkhead

Isolate resources so one failing dependency cannot take everything down (ship compartments).

| Form | Example |
| --- | --- |
| Thread pool / semaphore per dependency | Payments gets 20 threads, recommendations gets 10 |
| Connection pool per downstream | Separate DB pools for OLTP vs reports |
| Separate instances/queues per tenant tier | Premium customers isolated from free tier |
| Cell-based architecture | Users partitioned into independent cells; blast radius = one cell |

Prevents: a slow non-critical dependency exhausting the shared thread pool and starving critical paths.

## 5. Load Shedding

When overloaded, **reject excess work early and cheaply** rather than slow down for everyone.

| Technique | Detail |
| --- | --- |
| Concurrency/queue limit | Return `503` (with `Retry-After`) when in-flight requests or queue depth exceed a limit |
| Prioritisation | Shed low-priority (batch, prefetch, anonymous) before critical (checkout) |
| Adaptive limits | AIMD / gradient concurrency limits (Netflix concurrency-limits) |
| Drop stale requests | If the client's deadline has already passed, don't process |
| Rate limiting at the edge | See [Rate limiting](rate-limiting.md) (per-client fairness) |

Rate limiting protects from clients; load shedding protects the server from total demand. Prevents: congestion collapse where latency → timeouts → retries → more load.

## 6. Backpressure

Slow consumers must be able to signal producers to slow down.

| Mechanism | Example |
| --- | --- |
| Bounded queues | Block or reject when full (never unbounded queues, which hide the problem until OOM) |
| Pull-based consumption | Kafka/SQS consumers pull at their own pace |
| Flow control | TCP windows, HTTP/2 flow control, reactive streams `request(n)` |
| Consumer-lag autoscaling | Scale workers on queue depth / lag |
| Upstream 429/503 | Tell callers to back off |

Prevents: memory blowups and latency spikes from unbounded buffering.

## 7. Graceful Degradation

| Failure | Degraded behaviour |
| --- | --- |
| Recommendations down | Show popular/cached items |
| Search down | Fall back to basic DB query or cached results |
| Personalisation slow | Serve generic page |
| Cache down | Read DB with rate limit, accept slower responses |
| Write path overloaded | Queue writes and confirm "accepted" |
| Third-party (ads, analytics) down | Skip silently (timeout fast) |

Classify features as **critical vs non-critical** up front; use feature flags to switch off expensive features. Prevents: a non-essential failure becoming a full outage.

## 8. Health Checks

| Check | Question | On failure |
| --- | --- | --- |
| **Liveness** | Is the process alive? (cheap, no dependency checks) | Restart the instance |
| **Readiness** | Can it take traffic now? (warmed up, DB reachable) | Remove from load balancer, don't restart |
| **Startup** | Has it finished booting? | Delay other probes |
| **Deep / dependency** | Are dependencies healthy? | Use sparingly: a shared DB blip would mark **every** instance unhealthy |

Tips: LB checks every few seconds with a threshold of 2-3 failures; use connection draining on shutdown (stop accepting, finish in-flight, then exit); run across multiple AZs. Prevents: routing to dead instances and restart loops.

## Interview Gotchas

- **"What happens if a downstream is slow, not down?"** Timeouts + bulkheads + circuit breaker; slow is worse than dead because it ties up threads.
- **"Why jitter?"** Without it, clients retry in sync and re-overload the recovering service.
- **"Retries made the outage worse. Why?"** No budget, retries at several layers, or no backoff. Retry at one layer with a budget.
- **"Is retrying POST safe?"** Only with an idempotency key.
- **"Circuit breaker vs rate limiter?"** Breaker protects *you* from a failing dependency; limiter protects a service from excessive *callers*.
- **"Liveness probe checks the DB?"** Mistake: a DB outage restarts the whole fleet. Put dependency checks in readiness, carefully.
- **"What do you do at 150% of capacity?"** Shed low-priority load, serve degraded responses, autoscale, and keep the core path alive.
- **Unbounded queues** are a hidden failure: always bound and reject.

## Related

- [Rate limiting](rate-limiting.md)
- [Idempotency & distributed transactions](idempotency-distributed-transactions.md)
- [Message queues](message-queues.md)
- [Load balancing & gateways](load-balancing-gateways.md)
- [Observability](observability.md)
- [Latency & concurrency](latency-concurrency.md)
