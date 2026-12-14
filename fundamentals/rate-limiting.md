# ⏱️ Rate Limiting Architecture & Algorithms Cheat Sheet

## TL;DR

- **Token bucket**: refills at a steady rate and allows bursts.
- **Fixed window**: simplest and cheap (Redis `INCR` + `EXPIRE`), but a burst at a window edge can double the limit.
- **Sliding window log**: exact (Redis sorted set of timestamps) but memory-heavy.
- In distributed systems, keep the counters in Redis so every node shares one limit.

- **Resource Management:** Prevents a single greedy user from consuming all CPU and memory (preventing cascading failures).
- **Cost Control:** Protects against massive, unexpected bills when relying on paid third-party APIs.
- **Tiered Monetization:** Enforces pricing tiers (e.g., Free = 10 req/min, Pro = 1,000 req/min).

## Comparison of Rate Limiting Algorithms

| **Algorithm** | **How it Works** | **Pros / Cons** | **Real-World Example / Analogy** |
| --- | --- | --- | --- |
| **Token Bucket** | A bucket holds a max number of tokens. Tokens are added at a constant rate. Each request costs 1 token. | **Pros:** Allows for short bursts of traffic.<br /><br />**Cons:** Requires tuning bucket size and refill rate. | Used by **Stripe** and **AWS**. Like a subway turnstile where you periodically get a batch of free tickets. |
| **Fixed Window** | Counts requests in strict time boundaries (e.g., 1:00 PM to 1:01 PM). Resets the counter at the top of the next window. | **Pros:** Very simple to implement and memory efficient.<br /><br />**Cons:** Vulnerable to "edge-case bursts" (e.g., 100 requests at 1:00:59 and 100 at 1:01:01). | Basic API limits where exact precision isn't critical. |
| **Sliding Log** | Logs the exact timestamp of every single request. Deletes timestamps older than the window. | **Pros:** Flawless, mathematically perfect rate limiting.<br /><br />**Cons:** Massively expensive on memory and database operations. | High-security environments where strict compliance is required. |

## Code Implementations

In a production distributed system, these algorithms are often backed by a fast, in-memory cache like **Redis** so that multiple API Gateways share the exact same state. (For interviews, having clean Python logic ready to write on a whiteboard is highly valuable).

#### 1. Token Bucket (Python Logic)

This demonstrates the math of refilling tokens based on elapsed time before processing a request.

```py
import time

class TokenBucket:
    def __init__(self, capacity, refill_rate_per_sec):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate_per_sec
        self.last_refill = time.time()

    def allow_request(self) -> bool:
        now = time.time()

        # Calculate how many tokens to add based on elapsed time
        elapsed_time = now - self.last_refill
        self.tokens = min(self.capacity, self.tokens + (elapsed_time * self.refill_rate))
        self.last_refill = now

        # Check if we have enough tokens to process the request
        if self.tokens >= 1:
            self.tokens -= 1
            return True

        return False # HTTP 429
```

#### 2. Fixed Window Counter (Redis)

Using Redis atomic operations (`INCR` and `EXPIRE`) to track counts in strict time boundaries.

```py
import redis
import time

class FixedWindow:
    def __init__(self, host='localhost', port=6379):
        self.r = redis.Redis(host=host, port=port, decode_responses=True)

    def allow_request(self, user_id, limit, window_size) -> bool:
        # Snap time down to the strict start of the window
        current_window = int(time.time() // window_size) * window_size
        key = f"fixed_window:{user_id}:{current_window}"

        # Atomic increment
        current_count = self.r.incr(key)

        # Set expiry on the very first request
        if current_count == 1:
            self.r.expire(key, window_size)

        return current_count <= limit
```

#### 3. Sliding Window Log (Redis Sorted Sets)

This uses a Redis Sorted Set (`ZSET`) to store every timestamp. It is perfectly accurate but memory-intensive. We use a Redis `Pipeline` to execute multiple commands atomically.

```py
import redis
import time

class SlidingWindowLog:
    def __init__(self, host='localhost', port=6379):
        self.r = redis.Redis(host=host, port=port, decode_responses=True)

    def allow_request(self, user_id, limit, window_size) -> bool:
        now = time.time()
        window_start = now - window_size
        key = f"sliding_log:{user_id}"

        pipe = self.r.pipeline()

        # 1. Remove timestamps older than the current window size
        pipe.zremrangebyscore(key, 0, window_start)

        # 2. Add the current request's timestamp to the sorted set
        pipe.zadd(key, {now: now})

        # 3. Count how many requests remain in the set
        pipe.zcard(key)

        # 4. Refresh expiry so Redis cleans up inactive users
        pipe.expire(key, window_size)

        # Execute all commands atomically
        results = pipe.execute()

        # results[2] is the output of the zcard (count) command
        request_count = results[2]

        return request_count <= limit
```

```py
import time
from collections import defaultdict, deque
import threading

class InMemorySlidingWindowLog:
    def __init__(self):
        # Dictionary mapping user_id -> deque of timestamps
        # We use a deque because popping from the left is O(1) efficiency
        self.user_logs = defaultdict(deque)
        
        # Thread lock to prevent race conditions in multi-threaded environments
        self.lock = threading.Lock()

    def allow_request(self, user_id: str, limit: int, window_size: int) -> bool:
        now = time.time()
        window_start = now - window_size

        # Acquire lock for thread safety in memory
        with self.lock:
            timestamps = self.user_logs[user_id]

            # 1. Purge timestamps that fall outside the current sliding window
            while timestamps and timestamps[0] <= window_start:
                timestamps.popleft()

            # 2. Check if the user is within their allowed quota
            if len(timestamps) < limit:
                # Log the current request timestamp
                timestamps.append(now)
                return True # Allowed

            # 3. Quota exceeded
            return False # Blocked

# ==========================================

# USAGE EXAMPLE

# ==========================================
if __name__ == "__main__":
    limiter = InMemorySlidingWindowLog()
    
    user = "user_456"
    limit = 3  # Max 3 requests
    window = 5 # Within a 5-second window

    print("--- Simulating rapid requests ---")
    for i in range(1, 6):
        is_allowed = limiter.allow_request(user_id=user, limit=limit, window_size=window)
        status = "✅ Allowed" if is_allowed else "❌ Blocked (Rate Limited)"
        print(f"Request {i}: {status}")
        time.sleep(0.5) # Sleep half a second between requests

    print("
--- Waiting 3 seconds for window to clear ---")
    time.sleep(3)

    for i in range(6, 9):
        is_allowed = limiter.allow_request(user_id=user, limit=limit, window_size=window)
        status = "✅ Allowed" if is_allowed else "❌ Blocked (Rate Limited)"
        print(f"Request {i}: {status}")
```

```yaml
Twitter
High volume
Faster availability over consistency
celebrity problem

Whatsapp
Availability
low latency
guarantee delivery
Not storing messages
Billions of users

Uber
Availability - over surges
cosnsitency - No double bookings

Youtube
Netflix - Same as Youtube

Book my show
Consistency for booking, availability for viewing
scalable for large surge events

paypal
Inventory service

Leetcode
```

## Related

- [Resilience patterns](resilience-patterns.md)
- [`429` & `Retry-After`](api-design.md)
- [FastAPI `slowapi`](../languages/fastapi/06-middleware-and-deployment.md)
