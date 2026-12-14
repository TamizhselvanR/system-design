# Timers & Callback Hell

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- `setTimeout(fn, ms)` guarantees **at least** `ms`, never exactly. A busy call stack delays it; `setTimeout(fn, 0)` still runs after current code.
- **Callback hell**: nested callbacks form a pyramid of doom that is hard to read.
- **Inversion of control**: passing a callback hands control of its execution to someone else; you can't be sure it runs once, on time, or at all.
- `setInterval` drifts and can queue calls; prefer **recursive `setTimeout`** and always `clearInterval` on cleanup.

**Contents**

- [Trust Issues with `setTimeout()` & Concurrency Delays](#trust-issues-with-settimeout--concurrency-delays)
- [Callback Hell & Inversion of Control](#callback-hell--inversion-of-control)
- [`setInterval` & Periodic Execution Mechanics](#setinterval--periodic-execution-mechanics)

---

## Trust Issues with `setTimeout()` & Concurrency Delays

A `setTimeout` delay is **never guaranteed to run exactly at the given time**. The specified delay is merely a **minimum wait time**, not an execution guarantee.

```javascript
console.log("Start");

setTimeout(function cb(){
  console.log("Callback executed");
}, 5000); // Requested delay: 5000ms

console.log("End");

// What if the main thread takes 10 seconds after "End"?
// cb() will execute after 10+ seconds, NOT 5 seconds!
```

#### Why `setTimeout` Delays Slip (The Blocking Mechanism)

The delay happens because of the single-threaded **Call Stack invariant**:

1. At $t = 0\text{ms}$: `cb` is registered in the Web API timer environment.
2. At $t = 5000\text{ms}$: The timer expires. `cb` is moved to the **Callback Queue**.
3. At $t = 5000\text{ms}$: The **Event Loop** checks the Call Stack. If the Call Stack is **busy** running synchronous code (e.g., heavy loop, large dataset processing), the callback must sit waiting in the queue.
4. Only when the Call Stack completely drains (GEC finishes and pops) does the Event Loop push `cb` onto the stack.

```javascript
Time (ms):   0ms ------------- 5000ms ------------------------- 10000ms --->
Call Stack:  [ Synchronous code running continuously on Main Thread ] -> Empty
Web APIs:    [ Timer running ] -> Expired
Callback Q:                    [ cb waiting in queue...             ] -> Pushed to Stack
Console:     "Start" ... "End"                                           "Callback executed"
```

#### Demonstrating Main Thread Blocking

```javascript
console.log("Start");

setTimeout(function cb(){
  console.log("Callback");
}, 5000);

console.log("End");

// Simulate blocking the main thread for 10 seconds:
let startDate = new Date().getTime();
let endDate = startDate;
while (endDate < startDate + 10000) {
  endDate = new Date().getTime();
}
console.log("While loop expired");

// Actual Output Order:
// => "Start"
// => "End"
// => "While loop expired" (after 10 seconds)
// => "Callback"           (runs immediately AFTER the loop, ~10s total!)
```

#### Understanding `setTimeout(..., 0)`

`setTimeout(cb, 0)` does **not** execute immediately or run synchronously on the current line.

```javascript
console.log("Start");

setTimeout(function cb(){
  console.log("Callback");
}, 0);

console.log("End");

// Output:
// => "Start"
// => "End"
// => "Callback"
```

- **Purpose:** Defers a non-critical callback until **all synchronous code** in the current Call Stack finishes executing.
- **Flow:** `cb` is handed to the Web API $\rightarrow$ immediately moves to the Callback Queue $\rightarrow$ waits for the Call Stack to empty $\rightarrow$ Event Loop pushes it to execution.

#### 🔑 Key Takeaways & Interview Gotchas

- **The "Minimum Delay" Rule:** `setTimeout(fn, delay)` guarantees `fn` will run **at least** `delay` ms later—never sooner, but frequently later if the main thread is busy.
- **Why blocking the thread is fatal:** Long-running loops or intensive synchronous tasks starve the event loop, freezing timers, click listeners, and DOM updates.
- **Interview Gotcha with `0ms`:** Used intentionally to defer execution of secondary tasks so high-priority render or initialization logic can finish without delay.

## Callback Hell & Inversion of Control

Callbacks are the foundation of asynchronous operations in JavaScript, enabling single-threaded execution to defer tasks. However, scaling callback-based async patterns introduces two critical problems.

```javascript
const cart = ["shoes", "pants", "kurta"];

// Asynchronous flow with interdependent steps:
api.createOrder(cart, function (){
  api.proceedToPayment();
});
```

#### Problem 1: Callback Hell (Pyramid of Doom)

When multiple asynchronous operations depend sequentially on each other, callbacks are nested inside callbacks. The codebase expands **horizontally rather than vertically**, becoming unreadable and unmaintainable.

```javascript
api.createOrder(cart, function (orderId){
  api.proceedToPayment(orderId, function (paymentInfo){
    api.showOrderSummary(paymentInfo, function (summary){
      api.updateWallet(summary, function (){
        // ...grows endlessly to the right
      });
    });
  });
});
```

#### Problem 2: Inversion of Control (The Bigger Problem)

**Inversion of Control** means you hand over control of your own function's execution to another function or third-party API.

```javascript
api.createOrder(cart, function (){
  api.proceedToPayment(); // We surrender execution control to createOrder!
});
```

##### Why Inversion of Control is dangerous

1. **Blind Trust:** We assume `createOrder` will call our callback once its task completes.
2. **Never Called:** If `createOrder` encounters an internal unhandled bug, our callback might never run.
3. **Called Multiple Times:** If `createOrder` has a bug (e.g., executing the callback in a loop), sensitive operations like `proceedToPayment()` could fire twice, charging the customer twice.

#### 🔑 Key Takeaways & Interview Gotchas

- **The Two Flaws of Callbacks:**
  1. **Callback Hell / Pyramid of Doom:** Structural issue (readability, maintainability, nesting).
  2. **Inversion of Control:** Architectural & trust issue (surrendering control over when, how many times, or if our code executes).
- **The Foundation for Promises:** JavaScript introduced **Promises** specifically to eliminate Inversion of Control and flatten Callback Hell into manageable chains.

## `setInterval` & Periodic Execution Mechanics

`setInterval()` is a Web API (or Node.js timer utility) that repeatedly executes a callback function at a set interval until canceled.

```javascript
const timerId = setInterval(callback, delay, ...args);
```

#### Core Mechanics & Syntax

```javascript
let count = 0;

// Starts an interval repeating roughly every 1000ms
const intervalId = setInterval((greeting) => {
  count++;
  console.log(`${greeting}! Count: ${count}`);

  if (count === 5) {
    clearInterval(intervalId); // Stops repeating when condition is met
    console.log("Interval cleared");
  }
}, 1000, "Hello");
```

- **Return Value:** Returns a positive non-zero integer (`timerId` in browsers) or a `Timeout` object (in Node.js).
- **Teardown:** `clearInterval(intervalId)` removes the registered timer from the host environment.

#### The Concurrency Problem: `setInterval` Drifts & Queues Up

`setInterval` schedules execution based on fixed wall-clock ticks, **not** based on when the previous execution finishes.

```txt
Interval set to 1000ms:
Time (ms):   0 ---- 1000 ---- 2000 ---- 3000 ---- 4000
Scheduled:          [cb1]     [cb2]     [cb3]     [cb4]
Actual Task:        |=== 1500ms Execution ===>| (Blocks thread)
```

1. **Callback Pile-Up / Overlap:** If the callback takes longer to run than the delay itself (e.g., a network call or heavy calculation taking 1500ms on a 1000ms timer), the next callback fires immediately without the intended rest period.
2. **Timer Drift:** The timer measures elapsed time from scheduling, not from completion. Latency and main-thread contention accumulate over time.

#### The Industry Pattern: Recursive `setTimeout`

To guarantee a strict pause *between* consecutive executions, use a recursive `setTimeout` pattern instead of `setInterval`:

```javascript
// ❌ Problematic: Interval doesn't wait for async work to complete
setInterval(async () => {
  await fetchDashboardMetrics(); // Takes variable time (300ms - 2000ms)
}, 1000);

// ✅ Best Practice: Fixed gap between completion and next run
function pollData(){
  setTimeout(async () => {
    try {
      await fetchDashboardMetrics();
    } finally {
      pollData(); // Schedules next iteration ONLY after the current one completes
    }
  }, 1000);
}
pollData();
```

#### In Frameworks (React Lifecycle Cleanup)

A running interval creates a persistent closure holding references to outer variables. In component architectures, failure to clear it causes **stale closures** and memory leaks.

```javascript
useEffect(() => {
  const id = setInterval(() => {
    setSeconds((prev) => prev + 1); // Use functional update to avoid stale state closures
  }, 1000);

  // Mandatory teardown on unmount
  return () => clearInterval(id);
}, []);
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Host Provided:** Like `setTimeout`, `setInterval` is **not** part of ECMAScript core; it is provided by the host environment (Browser `window` or Node.js `global`).
- **Minimum Clamping Delay:** Browsers enforce a minimum timer clamping of $4\text{ms}$ after 5 nested recursive timer calls.
- **Never Accurate for Clocks:** Background tabs throttle timers to $\ge 1000\text{ms}$ to conserve battery/CPU. For animations, use `requestAnimationFrame()`. For precise clocks, calculate difference using `Date.now()` or `performance.now()`.

## Related

- [Promises: basics & chaining](09-promises-basics.md)
- [async / await](11-async-await.md)
