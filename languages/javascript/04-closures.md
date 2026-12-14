# Closures

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- A **closure** = a function bundled with its lexical environment. It keeps access to outer variables after the outer function returns.
- Closures hold a **reference**, not a snapshot, of the outer variables.
- Classic trap: `setTimeout` in a `var` loop prints the same value; fix with `let` (new binding per iteration) or an IIFE.
- Uses: data hiding (counter pattern), memoization, currying, event handlers.
- Cost: captured variables can't be garbage-collected while the closure lives, so watch memory leaks.

**Contents**

- [Closures in JavaScript](#closures-in-javascript)
- [`setTimeout` + Closures Interview Patterns](#settimeout--closures-interview-patterns)
- [Advanced Closures, Data Privacy & Garbage Collection](#advanced-closures-data-privacy--garbage-collection)

---

## Closures in JavaScript

A **Closure** is a function bundled together with references to its surrounding state (**its Lexical Environment**). In JavaScript, every inner function retains access to the variables of its outer parent function, even after that outer function has returned and its execution context has been popped off the Call Stack.

```javascript
function x(){
  var a = 7;
  function y(){
    console.log(a); // Maintains reference to lexical parent's 'a'
  }
  return y; // Returns the inner function bundle
}

var z = x();
console.log(z); // => ƒ y() { console.log(a); }

// x() has finished executing and its context is destroyed, yet:
z(); // => 7 (Closure remembers 'a')
```

#### Reference by Pointer, Not Snapshot Value

Closures do not store a static snapshot/copy of variable values. They **store a reference (pointer)** to the outer variable in memory.

```javascript
function x(){
  var a = 7;
  function y(){
    console.log(a);
  }
  a = 100; // Mutates variable before returning
  return y;
}

var z = x();
z(); // => 100 (Reads current referenced value, NOT 7!)
```

#### Deeply Nested Lexical Closures

Closures chain across arbitrary nesting levels. An inner function remembers variables from all ancestor lexical environments.

```javascript
function z(){
  var b = 900;
  function y(){
    var a = 7;
    function x(){
      console.log(a, b); // Closes over both 'a' (from y) and 'b' (from z)
    }
    x();
  }
  y();
}

z(); // => 7 900
```

#### Practical Use Cases for Closures

```javascript
// 1. Data Hiding & Encapsulation (Private Variables)
function createCounter(){
  var count = 0; // Private: Cannot be accessed or modified from the outside
  return function(){
    count++;
    return count;
  };
}
var counter = createCounter();
counter(); // => 1
counter(); // => 2

// 2. Currying / Partial Application
function multiply(a){
  return function(b){
    return a * b;
  };
}
var double = multiply(2);
double(5); // => 10
```

Other core use cases:

- **Module Design Pattern**
- **Functions like `once`** (functions that can execute only once)
- **Memoization & Caching**
- **Asynchronous Callbacks & Timers (`setTimeout`)**

#### 🔑 Key Takeaways & Interview Gotchas

- **Classic Interview Definition:** *"A closure is a function bundled together (enclosed) with its lexical environment."*
- **Garbage Collection Exception:** Normally, when a function finishes, its execution context and local variables are garbage collected. A closure **prevents** those referenced variables from being collected because active references still point to them.
- **Gotcha — Value vs Reference:** If an outer variable changes at any point before the closure is called, the closure reads the **latest updated value**, not the value at the time the function was declared.

## `setTimeout` + Closures Interview Patterns

`setTimeout` does not pause the execution thread. It registers a callback with a timer and allows the JavaScript engine to continue executing subsequent lines synchronously.

```javascript
function x(){
  var i = 1;
  setTimeout(function (){
    console.log(i);
  }, 3000);
  console.log("Namaste JavaScript");
}
x();

// Output:
// => "Namaste JavaScript" (logs immediately)
// => 1                    (logs after 3 seconds)
```

#### The Classic Interview Trap: Loop with `var`

**Goal:** Print numbers `1` through `5`, each after its respective second (`1s`, `2s`, `3s`, `4s`, `5s`).

```javascript
// ❌ Buggy Implementation:
function badTimer(){
  for (var i = 1; i <= 5; i++) {
    setTimeout(function (){
      console.log(i);
    }, i * 1000);
  }
}
badTimer();

// Output:
// Prints: 6, 6, 6, 6, 6 (each 1 second apart)
```

##### Why it fails

1. `var` is **function-scoped**, meaning only **one single reference** of `i` exists in memory for all loop iterations.
2. The loop runs synchronously to completion in fractions of a millisecond, leaving `i = 6`.
3. When the five timer callbacks execute later, their closures resolve the same referenced memory location of `i` (`6`).

#### Solution 1: Using `let` (Block Scope)

`let` is **block-scoped**. Every loop iteration creates a brand new binding and memory location for `i`. Each callback's closure captures its own iteration's copy of `i`.

```javascript
// ✅ Clean Fix with let:
function goodTimer(){
  for (let i = 1; i <= 5; i++) {
    setTimeout(function (){
      console.log(i);
    }, i * 1000);
  }
}
goodTimer();
// Output: 1, 2, 3, 4, 5 (1 second apart)
```

#### Solution 2: Without `let` (Using Function Closures / IIFE)

If an interviewer asks: *"Fix this without using **`let`** or **`const`**"*:

Wrap `setTimeout` inside a helper function. Invoking it passes `i` by value as an argument, creating an independent **Function Execution Context** with its own local parameter binding.

```javascript
// ✅ Fix using var + Function Closure wrapper:
function timerWithVar(){
  for (var i = 1; i <= 5; i++) {
    function close(x){
      setTimeout(function (){
        console.log(x); // 'x' is local to close()'s execution context
      }, x * 1000);
    }
    close(i); // Passes current value of i to create a private scope
  }
}
timerWithVar();
// Output: 1, 2, 3, 4, 5 (1 second apart)
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Closure Remembers References:** Closures hold a pointer to the variable in memory, **not** a frozen snapshot of its value at callback creation.
- **Non-blocking Timers:** JavaScript's thread never waits at `setTimeout`. The timer runs concurrently in browser Web APIs while the main thread completes synchronous execution.
- **Interview Follow-Up Trick:** Interviewers frequently restrict the use of `let` to verify that you understand how function arguments create isolated execution contexts and scopes.

## Advanced Closures, Data Privacy & Garbage Collection

#### 1. Nested Function Invocations & Parameters

Inner functions close over both parent variables and **function parameters**. You can chain executions directly using double parentheses `()()`.

```javascript
function outest(){
  var c = 20;
  function outer(b){
    function inner(){
      console.log(a, b, c); // 'a' from outer lexical scope, 'b' from parameter, 'c' from ancestor
    }
    let a = 10; // Sequence inside block doesn't matter; memory is allocated before execution
    return inner;
  }
  return outer;
}

let a = 100; // Outer 'a' is shadowed by the inner 'let a = 10'
outest()("Hello World")();
// => 10 "Hello World" 20
```

#### 2. Data Hiding & Encapsulation (Counter Pattern)

Closures allow creating truly **private variables** that cannot be tampered with directly from outside scopes.

```javascript
function Counter(){
  var count = 0; // Private variable hidden from the global scope

  this.incrementCounter = function (){
    count++;
    console.log(count);
  };

  this.decrementCounter = function (){
    count--;
    console.log(count);
  };
}

var counter1 = new Counter();
counter1.incrementCounter(); // => 1
counter1.incrementCounter(); // => 2
counter1.decrementCounter(); // => 1

// counter1 and counter2 are completely isolated instances:
var counter2 = new Counter();
counter2.incrementCounter(); // => 1 (Starts fresh with its own independent closure scope)
```

#### 3. Disadvantages of Closures

- **Overconsumption of Memory:** Since closures maintain live references to outer variables, those variables cannot be cleared automatically when parent execution contexts finish.
- **Potential Memory Leaks:** If unmanaged, accumulated closures will hold references indefinitely, leading to memory bloat.

#### 4. Garbage Collection & Smart Engine Optimization

A **Garbage Collector (GC)** is an internal engine program that recovers unused memory by freezing/deleting unreachable variables.

Modern JS engines (like Chrome's V8) feature **Smart Garbage Collection**: they inspect closures and collect variables that are **never referenced** by the inner functions, keeping only what is actually used.

```javascript
function a(){
  var x = 0;
  var z = 10; // Unused by inner function b()
  return function b(){
    console.log(x); // Closures over 'x'
    // 'z' is smartly garbage-collected by the engine even though it's in the same parent scope!
  };
}

var y = a();
y(); // => 0
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Constructor Functions + Closures:** Attaching methods to `this` inside a constructor gives those methods access to private local variables without exposing them on the returned object instance.
- **Parameters in Closures:** Remember that function parameters (like `b` in `outer(b)`) are treated identically to local variables within the lexical environment.
- **Smart Garbage Collection Gotcha:** If you inspect closure variables inside browser DevTools break-points, unreferenced outer variables might show as `<optimized out>` or `ReferenceError` because V8 collected them before runtime.

## Related

- [Python: decorators and context managers (closures in practice)](../python/05-memory-exceptions-decorators.md)
