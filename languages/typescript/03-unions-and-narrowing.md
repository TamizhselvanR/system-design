# Unions, Literals & Type Narrowing

> ← Back to [TypeScript cheat sheet](../typescript.md)

## TL;DR

- **Union** `A | B` means "either"; **literal types** (`'GET' | 'POST'`) restrict to exact values.
- **Narrowing** refines a broad type inside a block; TS does it automatically in `if`, `switch`, ternaries and logical operators.
- Guards: `typeof`, `instanceof`, `in`, equality checks, custom type predicates.
- A common discriminated-union pattern: a shared tag field + `switch` + `never` check.

**Contents**

- [Union Types & Literal Types](#union-types--literal-types)
- [Type Narrowing & Type Guards](#type-narrowing--type-guards)

---

## Union Types & Literal Types

```ts
// ==================== UNION TYPES (|) ====================

// A variable that can hold one of several types:
type StringOrNumber = string | number;

let input: StringOrNumber = "hello";
input = 42; // ✅ Also valid

// Union in function parameters:
function formatId(id: string | number): string {
  // Must NARROW the type before using type-specific methods:
  if (typeof id === "string") {
    return id.toUpperCase(); // TypeScript knows: string
  }
  return id.toString();       // TypeScript knows: number
}

// ==================== LITERAL TYPES ====================

// A variable restricted to EXACT values (not just types):

type Direction = "up" | "down" | "left" | "right";

function move(dir: Direction): void {
  console.log(`Moving${dir}`);
}

move("up");    // ✅
// move("diagonal"); // ❌ Error: '"diagonal"' is not assignable to type 'Direction'

// Numeric Literal Types:
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
const roll: DiceRoll = 4; // ✅
// const badRoll: DiceRoll = 7; // ❌

// Boolean Literal Types:
type TrueOnly = true;

// ==================== DISCRIMINATED UNIONS ====================

// The most powerful pattern in TypeScript for handling multiple shapes.
// Each variant has a common "discriminant" property (usually a literal type).

type SuccessResponse = {
  status: "success";
  data: string[];
};

type ErrorResponse = {
  status: "error";
  message: string;
  code: number;
};

type ApiResponse = SuccessResponse | ErrorResponse;

function handleResponse(response: ApiResponse): void {
  // TypeScript narrows based on the discriminant field 'status':
  switch (response.status) {
    case "success":
      console.log(response.data);    // ✅ TypeScript knows: SuccessResponse
      break;
    case "error":
      console.log(response.message); // ✅ TypeScript knows: ErrorResponse
      break;
  }
}
```

#### 🔑 Key Takeaways

- **Union = OR:** `string | number` means “either a string or a number.”
- **Literal Types = exact values:** `"admin" | "user"` means ONLY those two strings.
- **Discriminated Unions** are the go-to pattern for handling API responses, state machines, and Redux actions.

---

## Type Narrowing & Type Guards

Type narrowing is the process of refining a broad type into a more specific one within a code block.

```ts
// ==================== 1. typeof Guard ====================

function processValue(val: string | number | boolean): string {
  if (typeof val === "string") {
    return val.toUpperCase();  // TypeScript: val is string
  }
  if (typeof val === "number") {
    return val.toFixed(2);     // TypeScript: val is number
  }
  return val ? "true" : "false"; // TypeScript: val is boolean
}

// ==================== 2. instanceof Guard ====================

class Dog {
  bark() { return "Woof!"; }
}
class Cat {
  meow() { return "Meow!"; }
}

function makeSound(animal: Dog | Cat): string {
  if (animal instanceof Dog) {
    return animal.bark();  // TypeScript: animal is Dog
  }
  return animal.meow();   // TypeScript: animal is Cat
}

// ==================== 3. 'in' Operator Guard ====================

type Fish = { swim: () => void };
type Bird = { fly: () => void };

function move(animal: Fish | Bird): void {
  if ("swim" in animal) {
    animal.swim(); // TypeScript: animal is Fish
  } else {
    animal.fly();  // TypeScript: animal is Bird
  }
}

// ==================== 4. Custom Type Guard (Type Predicate) ====================

// A function that returns `value is Type` — tells TypeScript what the value is.

interface AdminUser {
  role: "admin";
  permissions: string[];
}

interface RegularUser {
  role: "user";
  subscription: string;
}

type AppUser = AdminUser | RegularUser;

// Type predicate: `user is AdminUser`
function isAdmin(user: AppUser): user is AdminUser {
  return user.role === "admin";
}

function getAccess(user: AppUser): void {
  if (isAdmin(user)) {
    console.log(user.permissions); // ✅ TypeScript: user is AdminUser
  } else {
    console.log(user.subscription); // ✅ TypeScript: user is RegularUser
  }
}

// ==================== 5. Truthiness Narrowing ====================

function printName(name: string | null | undefined): void {
  if (name) {
    // TypeScript narrows: name is string (removed null & undefined)
    console.log(name.toUpperCase());
  }
}

// ==================== 6. Equality Narrowing ====================

function compare(a: string | number, b: string | boolean): void {
  if (a === b) {
    // TypeScript: only 'string' is common to both unions
    // So a and b are both narrowed to 'string'
    console.log(a.toUpperCase());
  }
}
```

#### 🔑 Key Takeaways

- **TypeScript narrows automatically** inside `if`, `switch`, ternaries, and logical operators.
- **`typeof`** works for primitives (`string`, `number`, `boolean`, `undefined`).
- **`instanceof`** works for class instances.
- **`in`** checks for property existence on objects.
- **Custom Type Predicates** (`is` keyword) are the most powerful — use them for complex discriminations.

---
