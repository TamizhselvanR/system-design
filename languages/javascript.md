# 💛 JavaScript Engine, Event Loop & Internals Cheat Sheet

Split into 14 focused parts. Open the part you need; each has its own table of contents.

| Part | What's inside |
| :--- | :--- |
| [Engine & Execution Context](javascript/01-engine-and-execution.md) | Execution context, memory/code phases, call stack |
| [Hoisting, Variable Environment & `this`](javascript/02-hoisting-variable-environment-this.md) | Hoisting, variable environment, global object / `this`, `undefined` vs not defined |
| [Scope, TDZ & Shadowing](javascript/03-scope-tdz-shadowing.md) | Scope chain, let/const & the Temporal Dead Zone, block scope, shadowing |
| [Closures](javascript/04-closures.md) | Closures, setTimeout interview patterns, data privacy & GC |
| [Functions & First-Class Functions](javascript/05-functions-first-class.md) | Statements vs expressions, first-class functions |
| [Higher-Order Functions & map/filter/reduce](javascript/06-higher-order-functions.md) | HOFs, functional programming, map/filter/reduce |
| [Callbacks & the Event Loop](javascript/07-callbacks-and-event-loop.md) | Callbacks, main thread, event listeners, Web APIs, event loop & queues |
| [Timers & Callback Hell](javascript/08-timers-and-callback-hell.md) | setTimeout trust issues, callback hell, setInterval |
| [Promises: Basics & Chaining](javascript/09-promises-basics.md) | Promise lifecycle, creating, chaining, error handling |
| [Promise APIs](javascript/10-promise-apis.md) | all / allSettled / race / any |
| [async / await](javascript/11-async-await.md) | async/await mechanics, resolution order, fetch, error handling |
| [Destructuring, Rest & Spread](javascript/12-destructuring-rest-spread.md) | Object/array destructuring, rest vs spread, shallow vs deep copy |
| [Conditionals, Optional Chaining & Sorting](javascript/13-conditionals-optional-chaining-sorting.md) | Ternary, short-circuiting, `??`, `?.`, `Array.sort` comparators |
| [DOM Events](javascript/14-dom-events.md) | Bubbling, capturing, delegation |

Also see [TODO.md](javascript/TODO.md) for topics still to be added (React hooks, rendering, re-renders).

## Topic finder

**[Engine & Execution Context](javascript/01-engine-and-execution.md)**

- Execution Context & JS Engine Mechanics
- Execution Phases
- Call Stack Lifecycle

**[Hoisting, Variable Environment & `this`](javascript/02-hoisting-variable-environment-this.md)**

- Hoisting Mechanics
- Variable Environment & Function Scope Isolation
- Global Object, `window` & `this`
- `undefined` vs `not defined` & Data Typing

**[Scope, TDZ & Shadowing](javascript/03-scope-tdz-shadowing.md)**

- Scope, Lexical Environment & The Scope Chain
- `let`, `const` & The Temporal Dead Zone (TDZ)
- Block Scope & Variable Shadowing

**[Closures](javascript/04-closures.md)**

- Closures in JavaScript
- `setTimeout` + Closures Interview Patterns
- Advanced Closures, Data Privacy & Garbage Collection

**[Functions & First-Class Functions](javascript/05-functions-first-class.md)**

- Function Statements, Expressions & First-Class Functions

**[Higher-Order Functions & map/filter/reduce](javascript/06-higher-order-functions.md)**

- Higher-Order Functions & Functional Programming
- `map()`, `filter()` & `reduce()`

**[Callbacks & the Event Loop](javascript/07-callbacks-and-event-loop.md)**

- Callback Functions, Main Thread & Event Listeners
- Asynchronous JS, Web APIs, Event Loop & Queues

**[Timers & Callback Hell](javascript/08-timers-and-callback-hell.md)**

- Trust Issues with `setTimeout()` & Concurrency Delays
- Callback Hell & Inversion of Control
- `setInterval` & Periodic Execution Mechanics

**[Promises: Basics & Chaining](javascript/09-promises-basics.md)**

- Promises & Promise Chaining
- Creating a Promise, Chaining & Error Handling

**[Promise APIs](javascript/10-promise-apis.md)**

- Complete Guide: Promise APIs (`all`, `allSettled`, `race`, `any`)

**[async / await](javascript/11-async-await.md)**

- `async` & `await` In-Depth

**[Destructuring, Rest & Spread](javascript/12-destructuring-rest-spread.md)**

- Destructuring, Rest & Spread (ES6+)

**[Conditionals, Optional Chaining & Sorting](javascript/13-conditionals-optional-chaining-sorting.md)**

- Conditional & Logic Patterns (Ternary, Short-Circuiting & Optional Chaining)
- `Array.prototype.sort()` & Comparator Mechanics

**[DOM Events](javascript/14-dom-events.md)**

- Event Bubbling, Capturing (Trickling) & Event Delegation
