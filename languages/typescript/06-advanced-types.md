# Advanced Types & Patterns

> ← Back to [TypeScript cheat sheet](../typescript.md)

## TL;DR

- **Mapped types** iterate over keys: `{ [K in keyof T]: ... }`.
- **Conditional types** pick a type by condition: `T extends U ? X : Y`; `infer` captures a part of a type.
- Interview patterns and rapid-fire answers are at the bottom of the file.

**Contents**

- [Mapped Types & Conditional Types (Advanced)](#mapped-types--conditional-types-advanced)
- [Advanced Patterns for Interviews](#advanced-patterns-for-interviews)

---

---

## Mapped Types & Conditional Types (Advanced)

```ts
// ==================== MAPPED TYPES ====================

// Transform every property of an existing type systematically.

// Basic Mapped Type (recreating Partial manually):
type MyPartial<T> = {
  [K in keyof T]?: T[K]; // For each key K in T, make it optional
};

// Make all properties nullable:
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

interface User {
  name: string;
  age: number;
}

type NullableUser = Nullable<User>;
// { name: string | null; age: number | null; }

// Remove readonly (using -readonly modifier):
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};

// Remove optionality (using -? modifier):
type Concrete<T> = {
  [K in keyof T]-?: T[K];
};

// ==================== TEMPLATE LITERAL TYPES ====================

type EventName = "click" | "scroll" | "keypress";
type EventHandler = `on${Capitalize<EventName>}`;
// "onClick" | "onScroll" | "onKeypress"

// ==================== CONDITIONAL TYPES ====================

// Syntax: T extends U ? X : Y
// "If T is assignable to U, then the type is X; otherwise Y."

type IsString<T> = T extends string ? "yes" : "no";

type A = IsString<string>;  // "yes"
type B = IsString<number>;  // "no"
type C = IsString<"hello">; // "yes" (literal "hello" extends string)

// Real-World: Unwrap Promise types
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type X = UnwrapPromise<Promise<string>>;  // string
type Y = UnwrapPromise<Promise<number[]>>; // number[]
type Z = UnwrapPromise<boolean>;           // boolean (not a promise, returns as-is)

// ==================== infer Keyword ====================

// 'infer' declares a type variable within a conditional type:

// Extract the return type of a function:
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type FnReturn = MyReturnType<(x: number) => string>; // string

// Extract array element type:
type ElementType<T> = T extends (infer E)[] ? E : T;

type Elem = ElementType<string[]>; // string
type NotArr = ElementType<number>; // number
```

#### 🔑 Key Takeaways

- **Mapped Types** iterate over keys of a type using `[K in keyof T]`.
- **Modifiers:** `+?` / `?` add/remove optionality. `+readonly` / `readonly` add/remove readonly.
- **Conditional Types** are the ternary operator for types: `T extends U ? X : Y`.
- **`infer`** is used inside conditional types to extract/capture a part of a type.

---

## Advanced Patterns for Interviews

```ts
// ==================== INDEX SIGNATURES ====================

// When you don't know all property names in advance:
interface StringMap {
  [key: string]: string;
}

const headers: StringMap = {
  "Content-Type": "application/json",
  Authorization: "Bearer token123",
};

// ==================== FUNCTION OVERLOADS ====================

// Multiple call signatures for the same function:
function createElement(tag: "a"): HTMLAnchorElement;
function createElement(tag: "canvas"): HTMLCanvasElement;
function createElement(tag: "table"): HTMLTableElement;
function createElement(tag: string): HTMLElement;
function createElement(tag: string): HTMLElement {
  return document.createElement(tag);
}

const anchor = createElement("a"); // TypeScript knows: HTMLAnchorElement
anchor.href = "https://google.com"; // ✅ .href exists on HTMLAnchorElement

// ==================== TYPE NARROWING WITH EXHAUSTIVE CHECKS ====================

type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rectangle"; width: number; height: number }
  | { kind: "triangle"; base: number; height: number };

function getArea(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return 0.5 * shape.base * shape.height;
    default:
      // Exhaustive check: If a new Shape is added but not handled,
      // TypeScript will error here because the new shape can't be assigned to 'never'.
      const _exhaustive: never = shape;
      return _exhaustive;
  }
}

// ==================== BRANDED TYPES (Nominal Typing) ====================

// TypeScript uses STRUCTURAL typing (shape-based), not nominal (name-based).
// Branded types simulate nominal typing for domain safety:

type USD = number & { __brand: "USD" };
type EUR = number & { __brand: "EUR" };

function createUSD(amount: number): USD {
  return amount as USD;
}

function createEUR(amount: number): EUR {
  return amount as EUR;
}

function chargeUSD(amount: USD): void {
  console.log(`Charging $${amount}`);
}

const price = createUSD(99.99);
chargeUSD(price);           // ✅
// chargeUSD(createEUR(50)); // ❌ Error: EUR is not assignable to USD

// ==================== DECLARATION FILES (.d.ts) ====================

// .d.ts files contain ONLY type declarations (no implementation).
// They describe the shape of JavaScript libraries for TypeScript.

// Example: custom-lib.d.ts
declare module "untyped-library" {
  export function doSomething(input: string): number;
  export const VERSION: string;
}

// ==================== typeof FOR TYPE EXTRACTION ====================

const defaultConfig = {
  theme: "dark" as const,
  fontSize: 14,
  language: "en",
};

type AppConfig = typeof defaultConfig;
// { theme: "dark"; fontSize: number; language: string; }
```

#### 🔑 Interview Rapid-Fire

| **Concept** | **One-Liner** |
| --- | --- |
| **Structural Typing** | TypeScript checks the SHAPE, not the name. If it looks like a duck, it’s a duck. |
| **Type vs Interface** | `type` for unions/intersections/mapped. `interface` for objects/classes. |
| **Generics** | Type parameters that make functions/classes work with any type safely. |
| **`keyof`** | Converts object type to union of its keys. |
| **`typeof`** | Extracts the TypeScript type from a runtime value. |
| **`infer`** | Captures a type inside conditional types. |
| **`as const`** | Makes values deeply readonly and narrows to literal types. |
| **`satisfies`** | Validates type conformance without widening. |
| **Discriminated Union** | Union where each member has a literal tag field for narrowing. |
| **Branded Types** | Simulate nominal typing using intersection with a phantom property. |

---
