# Scope, TDZ & Shadowing

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- Scope = the **lexical environment** (local memory + reference to parent). Lookup walks up the **scope chain** and never looks down.
- `let`/`const` are hoisted too, but sit in the **Temporal Dead Zone** until initialized, so early access throws `ReferenceError`.
- `let`/`const` do not attach to `window`; `var` does. `const` cannot be reassigned or left uninitialized.
- Default to `const`, use `let` when reassigning, avoid `var`.
- Inner variables **shadow** outer ones; shadowing a `let`/`const` with `var` in the same scope is illegal.

**Contents**

- [Scope, Lexical Environment & The Scope Chain](#scope-lexical-environment--the-scope-chain)
- [`let`, `const` & The Temporal Dead Zone (TDZ)](#let-const--the-temporal-dead-zone-tdz)
- [Block Scope & Variable Shadowing](#block-scope--variable-shadowing)

---

## Scope, Lexical Environment & The Scope Chain

```javascript
function a(){
  var b = 10;
  c();
  function c(){
    console.log(b); // => 10 (Accesses 'b' from outer lexical parent)
  }
}

a();
console.log(b); // ❌ ReferenceError: b is not defined (Parent cannot look inward)
```

#### Lexical Environment Formula

Whenever an Execution Context is created, a **Lexical Environment** is created alongside it:

$$\text{Lexical Environment} = \text{Local Memory} + \text{Reference to Lexical Parent}$$

- **Lexical** = Physical placement in code hierarchy (where a function sits inside text).
  - `c` is lexically inside `a`.
  - `a` is lexically inside `Global`.
  - `Global` has no parent $\rightarrow$ its reference points to `null`.

#### The Scope Chain Lookup Mechanism

The sequential chain of lexical references that the JS engine traverses to resolve identifiers:

```txt
c() Execution Context
  [Local Memory: {}]
  [Reference to Parent] ----> a() Execution Context
                                [Local Memory: { b: 10 }]
                                [Reference to Parent] ----> Global Execution Context
                                                              [Local Memory: { a: ƒ }]
                                                              [Reference to Parent] ----> null
```

- **Step 1:** Lookup `b` in `c()` local memory $\rightarrow$ Not found.
- **Step 2:** Follow lexical reference to `a()` memory $\rightarrow$ **Found (`b = 10`)**!
- **Step 3 (If missing):** Traverse upwards to Global $\rightarrow$ If missing at `null`, throw `ReferenceError: b is not defined`.

#### 🔑 Key Takeaways & Interview Gotchas

- **One-Way Street:** Outer functions / global code **cannot** look down into child scopes. Inner functions can always look outward and upward.
- **Lexical Scope is Static:** A function’s parent environment is determined by **where the function is written in the code**, NOT where or when it is invoked.
- **Scope Chain Termination:** The end of the chain is always `null` (the parent reference of the Global Execution Context). Missing an identifier there triggers a `ReferenceError`.

The difference comes down to **Object Property Lookup** vs. **Variable / Scope Chain Lookup**.

#### Case 1: `window.x` $\rightarrow$ Object Property Lookup (`undefined`)

```javascript
console.log(window.x); // => undefined
```

- `window` is a standard JavaScript **object**.
- When you access a non-existent property on **any** JavaScript object using dot notation (`obj.prop`), JavaScript does not look through the scope chain or throw an error.
- The JavaScript engine simply checks: *"Does key **`'x'`** exist in this object?"*
- Since `'x'` is not a key in `window`, standard property lookup returns **`undefined`**.

```javascript
const user = {};
console.log(user.age); // => undefined (No error thrown!)
```

#### Case 2: `console.log(b)` $\rightarrow$ Scope Chain Lookup (`ReferenceError`)

```javascript
function a(){
  var b = 10;
}
a();

console.log(b); // ❌ ReferenceError: b is not defined
```

- Here, you are accessing an identifier **directly** as a variable, not as an object property (`b`, not `something.b`).
- JavaScript initiates a **Scope Chain Lookup**:
  1. Searches current local memory (Global scope) $\rightarrow$ Not found.
  2. Follows the lexical parent reference $\rightarrow$ Hits `null` (end of chain).
- When an identifier is requested directly and cannot be found anywhere in the scope chain, the engine cannot resolve the reference and throws **`ReferenceError: b is not defined`**.

#### Comparison

| **Syntax** | **Lookup Type** | **Behavior if Missing** | **Result** |
| --- | --- | --- | --- |
| `window.b` | **Object Property** | Checks `window` keys; missing keys evaluate to default | `undefined` |
| `b` | **Scope Chain** | Traverses lexical parents to `null`; fails identifier lookup | `ReferenceError: b is not defined` |

## `let`, `const` & The Temporal Dead Zone (TDZ)

Are `let` and `const` declarations hoisted? **Yes**, but differently than `var`.

- `var` is allocated in the **Global / Function scope** and initialized to `undefined`.
- `let` and `const` are allocated in a separate **Script / Block memory space** and remain **uninitialized** until their declaration line executes.

```javascript
console.log(b); // => undefined (var is initialized to undefined in Global space)
console.log(a); // ❌ ReferenceError: Cannot access 'a' before initialization

let a = 10;
var b = 100;
```

#### The Temporal Dead Zone (TDZ)

The time interval between when a `let`/`const` variable is **hoisted (allocated memory)** and when it is **formally initialized with a value**.

```javascript
+------------------------------------------+  <-- Phase 1: Hoisting allocates memory
|  TEMPORAL DEAD ZONE (TDZ) for variable a |
|  (Any access here throws ReferenceError) |
+------------------------------------------+
let a = 10;                                   <-- TDZ ends here (Initialization line)
console.log(a);                               <-- Safe to access (logs 10)
```

#### Global Object Attachment

Variables declared with `let` and `const` do not attach to the global object (`window` / `globalThis`).

```javascript
var x = 50;
let y = 100;

console.log(window.x); // => 50 (var attaches to window)
console.log(window.y); // => undefined (let lives in a separate Script memory space)
```

#### Strictness Rules: `var` vs `let` vs `const`

##### 1. Re-declaration

```javascript
var a = 1;
var a = 2; // ✅ Allowed with var

let b = 1;
let b = 2; // ❌ SyntaxError: Identifier 'b' has already been declared
```

##### 2. Declaration without Initialization

```javascript
let count;  // ✅ Valid (initialized to undefined once line passes)
const max;  // ❌ SyntaxError: Missing initializer in const declaration
```

##### 3. Mutation / Reassignment

```javascript
const PI = 3.14;
PI = 3.14159; // ❌ TypeError: Assignment to constant variable
```

#### Interview Triage: Identifying Error Types

| **Error Type** | **Common Cause** | **Code Example** |
| --- | --- | --- |
| **`ReferenceError`** | Variable does not exist in scope OR is accessed while inside the **TDZ**. | `console.log(a); let a = 10;` |
| **`SyntaxError`** | Grammar / syntax violation; blocks the script from parsing/starting altogether. | Re-declaring `let` in the same scope, or `const a;` without `= val`. |
| **`TypeError`** | Invalid operation on an existing data type or mutation of a constant identifier. | Reassigning a `const`: `const x = 5; x = 10;` |

#### 🔑 Key Takeaways & Best Practices

- **Best Practice Hierarchy:** Always default to `const` $\rightarrow$ use `let` if the value must be reassigned $\rightarrow$ avoid `var` entirely to prevent unintended hoisting bugs and global namespace pollution.
- **Shrinking the TDZ:** Always declare and initialize your variables at the top of their scope to keep the TDZ window as close to zero as possible.

## Block Scope & Variable Shadowing

A **Block** (defined by `{}`) groups multiple statements into a single compound statement. It allows multiple statements where JavaScript syntax expects only one (such as inside `if`, `for`, or `while` blocks).

```javascript
// A Block (Compound Statement)
{
  var a = 10;
  let b = 20;
  const c = 30;
}
console.log(a); // => 10 (var is NOT block-scoped; it leaks into Global scope)
console.log(b); // ❌ ReferenceError: b is not defined (let is Block-scoped)
console.log(c); // ❌ ReferenceError: c is not defined (const is Block-scoped)
```

#### Variable Shadowing

When a variable declared in an inner scope shares the same name as a variable in an outer scope, it **shadows** (overrides access to) the outer variable.

```javascript
// 1. var shadows var (MUTATES the outer variable!)
var x = 100;
{
  var x = 10; // Shares the same Global memory space!
}
console.log(x); // => 10 (Permanently modified outer x)

// 2. let / const shadowing (Completely independent memory spaces)
let y = 100;
{
  let y = 20; // Lives in its own separate "Block" scope
  console.log(y); // => 20 (Local block value)
}
console.log(y); // => 100 (Outer value remains untouched)
```

#### Illegal Shadowing

You **cannot** shadow a `let` or `const` using a `var` within the same or nested block scope because `var` attempts to escape the block and pollute the boundary where the identifier is already reserved.

```javascript
// ❌ Illegal Shadowing:
let a = 20;
{
  var a = 20; // ❌ SyntaxError: Identifier 'a' has already been declared
}

// ✅ Legal: var shadowed by let
var b = 20;
{
  let b = 100; // Allowed: 'let' stays safely locked inside the block
}

// ✅ Legal: var crossing a Function boundary (var is strictly function-scoped)
let c = 20;
function test(){
  var c = 100; // Allowed: 'var' is contained inside the function execution context
}
```

#### Lexical Block Scope Lookup

Blocks follow the exact same **lexical scope chain** hierarchy: nested blocks check their own scope first, then look outward to surrounding blocks before reaching the global/script scope.

```javascript
const val = 10;
{
  const val = 100;
  {
    const val = 1000;
    console.log(val); // => 1000 (Nearest lexical block scope)
  }
  console.log(val);   // => 100 (Middle lexical block scope)
}
console.log(val);     // => 10 (Outer script scope)
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Scope Classification:**
  - `var` $\rightarrow$ **Function-scoped** (ignores plain `{}` blocks entirely).
  - `let` and `const` $\rightarrow$ **Block-scoped** (trapped within `{}`).
- **Memory Separation in DevTools:** During block execution, DevTools displays two distinct non-global scopes: `Block` (for current `{}`) and `Script` (outer module/global `let`/`const`).
- **Illegal Shadowing Rule:** A variable declared with `var` cannot cross the boundary to redefine an existing `let`/`const` identifier in the same outer scope.
