# Async HTTP & Database

> ← Back to [FastAPI cheat sheet](../fastapi.md)

## TL;DR

- **aiohttp**: reuse one `ClientSession` (connection pooling), cap concurrency with `asyncio.Semaphore`, set explicit timeouts, mind DNS caching.
- `requests` is blocking; `httpx` does sync + async; `aiohttp` is async-only.
- **Async SQLAlchemy + PgBouncer**: choose the pool strategy (NullPool with PgBouncer, or two pools) and set `expire_on_commit=False`.
- Lazy loading crashes async code (`MissingGreenlet`): eager-load relationships.
- Create the DB engine once per process (thread-safe, cached).

**Contents**

- [⚡ `aiohttp`: Asynchronous HTTP Client/Server in Python](#-aiohttp-asynchronous-http-clientserver-in-python)
  - [1. The Core Architecture: `ClientSession` & Connection Pooling](#1-the-core-architecture-clientsession--connection-pooling)
  - [2. Handling Massive Concurrency Safely (Semaphores)](#2-handling-massive-concurrency-safely-semaphores)
  - [3. Senior-Level Production Considerations](#3-senior-level-production-considerations)
  - [Comparison: `requests` vs. `httpx` vs. `aiohttp`](#comparison-requests-vs-httpx-vs-aiohttp)
- [Async ORMs, PgBouncer & DB Management](#async-orms-pgbouncer--db-management)
  - [1. Core Tech: What & Why](#1-core-tech-what--why)
  - [2. The "Two-Pool" Strategy (FastAPI + PgBouncer)](#2-the-two-pool-strategy-fastapi--pgbouncer)
  - [3. Async Engine Configuration](#3-async-engine-configuration)
  - [4. The Async N+1 Trap & `MissingGreenlet`](#4-the-async-n1-trap--missinggreenlet)
  - [5. Thread-Safe Engine Instantiation](#5-thread-safe-engine-instantiation)

---

## ⚡ `aiohttp`: Asynchronous HTTP Client/Server in Python

When building modern high-performance microservices, scrapers, or data ingestion pipelines that need to make thousands of concurrent outbound API requests, synchronous libraries like `requests` will completely bottleneck your application.

`aiohttp` is an asynchronous HTTP client/server framework built on top of Python's native `asyncio` library, designed specifically for high-throughput, non-blocking I/O operations.

### 1. The Core Architecture: `ClientSession` & Connection Pooling

In `aiohttp`, all HTTP requests are handled through a `ClientSession`.

- **The Golden Rule:** **Never create a new `ClientSession` for every request.**
- **Why?** A `ClientSession` manages an internal connection pool using `TCPConnector`. Opening a new session forces the application to perform a fresh TCP handshake (and TLS negotiation) for every single request, destroying performance and leaking sockets. Instead, instantiate **one** session globally or per service lifecycle and reuse it.

```py
import aiohttp
import asyncio

async def fetch_data(session, url):
    async with session.get(url) as response:
        return await response.json()

async def main():
    # ✅ BEST PRACTICE: Create a single session and reuse it
    async with aiohttp.ClientSession() as session:
        html = await fetch_data(session, 'https://api.example.com/data')
        print(html)

# asyncio.run(main())
```

### 2. Handling Massive Concurrency Safely (Semaphores)

If you have a list of 10,000 URLs to fetch concurrently, running `asyncio.gather(*[fetch(url) for url in urls])` all at once will trigger a catastrophic failure: **`Too many open files (OSError: [Errno 24])`** or get your IP rate-limited and banned by the target server.

#### The Solution: Concurrency Limiting via `asyncio.Semaphore`

A semaphore restricts how many coroutines can execute a specific block of code simultaneously.

```py
import aiohttp
import asyncio

async def fetch_with_limit(semaphore, session, url):
    # Acquire a slot from the semaphore (blocks if limit is reached)
    async with semaphore:
        async with session.get(url) as response:
            return await response.json()

async def main_batch(urls):
    # Limit concurrency to a maximum of 50 simultaneous requests
    semaphore = asyncio.Semaphore(50)

    async with aiohttp.ClientSession() as session:
        tasks = [fetch_with_limit(semaphore, session, url) for url in urls]
        results = await asyncio.gather(*tasks)
        return results
```

### 3. Senior-Level Production Considerations

When discussing `aiohttp` in a system design or code review interview, demonstrate mastery over these operational details:

#### A. Explicit Timeouts

By default, some `aiohttp` operations don't timeout aggressively enough, causing hanging coroutines to tie up connection pools indefinitely if a remote server stalls.

- *Fix:* Always define explicit client-level or request-level timeouts using `aiohttp.ClientTimeout(total=10, connect=2)`.

#### B. DNS Caching & Resolver Bottlenecks

If you fire 1,000 requests to the same domain simultaneously, standard async setups might hammer the local DNS resolver.

- *Fix:* Use `aiohttp` with a third-party caching DNS resolver like `aiodns` to drastically cut down lookup latency.

#### C. Client vs. Server Capabilities

- While `aiohttp` is widely used as a **client** to consume external APIs, it is also a fully-fledged **asynchronous web server** (similar to FastAPI or Node.js Express). However, for building APIs, modern Python engineering largely favors **FastAPI** due to automatic OpenAPI documentation, Pydantic validation, and type safety.

### Comparison: `requests` vs. `httpx` vs. `aiohttp`

| **Library** | **Execution Model** | **Connection Pooling** | **Best Used For** |
| --- | --- | --- | --- |
| **`requests`** | Blocking / Synchronous | Manual / Limited | Simple scripts, CLI tools, low-throughput apps. |
| **`httpx`** | Both Sync & Async | Built-in | Modern Python apps wanting a clean API supporting both sync and async. |
| **`aiohttp`** | Strictly Asynchronous (`asyncio`) | Advanced `TCPConnector` | High-throughput scrapers, webhook dispatchers, asynchronous microservice communication. |

## Async ORMs, PgBouncer & DB Management

**Core Concept:** Managing asynchronous database connections efficiently using FastAPI, SQLAlchemy, and PgBouncer to prevent application blocking and connection starvation.

### 1. Core Tech: What & Why

| **Technology** | **What it is** | **Why we use it** |
| --- | --- | --- |
| **`asyncpg`** | Async PostgreSQL driver. | Prevents standard blocking drivers from freezing FastAPI's single event loop during I/O waits. |
| **SQLAlchemy** | Object-Relational Mapper (ORM). | Prevents SQL injection, handles connection pools, and maps tables to Python objects. |
| **`sessionmaker`** | Factory for DB Sessions. | Defines transaction rules once at startup, creating isolated sessions for every API request. |
| **PgBouncer** | Lightweight connection pooler. | Postgres OS processes are heavy. PgBouncer holds a small pool of heavy DB connections while accepting thousands of cheap connections from FastAPI. |

### 2. The "Two-Pool" Strategy (FastAPI + PgBouncer)

- **Option A: No Internal Pool (`NullPool`)**
  - FastAPI opens/closes a connection to PgBouncer per request.
  - *Flaw:* TCP handshakes add significant network latency at scale.
- **Option B: The "Two-Pool" System (Best Practice)**
  - Set a tiny internal pool in FastAPI (e.g., `pool_size=2` per worker).
  - *Why:* Keeps connections "warm" (zero TCP delay) for incoming requests, while PgBouncer maps those fast connections to the heavy database processes.

### 3. Async Engine Configuration

```py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

engine = create_async_engine(
    "postgresql+asyncpg://user:pass@localhost/dbname",
    future=True,
    pool_size=2,         # Keeps connections low so workers don't overwhelm PgBouncer
    max_overflow=3,      # Small buffer for traffic spikes
    pool_pre_ping=True,  # Sends 'SELECT 1' to ensure PgBouncer hasn't dropped connection
    pool_recycle=3600    # Auto-refreshes connections older than 1 hour
)

# CRITICAL: expire_on_commit=False prevents "MissingGreenlet" crashes
# Stops SQLAlchemy from making implicit, blocking DB calls after a commit.
AsyncSessionLocal = async_sessionmaker(
    engine, class_=AsyncSession, expire_on_commit=False, autocommit=False
)
```

### 4. The Async N+1 Trap & `MissingGreenlet`

In async SQLAlchemy, **Lazy Loading is impossible** and crashes the app with a `MissingGreenlet` error because it triggers a blocking I/O call. You must eagerly load relationships in a single batch using `selectinload`.

```py
from sqlalchemy.orm import selectinload
from sqlalchemy import select

async def get_users_with_posts(session: AsyncSession):
    # Eagerly fetch users AND their posts in one async operation
    stmt = select(User).options(selectinload(User.posts))
    result = await session.execute(stmt)
    return result.scalars().all()
```

### 5. Thread-Safe Engine Instantiation

- **The Problem:** Concurrent requests at startup can create duplicate DB Engines and leak connections.
- **The Solution:** Use Python's built-in `@lru_cache`. It handles thread-safe memoization natively in C. If 10 threads call it simultaneously, it blocks 9, runs the code once, and serves the cached object to all.

```py
from functools import lru_cache

class PostgresDb:
    def __init__(self, database_url: str):
        self.engine = create_async_engine(database_url, pool_size=2)
        # ... setup logic ...

# Built-in thread-safe caching replaces manual double-checked locking
@lru_cache(maxsize=None)
def get_postgres_db(database_url: str) -> PostgresDb:
    if not database_url:
        raise ValueError("Missing database_url")
    return PostgresDb(database_url)

# Usage in FastAPI Dependencies:
# db = get_postgres_db("postgresql+asyncpg://...")
```

## Related

- [SQL: PgBouncer & connection pooling](../../databases/sql.md)
- [Python concurrency](../python/02-scope-gil-concurrency.md)
- [JavaScript Promise APIs](../javascript/10-promise-apis.md)
