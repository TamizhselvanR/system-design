# Promises: Basics & Chaining

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- A **Promise** is an object for the eventual result of async work. States: `pending` → `fulfilled` / `rejected`, settled once.
- Create one with `new Promise((resolve, reject) => ...)`; consume with `.then()` / `.catch()`.
- **Chain flat**: return each promise from `.then()`; don't nest `.then()` inside `.then()`.
- `.catch()` handles errors from every `.then()` above it. An unhandled rejection kills the chain.
- Promises fix callback hell and inversion of control.

**Contents**

- [Promises & Promise Chaining](#promises--promise-chaining)
- [Creating a Promise, Chaining & Error Handling](#creating-a-promise-chaining--error-handling)

---

## Promises & Promise Chaining

A **Promise** is an object representing the eventual completion (or failure) of an asynchronous operation.

```javascript
const cart = ["shoes", "pants", "kurta"];

// ❌ Callbacks: We PASS our function to an external API (Inversion of Control)
createOrder(cart, function (orderId){
  proceedToPayment(orderId);
});

// ✅ Promises: We ATTACH our handler to a returned Promise object (Control retained)
const promise = createOrder(cart);

promise.then(function (orderId){
  proceedToPayment(orderId);
});
```

#### Passing vs. Attaching Callbacks

| **Strategy** | **Ownership** | **Risk** |
| --- | --- | --- |
| **Passing** (Callbacks) | We give our code to `createOrder`. It decides when, how, or if to call it. | High risk of double-calling or silent failure. |
| **Attaching** (Promises) | `createOrder` returns an object immediately. We attach `.then()`. | The engine guarantees execution **exactly once**, only after data arrives. |

#### Internal Structure & States of a Promise

A Promise object contains two internal properties:

1. **`PromiseState`**: Tracks lifecycle status.
2. **`PromiseResult`**: Holds the returned payload or error message (initially `undefined`).

```javascript
               +-----------------------------+
               |      pending (initial)      |
               |  PromiseResult: undefined   |
               +-----------------------------+
                              |
              +---------------+---------------+
              |                               |
              v                               v
+---------------------------+   +---------------------------+
|   fulfilled (resolved)    |   |    rejected (failed)      |
|   PromiseResult: <data>   |   |   PromiseResult: <error>  |
+---------------------------+   +---------------------------+
```

- **Immutability:** Once a Promise reaches `fulfilled` or `rejected`, its state and result are **frozen forever**. It cannot be resolved again or tampered with by external code.

#### Inspecting via `fetch()`

`fetch()` returns a Promise object immediately:

```javascript
const user = fetch("https://api.github.com/users/akshaymarch7");

console.log(user);
// Shows Promise {<pending>} when logged synchronously,
// but expands to Promise {<fulfilled>: Response} once network finishes.

user.then(function (response){
  console.log(response);
});
```

#### Promise Chaining (Flattening Callback Hell)

To avoid horizontal nesting (Pyramid of Doom), pipe asynchronous calls down a single vertical chain.

```javascript
// ✅ Always RETURN the promise to pipe data down the chain:
createOrder(cart)
  .then(function (orderId){
    return proceedToPayment(orderId);
  })
  .then(function (paymentInfo){
    return showOrderSummary(paymentInfo);
  })
  .then(function (summary){
    return updateWalletBalance(summary);
  });

// Lean syntax with Arrow Functions (implicit returns):
createOrder(cart)
  .then((orderId) => proceedToPayment(orderId))
  .then((paymentInfo) => showOrderSummary(paymentInfo))
  .then((summary) => updateWalletBalance(summary));
```

#### 🔑 Key Takeaways & Interview Gotchas

- **The Exact MDN Definition:** *"A Promise is an object representing the eventual completion (or failure) of an asynchronous operation."*
- **The 3 Mutually Exclusive States:** `pending`, `fulfilled`, and `rejected`.
- **The Promise Chaining Trap:** Always write **`return`** when invoking the next async operation inside a `.then()` handler. Omitting `return` breaks the data pipeline, passing `undefined` to the next `.then()`.

Here is the concise cheat sheet entry for **Namaste JavaScript — Season 2, Episode 3: Creating a Promise, Chaining & Error Handling** (Video: [Creating a Promise, Chaining & Error Handling | Ep 03 Season 02 Namaste JavaScript](http://www.youtube.com/watch?v=U74BJcr8NeQ)):

## Creating a Promise, Chaining & Error Handling

Promises are produced using the built-in `new Promise()` constructor, which takes an **executor function** with two engine-provided callbacks: `resolve` and `reject`.

```javascript
// Producer: Creating a Promise
function createOrder(cart){
  return new Promise(function (resolve, reject){
    if (!validateCart(cart)) {
      const err = new Error("Cart is not valid");
      reject(err); // Rejects and triggers attached .catch()
      return;
    }

    // Simulate async operation (DB write, network call)
    const orderId = "12345";
    setTimeout(() => {
      resolve(orderId); // Fulfills and passes data down to .then()
    }, 5000);
  });
}
```

#### Graceful Error Handling: `.catch()`

Unhandled rejections log raw red error traces in DevTools and terminate the execution chain. Always attach `.catch()` to handle failures gracefully.

```javascript
createOrder(cart)
  .then(function (orderId){
    console.log("Order created:", orderId);
  })
  .catch(function (err){
    console.error("Failed gracefully:", err.message); // Logs cleanly without crashing
  });
```

#### Flat Promise Chaining Rules

To prevent **Promise Hell** (nesting `.then()` inside another `.then()`), return promises down a flat pipeline.

```javascript
function proceedToPayment(orderId){
  return new Promise((resolve, reject) => {
    resolve("Payment successful for order: " + orderId);
  });
}

// ✅ Correct: Flat chain with returned promises
createOrder(cart)
  .then(function (orderId){
    console.log(orderId);
    return proceedToPayment(orderId); // Pass promise down the chain
  })
  .then(function (paymentInfo){
    console.log(paymentInfo);
  })
  .catch(function (err){
    console.error(err.message);
  });
```

#### Placement of `.catch()` (Selective vs. Catch-All)

A `.catch()` block catches errors thrown by any `.then()` positioned **above** it in the chain. It has no effect on steps written below it.

```javascript
createOrder(cart)
  .then(function (orderId){
    console.log(orderId);
    return proceedToPayment(orderId);
  })
  .catch(function (err){
    // 🛡️ Handles errors from createOrder or proceedToPayment ONLY
    console.log("Error during order/payment:", err.message);
  })
  .then(function (){
    // ⚡ Guaranteed to execute regardless of whether the above failed!
    console.log("No matter what happens, I will definitely be called.");
  });
```

- **Catch at the bottom:** Protects the entire chain from top to bottom.
- **Catch in the middle:** Recovers from a specific failure point, allowing subsequent `.then()` steps below it to continue executing.

#### 🔑 Key Takeaways & Interview Gotchas

- **Producer vs. Consumer:** The API author creates the Promise with `new Promise((resolve, reject) => ...)`; the caller consumes it with `.then()` and `.catch()`.
- **Single Settlement Guarantee:** Calling `resolve()` or `reject()` sets the promise state **permanently**. Once settled, subsequent calls to either are ignored.
- **The Return Rule in Chains:** If you do not explicitly `return` a promise or value from a `.then()` callback, the next `.then()` immediately receives `undefined`.
- **Middle `.catch()` Behavior:** Placing `.catch()` midway handles errors for upstream steps and passes execution to any subsequent `.then()` calls downstream.

## Related

- [Promise APIs](10-promise-apis.md)
- [async / await](11-async-await.md)
- [Python asyncio comparison](../python/02-scope-gil-concurrency.md)
