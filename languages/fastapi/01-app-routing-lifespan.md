# App Setup, Routing & Lifespan

> ← Back to [FastAPI cheat sheet](../fastapi.md)

## TL;DR

- Install with `pip install fastapi uvicorn`; run `uvicorn main:app --reload`.
- Use the `lifespan` context manager (not deprecated `@app.on_event`) to open/close DB connections and load models.
- Split endpoints into `APIRouter` modules and include them in `main.py`; configure CORS middleware for browser clients.

---

## Installation & Running

**Installation:**

```txt
pip3 install fastapi
pip3 install uvicorn
```

**Project Folder Setup & Execution:**

```txt
python3 -m venv v1
source v1/bin/activate
uvicorn main:app --reload
```

## FastAPI Architecture, Routing & Lifespan

As a senior FastAPI developer, interviewers want to see that you don't put all your endpoints in a single `main.py` file. You should understand how to use `APIRouter` (like Django/Rails apps or controllers), manage startup/shutdown states securely, and handle global middleware like CORS.

### Lifespan Events & App Initialization

In older versions of FastAPI, developers used `@app.on_event("startup")`. This is now deprecated. The modern, enterprise pattern uses `asynccontextmanager`. This ensures database connections and ML models are loaded *before* accepting traffic, and gracefully closed when the server shuts down.

```py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api.v1 import users, orders # Importing routers from other files

# 1. LIFESPAN (Replaces @app.on_event("startup" / "shutdown"))
@asynccontextmanager
async def lifespan(app: FastAPI):
    # --- SETUP (Runs before the server takes requests) ---
    print("Initializing Database Connection Pool...")
    # await db.connect()

    yield # Server is running and accepting requests

    # --- TEARDOWN (Runs during shutdown) ---
    print("Closing Database Connections...")
    # await db.disconnect()

# 2. APP INITIALIZATION
app = FastAPI(
    title="Enterprise API",
    lifespan=lifespan,
    docs_url="/api/docs" # Built-in Swagger UI
)

# 3. CORS (Cross-Origin Resource Sharing)
# Critical for web apps interacting with frontend frameworks (React/Vue)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://my-frontend.com"], # Never use ["*"] in prod!
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

### APIRouter (Modular Architecture)

Instead of attaching every endpoint to `app`, you create modular routers in separate files and include them in your main application.

```py
# In a separate file: app/api/v1/users.py
from fastapi import APIRouter

router = APIRouter(
    prefix="/api/v1/users",
    tags=["Users"],
    responses={404: {"description": "User not found"}},
)

@router.get("/")
async def get_users():
    return [{"id": 1, "name": "Alice"}]

# Back in main.py:
# Link the routers to the main app instance
app.include_router(users.router)
app.include_router(orders.router, prefix="/api/v1/orders", tags=["Orders"])
```

## Related

- [CORS, JWT & auth](../../fundamentals/security-auth.md)
- [REST API design](../../fundamentals/api-design.md)
