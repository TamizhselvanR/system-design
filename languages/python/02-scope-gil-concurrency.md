# Scope, GIL & Concurrency

> ← Back to [Python cheat sheet](../python.md)

## TL;DR

- **GIL**: a mutex that lets only one thread run Python bytecode at a time, so threads don't speed up CPU-bound work. It is released during I/O waits.
- `global` modifies a module-level variable from a function; `nonlocal` modifies an enclosing function's variable.
- **Asyncio**: I/O-bound, very light (10k+ connections), one core, and one blocking call freezes everything.
- **Threading**: I/O-bound with old sync libraries (`requests`, `boto3`); watch race conditions.
- **Multiprocessing**: CPU-bound; true parallelism across cores; heavy memory.
- FastAPI trap: a blocking call inside `async def` blocks the whole event loop.

**Contents**

- [Memory & Concurrency: Global Interpreter Lock (GIL)](#memory--concurrency-global-interpreter-lock-gil)
- [global vs nonlocal](#global-vs-nonlocal)
- [`global` Keyword](#global-keyword)
- [`nonlocal` Keyword](#nonlocal-keyword)
- [Summary Table](#summary-table)
- [Concurrency Approaches: Threading vs. Multiprocessing vs. Asyncio](#concurrency-approaches-threading-vs-multiprocessing-vs-asyncio)

---

## Memory & Concurrency: Global Interpreter Lock (GIL)

- **Definition:** A mechanism (mutex) that protects access to Python objects, preventing multiple native threads from executing Python bytecodes at once.
- **Impact:** Makes CPython inherently single-threaded for CPU-bound operations. However, the GIL is released during I/O operations (like disk or network access), allowing I/O concurrency.

## global vs nonlocal

## `global` Keyword

The `global` keyword allows you to access and modify a variable defined at the **module level (global scope)** from inside a function. Without it, trying to assign a value to a global variable inside a function will treat it as a new local variable.

```py
x = 10  # Global variable

def modify_global():
    global x
    x = 20  # Modifies the global x, not a local one

modify_global()
print(x)  # Output: 20
```

## `nonlocal` Keyword

The `nonlocal` keyword allows you to access and modify a variable defined in an **enclosing (outer/parent) function scope** from inside a nested (inner) function. It is used in closures when a variable is neither local nor global.

```py
def outer_function():
    x = 10  # Enclosing variable

    def inner_function():
        nonlocal x
        x = 20  # Modifies x in outer_function

    inner_function()
    print(x)  # Output: 20

outer_function()
```

## Summary Table

| **Keyword** | **Scope Target** | **Use Case** |
| --- | --- | --- |
| **`global`** | Module / File level | Modifying a global variable from inside a function. |
| **`nonlocal`** | Parent / Enclosing function | Modifying an outer function's variable from inside a nested function. |

## Concurrency Approaches: Threading vs. Multiprocessing vs. Asyncio

| **Approach** | **Execution Model** | **Best For** | **GIL Impacted?** |
| --- | --- | --- | --- |
| **Threading** | Pre-emptive multitasking (OS switches threads). Shared memory space. | I/O-bound tasks with small scale or legacy code bases. | Yes (Limited for CPU tasks). |
| **Multiprocessing** | True parallelism (Multiple OS processes, separate memory spaces). | CPU-bound tasks (e.g., heavy math, data processing). | No (Bypasses GIL entirely). |
| **Asyncio** | Cooperative multitasking via a single-threaded Event Loop. | High-performance, network-heavy I/O tasks (e.g., FastAPI web servers). | Yes (Runs on one thread, but yields effectively on I/O). |

**CPU vs I/O Bound:**

| **Feature** | **CPU-Bound** | **I/O-Bound** |
| --- | --- | --- |
| **Bottleneck** | Processor speed / Compute power | Network, Disk, or Database speed |
| **CPU State** | Actively working (high utilization) | Idling / Waiting (low utilization) |
| **How to speed it up** | Faster CPU, optimize algorithms, caching | Faster SSD, faster internet, connection pooling |
| **Python Solution** | `multiprocessing` | `asyncio` or `threading` |

### Code Snippets for Concurrency Paradigms

**Threading Example (I/O Bound):**

```py
import threading
x = 0
def add():
	global x
	x += 1
t1 = threading.Thread(target=add)
t2 = threading.Thread(target=add)
t1.start()
t2.start()
t1.join()
t2.join()

Answer is race condition
```

```py
import threading
import time

def fetch_data(site):
    print(f"Starting fetch for {site}")
    time.sleep(2)  # Simulating I/O operation
    print(f"Finished fetch for {site}")

threads = []
for url in ["site1.com", "site2.com"]:
    t = threading.Thread(target=fetch_data, args=(url,))
    threads.append(t)
    t.start()

for t in threads:
    t.join()
```

**Multiprocessing:**

```py
import multiprocessing

def compute_square(number):
    return number * number

if __name__ == "__main__":
    numbers = [1, 2, 3, 4, 5]
    with multiprocessing.Pool() as pool:
        results = pool.map(compute_square, numbers)
    print(results)  # [1, 4, 9, 16, 25]
```

**Asyncio Example (Cooperative I/O):**

```py
import asyncio

async def fetch_api(endpoint):
    print(f"Calling {endpoint}")
    await asyncio.sleep(2)  # Non-blocking I/O sleep
    print(f"Received from {endpoint}")
    return {"data": endpoint}

async def main():
    # Run concurrently on the event loop
    results = await asyncio.gather(
        fetch_api("users"),
        fetch_api("products")
    )
    print(results)

asyncio.run(main())
```

**Asyncio Gathering Example:**

```py
import asyncio

async def fetch_data(task_id: int):
    # Simulates a non-blocking network request
    await asyncio.sleep(1)
    return {"id": task_id, "status": "success"}

# BAD: Runs sequentially (Takes 3 seconds)
async def fetch_sequentially():
    res1 = await fetch_data(1)
    res2 = await fetch_data(2)
    res3 = await fetch_data(3)

# GOOD: Runs concurrently (Takes 1 second)
async def fetch_concurrently():
    # asyncio.gather groups coroutines and runs them at the same time
    results = await asyncio.gather(
        fetch_data(1),
        fetch_data(2),
        fetch_data(3)
    )
    return results
```

### Concurrency Summary for Interviews

Memorize these distinctions for architectural questions:

- **Asyncio:** Best for I/O bound tasks (Database queries, API calls).
  - *Pros:* Extremely lightweight, handles 10,000+ concurrent connections easily.
  - *Cons:* Runs on 1 CPU core. A single blocking synchronous call (like `time.sleep()`) freezes everything.
- **Threading:** Best for I/O bound tasks when dealing with older synchronous libraries (e.g., standard `requests`, `boto3`).
  - *Pros:* Python releases the GIL during I/O wait times.
  - *Cons:* Context switching overhead, thread-safety issues (race conditions).
- **Multiprocessing:** Best for CPU bound tasks (Machine Learning, Video Encoding, heavy math).
  - *Pros:* True parallelism. Utilizes all CPU cores. Bypasses the GIL.
  - *Cons:* Heavy memory overhead (copies the whole Python process).

### The FastAPI Context: The `def` vs `async def` Trap

- **Interview Trap:** What happens if you define a FastAPI endpoint as `async def` but put a blocking synchronous operation (like `time.sleep(5)` or `requests.get`) inside it?
- **Answer:** You will freeze the entire FastAPI server for 5 seconds. No other users can make requests because the single event loop is blocked.
  - *Fix 1:* Use non-blocking async libraries (e.g., `httpx` instead of `requests`, `asyncpg` instead of `psycopg2`).
  - *Fix 2:* If you MUST use a blocking library, define the endpoint as a standard `def`. FastAPI is smart enough to run standard `def` endpoints in a separate background thread pool, keeping the main async event loop free to handle other traffic.

## Related

- [JavaScript event loop](../javascript/07-callbacks-and-event-loop.md)
- [FastAPI: `def` vs `async def` trap](../fastapi/03-dependency-injection.md)
- [Processes vs threads & tail latency](../../fundamentals/latency-concurrency.md)
