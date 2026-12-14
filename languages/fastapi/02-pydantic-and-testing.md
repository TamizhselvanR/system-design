# Pydantic V2 & Testing

> ← Back to [FastAPI cheat sheet](../fastapi.md)

## TL;DR

- Pydantic V2 (Rust-based): separate **request**, **response** and **DB** models so secrets like `password` never leak.
- Validate with field constraints and custom validators; `from_attributes=True` lets Pydantic read ORM objects.
- Test with `TestClient`; swap real dependencies via `dependency_overrides` and patch external APIs with `unittest.mock.patch`.

**Contents**

- [Pydantic V2 & Data Validation](#pydantic-v2--data-validation)
- [Testing & Mocking (Pytest)](#testing--mocking-pytest)
- [Common Interview Questions](#common-interview-questions)

---

## Pydantic V2 & Data Validation

FastAPI is fundamentally built on top of Pydantic. In an enterprise interview, you need to show you understand Pydantic V2 (which is written in Rust and much faster), how to use strict validation, and the pattern of separating API models from Database models.

### The Enterprise Schema Pattern

**Bad Practice:** Using one model for everything (Database, API Request, API Response).

**Good Practice:** Create distinct schemas for different lifecycle stages to prevent mass-assignment and accidental data leakage (like returning a password hash to a user).

```py
from datetime import datetime
from pydantic import BaseModel, Field, EmailStr, field_validator, model_validator, ConfigDict

class UserBase(BaseModel):
    email: EmailStr # Requires the 'email-validator' package
    username: str = Field(..., min_length=3, max_length=50)

# 1. REQUEST SCHEMA (What the client sends)
class UserCreate(UserBase):
    password: str = Field(..., min_length=8, description="Must contain strong characters")

# 2. RESPONSE SCHEMA (What the API returns)
class UserResponse(UserBase):
    id: int
    is_active: bool
    created_at: datetime

    # model_config replaces the old Config class in Pydantic V2.
    # from_attributes=True (formerly orm_mode=True) is CRITICAL for FastAPI.
    # It tells Pydantic to read data using dot notation (user.id) instead of
    # dictionary notation (user["id"]) when serializing SQLAlchemy DB objects.
    model_config = ConfigDict(from_attributes=True)
```

### Advanced Field & Model Validation

You can write custom logic to sanitize data or validate multiple fields against one another before the endpoint is even reached.

```py
class DateRange(BaseModel):
    start_date: datetime
    end_date: datetime
    ticker: str

    # Validating a single field (Class method)
    @field_validator("ticker")
    @classmethod
    def ticker_must_be_uppercase(cls, value: str) -> str:
        if not value.isupper():
            return value.upper() # Auto-fixes the data
        return value

    # Validating multiple fields against each other (Instance method in V2)
    @model_validator(mode="after")
    def check_dates(self) -> "DateRange":
        if self.start_date >= self.end_date:
            raise ValueError("end_date must occur after start_date")
        return self
```

### Using Schemas in Routers

```py
from fastapi import APIRouter, status

router = APIRouter()

# response_model ensures we NEVER leak the 'password' field,
# even if the db_user dictionary contains it.
@router.post("/users/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(user_in: UserCreate):
    # user_in is fully validated by Pydantic here.
    # If validation fails, FastAPI automatically returns a 422 Unprocessable Entity.

    db_user = {
        "id": 1,
        "email": user_in.email,
        "username": user_in.username,
        "is_active": True,
        "created_at": datetime.now(),
        "password_hash": "hashed_secret" # This gets stripped out by UserResponse automatically
    }

    return db_user
```

## Testing & Mocking (Pytest)

Senior engineers are expected to write tests. For FastAPI, this means utilizing `TestClient` (built on top of `httpx`) and knowing how to mock external APIs or database dependencies.

### Basic Integration Testing

```txt
from fastapi.testclient import TestClient
from main import app # Import your FastAPI instance

client = TestClient(app)

def test_read_main():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello World"}
```

### Mocking Dependencies

As mentioned in the Dependencies section, you can swap out production code (like auth or real databases) for tests.

```py
from main import app
from dependencies import get_current_user

# Mock dependency
def override_get_current_user():
    return {"id": 999, "username": "test_admin"}

# Override the production dependency
app.dependency_overrides[get_current_user] = override_get_current_user

def test_admin_dashboard():
    # This will now bypass the real JWT check and use our mock user
    response = client.get("/admin/dashboard")
    assert response.status_code == 200
    assert response.json()["user"] == "test_admin"

# Clean up after test
app.dependency_overrides.clear()
```

### Patching External APIs (`unittest.mock.patch`)

If your endpoint calls an external API (like Stripe or a firewall), you must *patch* it so your tests don't make real network requests.

```py
from unittest.mock import patch
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

# @patch replaces the actual 'requests.post' function with a Mock object
@patch("app.api.v1.firewall.requests.post")
def test_block_ip(mock_post):
    # Configure the mock to return a fake 200 OK response
    mock_post.return_value.status_code = 200
    mock_post.return_value.json.return_value = {"status": "blocked"}

    response = client.post("/api/v1/firewall/block", json={"ip": "192.168.1.1"})

    assert response.status_code == 200
    # Verify our mock was actually called by the FastAPI endpoint
    mock_post.assert_called_once()
```

## Common Interview Questions

- **Q: What is the purpose of `from_attributes=True` (or `orm_mode=True` in V1) in a Pydantic model?** *(Answer is in the text).*
- **Q: Why should you separate your API Request schemas from your API Response schemas?** *(Answer is in the text).*
- **Q: How does FastAPI handle validation errors from Pydantic?**
  - **A:** If Pydantic raises a `ValidationError` during request parsing, FastAPI automatically catches it and returns a `422 Unprocessable Entity` HTTP response, along with a JSON payload detailing exactly which fields failed and why.
- **Q: How do you bypass database connections or JWT verification when running unit tests in FastAPI?** *(Answer is in the text - **`dependency_overrides`**).*
- **Q: What is the difference between a unit test and an integration test in the context of FastAPI?**
  - **A:** A unit test isolates a single function (like testing a Pydantic `@field_validator` or a standalone data processing function) without spinning up the app. An integration test uses `TestClient` to send an actual HTTP request through the FastAPI router, hitting middlewares, dependencies, and returning a full HTTP response.

**This concludes the core Senior Python & FastAPI study guide!** You now have a complete, interview-ready cheat sheet covering Data Structures, Concurrency, Memory Management, Advanced OOP, FastAPI Architecture, Pydantic, and Testing.

## Related

- [REST API design & status codes](../../fundamentals/api-design.md)
