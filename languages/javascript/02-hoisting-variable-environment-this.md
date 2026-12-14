# Hoisting, Variable Environment & `this`

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- **Hoisting** is not code moving. In the memory phase `var` is set to `undefined` and function declarations store their full body.
- Arrow functions and function expressions are **not** hoisted as functions, only their variable is.
- Each function call gets its own isolated Variable Environment, so same-named variables never clash.
- The global object is `window` (browser) / `global` (Node); top-level `this` points to it.
- `undefined` = declared but unassigned (a real value); `not defined` = never declared (`ReferenceError`).

**Contents**

- [Hoisting Mechanics](#hoisting-mechanics)
- [Variable Environment & Function Scope Isolation](#variable-environment--function-scope-isolation)
- [Global Object, `window` & `this`](#global-object-window--this)
- [`undefined` vs `not defined` & Data Typing](#undefined-vs-not-defined--data-typing)

---

## Hoisting Mechanics

Hoisting allows accessing variables and functions **before initialization** without throwing a compilation error. It happens purely because of **Phase 1 (Memory Creation Phase)**.

```txt
// Function Declaration vs Variable (var)
getName();           // => "Namaste JavaScript" (Full function is in memory)
console.log(x);      // => undefined (Memory allocated, but not assigned)
console.log(getName);// => ƒ getName() { ... }

var x = 7;
function getName(){
  console.log("Namaste JavaScript");
}
```

#### Function Declarations vs. Expressions & Arrow Functions

Only standard **function declarations** copy the entire code into memory during Phase 1. Arrow functions and function expressions behave like **variables**.

```javascript
// 1. Function Declaration -> HOISTED WITH CODE
greet(); // => "Hello!"
function greet(){
  console.log("Hello!");
}

// 2. Arrow Function -> TREATED AS A VARIABLE (undefined)
sayHi(); // ❌ TypeError: sayHi is not a function
var sayHi = () => {
  console.log("Hi!");
};

// 3. Function Expression -> TREATED AS A VARIABLE (undefined)
sayBye(); // ❌ TypeError: sayBye is not a function
var sayBye = function(){
  console.log("Bye!");
};
```

#### `undefined` vs `not defined`

| **State** | **What It Means** | **Result** |
| --- | --- | --- |
| **`undefined`** | Variable exists in memory, but has not been assigned a value yet. | Placeholder value |
| **`not defined`** | Variable was **never allocated** in memory (never declared in scope). | `ReferenceError: x is not defined` |

```javascript
console.log(a); // => undefined (Memory allocated in Phase 1)
var a = 10;

console.log(b); // ❌ Uncaught ReferenceError: b is not defined
```

#### 🔑 Key Takeaways & Interview Gotchas

- **The Hoisting Myth:** JavaScript **does not** physically move your code to the top of the file. It only seems that way because the engine scans and allocates memory in **Phase 1** before running any line in **Phase 2**.
- **`TypeError` vs `ReferenceError`:**
  - Calling an arrow function or function expression defined with `var` before its line throws: `TypeError: fn is not a function` (because `undefined()` is an invalid invocation).
  - Accessing an undeclared identifier throws: `ReferenceError: x is not defined`.

## Variable Environment & Function Scope Isolation

Variables declared inside different functions have completely isolated **Variable Environments** (local memory), even if they share the exact same identifier name.

```javascript
var x = 1;

a();
b();
console.log(x); // => 1 (Global x was never mutated)

function a(){
  var x = 10;
  console.log(x); // => 10 (Reads local x in Context A)
}

function b(){
  var x = 100;
  console.log(x); // => 100 (Reads local x in Context B)
}

// Output sequence:
// 10
// 100
// 1
```

#### Execution & Call Stack Trace

Each function invocation gets its own independent scope box that gets pushed to the stack, executed, and immediately deleted:

```javascript
1. GEC Created:
   Memory: { x: 1, a: ƒ, b: ƒ }
   Call Stack: [ GEC ]

2. Invoke a():
   Call Stack: [ GEC, FEC(a) ]
   FEC(a) Local Memory: { x: 10 }
   Logs: 10
   FEC(a) completes -> POPPED & DESTROYED.

3. Invoke b():
   Call Stack: [ GEC, FEC(b) ]
   FEC(b) Local Memory: { x: 100 }
   Logs: 100
   FEC(b) completes -> POPPED & DESTROYED.

4. Back to GEC:
   Looks up x in its own local memory -> Finds x = 1.
   Logs: 1
   GEC completes -> POPPED. Stack is empty.
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Scope Independence:** Every function call creates a brand new **Variable Environment** (local memory). Declaring `var x` inside function `a()` creates a private variable that **shadows** global `x` locally without overwriting it.
- **Variable Resolution Order:** When JS encounters a variable (e.g., `console.log(x)`), it first searches the **current local memory space** of the active execution context.
- **Garbage Collection on Pop:** The moment a function returns or finishes, its entire execution context and its local variable environment are wiped from memory.

## Global Object, `window` & `this`

An empty file is the shortest JavaScript program. Even with zero lines of code, the JS engine sets up two things automatically:

1. **Global Execution Context (GEC)** pushed to the Call Stack.
2. A **Global Object** (`window` in browsers, `global` in Node.js) and the **`this`** variable.

```javascript
// At the global level, 'this' points directly to the Global Object
console.log(this === window); // => true (in browser environments)
```

#### Global Space vs Function Space

Any code written **outside** of any function resides in the **Global Space**. Variables declared here with `var` or top-level function declarations are automatically attached as properties of the global object.

```javascript
var a = 10;

function b(){
  var x = 100; // Inside function space -> NOT attached to window
}

// Accessing global variables:
console.log(a);          // => 10
console.log(window.a);   // => 10 (Attached to global window object)
console.log(this.a);     // => 10 ('this' refers to window in global context)

// Local function variable:
console.log(window.x);   // => undefined (x belongs only to b's local memory)
```

#### 🔑 Key Takeaways & Interview Gotchas

- **The Global Object depends on the environment:**
  - Browsers → `window`
  - Node.js → `global`
  - Universal cross-environment keyword (modern JS) → `globalThis`
- **Auto-binding to Global Scope:** If you access `a` directly without a prefix, the engine assumes you mean `window.a` when resolving from the global scope.
- **`this` in GEC:** At the global level (outside any function/class), `this` always points to the global object (`this === window`).

## `undefined` vs `not defined` & Data Typing

```javascript
// 1. undefined: Variable is declared & allocated memory, but has no assigned value.
var a;
console.log(a); // => undefined (Takes up memory; serves as an engine placeholder)

// 2. not defined: Variable has never been declared or allocated memory in any scope.
console.log(b); // ❌ Uncaught ReferenceError: b is not defined
```

#### Loosely Typed (Weakly Typed) Language

JavaScript variables do not have fixed data types; the values inside them do. A variable can hold any type dynamically at runtime.

```javascript
var data;
console.log(typeof data); // => "undefined"

data = 10;
console.log(typeof data); // => "number"

data = "Namaste";
console.log(typeof data); // => "string"

data = true;
console.log(typeof data); // => "boolean"
```

#### Best Practices: Avoid Manual `undefined` Assignment

```javascript
// ❌ Bad Practice / Anti-pattern:
var x = undefined; // Do NOT explicitly assign undefined

// Why?
// 'undefined' is the engine's internal default to indicate "not yet assigned".
// Assigning it manually breaks clarity and can cause debugging inconsistencies.

// ✅ Recommended:
// Use `null` when you intentionally want to denote an empty or cleared value.
var x = null;
```

#### 🔑 Key Takeaways & Interview Gotchas

- **`undefined` is not "empty":** It is a real primitive data type and a memory placeholder reserved during the Memory Creation Phase.
- **Equality Check:**
  - `a === undefined` checks strictly whether the variable has never been assigned a value.
- **`undefined` vs `null`:**
  - `undefined` -> System-level default: "Variable exists in memory, but no value has been assigned yet."
  - `null` -> Developer-level assignment: "Intentionally empty or non-existent value."
