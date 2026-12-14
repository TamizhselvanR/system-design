# Engine & Execution Context

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- Everything runs inside an **Execution Context**: a Memory component (Variable Environment) plus a Code component (Thread of Execution).
- JS is **synchronous and single-threaded**: one call stack, one command at a time.
- Each context runs in two phases: **memory creation** (allocate variables/functions) then **code execution**.
- Every function call pushes a new context onto the **Call Stack** (LIFO); `return` pops it.

**Contents**

- [Execution Context & JS Engine Mechanics](#execution-context--js-engine-mechanics)
- [Execution Phases](#execution-phases)
- [Call Stack Lifecycle](#call-stack-lifecycle)

---

## Execution Context & JS Engine Mechanics

```javascript
// JavaScript is Synchronous & Single-Threaded:
// Executes one command at a time, strictly line-by-line, on a single call stack.

var a = 10;
function square(num){
  var ans = num * num;
  return ans;
}
var result = square(a);
```

#### Execution Context Structure (The "Big Box")

Every execution environment (Global or Function) contains two parts:

```txt
+-----------------------------------+-----------------------------------+
|     Memory Component              |       Code Component              |
|  (Variable Environment)           |   (Thread of Execution)           |
+-----------------------------------+-----------------------------------+
| Key-Value Pairs:                  | Code executed line-by-line:       |
|   a: 10                           |   1. var a = 10;                  |
|   square: { ...function code... } |   2. var result = square(a);      |
+-----------------------------------+-----------------------------------+
```

- **Memory Component (`Variable Environment`)** [▶ 01:15](https://www.youtube.com/watch?v=ZvbzSrg0afE&t=75): stores all variables and functions as key-value pairs (`key: value`).
- **Code Component (`Thread of Execution`)** [▶ 01:54](https://www.youtube.com/watch?v=ZvbzSrg0afE&t=114): the actual thread where lines of code are evaluated and executed one at a time ([▶ 01:42](https://www.youtube.com/watch?v=ZvbzSrg0afE&t=102)).

#### The Nature of the JavaScript Runtime

- **Single-threaded:** can only execute ONE command at a time. There is a single Call Stack / Thread of Execution.
- **Synchronous:** executes code sequentially, line by line. It NEVER proceeds to the next line until the current line finishes executing.

## Execution Phases

Every context executes in exactly **two phases**:

```javascript
// PHASE 1: Memory Creation Phase (Scan & Allocate)
// - Variables (var)  => initialized to `undefined`
// - Functions (decl) => entire function body copied into memory

// Memory at Phase 1:
// a: undefined
// square: function(num) { ... }
// result: undefined

// PHASE 2: Code Execution Phase (Run line by line)
// - Executes statements, performs math, assigns real values
// a = 10
// square(a) => spawns a new Function Execution Context (FEC)
// result = 100
```

## Call Stack Lifecycle

The **Call Stack** (Execution Context Stack) tracks program execution order (LIFO).

```javascript
1. Script starts      => Push GEC (Global Execution Context) to stack bottom
2. Fn called ()       => Push new FEC onto stack
3. Fn returns / ends  => Pop FEC off stack (context is destroyed/garbage collected)
4. Script ends        => Pop GEC (Call Stack becomes empty)
```

```javascript
function b(){ return 5; }
function a(){ return b(); }
a();

// Call Stack Trace:
// [Push GEC] -> [Push a] -> [Push b] -> [Pop b] -> [Pop a] -> [Pop GEC]
```

#### 🔑 Quick Interview Takeaways

- **Everything runs in an Execution Context:** A container split into Memory (`Variable Environment`) and Code (`Thread of Execution`).
- **Why Hoisting Happens:** In Phase 1, `var` gets allocated with `undefined` while function declarations get stored with their **full definition**.
- **Functions create nested contexts:** Every invocation `()` pushes a new context onto the Call Stack; hitting `return` pops and deletes it.
