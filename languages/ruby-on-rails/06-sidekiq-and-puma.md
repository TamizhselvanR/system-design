# Sidekiq & Puma

> ← Back to [Ruby on Rails cheat sheet](../ruby-on-rails.md)

## TL;DR

- Sidekiq workers declare `queue`, `retry` and DLQ behaviour; jobs **must be idempotent** because retries rerun them.
- Puma total concurrency = **workers × threads**; start with **workers = CPU cores**, if RAM allows.
- Each worker opens its own DB connection pool, so keep total connections within the DB limit.
- Cluster mode copies the app per worker; check RAM, not just cores.

**Contents**

- [10. SIDEKIQ (Advanced Background Processing)](#10-sidekiq-advanced-background-processing)
- [🚀 Aligning Rails with CPU Cores (Puma Cluster Mode)](#-aligning-rails-with-cpu-cores-puma-cluster-mode)
- [How Puma Handles Multi-Core Scaling](#how-puma-handles-multi-core-scaling)
- [🧮 The Golden Equation: Calculating Your Concurrency](#-the-golden-equation-calculating-your-concurrency)
- [⚠️ The Critical Database Connection Rule](#-the-critical-database-connection-rule)
- [🖥️ 4 Cores = 4 Workers (The Industry Standard)](#-4-cores--4-workers-the-industry-standard)
- [⚠️ The RAM Trap: Why Cores Aren't the Only Factor](#-the-ram-trap-why-cores-arent-the-only-factor)
- [The Final Checklist for Your 4-Core Server](#the-final-checklist-for-your-4-core-server)

---

## 10. SIDEKIQ (Advanced Background Processing)

While Rails provides `ActiveJob` as a wrapper, enterprise applications often use native `Sidekiq::Worker` directly for better performance and access to advanced Sidekiq-specific features. Sidekiq uses **Redis** to store its job queues.

```rb
# ==========================================
# 10. SIDEKIQ (Native Implementation)
# ==========================================

# ------------------------------------------
# 1. CONFIGURATION (config/sidekiq.yml)
# ------------------------------------------
# This file controls how the Sidekiq process boots up.
#
# :concurrency: 10              # How many threads Sidekiq will run per process
# :queues:                      # Queue priority (checked top to bottom)
#   - critical
#   - default
#   - low

# ------------------------------------------
# 2. THE SIDEKIQ WORKER
# ------------------------------------------
class ProcessReportWorker
  include Sidekiq::Worker # Note: Sidekiq::Job in Sidekiq 7+

  # Native options: Customize queue, retry behavior, and dead-letter queue (DLQ)
  sidekiq_options queue: 'default', retry: 3, dead: false

  # INTERVIEW GOTCHA: ARGUMENTS MUST BE PRIMITIVES (JSON Safe)
  # Bad: def perform(user_object) -> Redis cannot serialize complex Ruby objects efficiently.
  # Good: def perform(user_id) -> Pass the ID, find the record inside the job.
  def perform(user_id, report_type)
    user = User.find_by(id: user_id)
    return if user.nil? # Always handle cases where the record was deleted before the job ran

    # INTERVIEW GOTCHA: IDEMPOTENCY
    # Sidekiq guarantees "at-least-once" delivery, meaning a job might run TWICE
    # if a network blip happens. Your job MUST be idempotent (safe to run multiple times).
    return if user.reports.exists?(type: report_type, date: Date.today)

    ReportGeneratorService.call(user, report_type)
  end
end

# ------------------------------------------
# 3. ENQUEUEING JOBS
# ------------------------------------------
# Async Execution (Runs as soon as possible)
ProcessReportWorker.perform_async(current_user.id, 'monthly')

# Delayed Execution (Runs after a duration)
ProcessReportWorker.perform_in(5.minutes, current_user.id, 'monthly')

# Scheduled Execution (Runs at a specific timestamp)
ProcessReportWorker.perform_at(Date.tomorrow.noon, current_user.id, 'monthly')

# ------------------------------------------
# 4. SIDEKIQ BATCHES (Enterprise / Sidekiq Pro Feature)
# ------------------------------------------
# Allows you to group multiple jobs together and trigger a callback when ALL are finished.
class DailyReportBatchWorker
  include Sidekiq::Worker

  def perform
    batch = Sidekiq::Batch.new
    batch.description = "Daily Reports"
    batch.on(:success, BatchCallbacks, 'to' => 'admin@email.com')

    batch.jobs do
      User.find_each do |user|
        ProcessReportWorker.perform_async(user.id, 'daily')
      end
    end
  end
end
```

## 🚀 Aligning Rails with CPU Cores (Puma Cluster Mode)

**Yes, your instinct is spot on:** you want your Rails application to utilize your CPU cores, but **you don't manually spin up 3 separate server instances** from the terminal.

Instead, Rails uses **Puma's Cluster Mode** to spawn multiple worker *processes* under a single master process, letting you map your app directly to your machine's available cores.

## How Puma Handles Multi-Core Scaling

By default, Puma runs in **single-mode** (1 process, multiple threads). To utilize multiple CPU cores, you configure Puma to run in **cluster mode** by specifying the number of `workers` in your `config/puma.rb` file.

```txt
# config/puma.rb

# 1. Number of OS processes (Map this close to your available CPU cores)
workers ENV.fetch("WEB_CONCURRENCY") { 3 }

# 2. Number of threads per worker process
threads ENV.fetch("RAILS_MAX_THREADS") { 5 }, ENV.fetch("RAILS_MAX_THREADS") { 5 }
```

- **The Master Process:** Manages the worker processes, handles zero-downtime restarts, and monitors health.
- **The Worker Processes (The "3 Rails Servers"):** Puma spawns 3 isolated OS worker processes. Each worker gets its own memory space, its own GVL, and is scheduled by the operating system to run simultaneously on a separate CPU core.

## 🧮 The Golden Equation: Calculating Your Concurrency

When configuring Puma cluster mode, your total server concurrency is calculated as:

$$\text{Total Concurrency} = \text{Workers} \times \text{Threads per Worker}$$

- If you have **3 workers** and **5 threads per worker**, your server can handle **15 concurrent requests** simultaneously across your cores.

## ⚠️ The Critical Database Connection Rule

Because each worker process runs independently and spawns its own thread pool, **every single worker process opens its own set of database connections.**

If you have 3 workers and 5 threads per worker, your maximum possible database connections from a single app instance is $3 \times 5 = 15$.

Therefore, your `config/database.yml` pool size must be configured correctly for *each worker*:

```txt
production:
  adapter: postgresql
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 }%> # Must match your max threads per worker!
```

*(If you set pool to 5, each of the 3 workers gets a pool of 5 connections, totaling 15 connections to PostgreSQL).*

## 🖥️ 4 Cores = 4 Workers (The Industry Standard)

**Yes, exactly!** If your server has 4 CPU cores, configuring Puma to run **4 workers** is the absolute best-practice starting point.

By setting `WEB_CONCURRENCY=4` (or explicitly setting `workers 4` in `puma.rb`), the operating system can map exactly one Puma worker process to one physical CPU core, giving you true parallel processing.

However, before you lock in this configuration, there is one major catch you must check: **RAM (Memory).**

## ⚠️ The RAM Trap: Why Cores Aren't the Only Factor

Because Puma uses multiple *processes* in cluster mode, **each worker loads an almost complete copy of your Rails application into memory.**

- A typical modern Rails application consumes roughly **300 MB to 500 MB of RAM** per worker process.
- If you boot 4 workers, Puma alone will consume **1.2 GB to 2.0 GB of RAM**.
- If you are running this on a small VPS (like a $5 DigitalOcean droplet with only 1 GB of RAM), spinning up 4 workers will instantly exhaust your server's memory, causing it to swap to disk and crash with an Out-Of-Memory (OOM) error.

**The Rule of Thumb:** Set your workers to match your CPU cores, **only if you have enough RAM to support them.**

## The Final Checklist for Your 4-Core Server

If you have a 4-core instance with plenty of RAM (e.g., 4 GB or 8 GB), here is exactly what your setup looks like:

1. **Workers (`WEB_CONCURRENCY`):** 4 (Maps perfectly to your 4 cores).
2. **Threads (`RAILS_MAX_THREADS`):** 5 (The Rails default. Handles I/O concurrency perfectly).
3. **Total Max Concurrency:** 20 simultaneous web requests at any given millisecond (4 workers × 5 threads).
4. **Database Connections Required:** Your PostgreSQL database must be configured to accept **at least 20 connections** from this server instance.

## Related

- [Message queues](../../fundamentals/message-queues.md)
- [Idempotency](../../fundamentals/idempotency-distributed-transactions.md)
- [FastAPI: background tasks vs queues](../fastapi/05-background-tasks-airflow.md)
- [FastAPI: Gunicorn workers](../fastapi/06-middleware-and-deployment.md)
