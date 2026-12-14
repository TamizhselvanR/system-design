# Middleware & Deployment

> ← Back to [FastAPI cheat sheet](../fastapi.md)

## TL;DR

- Middleware wraps every request/response (logging, timing, tracing); a dependency only runs for the routes it is attached to.
- Register global exception handlers so errors return clean JSON instead of raw 500s.
- Production: **Gunicorn managing Uvicorn workers**; `--preload` shares memory, and workers ≈ cores for true parallelism.
- Each Uvicorn worker is a single-threaded event loop, so CPU-heavy work still blocks it.
- Rate limiting with `slowapi`.

**Contents**

- [Custom Middlewares & Exception Handling](#custom-middlewares--exception-handling)
- [Common Interview Questions](#common-interview-questions)
- [Deployment, Workers & Rate Limiting (Gunicorn + Uvicorn)](#deployment-workers--rate-limiting-gunicorn--uvicorn)
- [Common Interview Questions](#common-interview-questions-1)
- [1. The Process Level (True Parallelism)](#1-the-process-level-true-parallelism)
- [2. The Uvicorn / Async Catch (Why it’s a bad idea for CPU tasks)](#2-the-uvicorn--async-catch-why-its-a-bad-idea-for-cpu-tasks)
- [Summary & Best Practice](#summary--best-practice)

---

## Custom Middlewares & Exception Handling

In a senior role, you are responsible for the observability and stability of the application. Interviewers will want to see how you track requests across microservices (using middlewares) and how you ensure the app never returns a raw Python stack trace to the client (using global exception handlers).

### 1. Custom Middleware

Middleware is a function that intercepts every incoming request *before* it hits your endpoints, and intercepts every outgoing response *before* it is sent to the client.

- **Best For:** Global operations like logging, CORS, rate limiting, and adding tracing IDs.
- **The Enterprise Pattern:** Adding an `X-Request-ID` (or Correlation ID). In a microservices architecture, this ID is passed down to other APIs and database logs, allowing you to trace a single user's action across your entire infrastructure.

```py
import time
import uuid
from fastapi import FastAPI, Request
from starlette.middleware.base import BaseHTTPMiddleware

app = FastAPI()

# ------------------------------------------
# CUSTOM MIDDLEWARE: Request Tracing & Timing
# ------------------------------------------
class AdvancedTracingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        # 1. BEFORE THE ENDPOINT: Generate a unique ID for the request
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        start_time = time.perf_counter()

        # We can attach the ID to the request state so endpoints/dependencies can log it
        request.state.request_id = request_id

        # 2. EXECUTE THE ENDPOINT
        # Hand control over to FastAPI to route the request
        response = await call_next(request)

        # 3. AFTER THE ENDPOINT: Calculate time and add headers
        process_time = time.perf_counter() - start_time

        # Inject the ID and processing time into the response headers
        response.headers["X-Request-ID"] = request_id
        response.headers["X-Process-Time"] = str(process_time)

        return response

app.add_middleware(AdvancedTracingMiddleware)
```

### 2. Global Exception Handling

If your code raises a standard Python `ValueError` or `KeyError` and it isn't caught, FastAPI returns an ugly `500 Internal Server Error`. A senior engineer catches these globally to return standardized, clean JSON error payloads.

```py
from fastapi import Request, status
from fastapi.responses import JSONResponse

class BusinessLogicException(Exception):
    """Custom exception for domain-specific errors."""
    def __init__(self, name: str):
        self.name = name

# ------------------------------------------
# GLOBAL EXCEPTION HANDLER
# ------------------------------------------
@app.exception_handler(BusinessLogicException)
async def business_logic_exception_handler(request: Request, exc: BusinessLogicException):
    # Logs the error internally, but returns a clean response to the client
    return JSONResponse(
        status_code=status.HTTP_400_BAD_REQUEST,
        content={
            "error": "Business Logic Violation",
            "message": f"Invalid operation on resource: {exc.name}",
            "path": request.url.path # E.g., /api/v1/orders
        },
    )

# Generic fallback for unhandled 500 errors
@app.exception_handler(Exception)
async def global_500_exception_handler(request: Request, exc: Exception):
    # Here you would log the full stack trace to Datadog/Sentry
    # logger.error(f"Unhandled Exception: {exc}", exc_info=True)

    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={"detail": "An unexpected server error occurred. Please try again later."},
    )
```

## Common Interview Questions

- **Q: What is the difference between Middleware and a Dependency (`Depends`)?**
  - **A:** Middleware runs on *every single incoming HTTP request* at the application level, regardless of the route. A Dependency only runs for the specific endpoints or routers where it is injected. Middleware is for protocol-level things (headers, CORS, timing). Dependencies are for business logic (database connections, checking user roles).
- **Q: What is the danger of reading the `request.body()` inside a custom Middleware?**
  - **A:** In FastAPI (Starlette), the request body is an async stream. If you `await request.body()` inside a middleware to log the payload, you consume the stream. When the request finally reaches your endpoint or Pydantic model, the stream is empty, and the app will hang or crash. (You must manually buffer and recreate the stream if you absolutely need to read it in middleware, though it is highly discouraged).
- **Q: How do you handle custom errors without filling your endpoints with `try/except` blocks?**
  - **A:** By defining custom exception classes (like `UserNotFoundException`) and raising them inside the endpoint or dependency. Then, register a global `@app.exception_handler` at the root of the application that specifically listens for that exception class and translates it into a standard JSON `HTTPException` response.

## Deployment, Workers & Rate Limiting (Gunicorn + Uvicorn)

- **The Architecture:** FastAPI is an ASGI framework and requires an ASGI server. While Uvicorn handles the async event loop, running a single Uvicorn process leaves other CPU cores idle and creates a single point of failure. In production, we pair **Gunicorn** (as the process manager) with **Uvicorn workers** (`uvicorn.workers.UvicornWorker`).
- **Why Gunicorn + Uvicorn?** Gunicorn handles process scaling, automatic worker restarts on crashes, and graceful reloads, while each worker runs Uvicorn's high-performance event loop.
- **Worker Sizing Rule:** For async applications, set the worker count equal to the number of available CPU cores (e.g., `2 workers for a 2-core instance`) to minimize context-switching overhead, unlike synchronous apps which use `(2 × cores) + 1`.

### Production Command & Configuration

```py
# Running Gunicorn with Uvicorn workers
gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000 --preload
```

- `-preload`: Loads application code and modules *before* forking workers, reducing memory usage through copy-on-write optimization.
- **The Trap:** Never configure workers inside your application code (e.g., `uvicorn.run(..., workers=4)`) when using Gunicorn, or you will trigger a multiplication effect, spawning competing processes that overload your CPU cores.

### API Rate Limiting (`slowapi`)

To protect endpoints from being overwhelmed or subjected to brute-force attacks, production apps implement rate limiting based on client IP or user tokens.

```py
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded
from fastapi import FastAPI, Request

limiter = Limiter(key_func=get_remote_address)
app = FastAPI()

app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/api/v1/limited-route")
@limiter.limit("5/minute")# Restricts user to 5 requests per minute per IP address
async def limited_endpoint(request: Request):
    return {"message": "Success"}
```

## Common Interview Questions

- **Q: Why do you need Gunicorn if Uvicorn can already run a FastAPI app?**
  - **A:** Uvicorn alone runs as a single process on a single CPU core. If that process crashes or encounters a heavy block, the app goes down. Gunicorn acts as a production process manager that handles multiple Uvicorn worker processes across all available CPU cores, automatically restarting dead workers and handling zero-downtime graceful reloads.
- **Q: What happens if you configure `-workers 4` in Gunicorn AND specify `workers=4` inside `uvicorn.run()`?**
  - **A:** You trigger a resource disaster. Gunicorn forks 4 worker processes, and each of those spawns another 4 Uvicorn workers, resulting in 16 total processes competing for CPU cores, leading to severe context-switching overhead and performance degradation.
- **Q: What does the `-preload` flag do in Gunicorn?**
  - **A:** It loads the application code and imports into memory *before* forking the worker processes. This allows workers to share memory via copy-on-write optimization, significantly reducing overall RAM consumption.

## 1. The Process Level (True Parallelism)

Because Gunicorn spawns separate **OS processes** (and does not just use threads), each worker gets its own independent Python interpreter and its own **Global Interpreter Lock (GIL)**.

- Worker 1 runs on Core 1.
- Worker 2 runs on Core 2.
- They bypass the GIL completely and execute code simultaneously.

## 2. The Uvicorn / Async Catch (Why it’s a bad idea for CPU tasks)

Even though they run on separate cores, **Uvicorn workers are single-threaded event loops (`asyncio`)**.

If Worker 1 receives a heavy CPU-bound task (like video processing or heavy math), that synchronous computation blocks Worker 1's event loop entirely. While Worker 2 on Core 2 will keep running normally, any incoming request hitting Worker 1 will freeze and wait until that CPU task finishes.

## Summary & Best Practice

- **Can they?** Yes, Gunicorn + 2 workers will utilize both of your 2 cores.
- **Should you use them for CPU tasks?** No. FastAPI and Uvicorn are architected for **I/O-bound tasks** (network requests, database queries).
- **The Fix:** If you have heavy CPU tasks, do not rely on Gunicorn workers to crunch them. Keep your web workers for I/O and offload heavy computation to `multiprocessing` or a dedicated task queue like Celery.

## Related

- [Rate limiting algorithms](../../fundamentals/rate-limiting.md)
- [Rails: Puma workers & threads](../ruby-on-rails/06-sidekiq-and-puma.md)
- [CORS & auth](../../fundamentals/security-auth.md)
