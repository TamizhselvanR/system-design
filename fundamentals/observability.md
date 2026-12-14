# 🔭 Observability Cheat Sheet

## TL;DR

| Topic | One-liner |
| --- | --- |
| Three pillars | **Metrics** (what/how much), **Logs** (what happened), **Traces** (where time went) |
| RED | For services: **R**ate, **E**rrors, **D**uration |
| USE | For resources: **U**tilization, **S**aturation, **E**rrors |
| Golden signals | Latency, traffic, errors, saturation |
| SLI / SLO / SLA | Measurement / internal target / contractual promise (with penalty) |
| Error budget | `1 - SLO`; spend it on releases, freeze when exhausted |
| Alerting | Alert on **symptoms** (user pain, burn rate), not causes (CPU 80%) |
| Correlation ID | One ID per request, propagated across all services, logged everywhere |

## Contents
1. [Metrics, logs, traces](#1-metrics-logs-traces)
2. [RED and USE](#2-red-and-use-methods)
3. [SLI / SLO / SLA / error budget](#3-sli-slo-sla-and-error-budget)
4. [Alerting rules](#4-alerting-rules-that-avoid-noise)
5. [Correlation IDs & tracing](#5-correlation-ids-and-tracing)
6. [Sample dashboard layout](#6-sample-dashboard-layout)
7. [Interview Gotchas](#interview-gotchas)
8. [Related](#related)

## 1. Metrics, Logs, Traces

| Pillar | Answers | Cost / cardinality | Tools | Pitfall |
| --- | --- | --- | --- | --- |
| **Metrics** | Is something wrong? Trends, alerts | Cheap (aggregated numbers) | Prometheus, Datadog, CloudWatch, Grafana | High-cardinality labels (`user_id`) blow up storage |
| **Logs** | Why did it happen? Details of events | Expensive at volume | ELK/OpenSearch, Loki, Splunk, CloudWatch Logs | Unstructured text, PII, no retention policy |
| **Traces** | Where is the latency? Which hop failed? | Medium; usually **sampled** | OpenTelemetry, Jaeger, Zipkin, X-Ray, Tempo | Missing context propagation breaks traces |

Best practices:
- **Structured JSON logs** with `timestamp, level, service, trace_id, request_id, user_id (hashed), message`. No secrets or PII.
- Metric types: **counter** (requests_total), **gauge** (queue_depth), **histogram** (latency buckets). Use **percentiles (p50/p95/p99)**, never averages.
- Tracing sampling: head-based (e.g. 1-10%) or tail-based (keep all errors and slow traces).
- Use **OpenTelemetry** as the vendor-neutral instrumentation standard.

## 2. RED and USE Methods

| Method | Applies to | Signals |
| --- | --- | --- |
| **RED** | Request-driven services (APIs, microservices) | **Rate** (req/s), **Errors** (failed req/s or %), **Duration** (latency distribution) |
| **USE** | Infrastructure resources (CPU, memory, disk, network, DB connections, queues) | **Utilization** (% busy), **Saturation** (queue/wait length), **Errors** (error counts) |
| **Four golden signals** (Google SRE) | Any user-facing system | Latency, Traffic, Errors, Saturation (≈ RED + saturation) |

Examples:
- RED for `POST /checkout`: 120 req/s, 0.4% 5xx, p99 = 480 ms.
- USE for DB: connection pool 90% used (U), 40 waiting requests (S), 3 connection errors/min (E).

Saturation is the leading indicator; it rises before errors do. Watch queue depth, thread pool wait, consumer lag, and disk IO wait.

## 3. SLI, SLO, SLA and Error Budget

| Term | Definition | Example |
| --- | --- | --- |
| **SLI** | A measured indicator, as a ratio of good events / valid events | % of requests with status < 500 **and** latency < 300 ms |
| **SLO** | Target for the SLI over a window | 99.9% over 30 days |
| **SLA** | Contract with consequences (credits, penalties); looser than the SLO | 99.5% or credits |
| **Error budget** | `1 - SLO` of allowed failures | 99.9% → 0.1% = ~43 min/month of full downtime, or 1 in 1,000 requests |

Typical SLIs: availability, latency (p99), correctness/freshness, durability, throughput.

Using the budget: budget remaining → ship features; budget exhausted → freeze risky releases and fix reliability. SLO < SLA (internal buffer). Choose SLOs from user expectations, not "100%" (impossible and costs ∞). See [availability nines](../quick-reference/latency-and-scale-numbers.md#4-availability-nines).

## 4. Alerting Rules That Avoid Noise

| Rule | Why |
| --- | --- |
| **Alert on symptoms** (error rate, latency SLO burn) not causes (CPU, memory) | Users care about outcomes; cause metrics belong on dashboards |
| **Every alert must be actionable and urgent** | Otherwise it becomes a ticket/dashboard, not a page |
| **Multi-window burn-rate alerts** | Page on fast burn (e.g. 14.4x burn over 1 h and 5 min = 2% of monthly budget gone in 1 h), ticket on slow burn (e.g. 3x over 6 h) |
| **Use `for:` durations** | Ignore blips shorter than 2-5 minutes |
| **Alert on absence** (heartbeat / dead-man switch) | Detect a silent monitoring or pipeline failure |
| **Group and deduplicate** | One incident, one page (Alertmanager grouping, inhibition) |
| **Attach a runbook link and dashboard** | Faster mitigation |
| **Route by severity** | Page (wakes someone) vs ticket vs Slack |
| **Review alert quality regularly** | Delete alerts nobody acted on; track pages per on-call shift |

Black-box (synthetic probes from outside) + white-box (internal metrics) monitoring: probes catch what the instrumented service can't see (DNS, TLS, CDN).

## 5. Correlation IDs and Tracing

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as Service A
    participant B as Service B
    C->>G: request
    G->>A: "traceparent: 00-<trace_id>-<span_id>-01" (+ X-Request-ID)
    A->>B: same trace_id, new span_id
    B-->>A: response
    A-->>G: response
    G-->>C: response + X-Request-ID
```

- Generate the ID at the **edge** if absent; propagate via headers (`traceparent` W3C Trace Context, or `X-Request-ID`) on every HTTP/gRPC call **and** in message headers (Kafka/SQS) for async hops.
- Put the ID in every log line (MDC / context) and return it to the client in the response so support can quote it.
- Link metrics to traces with **exemplars**; jump from a latency spike to a sample slow trace.
- Async flows: use span links or carry the trace context in message attributes.

## 6. Sample Dashboard Layout

Top-to-bottom, most important first (one dashboard per service):

| Row | Panels |
| --- | --- |
| **1. SLO / health** | SLO status, error budget remaining, burn rate, current availability |
| **2. RED** | Request rate, error rate % (by status class), latency p50/p95/p99 |
| **3. Dependencies** | Calls to DB/cache/downstream: rate, errors, latency; circuit breaker state |
| **4. Saturation (USE)** | CPU, memory, thread pool/connection pool usage, queue depth, consumer lag, GC pauses |
| **5. Business metrics** | Orders/min, signups, payment success rate |
| **6. Deploys / events** | Release markers, config changes, scaling events overlaid on graphs |
| **7. Logs / traces** | Top error messages, link to slow traces |

Dashboard tips: same time range across panels, annotate deploys, show percentiles not averages, include units, and keep it to what you'd look at during an incident.

## Interview Gotchas

- **"How do you know your system is healthy?"** SLIs/SLOs on RED metrics, plus saturation; alerts on SLO burn.
- **"Why p99 and not average?"** Averages hide tail latency, and with fan-out the tail dominates user experience.
- **"CPU is 90%, do you page?"** Only if users are affected; alert on symptoms, graph causes.
- **"How do you debug one slow request across 10 services?"** Distributed trace with a propagated trace ID, then correlated logs.
- **"SLO vs SLA?"** SLO is internal and stricter; SLA is the contract with penalties.
- **"What is an error budget for?"** Balances velocity and reliability; exhausted budget freezes launches.
- **High-cardinality labels** (user_id, request_id) on metrics are a classic cost explosion. Put those in logs/traces.
- **Logging everything at DEBUG in prod** costs money and leaks PII; sample and set retention.

## Related

- [Resilience patterns](resilience-patterns.md)
- [Latency & scale numbers (availability nines)](../quick-reference/latency-and-scale-numbers.md)
- [Rate limiting](rate-limiting.md)
- [Message queues](message-queues.md)
- [Security & auth](security-auth.md)
- [Docker cheat sheet (logs, stats)](../tools/docker-cheatsheet.md)
