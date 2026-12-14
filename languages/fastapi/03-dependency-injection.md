# Dependency Injection

> ← Back to [FastAPI cheat sheet](../fastapi.md)

## TL;DR

- `Depends()` is FastAPI's DI: reusable DB sessions (with `yield` for cleanup), auth checks, shared params.
- `Annotated[...]` aliases keep endpoint signatures clean.
- Apply dependencies to a whole router or app for global checks.
- Trap: `async def` with a blocking sync call blocks the event loop; use plain `def` or an async library.

---

## FastAPI Dependencies (`Depends`)

Dependency Injection is FastAPI's core mechanism for handling reusable logic. Instead of writing the same code in every endpoint (like connecting to a database or verifying a JWT), you inject it.

- **DRY Code:** Write your authentication or database connection logic exactly once.
- **Easy Testing:** You can easily swap out production dependencies for mock dependencies during tests using `app.dependency_overrides`.
- **Teardown Logic (`yield` vs `return`):** Dependencies can use `yield` instead of `return`. This allows the dependency to run setup code, pause while the endpoint executes, and then run teardown code (like closing a database session) *after* the response is sent.

#### The `def` vs `async def` Trap (Reminder)

If your endpoint (or dependency) is defined as `async def` but you use a synchronous, blocking library (like standard `requests` or `psycopg2`) inside it, you will freeze the entire server.

- **Fix 1:** Use async libraries (`httpx`, `asyncpg`).
- **Fix 2:** Define the endpoint/dependency as standard `def`. FastAPI will automatically run it in a separate background thread pool so the main event loop isn't blocked.

```py
from fastapi import APIRouter, Depends, HTTPException, status
from typing import Annotated

# ------------------------------------------
# 1. DATABASE SESSION DEPENDENCY (yield)
# ------------------------------------------
def get_db():
    db = SessionLocal() # Create a new DB session
    try:
        # Pass the session to the endpoint
        yield db
    finally:
        # This block executes AFTER the API response is sent to the client
        db.close()

# ------------------------------------------
# 2. AUTHENTICATION DEPENDENCY (return)
# ------------------------------------------
def get_current_user(token: str):
    # Simulate token decoding
    user = decode_jwt_token(token)
    if not user:
        # If a dependency raises an HTTPException, the request is halted immediately
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials"
        )
    return user

# ------------------------------------------
# 3. TYPE ANNOTATIONS (Modern FastAPI Pattern)
# ------------------------------------------
# Instead of writing `db: Session = Depends(get_db)` in every endpoint,
# Annotated allows you to define the type and the dependency in one place.
DbSession = Annotated[Session, Depends(get_db)]
CurrentUser = Annotated[dict, Depends(get_current_user)]

router = APIRouter()

# ------------------------------------------
# 4. INJECTING DEPENDENCIES
# ------------------------------------------
@router.get("/profile")
def read_profile(
    db: DbSession,           # Injects the DB session
    user: CurrentUser        # Injects the authenticated user):
    # This endpoint logic only executes if get_current_user succeeds
    return {"username": user["username"], "db_status": "connected"}
```

#### Global & Router-Level Dependencies

If you have a router where *every* endpoint requires authentication, you don't need to pollute every function signature with `CurrentUser`. You can apply the dependency to the router itself.

```py
# The verify_admin dependency will run for EVERY endpoint in this router automatically
admin_router = APIRouter(
    prefix="/admin",
    dependencies=[Depends(verify_admin)]
)

@admin_router.get("/dashboard")
def admin_dashboard():
    # Admin is already verified by the time this executes
    return {"message": "Welcome Admin"}
```
