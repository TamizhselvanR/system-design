# TypeScript Basics & Primitive Types

> ← Back to [TypeScript cheat sheet](../typescript.md)

## TL;DR

- **TypeScript = JavaScript + types.** It adds compile-time safety and doesn't change how JS runs.
- Same primitives as JS, plus annotations (`let n: number`); inference usually makes them optional.
- `any` turns off checking (avoid); `unknown` is the safe version and must be narrowed before use.
- `void` = no return value; `never` = can't happen (use it for **exhaustiveness checks** on unions).

**Contents**

- [What is TypeScript & Why It Exists](#what-is-typescript--why-it-exists)
- [Primitive Types & Type Annotations](#primitive-types--type-annotations)

---

## What is TypeScript & Why It Exists

```ts
// TypeScript is a SUPERSET of JavaScript:
// Every valid JavaScript file is also a valid TypeScript file.
// TypeScript adds a STATIC TYPE SYSTEM on top of JavaScript.

// JavaScript = Dynamic typing (errors found at RUNTIME)
// TypeScript = Static typing (errors found at COMPILE TIME / in your editor)

// TypeScript compiles (transpiles) down to plain JavaScript.
// Browsers and Node.js do NOT run TypeScript directly.

// tsc (TypeScript Compiler):
// .ts / .tsx  →  tsc  →  .js / .jsx
```

#### Why TypeScript?

```ts
// ❌ JavaScript: Silent bugs that only crash at runtime
function greet(name) {
  return "Hello, " + name.toUpperCase();
}
greet(42); // 💥 Runtime crash: name.toUpperCase is not a function

// ✅ TypeScript: Caught BEFORE running the code
function greet(name: string): string {
  return "Hello, " + name.toUpperCase();
}
greet(42); // ❌ Compile Error: Argument of type 'number' is not assignable to parameter of type 'string'
```

#### 🔑 Key Takeaways

- **TypeScript = JavaScript + Types.** It doesn’t change how JS runs; it adds a safety net during development.
- **No Runtime Overhead:** All type annotations are stripped during compilation. The output is plain JS.
- **Gradual Adoption:** You can add TypeScript to an existing JS project file-by-file.

---

## Primitive Types & Type Annotations

TypeScript has the same primitive types as JavaScript, but lets you explicitly declare them.

```ts
// Type Annotations: Use `:` after the variable name
let username: string = "Tamizh";
let age: number = 25;
let isActive: boolean = true;
let nothing: null = null;
let notDefined: undefined = undefined;
let uniqueId: symbol = Symbol("id");
let bigNumber: bigint = 100n;

// TYPE INFERENCE: TypeScript can automatically infer the type from the assigned value
let city = "Chennai"; // TypeScript infers: string
// city = 42;         // ❌ Error: Type 'number' is not assignable to type 'string'

// Best Practice: Let TypeScript INFER when the type is obvious from the value.
// Annotate EXPLICITLY when:
//   1. The type isn't clear from context
//   2. Function parameters (always annotate!)
//   3. Empty initializations
let data: string; // No initial value → must annotate
```

#### The `any` Type — The Escape Hatch (Anti-Pattern)

```ts
// 'any' disables ALL type checking for that variable.
// It makes TypeScript behave exactly like JavaScript.
let flexible: any = 42;
flexible = "hello";     // ✅ No error
flexible = true;        // ✅ No error
flexible.foo.bar.baz;   // ✅ No error (but will crash at runtime!)

// ❌ AVOID 'any' — It defeats the entire purpose of using TypeScript.
// Use 'unknown' instead when you truly don't know the type.
```

#### The `unknown` Type — Safe Alternative to `any`

```ts
// 'unknown' is the type-safe counterpart to 'any'.
// You CAN assign anything to it, but you CANNOT use it without narrowing first.

let input: unknown = "Hello";

// ❌ Error: Object is of type 'unknown'
// console.log(input.toUpperCase());

// ✅ Must narrow the type first:
if (typeof input === "string") {
  console.log(input.toUpperCase()); // ✅ TypeScript now knows it's a string
}

// Once execution leaves the if block, input reverts back to unknown.
// ❌ OUTSIDE THE BLOCK: `input` reverts back to 'unknown'
// console.log(input.toUpperCase()); // Error: Object is of type 'unknown'
```

#### `void` and `never`

```ts
// void: A function that does NOT return a value
function logMessage(msg: string): void {
  console.log(msg);
  // No return statement, or: return; (without a value)
}

// never: A function that NEVER returns (always throws or infinite loop)
function throwError(message: string): never {
  throw new Error(message);
  // Code after this line is unreachable
}

function infiniteLoop(): never {
  while (true) {
    // Never terminates
  }
}
```

#### 🔑 Key Takeaways

- **`any` vs `unknown`:** `any` = “I don’t care” (dangerous). `unknown` = “I don’t know yet” (safe).
- **Type Inference is your friend:** Don’t annotate `const x: number = 5;` — just write `const x = 5;`.
- **`void` vs `never`:** `void` means “returns nothing useful.” `never` means “this function will never finish or always throws.”

`never` represents the **empty type** (a value that can literally never exist).

While annotating an infinite loop or throw helper with `never` looks academic, `never` serves two critical, practical purposes in production code: **exhaustiveness checking at compile time** and **pruning impossible types during filtering/narrowing**.

#### 1. Exhaustiveness Checking (Compile-Time Guard)

This is the primary real-world use case in application development and state machines (discriminated unions).

Suppose you handle notification channels:

```ts
type NotificationType = "EMAIL" | "SMS" | "PUSH";

function sendNotification(type: NotificationType){
  switch (type) {
    case "EMAIL":
      return sendEmail();
    case "SMS":
      return sendSms();
    case "PUSH":
      return sendPush();
    default: {
      // TypeScript knows all 3 cases were handled above.
      // Therefore, inside `default`, the type of `type` has been narrowed to `never`.
      const _exhaustiveCheck: never = type;
      return _exhaustiveCheck;
    }
  }
}
```

##### What happens when a teammate updates the union?

Months later, someone adds `"WHATSAPP"` to `NotificationType`:

```ts
type NotificationType = "EMAIL" | "SMS" | "PUSH" | "WHATSAPP";
```

If they forget to update the `switch` statement in `sendNotification`, TypeScript immediately flags a compile error at build time:

```txt
Type 'string' is not assignable to type 'never'.
Type '"WHATSAPP"' is not assignable to type 'never'.
```

Without `never`, the forgotten case fails silently at runtime or returns `undefined`. With `never`, your build fails until every case is handled.

#### 2. Pruning Impossible Types in Conditional Generics

In advanced TypeScript libraries, `never` acts like the number `0` in addition: it removes dead branches from union types.

In TypeScript unions:

$$\text{T} \mid \text{never} \equiv \text{T}$$

For example, when building an utility type to extract only string properties:

```ts
type NonNullable<T> = T extends null | undefined ? never : T;

// How TypeScript computes NonNullable<string | null | undefined>:
// string extends null | undefined ? never : string  =>  string
// null extends null | undefined ? never : null      =>  never
// undefined extends null | undefined ? never : undef => never
// Result: string | never | never  =>  string
```

Assigning `never` to the branches you want to discard drops them from the resulting union.

#### 3. Catching Contradictory Types

`never` is what TypeScript computes when two mutually exclusive types intersect:

```ts
type Impossible = string & number; // Type: never
```

If your control-flow logic accidentally narrows a value down to a state that cannot physically happen:

```ts
function test(value: string | number){
  if (typeof value === "string" && typeof value === "number") {
    // Inside this block, `value` is typed as `never`
    // TypeScript flags anything you try to do here as dead/unreachable code.
  }
}
```

#### Summary

| **Concept** | **Purpose of never** |
| --- | --- |
| **Exhaustiveness Check** | Fails compilation if a new variant is added to a union without a matching handler. |
| **Unions (`A | never`)** | Drops discarded members during conditional type filtering. |
| **Intersections (`A & B`)** | Flags impossible states and dead code paths. |
| **Function returns** | Explicitly signals that execution stops (e.g., throwing a fatal exception or process termination). |

---
