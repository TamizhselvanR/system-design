# Callbacks & the Event Loop

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- A **callback** is a function passed to another function to run later. It is how a single-threaded language does async work.
- Blocking the main thread freezes the page, since there is only one call stack.
- The host (browser/Node) provides **Web APIs** (`setTimeout`, `fetch`, DOM) outside core JS.
- Finished async work queues a callback: **microtask queue** (promises) runs before the **callback/task queue** (timers, events).
- The **event loop** only moves callbacks to the stack when it is empty; endless microtasks can starve the task queue.
- Remove event listeners (or use `AbortController`) to avoid leaks.

**Contents**

- [Callback Functions, Main Thread & Event Listeners](#callback-functions-main-thread--event-listeners)
- [Asynchronous JS, Web APIs, Event Loop & Queues](#asynchronous-js-web-apis-event-loop--queues)

---

## Callback Functions, Main Thread & Event Listeners

A **Callback Function** is a function passed as an argument into another function, delegating its execution to that receiver to be called back later.

```javascript
// 'y' is a callback function passed into 'x'
function x(y){
  console.log("x executed");
  y(); // Invoked later inside x
}

x(function y(){
  console.log("y called back");
});
```

#### Blocking the Main Thread

JavaScript has **only one Call Stack** (single-threaded).

- Any operation that takes excessive CPU time inside the Call Stack blocks the thread completely.
- **Never block the main thread:** Long computations freeze user interactions, rendering, and timers.
- Use **callbacks** and asynchronous APIs (`setTimeout`, fetch, events) to offload delays and keep the Call Stack free.

```javascript
// Synchronous Flow vs Asynchronous Callback:
setTimeout(function (){
  console.log("timer"); // Offloaded to Web API; executes after 5s
}, 5000);

function a(){ console.log("a"); }
function b(){ console.log("b"); }

a();
b();
// Output:
// => "a"
// => "b"
// => "timer" (after 5 seconds, once Call Stack is clear)
```

#### Event Listeners & Closures (Encapsulating State)

Instead of using a global variable that pollutes the namespace, wrap the listener inside a function to create a **private closure scope**:

```javascript
// ❌ Bad: Global variable pollutes namespace and can be mutated anywhere
let count = 0;
document.getElementById("clickMe").addEventListener("click", function (){
  console.log("Button clicked", ++count);
});

// ✅ Best Practice: Private data encapsulation via closure
function attachClickListener(){
  let count = 0; // Trapped safely inside lexical scope
  document.getElementById("clickMe").addEventListener("click", function (){
    console.log("Button clicked", ++count);
  });
}
attachClickListener();
```

#### Why Event Listeners Must Be Cleaned Up (Garbage Collection)

- **Memory Heavy:** Event listeners form persistent closures over their outer variables (`count`, DOM references, etc.).
- **No Auto-GC:** The JavaScript engine **cannot garbage-collect** these enclosed variables because the user could click the button at any unpredictable point in the future.
- **The Fix:** When DOM elements are unmounted or discarded (SPAs/page transitions), always invoke `removeEventListener`. This severs the closure reference and allows the Garbage Collector to reclaim that memory.

#### 🔑 Key Takeaways & Interview Gotchas

- **Asynchronous Superpower:** Callbacks enable asynchronous behavior in a strictly single-threaded language by deferring execution until external operations complete.
- **The "Main Thread":** The JavaScript Call Stack **is** the main thread. If a function is executing in the Call Stack, nothing else runs simultaneously.
- **Memory Leaks via Listeners:** Having hundreds of unremoved event listeners keeps thousands of closures alive in memory, creating major application slowdowns and memory leaks.

To remove an event listener and allow the Garbage Collector (GC) to reclaim memory, you must pass the **exact same function reference** to `removeEventListener` that was provided to `addEventListener`.

#### The Reference Identity Rule

```javascript
// ❌ FAILS TO CLEAN UP (Memory Leak)
// Anonymous arrow functions create two completely distinct function instances in memory:
btn.addEventListener("click", () => console.log("clicked"));
btn.removeEventListener("click", () => console.log("clicked")); // Does nothing!

// ✅ CORRECT: Reference matches exactly
function handleClick(){
  console.log("clicked");
}
btn.addEventListener("click", handleClick);
btn.removeEventListener("click", handleClick); // Successfully detached
```

#### 1. Vanilla JavaScript Lifecycle (Single-Page Apps)

When navigating away from a view or tearing down a widget, clean up in the teardown phase:

```javascript
function setupSearchWidget(){
  const input = document.getElementById("search-input");
  let queryHistory = []; // Heavy array trapped in closure

  function onInput(e){
    queryHistory.push(e.target.value);
  }

  // 1. Attach
  input.addEventListener("input", onInput);

  // 2. Return teardown hook
  return function destroy(){
    input.removeEventListener("input", onInput);
    queryHistory = null; // Sever internal reference
  };
}

// When leaving the page:
const teardown = setupSearchWidget();
// ... on page change:
teardown();
```

#### 2. Modern Alternative: `AbortController` (No named function needed)

Pass an `AbortSignal` directly. Calling `abort()` removes the listener automatically without keeping a named function reference:

```javascript
const controller = new AbortController();

window.addEventListener("resize", () => {
  // Heavy computation/closure
}, { signal: controller.signal });

// On unmount / view teardown:
controller.abort(); // Detaches all listeners bound to this signal instantly
```

#### 3. Framework Lifecycle Cleanup

```javascript
// React: Cleanup in useEffect return callback
useEffect(() => {
  function handleScroll(){ /* ... */ }
  window.addEventListener("scroll", handleScroll);

  return () => {
    window.removeEventListener("scroll", handleScroll);
  };
}, []);
```

#### 🔑 Why This Enables Garbage Collection

1. **The Root Link:** The browser DOM tree and `window` are active GC roots.
2. **The Chain:** `window` $\rightarrow$ DOM Element $\rightarrow$ Event Listener $\rightarrow$ Handler Function $\rightarrow$ **Lexical Environment (All Enclosed Variables)**.
3. **The Break:** Calling `removeEventListener` severs the pointer from the DOM element to the handler. Since nothing else in the application references the handler or its lexical scope, the entire memory block becomes unreachable and is reclaimed on the next GC pass.

## Asynchronous JS, Web APIs, Event Loop & Queues

JavaScript is synchronous and single-threaded with one Call Stack. It achieves concurrency because the host runtime (**Browser** / **Node.js**) provides external APIs and a scheduling system.

```txt
+-----------------------------------------------------------------------------------------+
|                                    BROWSER RUNTIME                                      |
|                                                                                         |
|   +-----------------------+                    +------------------------------------+   |
|   |       JS ENGINE       |                    |              WEB APIs              |   |
|   |                       |                    |  setTimeout()      DOM APIs        |   |
|   |   +---------------+   |                    |  fetch()           console         |   |
|   |   |   Call Stack  |   |                    |  localStorage      location        |   |
|   |   +---------------+   |                    +------------------------------------+   |
|   +-----------^-----------+                                      |                      |
|               | (Pushes callback if Call Stack is empty)          |                     |
|        [ EVENT LOOP ] <-----------------------------+            |                      |
|                                                     |            |                      |
|   +---------------------------------------+         |            |                      |
|   | MICROTASK QUEUE (High Priority)       | --------+            |                      |
|   |  - Promise callbacks (.then/.catch)   | <--------------------+                      |
|   |  - MutationObserver                   |                      |                      |
|   +---------------------------------------+                      |                      |
|                                                                  |                      |
|   +---------------------------------------+                      |                      |
|   | CALLBACK QUEUE / Task Queue (Low Prio)| <--------------------+                      |
|   |  - setTimeout / setInterval           |                                             |
|   |  - DOM Event Listeners (click, etc.)  |                                             |
|   +---------------------------------------+                                             |
+-----------------------------------------------------------------------------------------+
```

#### Web APIs

Features like `setTimeout`, `fetch`, and `console` are **not part of core JavaScript**—they are browser/runtime capabilities exposed to the engine via the global `window` object:

- `setTimeout()` $\rightarrow$ Timer API
- `DOM APIs` (`document.*`) $\rightarrow$ Document Object Model tree
- `fetch()` $\rightarrow$ Network / HTTP communication
- `localStorage` $\rightarrow$ Browser storage

#### Callback Queue vs. Microtask Queue

When an asynchronous task completes in the Web API layer, its callback is placed into one of two FIFO queues:

| **Queue** | **What Goes Here** | **Priority** |
| --- | --- | --- |
| **Microtask Queue** | Promises (`.then`, `.catch`, `.finally`), `async/await`, `MutationObserver` | **High Priority** (Always emptied first) |
| **Callback Queue** (Task Queue / Macrotask Queue) | `setTimeout`, `setInterval`, DOM event callbacks (`click`, `scroll`) | **Normal Priority** |

#### The Event Loop's Only Job

A continuous gatekeeper loop that checks two conditions:

1. **Is the Call Stack empty?**
2. **Is there any pending callback in the queues?**

If the Call Stack is empty:

1. It flushes **all** callbacks in the **Microtask Queue** into the Call Stack one by one until that queue is completely drained.
2. Only when the Microtask Queue is empty does it take the **oldest single callback** from the **Callback Queue** and push it onto the Call Stack.

#### Code Execution Trace

```javascript
console.log("Start");

setTimeout(function cbT(){
  console.log("CB Timeout");
}, 0);

fetch("https://api.netflix.com")
  .then(function cbF(){
    console.log("CB Netflix");
  });

console.log("End");

// Execution Order:
// 1. "Start"       (Synchronous GEC)
// 2. "End"         (Synchronous GEC)
// 3. "CB Netflix"  (Microtask Queue executes before Callback Queue)
// 4. "CB Timeout"  (Callback Queue executes last)
```

#### Queue Starvation

If microtasks continuously schedule further microtasks recursively, the Event Loop will keep processing the Microtask Queue and never yield control to the Callback Queue. This condition is called **Starvation** (the tasks in the Callback Queue never get executed).

#### 🔑 Key Takeaways & Interview Gotchas

- **`setTimeout(..., 0)` does not run instantly:** It merely specifies a 0ms minimum delay before moving its callback to the Callback Queue. It will not run until the synchronous script completes **and** all pending microtasks finish.
- **Promises bypass the Callback Queue entirely:** Handlers for settled promises go straight to the Microtask Queue, giving them execution priority over timer and DOM event callbacks.
- **Event Loop Rule:** The Event Loop **never** pushes any callback onto the Call Stack until the Call Stack is completely clear of executing contexts.

## Related

- [Python: GIL, threading vs multiprocessing vs asyncio](../python/02-scope-gil-concurrency.md)
- [Promises (the fix for callback hell)](09-promises-basics.md)
- [Processes, threads & tail latency](../../fundamentals/latency-concurrency.md)
