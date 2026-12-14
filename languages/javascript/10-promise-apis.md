# Promise APIs

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- `Promise.all` = all succeed, **fail-fast** on first rejection.
- `Promise.allSettled` = waits for all, never rejects; safest for independent calls.
- `Promise.race` = first to settle wins (success or failure).
- `Promise.any` = first **success**; rejects with `AggregateError` only if all fail.
- These run work concurrently via the host, not parallel JS threads; in-flight promises can't be cancelled.

**Contents**

- [Complete Guide: Promise APIs (`all`, `allSettled`, `race`, `any`)](#complete-guide-promise-apis-all-allsettled-race-any)
  - [1. Core Terminology & Lifecycle States](#1-core-terminology--lifecycle-states)
  - [2. The Base Dummy Promises (From the Video)](#2-the-base-dummy-promises-from-the-video)
  - [3. The 4 Promise APIs: Code & Behavior](#3-the-4-promise-apis-code--behavior)
  - [4. Comparison Matrix](#4-comparison-matrix)
  - [5. Concurrency Architecture: Single Thread vs. Multi-Threaded Host](#5-concurrency-architecture-single-thread-vs-multi-threaded-host)
  - [6. Interview Questions & Key Gotchas](#6-interview-questions--key-gotchas)

---

## Complete Guide: Promise APIs (`all`, `allSettled`, `race`, `any`)

### 1. Core Terminology & Lifecycle States

Interviewers heavily test the distinction between these terms:

- **Pending:** The initial state where the operation has neither succeeded nor failed.
- **Settled:** The asynchronous operation has finished. It is no longer pending. It has reached a terminal state.
- **Fulfilled (Resolved):** Settled with **Success**.
- **Rejected:** Settled with **Failure / Error**.

```javascript
                  +---------------------------+
                  |     PENDING (Initial)     |
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |          SETTLED          |
                  +-------------+-------------+
                                |
                +---------------+---------------+
                |                               |
                v                               v
    +-----------------------+       +-----------------------+
    |  FULFILLED (Success)  |       |  REJECTED (Failure)   |
    +-----------------------+       +-----------------------+
```

### 2. The Base Dummy Promises (From the Video)

To simulate parallel execution with precise control over time delays and failures, Akshay constructed three dummy promises:

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("P1 Success"), 3000);
  // Failure variant:
  // setTimeout(() => reject("P1 Fail"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("P2 Success"), 1000);
  // Failure variant:
  // setTimeout(() => reject("P2 Fail"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("P3 Success"), 2000);
  // Failure variant:
  // setTimeout(() => reject("P3 Fail"), 2000);
});
```

### 3. The 4 Promise APIs: Code & Behavior

#### I. `Promise.all([p1, p2, p3])` — "All or None" / Fail-Fast

Takes an iterable of promises and makes concurrent calls.

```javascript
Promise.all([p1, p2, p3])
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
  });
```

- **Success Scenario:**
  - `P1` (3s), `P2` (1s), and `P3` (2s) all resolve.
  - Waits **3 seconds** (the time of the slowest promise).
  - **Output:** `["P1 Success", "P2 Success", "P3 Success"]` (maintains the exact order of the input array).
- **Failure Scenario (Fail-Fast):**
  - If `P2` rejects at 1s (`reject("P2 Fail")`).
  - Immediately after **1 second**, `Promise.all` throws `"P2 Fail"`.
  - It does not wait for `P3` (2s) or `P1` (3s) to finish.

#### II. `Promise.allSettled([p1, p2, p3])` — Safest Option

Waits for **all** promises to settle, regardless of whether they resolve or reject. It never short-circuits to `.catch()`.

```javascript
Promise.allSettled([p1, p2, p3])
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
  });
```

- **Scenario (e.g., `P1` resolves in 3s, `P2` resolves in 1s, `P3` fails in 2s):**
  - Waits **3 seconds** until the last promise settles.
  - **Output:** An array of result objects with `status` and `value` (if fulfilled) or `reason` (if rejected):

```javascript
[
  { status: "fulfilled", value: "P1 Success" },
  { status: "fulfilled", value: "P2 Success" },
  { status: "rejected",  reason: "P3 Fail" }
]
```

#### III. `Promise.race([p1, p2, p3])` — First to Settle

A pure race. Returns the result of the **very first promise that settles**, whether it is a success or a failure.

```javascript
Promise.race([p1, p2, p3])
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
  });
```

- **Success First:** If `P2` resolves in 1s, `P1` (3s), `P3` (2s) $\rightarrow$ Returns `"P2 Success"` after **1 second**.
- **Failure First:** If `P2` takes 5s, `P1` takes 3s, and `P3` fails in 2s $\rightarrow$ Rejects with `"P3 Fail"` after **2 seconds**.

#### IV. `Promise.any([p1, p2, p3])` — First Success Seeking

Waits for the **first fulfilled (successful)** promise and ignores rejections.

```javascript
Promise.any([p1, p2, p3])
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
    console.log(err.errors); // Accesses the underlying array of error messages
  });
```

- **Seeking First Success:**
  - If `P2` fails in 1s, `P3` fails in 2s, and `P1` succeeds in 3s:
  - Ignores the failures at 1s and 2s $\rightarrow$ Logs `"P1 Success"` after **3 seconds**.
- **All Fail Scenario (`AggregateError`):**
  - If `P1` (3s), `P2` (5s), and `P3` (2s) all reject:
  - After **5 seconds** (when the final promise fails), triggers `.catch()`.
  - Logs: `[AggregateError: All promises were rejected]`.
  - Logging `err.errors` outputs the underlying array: `["P1 Fail", "P2 Fail", "P3 Fail"]`.

### 4. Comparison Matrix

| **API** | **Resolves When...** | **Rejects When...** | **Return Type on Success** |
| --- | --- | --- | --- |
| **`Promise.all`** | **All** promises fulfill | **Any** single promise rejects (Fail-Fast) | Array of results `[v1, v2, ...]` |
| **`Promise.allSettled`** | **All** promises settle | Never rejects | Array of status objects `{ status, value/reason }` |
| **`Promise.race`** | **First** promise settles (if fulfilled) | **First** promise settles (if rejected) | Single value of the winner |
| **`Promise.any`** | **First** promise fulfills | **All** promises reject (`AggregateError`) | Single value of the first success |

### 5. Concurrency Architecture: Single Thread vs. Multi-Threaded Host

A classic interview question: *"If JavaScript is single-threaded, how does **`Promise.all`** run calls in parallel?"*

```javascript
+-----------------------------------------------------------------------------------------+
|                                    HOST RUNTIME                                         |
|                                                                                         |
|  [ LAYER 1: Single-Threaded JS Engine ]                                                 |
|    - Call Stack: Only 1 task at a time. Executes JS synchronous code.                   |
|                                                                                         |
|  [ LAYER 2: Multi-Threaded Host Layer (Web APIs / libuv Thread Pool & OS Kernel) ]     |
|    - Socket 1 / Thread 1  ---> Handling fetch('/users')        (OS Network Layer)      |
|    - Socket 2 / Thread 2  ---> Handling fetch('/products')     (OS Network Layer)      |
|    - Timer thread         ---> Handling setTimeout(..., 1000)                           |
|                                                                                         |
|  [ LAYER 3: Scheduling Queues & Event Loop ]                                            |
|    - Microtask Queue: [ Promise.all final handler ]                                     |
|    - Event Loop: Checks if Call Stack is empty -> pushes handler to Call Stack          |
+-----------------------------------------------------------------------------------------+
```

1. **Delegation ($t = 0\text{s}$):** The JS Call Stack triggers `fetch()`/`setTimeout()`. It registers them immediately with the host environment (Browser Web APIs or Node.js libuv) and returns pending Promise objects.
2. **Background Execution ($0\text{s} \rightarrow 3\text{s}$):** Network sockets or OS threads handle data transmission concurrently in the background.
3. **Single-Threaded Settlement:** When all required promises settle, the final handler is pushed to the **Microtask Queue**. The Event Loop moves it onto the Call Stack only when the main thread is idle.

### 6. Interview Questions & Key Gotchas

1. **Can in-flight promises be cancelled when `Promise.all` fails fast or `Promise.race` finishes?**
   - **Answer:** **No.** JavaScript Promises cannot be cancelled natively. Even if `Promise.all` rejects at 1s, the other requests continue running to completion in the background; their results are simply discarded.
2. **Difference between `Promise.race` and `Promise.any`:**
   - `race` yields the **first settled** promise (success OR failure).
   - `any` yields the **first fulfilled/successful** promise, ignoring errors unless every single promise rejects.
3. **How do you read errors from `Promise.any`?**
   - It throws an **`AggregateError`**. Reading `err.message` only gives `"All promises were rejected"`. You must inspect the **`err.errors`** property to get the array of individual rejection reasons.
4. **Why always write `.catch()` in production?**
   - Omitting `.catch()` results in an **Uncaught (in promise) Error** in the browser console. This leaves the error unhandled, potentially crashing client application flows. Always catch your errors gracefully before the runtime does.

## Related

- [FastAPI: aiohttp, `asyncio.gather` & semaphores](../fastapi/04-async-http-and-db.md)
