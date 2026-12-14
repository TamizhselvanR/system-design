# async / await

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- `async/await` is syntax sugar over promises; an `async` function **always returns a Promise**.
- `await` pauses only that function; the call stack and main thread keep running other work.
- Total wait depends on the order of awaits versus when each promise was created (see Scenario A vs B for 10s/5s timings).
- `fetch` needs two awaits: one for the response, one for `response.json()`.
- Handle errors with `try/catch` or `.catch()` on the call.

**Contents**

- [`async` & `await` In-Depth](#async--await-in-depth)
  - [1. The `async` Keyword & Promise Return Rules](#1-the-async-keyword--promise-return-rules)
  - [2. The `await` Keyword](#2-the-await-keyword)
  - [3. Execution Mechanics: Promise Resolution Order & Timing](#3-execution-mechanics-promise-resolution-order--timing)
  - [4. Behind the Scenes: The Call Stack & Function Suspension](#4-behind-the-scenes-the-call-stack--function-suspension)
  - [5. Real-World API Example: How `fetch()` Actually Works](#5-real-world-api-example-how-fetch-actually-works)
  - [6. Error Handling in `async/await`](#6-error-handling-in-asyncawait)
  - [7. Key Interview Questions & Takeaways](#7-key-interview-questions--takeaways)

---

---

## `async` & `await` In-Depth

`async/await` is syntactic sugar built on top of native Promises and Generators, designed to write asynchronous code that reads sequentially without nested `.then()` callbacks.

### 1. The `async` Keyword & Promise Return Rules

An `async` function **always returns a Promise**:

1. If you return a **non-promise primitive or object**, JavaScript automatically wraps it inside a resolved Promise (`Promise.resolve(...)`).
2. If you explicitly return a **Promise**, it returns that exact Promise directly without re-wrapping it.

```javascript
// Case 1: Returning a non-promise value
async function getData(){
  return "Namaste";
}

const dataPromise = getData();
console.log(dataPromise);
// => Promise {<fulfilled>: "Namaste"}

dataPromise.then((res) => console.log(res));
// => "Namaste"
```

```javascript
// Case 2: Returning an explicit Promise
const p = new Promise((resolve, reject) => {
  resolve("Promise Resolved Value!!");
});

async function getDataFromPromise(){
  return p; // Returned directly, not wrapped again
}

const dataPromise2 = getDataFromPromise();
dataPromise2.then((res) => console.log(res));
// => "Promise Resolved Value!!"
```

### 2. The `await` Keyword

- `await` can **only be used inside an `async` function**. Using it in a normal function throws a `SyntaxError`.
- Placed in front of a Promise, `await` pauses sequential execution of that specific function until the Promise resolves, extracting the resolved value directly.

#### Traditional `.then()` vs. `async/await`

```javascript
const p = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Promise Resolved Value!!");
  }, 10000); // 10 seconds
});

// ❌ Older approach with .then():
function getDataOlder(){
  // Engine registers the callback, DOES NOT WAIT, and immediately moves to the next line
  p.then((res) => console.log(res));
  console.log("Namaste JavaScript");
}
getDataOlder();
// Output:
// => "Namaste JavaScript" (logged immediately at 0s)
// => "Promise Resolved Value!!" (logged after 10s)

// ✅ Modern approach with async/await:
async function handlePromise(){
  console.log("Hello World!!"); // Logs immediately at 0s

  // Appears to halt execution right here until p resolves
  const val = await p;
  console.log("Namaste JavaScript");
  console.log(val);
}
handlePromise();
// Output:
// => "Hello World!!" (at 0s)
// ...waits 10s...
// => "Namaste JavaScript" (at 10s)
// => "Promise Resolved Value!!" (at 10s)
```

### 3. Execution Mechanics: Promise Resolution Order & Timing

Akshay used two specific scenarios with multiple promises to illustrate how `await` works across different time intervals:

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("P1 Success"), 10000); // 10s
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("P2 Success"), 5000);  // 5s
});
```

#### Scenario A: Slower Promise First (`P1` = 10s, `P2` = 5s)

```javascript
async function handlePromiseA(){
  console.log("Hello World!!");

  const val1 = await p1; // 10s
  console.log("Namaste JavaScript 1");
  console.log(val1);

  const val2 = await p2; // 5s
  console.log("Namaste JavaScript 2");
  console.log(val2);
}
handlePromiseA();
```

- **Output:**
  1. `"Hello World!!"` logs immediately ($t = 0\text{s}$).
  2. The function suspends at `await p1` ($10\text{s}$). In the background, `p2` finishes its timer at $5\text{s}$ and is already resolved.
  3. At $t = 10\text{s}$, `p1` finishes. `handlePromiseA` resumes:
     - Logs `"Namaste JavaScript 1"` and `"P1 Success"`.
  4. It reaches `await p2`. Because `p2` already finished at $t = 5\text{s}$, it does not wait:
     - Immediately logs `"Namaste JavaScript 2"` and `"P2 Success"`.
- **Total Time:** **10 seconds**.

#### Scenario B: Faster Promise First (`P1` = 5s, `P2` = 10s)

```javascript
const p1Fast = new Promise((resolve, reject) => {
  setTimeout(() => resolve("P1 Success"), 5000); // 5s
});

const p2Slow = new Promise((resolve, reject) => {
  setTimeout(() => resolve("P2 Success"), 10000); // 10s
});

async function handlePromiseB(){
  console.log("Hello World!!");

  const val1 = await p1Fast; // 5s
  console.log("Namaste JavaScript 1");
  console.log(val1);

  const val2 = await p2Slow; // 10s
  console.log("Namaste JavaScript 2");
  console.log(val2);
}
handlePromiseB();
```

- **Output:**
  1. `"Hello World!!"` logs immediately ($t = 0\text{s}$).
  2. Suspends at `await p1Fast`. At $t = 5\text{s}$, `p1Fast` resolves:
     - Logs `"Namaste JavaScript 1"` and `"P1 Success"`.
  3. Reaches `await p2Slow`. Because only $5\text{s}$ have passed and `p2Slow` needs $10\text{s}$, it suspends again for the remaining $5\text{s}$.
  4. At $t = 10\text{s}$, `p2Slow` resolves:
     - Logs `"Namaste JavaScript 2"` and `"P2 Success"`.
- **Total Time:** **10 seconds** (split into two distinct pauses: 5s and 5s).

### 4. Behind the Scenes: The Call Stack & Function Suspension

A major misconception is that `await` freezes the Call Stack or halts the main thread.

**The JavaScript Engine NEVER blocks the Call Stack.** Instead, the execution of the async function is **suspended**:

```txt
1. handlePromise() is called -> Pushed to Call Stack
2. Logs "Hello World!!" synchronously
3. Hits 'await p1' -> Promise p1 is not yet resolved:
   -> handlePromise() is SUSPENDED and POPPED OFF the Call Stack
   -> Call Stack is now completely EMPTY and UNBLOCKED
   -> UI events, clicks, scrolling, and other scripts run freely

4. Background timer finishes (Web API resolves p1)
5. Event Loop pushes handlePromise() BACK onto the Call Stack
6. Resumes execution EXACTLY where it left off
```

### 5. Real-World API Example: How `fetch()` Actually Works

A `fetch()` call requires **two `await` steps** because it resolves in two distinct phases:

1. `fetch(url)` returns a Promise that resolves to a **`Response` object**.
2. `response.body` is a **ReadableStream**.
3. `response.json()` reads that stream to completion and parses it, returning a **second Promise**.

```javascript
const API_URL = "https://api.github.com/users/akshaymarch7";

async function fetchUserData(){
  // Step 1: Await network headers and initial response stream
  const response = await fetch(API_URL);

  // Step 2: Await reading and parsing the ReadableStream into a JSON object
  const jsonValue = await response.json();

  console.log(jsonValue);
}

fetchUserData();
```

### 6. Error Handling in `async/await`

#### Approach 1: `try...catch` Block (Standard & Idiomatic)

Wrap `await` calls inside `try...catch` to intercept network failures or invalid URLs gracefully:

```javascript
const INVALID_URL = "https://invalid-random-url-xyz.com";

async function handleApiCall(){
  try {
    const response = await fetch(INVALID_URL);
    const data = await response.json();
    console.log(data);
  } catch (err) {
    // Gracefully catches TypeError: Failed to fetch
    console.error("API call failed:", err);
  }
}

handleApiCall();
```

#### Approach 2: Chaining `.catch()` on Invocation

Because an `async` function itself returns a standard Promise, you can catch errors directly on the call site using `.catch()`:

```javascript
async function handleApiCallWithoutTry(){
  const response = await fetch(INVALID_URL);
  const data = await response.json();
  console.log(data);
}

// Catching errors at the function invocation level:
handleApiCallWithoutTry().catch((err) => {
  console.error("Caught error at function boundary:", err);
});
```

### 7. Key Interview Questions & Takeaways

1. **What is `async/await` under the hood?**
   - It is **syntactic sugar** built on top of Promises (`.then()` and `.catch()`) and Generators. The JS engine evaluates it using the same microtask scheduling mechanisms as Promises.
2. **Does `await` block the main JavaScript thread?**
   - **No.** It suspends only the specific async function's execution context, removing it from the Call Stack and keeping the main thread free for UI events, rendering, and other scripts.
3. **What happens if you return a primitive string or number from an `async` function?**
   - The JS engine automatically wraps the primitive value in a fulfilled Promise (`Promise.resolve(val)`).
4. **Why do we need two `await` statements when using `fetch()`?**
   - The first `await fetch()` waits for the server response headers and stream availability. The second `await response.json()` reads and parses the incoming stream payload into a JavaScript object.
5. **How do you handle errors with `async/await`?**
   - Primarily with a `try...catch` block around `await` statements, or by appending `.catch()` to the function call itself since `async` functions return a Promise.

## Related

- [Event loop & queues](07-callbacks-and-event-loop.md)
- [Python asyncio](../python/02-scope-gil-concurrency.md)
- [FastAPI async patterns](../fastapi/04-async-http-and-db.md)
