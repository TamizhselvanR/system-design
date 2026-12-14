# 🔌 Production API Design & REST Architecture Cheat Sheet

## TL;DR

- Resources are **nouns, plural** (`/orders`); nest only for true ownership (`/customers/101/orders`).
- **Safe** = read-only; **idempotent** = same result when repeated. `GET`/`PUT`/`DELETE` are idempotent, `POST` isn't.
- Use precise status codes (`201` + `Location`, `202`, `401` vs `403`, `404`, `409`, `422`, `429` + `Retry-After`); never `200` with an error body.
- Make `POST` safe to retry with an `Idempotency-Key` header.
- Version via the URI (`/v1`), header or query param; prefer **cursor pagination** over offset.

When designing APIs at a senior level, the focus shifts from just "making endpoints work" to **resilience, idempotency, strict contract design, and predictable client-server behavior**.

**Contents**

- [1. REST Resource Modeling & Naming Conventions](#1-rest-resource-modeling--naming-conventions)
- [2. HTTP Methods, Safety, and Idempotency](#2-http-methods-safety-and-idempotency)
- [3. HTTP Status Codes: Choosing the Right Response](#3-http-status-codes-choosing-the-right-response)
- [4. Advanced Production Patterns](#4-advanced-production-patterns)
- [📑 Cursor-Based Pagination API Guide & cURL Examples](#-cursor-based-pagination-api-guide--curl-examples)

## 1. REST Resource Modeling & Naming Conventions

REST (Representational State Transfer) treats everything as a **resource** identified by a URI.

- **Use Nouns, Not Verbs:** URIs should represent entities, not actions. HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) handle the action.
  - ❌ `POST /createOrder` or `GET /getUsers/101`
  - ✅ `POST /orders` or `GET /users/101`
- **Plural Nouns for Collections:** Always use plural nouns for consistency.
  - ✅ `/products`, `/orders`, `/customers`
- **Nesting for Relationships:** Use nested paths when a resource belongs strictly to another.
  - ✅ `GET /customers/101/orders` (Get all orders belonging to customer 101)

## 2. HTTP Methods, Safety, and Idempotency

Interviewers love testing your understanding of **Safe** and **Idempotent** methods because they dictate how systems handle network failures and retries.

- **Safe:** The request does not alter the server's state (read-only).
- **Idempotent:** Making the exact same request multiple times produces the exact same state on the server as making it once.

| Method | Safe? | Idempotent? | Description & Best Practice |
| --- | --- | --- | --- |
| **`GET`** | **Yes** | **Yes** | Retrieves a resource. Must never mutate state. |
| **`POST`** | No | **No** | Creates a new resource. Repeated calls create duplicate records unless an idempotency key is used. |
| **`PUT`** | No | **Yes** | Replaces an existing resource entirely (or creates it if it doesn't exist at a known URI). Requires sending the full payload. |
| **`PATCH`** | No | *Depends* | Applies a **partial update** to a resource. (Can be made idempotent, but standard implementations aren't strictly guaranteed). |
| **`DELETE`** | No | **Yes** | Deletes a resource. Deleting a resource twice still leaves it deleted (though the second call might return a `404`). |

## 3. HTTP Status Codes: Choosing the Right Response

Never return a generic `200 OK` with an error message in the body. Use precise status codes so API gateways, load balancers, and clients can react correctly.

#### 2xx Success

- `200 OK`: Standard success for `GET`, `PUT`, or `PATCH`.
- `201 Created`: Resource successfully created via `POST`. (Should include a `Location` header pointing to the new resource URI).
- `202 Accepted`: Request accepted for **asynchronous processing** (e.g., heavy background jobs). Returns a tracking URL.

#### 4xx Client Errors (The Client Did Something Wrong)

- `400 Bad Request`: General malformed syntax or invalid JSON payload.
- `401 Unauthorized`: Missing or invalid authentication credentials (you are a stranger).
- `403 Forbidden`: Authenticated, but you lack permissions to access this specific resource (you are logged in, but not an admin).
- `404 Not Found`: The resource URI does not exist.
- `409 Conflict`: The request conflicts with current state (e.g., an in-progress duplicate `Idempotency-Key`, or a version mismatch on update).
- `422 Unprocessable Entity`: The syntax is valid, but the payload failed semantic business validation (e.g., "quantity cannot be negative" or "email already exists").
- `429 Too Many Requests`: Rate limit exceeded. (Must include `Retry-After` headers).

#### 5xx Server Errors (The Server Failed)

- `500 Internal Server Error`: Unhandled exception or unexpected server crash.
- `502 Bad Gateway`: Upstream service or database failure.
- `503 Service Unavailable`: Server is overloaded or down for maintenance.

## 4. Advanced Production Patterns

#### A. Idempotency Keys (Handling Network Failures)

If a client sends a `POST /payments` request and the network drops right before the response arrives, the client can't tell whether the payment went through. A blind retry might charge the customer twice.

- **Solution:** Require an `Idempotency-Key` header (a UUID generated by the client once per logical operation and reused on every retry).
- **How it works:** The server stores the key and its resulting response (typically for 24 hours). A duplicate request with the same key skips execution and returns the stored response.
- **Full design** (storage schema, race handling, TTLs, same-key-different-payload, consumer-side dedup): [Idempotency & Distributed Transactions](idempotency-distributed-transactions.md#1-idempotency-keys).

#### B. API Versioning Strategies

APIs evolve, but breaking changes will crash client applications. How do you version them?

1. **URI Versioning:** `/api/v1/orders` vs `/api/v2/orders` *(Most common, easy to route via API gateways).*
2. **Header Versioning:** Passing `Accept: application/vnd.mycompany.v2+json` *(Keeps URLs clean, but harder to test directly in a browser).*
3. **Query Parameter:** `/orders?version=2` *(Generally discouraged as it violates REST purity).*

Would you like to move forward to **System Design (Caching, Scalability, and Latency)** or explore how API rate-limiting is implemented in distributed systems?

## 📑 Cursor-Based Pagination API Guide & cURL Examples

Unlike traditional **offset pagination** (`?page=5&per_page=20`), which forces the database to skip thousands of rows (`OFFSET 10000 LIMIT 20`) and slows down as tables grow, **cursor-based pagination** uses a pointer (the *cursor*—usually the ID or timestamp of the last item on the previous page) to fetch the next set of records instantly via an index lookup ($O(1)$ performance).

### Step 1: Requesting the First Page

When fetching the first page, you don't provide a cursor yet. You typically specify a limit (e.g., 10 items).

#### cURL Command

```json
curl -X GET "https://api.myapp.com/api/v1/orders?limit=10" \
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
     -H "Content-Type: application/json"
```

#### Expected JSON Response

Notice the pagination metadata at the bottom. It includes a `next_cursor` (often a base64-encoded token containing the last record's ID or timestamp) and a `has_more` flag.

```json
{
  "data": [
    { "id": 105, "item": "MacBook Pro", "status": "completed" },
    { "id": 104, "item": "AirPods Pro", "status": "completed" }
  ],
  "pagination": {
    "next_cursor": "eyJpZCI6MTA0fQ==",
    "has_more": true
  }
}
```

### Step 2: Requesting the Next Page (Using the Cursor)

To fetch the next batch, you pass the `next_cursor` token you received from the previous response into the query parameters.

#### cURL Command

```txt
curl -X GET "https://api.myapp.com/api/v1/orders?limit=10&cursor=eyJpZCI6MTA0fQ==" \
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
     -H "Content-Type: application/json"
```

#### Expected JSON Response

```json
{
  "data": [
    { "id": 103, "item": "Magic Mouse", "status": "pending" },
    { "id": 102, "item": "Studio Display", "status": "completed" }
  ],
  "pagination": {
    "next_cursor": "eyJpZCI6MTAyfQ==",
    "has_more": true
  }
}
```

### 🛠️ How this looks under the hood in a Rails Controller

If you were writing the backend logic in Rails to power these cURL requests, it looks like this:

```rb
def index
  limit = params.fetch(:limit, 10).to_i
  cursor = params[:cursor]

  # Decode the cursor if using opaque base64 tokens
  last_id = cursor.present? ? JSON.parse(Base64.decode64(cursor))["id"] : nil

  # Build the cursor query
  query = Order.order(id: :desc)
  query = query.where("id < ?", last_id) if last_id.present?

  orders = query.limit(limit + 1) # Fetch one extra to check if `has_more` is true

  has_more = orders.size > limit
  orders = orders.to_a[0...limit] # Trim the extra record if present

  next_cursor = has_more ? Base64.strict_encode64({ id: orders.last.id }.to_json) : nil

  render json: {
    data: ActiveModelSerializers::SerializableResource.new(orders),
    pagination: {
      next_cursor: next_cursor,
      has_more: has_more
    }
  }
end
```

## Related

- [Idempotency keys & sagas](idempotency-distributed-transactions.md)
- [Rate limiting](rate-limiting.md)
