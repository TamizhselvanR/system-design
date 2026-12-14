# Enums & Type Assertions

> ← Back to [TypeScript cheat sheet](../typescript.md)

## TL;DR

- Enums are named constants; **string enums** are more readable and debuggable than numeric ones.
- `const enum` is inlined at compile time (no runtime object).
- `as` is a **type assertion**: it tells TS what you know and does **not** convert values at runtime.
- `as const` makes values deeply readonly literals; `satisfies` checks conformance without widening.

**Contents**

- [Enums — Named Constants](#enums--named-constants)
- [Type Assertions & Casting](#type-assertions--casting)

---

## Enums — Named Constants

```ts
// ==================== NUMERIC ENUMS ====================
// Default: auto-incrementing numbers starting from 0.

enum Direction {
  Up,      // 0
  Down,    // 1
  Left,    // 2
  Right,   // 3
}

const move: Direction = Direction.Up; // 0

// Custom starting value:
enum StatusCode {
  OK = 200,
  Created = 201,
  BadRequest = 400,
  NotFound = 404,
  ServerError = 500,
}

// ==================== STRING ENUMS ====================
// Each member must be explicitly initialized with a string literal.

enum LogLevel {
  Debug = "DEBUG",
  Info = "INFO",
  Warning = "WARNING",
  Error = "ERROR",
}

function log(level: LogLevel, message: string): void {
  console.log(`[${level}]:${message}`);
}

log(LogLevel.Error, "Something went wrong");
// Output: [ERROR]: Something went wrong

// ==================== const enum (Inlined at Compile Time) ====================

const enum Color {
  Red = "#FF0000",
  Green = "#00FF00",
  Blue = "#0000FF",
}

// At compile time, the entire enum reference is replaced with the literal value:
const bg = Color.Red; // Compiled JS: const bg = "#FF0000";

// ==================== ENUM VS UNION LITERAL TYPES ====================

// Modern TypeScript: Prefer union literal types over enums in most cases.

// ❌ Enum (more verbose, generates runtime code):
enum Theme { Light = "light", Dark = "dark" }

// ✅ Union Literal (zero runtime overhead, simpler):
type Theme2 = "light" | "dark";

// When TO use enums:
// - When you need reverse mapping (numeric enums: Direction[0] → "Up")
// - When you need to iterate over all values
// - When integrating with non-TypeScript code or APIs
```

#### 🔑 Key Takeaways

- **String enums** are more readable and debuggable than numeric enums.
- **`const enum`** is inlined at compile time — no runtime overhead, but cannot be iterated.
- **Modern preference:** Use **union literal types** (`"light" | "dark"`) over enums for simplicity.

---

## Type Assertions & Casting

```ts
// Type Assertions tell TypeScript: "Trust me, I know the type better than you."
// They do NOT perform any runtime conversion or validation.

// ==================== as Syntax (Recommended) ====================

const inputEl = document.getElementById("username") as HTMLInputElement;
inputEl.value = "Tamizh"; // TypeScript now treats it as HTMLInputElement

// ==================== Angle-Bracket Syntax (Not in .tsx files!) ====================

const el = <HTMLInputElement>document.getElementById("username");
// ⚠️ This conflicts with JSX syntax in .tsx files. Always use 'as' in React projects.

// ==================== Non-Null Assertion (!) ====================

// Tells TypeScript: "I guarantee this value is NOT null or undefined."
const root = document.getElementById("root")!; // Removes null from the type
// Equivalent to: document.getElementById("root") as HTMLElement

// ⚠️ Use sparingly! If the element doesn't exist, you'll get a runtime crash.

// ==================== const Assertion (as const) ====================

// Makes the value deeply readonly and narrows types to their literal values:

const config = {
  apiUrl: "https://api.example.com",
  retries: 3,
} as const;

// Without 'as const': { apiUrl: string; retries: number; }
// With 'as const':    { readonly apiUrl: "https://api.example.com"; readonly retries: 3; }

// config.retries = 5; // ❌ Error: Cannot assign to 'retries' because it is a read-only property

// Perfect for creating literal union types from arrays:
const ROLES = ["admin", "editor", "viewer"] as const;
type Role = (typeof ROLES)[number]; // "admin" | "editor" | "viewer"

// ==================== satisfies Keyword (TypeScript 4.9+) ====================

// Validates that a value conforms to a type WITHOUT widening it:

type ColorMap = Record<string, string | number[]>;

const palette = {
  red: "#FF0000",      // TypeScript keeps: string (not string | number[])
  green: [0, 255, 0],  // TypeScript keeps: number[] (not string | number[])
} satisfies ColorMap;

// palette.red is narrowed to string:
palette.red.toUpperCase(); // ✅ Works!
// With plain type annotation, TypeScript would widen to string | number[]:
// palette.red.toUpperCase(); // ❌ Would fail
```

#### 🔑 Key Takeaways

- **`as`** is for type assertions (telling TS what you know). It does NOT convert values at runtime.
- **`!` (Non-null assertion)** removes null/undefined from a type. Use only when you’re 100% sure.
- **`as const`** makes everything deeply readonly and literal. Essential for deriving union types from arrays.
- **`satisfies`** validates type conformance without losing inferred specificity.

---
