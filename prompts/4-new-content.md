# Prompt 4: New Cheat-Sheet Content (Quick-Reference, Fundamentals, Docker)

Run this in its own terminal/session, from the repo root (`system-design/`). It can run **in parallel** with Prompt 3 because the two prompts own different files (see "File ownership").

---

```markdown
You are working in my system-design cheat-sheet repo (markdown only, no git). The repo is a personal interview cheat sheet. Your job: write new, high-quality reference files that fill the gaps in it.

## File ownership (IMPORTANT: another session is editing `hld/` at the same time)
- You OWN and may create/edit: `quick-reference/**` (new folder), new files inside `fundamentals/`, and `tools/docker-cheatsheet.md` (new).
- You must NOT touch: `hld/`, `images/`, `languages/`, `databases/`, root `README.md`, `use-cases.md`, other `prompts/*`, or any EXISTING file in `fundamentals/` or `tools/`.
- When done, add a "Related" link to your new files at the bottom of an existing fundamentals file only if I say so. Do not do it on your own.

## Step 0: Read first (to match voice and avoid duplicating)
Read `fundamentals/caching.md`, `fundamentals/rate-limiting.md`, `fundamentals/message-queues.md`, `fundamentals/networking.md`, `databases/master.md`, `use-cases.md`. Note their style: tables first, short rationale, bold keywords, code only where it earns its place. New files must read like they belong. Do NOT duplicate what these already cover; link to them with relative links instead.

## Required shape of EVERY new file
1. `# Title` (with one fitting emoji, like the other files)
2. `## TL;DR`: 5 to 8 lines or a compact table. Must be useful to someone with 30 seconds.
3. Table of contents if the file has 4+ sections.
4. Body: tables and decision rules over prose. Concrete numbers. Short code/config/SQL/diagram only where it adds value (Mermaid for flows).
5. `## Interview Gotchas`: 4 to 8 bullets: common mistakes, follow-up questions interviewers ask, the one-line answer to each.
6. `## Related`: relative links to other repo files.
Length: 80 to 250 lines per file. Cheat sheet, not a textbook. No filler intros.

## Step 1: Quick-reference sheets (do these first) in `quick-reference/`
1. `latency-and-scale-numbers.md`: latency numbers every engineer should know (L1 to cross-region, SSD, network, disk seek), storage unit conversions, powers of two/ten, typical throughput of Redis/Postgres/Kafka/Nginx/a single server, availability nines with downtime per year/month.
2. `back-of-envelope-estimation.md`: the formulas (DAU to QPS, peak factor, storage per year, bandwidth, cache size via the 80/20 rule, number of servers) plus 3 fully worked examples (URL shortener, chat, video upload) showing the arithmetic step by step.
3. `choosing-db-cache-queue.md`: decision trees/tables: which database (SQL vs key-value vs document vs wide-column vs graph vs search vs time-series), which cache strategy, which queue/stream (SQS vs RabbitMQ vs Kafka vs Pub/Sub), which consistency model. Use Mermaid flowcharts for the trees plus a one-line "pick X when" table. Link to the existing `databases/` and `fundamentals/` files.
4. `interview-framework-checklist.md`: the Hello Interview step order (requirements, entities, API, high-level design, deep dives), what to say in each step, a time budget for a 45-minute interview, and a "common mistakes" list.

## Step 2: Fundamentals (new files in `fundamentals/`), in this priority order
1. `sharding-partitioning.md`: range vs hash vs directory vs geo sharding, shard-key selection rules, hot partitions, resharding, cross-shard queries/joins, per-database examples (Postgres, DynamoDB, Cassandra, Elasticsearch).
2. `replication-consistency.md`: leader/follower, multi-leader, leaderless, sync vs async, replication lag and read-your-writes, quorum math (W+R>N), CAP and PACELC with real examples, consistency model ladder (strong, linearizable, causal, eventual).
3. `consistent-hashing.md`: the ring, virtual nodes, adding/removing a node (what moves), where it is used (DynamoDB, Cassandra, CDN, caches), a small working code sketch.
4. `idempotency-distributed-transactions.md`: idempotency keys (header, storage, TTL, race handling), 2PC vs saga (choreography vs orchestration), transactional outbox, exactly-once myths, compensating actions, a payment example.
5. `resilience-patterns.md`: timeouts, retries with exponential backoff and jitter, circuit breaker states, bulkhead, load shedding, backpressure, graceful degradation, health checks, with the failure each one prevents.
6. `cdn.md`: push vs pull, cache keys and TTLs, invalidation, edge vs origin shield, signed URLs, when a CDN does NOT help.
7. `observability.md`: metrics/logs/traces, RED and USE methods, SLI/SLO/SLA/error budget, alerting rules that avoid noise, correlation IDs, a sample dashboard layout.

## Step 3: Docker command cheat sheet
Create `tools/docker-cheatsheet.md`: a pure command-and-template reference (no analogies): image/container/volume/network commands grouped in tables, a production Dockerfile template (multi-stage, non-root, healthcheck, .dockerignore), a docker-compose template (healthchecks, depends_on conditions, volumes, networks), debugging commands (logs, exec, inspect, stats, prune), and the top gotchas. Link to the long-form guide at `tools/docker.md` (and its parts in `tools/docker/`) for explanations.

## Quality rules
- Accuracy over volume. If you are not sure about a number, give a range or say "typically", never invent precision.
- Every claim a reader could be quizzed on should be answerable from the file in under 10 seconds.
- Use relative links only. After writing, check every link and Mermaid block resolves/parses (quote labels containing parentheses or slashes).
- Do not rename, move or edit any file you do not own.

## Report at the end
A table: file | lines | sections present (TL;DR / Gotchas / Related) | anything uncertain or skipped. Work through the list in order, one progress line per file; if you run out of budget, stop cleanly after finishing a whole file.
```
