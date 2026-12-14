# Generics & Utility Types

> ← Back to [TypeScript cheat sheet](../typescript.md)

## TL;DR

- **Generics** are type variables (`function f<T>(x: T): T`) that keep type safety while staying reusable.
- Constrain with `extends` (`<T extends HasId>`); use `keyof` for safe property access.
- Utility types transform existing types: `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `ReturnType`, and more.
- See the interview summary table at the bottom for one-line definitions.

**Contents**

- [Generics — The Core of Reusable TypeScript](#generics--the-core-of-reusable-typescript)
- [Utility Types — TypeScript’s Built-In Transformers](#utility-types--typescripts-built-in-transformers)

---

---

## Generics — The Core of Reusable TypeScript

Generics let you write functions, classes, and interfaces that work with **any type** while still preserving type safety.

```ts
// ==================== THE PROBLEM ====================

// Without generics, you'd need separate functions for each type:
function identityString(val: string): string { return val; }
function identityNumber(val: number): number { return val; }
// ...this doesn't scale.

// Or use 'any' and lose all type safety:
function identityAny(val: any): any { return val; }
const result = identityAny("hello"); // result is 'any' — no intellisense!

// ==================== THE SOLUTION: GENERICS ====================

// <T> is a Type Parameter — a placeholder for the actual type.
// T is filled in when the function is called.

function identity<T>(val: T): T {
  return val;
}

// TypeScript INFERS T from the argument:
const str = identity("hello");  // T = string → returns string
const num = identity(42);       // T = number → returns number

// Or explicitly specify T:
const explicit = identity<boolean>(true); // T = boolean

// ==================== GENERIC FUNCTIONS ====================

// Multiple Type Parameters:
function pair<A, B>(first: A, second: B): [A, B] {
  return [first, second];
}

const p = pair("hello", 42); // [string, number]

// Generic with Arrays:
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0];
}

const first = firstElement([10, 20, 30]); // number | undefined
const firstStr = firstElement(["a", "b"]); // string | undefined

// ==================== GENERIC CONSTRAINTS (extends) ====================

// Restrict what types T can be:
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}

getLength("hello");       // ✅ string has .length
getLength([1, 2, 3]);     // ✅ array has .length
// getLength(42);          // ❌ Error: number doesn't have .length

// Using 'keyof' for property access:
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "Tamizh", age: 25 };
const name = getProperty(user, "name"); // string
const age = getProperty(user, "age");   // number
// getProperty(user, "email");           // ❌ Error: '"email"' is not assignable

// ==================== GENERIC INTERFACES ====================

interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
  timestamp: Date;
}

// Reusable with ANY data type:
type UserResponse = ApiResponse<User>;
type ProductResponse = ApiResponse<Product[]>;
type CountResponse = ApiResponse<number>;

// ==================== DEFAULT TYPE PARAMETERS ====================

interface PaginatedResult<T = any> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
}

// Uses default (any) when no type is provided:
const untyped: PaginatedResult = { items: [], total: 0, page: 1, pageSize: 10 };

// Or specify the type:
const typed: PaginatedResult<User> = { items: [], total: 0, page: 1, pageSize: 10 };
```

#### 🔑 Key Takeaways

- **Generics = “Type Variables”:** They are placeholders that get filled in with real types.
- **Convention:** Use `T` for single types, `K` for keys, `V` for values, `E` for elements.
- **`extends` on generics** = constraints (not inheritance). It limits what types are accepted.
- **`keyof`** converts an object type into a union of its key names: `keyof User` → `"id" | "name" | "age"`.

---

## Utility Types — TypeScript’s Built-In Transformers

TypeScript provides built-in generic utility types that transform existing types.

```ts
interface User {
  id: string;
  name: string;
  email: string;
  age: number;
  isAdmin: boolean;
}

// ==================== Partial<T> ====================
// Makes ALL properties optional. Perfect for update/patch operations.

type UpdateUserPayload = Partial<User>;
// Equivalent to:
// { id?: string; name?: string; email?: string; age?: number; isAdmin?: boolean; }

function updateUser(id: string, updates: Partial<User>): void {
  // Only send the fields that changed
}
updateUser("u-001", { name: "New Name" }); // ✅ Only updating name

// ==================== Required<T> ====================
// Makes ALL properties required (opposite of Partial).

type StrictUser = Required<User>;

// ==================== Readonly<T> ====================
// Makes ALL properties readonly (immutable).

type FrozenUser = Readonly<User>;
const frozenUser: FrozenUser = { id: "1", name: "T", email: "t@t.com", age: 25, isAdmin: false };
// frozenUser.name = "New"; // ❌ Error: Cannot assign to 'name' because it is a read-only property

// ==================== Pick<T, Keys> ====================
// Creates a type with ONLY the specified properties.

type UserPreview = Pick<User, "id" | "name">;
// Equivalent to: { id: string; name: string; }

// ==================== Omit<T, Keys> ====================
// Creates a type WITHOUT the specified properties (opposite of Pick).

type PublicUser = Omit<User, "email" | "isAdmin">;
// Equivalent to: { id: string; name: string; age: number; }

// ==================== Record<Keys, Type> ====================
// Creates an object type with specified keys and a uniform value type.

type Role = "admin" | "editor" | "viewer";
type RolePermissions = Record<Role, string[]>;

const permissions: RolePermissions = {
  admin: ["read", "write", "delete"],
  editor: ["read", "write"],
  viewer: ["read"],
};

// ==================== Exclude<UnionType, ExcludedMembers> ====================
// Removes members from a union type.

type AllColors = "red" | "green" | "blue" | "yellow";
type PrimaryColors = Exclude<AllColors, "yellow">; // "red" | "green" | "blue"

// ==================== Extract<UnionType, Union> ====================
// Keeps only union members that are assignable to the second argument.

type Extracted = Extract<string | number | boolean, string | number>; // string | number

// ==================== NonNullable<T> ====================
// Removes null and undefined from a type.

type MaybeString = string | null | undefined;
type DefinitelyString = NonNullable<MaybeString>; // string

// ==================== ReturnType<T> ====================
// Extracts the return type of a function type.

function createUser() {
  return { id: "1", name: "Tamizh", age: 25 };
}

type CreatedUser = ReturnType<typeof createUser>;
// { id: string; name: string; age: number; }

// ==================== Parameters<T> ====================
// Extracts the parameter types of a function as a tuple.

function register(name: string, age: number, isAdmin: boolean): void {}

type RegisterParams = Parameters<typeof register>;
// [string, number, boolean]

// ==================== Awaited<T> ====================
// Unwraps the resolved type of a Promise (recursively).

type PromiseString = Promise<string>;
type Resolved = Awaited<PromiseString>; // string

type NestedPromise = Promise<Promise<number>>;
type DeepResolved = Awaited<NestedPromise>; // number
```

#### 🔑 Interview Summary Table

| **Utility Type** | **What It Does** | **Use Case** |
| --- | --- | --- |
| `Partial<T>` | All properties optional | PATCH / update payloads |
| `Required<T>` | All properties required | Form validation |
| `Readonly<T>` | All properties immutable | Frozen state / configs |
| `Pick<T, K>` | Keep only specified keys | API response subsets |
| `Omit<T, K>` | Remove specified keys | Hide sensitive fields |
| `Record<K, V>` | Key-value map with uniform types | Lookup tables, permissions |
| `Exclude<U, E>` | Remove from union | Filter allowed values |
| `Extract<U, E>` | Keep from union | Intersect allowed values |
| `NonNullable<T>` | Remove null/undefined | Strict non-null checks |
| `ReturnType<T>` | Get function’s return type | Infer API response types |
| `Parameters<T>` | Get function’s param types | Dynamic function wrappers |
| `Awaited<T>` | Unwrap Promise type | Async return types |

---
