# Arrays, Tuples, Objects & Interfaces

> ← Back to [TypeScript cheat sheet](../typescript.md)

## TL;DR

- Arrays: `string[]`; **tuples** fix length and per-position types (React `useState` returns one).
- `type` aliases can name anything: primitives, unions, tuples, functions, objects.
- `interface` describes object shapes / class contracts and can be extended or merged.
- Rule of thumb: `interface` for object shapes and public APIs; `type` for unions and compositions.

**Contents**

- [Arrays & Tuples](#arrays--tuples)
- [Object Types & Type Aliases](#object-types--type-aliases)
- [Interfaces — Object Contract Definitions](#interfaces--object-contract-definitions)

---

## Arrays & Tuples

```ts
// ==================== ARRAYS ====================

// Two syntax forms (identical behavior):
const numbers: number[] = [1, 2, 3];
const names: Array<string> = ["Alice", "Bob"]; // Generic syntax

// Mixed type arrays (Union Types):
const mixed: (string | number)[] = ["hello", 42];

// Read-only arrays (cannot push, pop, or mutate):
const frozen: readonly number[] = [1, 2, 3];
// frozen.push(4); // ❌ Error: Property 'push' does not exist on type 'readonly number[]'

// ==================== TUPLES ====================

// Tuples: Fixed-length arrays where EACH position has a SPECIFIC type.
// Unlike regular arrays, tuples enforce both length and type at each index.

let point: [number, number] = [10, 20];       // 2D coordinate
let entry: [string, number] = ["age", 25];    // Key-value pair
let rgb: [number, number, number] = [255, 0, 128];

// Accessing tuple elements:
const key = entry[0];   // TypeScript knows: string
const value = entry[1]; // TypeScript knows: number

// ❌ Error: Tuple type '[string, number]' of length '2' has no element at index '2'
// entry[2];

// Named Tuples (TypeScript 4.0+) — Better readability:
type UserRecord = [name: string, age: number, isAdmin: boolean];
const user: UserRecord = ["Tamizh", 25, false];

// Optional Tuple Elements:
type FlexPoint = [x: number, y: number, z?: number];
const point2D: FlexPoint = [10, 20];
const point3D: FlexPoint = [10, 20, 30];

// Tuples with Rest Elements:
type StringNumberBooleans = [string, number, ...boolean[]];
const row: StringNumberBooleans = ["hello", 42, true, false, true];
```

#### When to Use Arrays vs Tuples?

| **Feature** | **Array** | **Tuple** |
| --- | --- | --- |
| **Length** | Dynamic (any length) | Fixed (or with explicit rest) |
| **Types** | Same type for ALL elements | Different type PER position |
| **Use Case** | Lists of items (`users[]`, `scores[]`) | Structured data (`[id, name]`, `useState` return) |

#### Real-World Tuple: React’s `useState`

```ts
// React's useState returns a Tuple: [value, setter]
const [count, setCount] = useState<number>(0);
//      ^string              ^function
// TypeScript knows count is number, setCount is (value: number) => void
```

---

## Object Types & Type Aliases

```ts
// ==================== INLINE OBJECT TYPES ====================

// Annotate object shape directly:
function printUser(user: { name: string; age: number; email?: string }): void {
  console.log(`${user.name}, age${user.age}`);
  // 'email' is optional (?) — accessing it returns string | undefined
  console.log(user.email?.toUpperCase()); // Optional chaining from JS Cheat #27
}

// ==================== TYPE ALIASES ====================

// 'type' keyword creates a reusable name for any type.
// Can describe primitives, objects, unions, tuples, functions — anything.

type UserID = string | number; // Union type alias

type User = {
  id: UserID;
  name: string;
  age: number;
  email?: string;        // Optional property
  readonly createdAt: Date; // Cannot be reassigned after creation
};

const user: User = {
  id: "u-001",
  name: "Tamizh",
  age: 25,
  createdAt: new Date(),
};

// user.createdAt = new Date(); // ❌ Error: Cannot assign to 'createdAt' because it is a read-only property

// ==================== INTERSECTION TYPES (&) ====================

// Combines multiple types into one (AND logic):
type HasName = { name: string };
type HasAge = { age: number };
type Person = HasName & HasAge; // Must have BOTH name AND age

const person: Person = { name: "Tamizh", age: 25 };

// ==================== TYPE ALIAS FOR FUNCTIONS ====================

type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;
const multiply: MathOperation = (a, b) => a * b;
```

#### 🔑 Key Takeaways

- **`type` is versatile:** Can alias primitives, objects, unions, tuples, and functions.
- **`?` for optional:** `email?: string` means the property may or may not exist.
- **`readonly`:** Prevents mutation at the type level (like `const` for object properties).
- **Intersection (`&`):** Merge multiple types. All properties from all types are required.

---

## Interfaces — Object Contract Definitions

```ts
// Interfaces define the SHAPE (contract) that an object must conform to.
// They are specifically designed for OBJECT types.

interface User {
  id: string | number;
  name: string;
  age: number;
  email?: string;
  readonly createdAt: Date;
}

// ==================== EXTENDING INTERFACES ====================

// Interfaces can EXTEND other interfaces (inheritance):
interface Employee extends User {
  department: string;
  salary: number;
}

const emp: Employee = {
  id: "e-001",
  name: "Tamizh",
  age: 25,
  createdAt: new Date(),
  department: "Engineering",
  salary: 100000,
};

// ==================== DECLARATION MERGING ====================

// Interfaces with the same name automatically MERGE their declarations.
// This is a unique feature that 'type' aliases do NOT support.

interface Config {
  apiUrl: string;
}

interface Config {
  timeout: number; // Merged into the same Config interface
}

const config: Config = {
  apiUrl: "https://api.example.com",
  timeout: 5000,
};

// ==================== INTERFACE FOR FUNCTIONS ====================

interface SearchFunction {
  (query: string, limit?: number): Promise<string[]>;
}

// ==================== INTERFACE FOR CLASSES ====================

interface Printable {
  print(): void;
}

interface Loggable {
  log(message: string): void;
}

// A class can implement MULTIPLE interfaces:
class Report implements Printable, Loggable {
  print(): void {
    console.log("Printing report...");
  }
  log(message: string): void {
    console.log(`[Report Log]:${message}`);
  }
}
```

#### `type` vs `interface` — When to Use Which?

| **Feature** | **`type`** | **`interface`** |
| --- | --- | --- |
| Object shapes | ✅ | ✅ |
| Union types (`A \| B`) | ✅ | ❌ |
| Intersection types (`A & B`) | ✅ | ✅ (via `extends`) |
| Primitive aliases | ✅ (`type ID = string`) | ❌ |
| Declaration merging | ❌ | ✅ |
| Class `implements` | ✅ | ✅ |
| Tuple types | ✅ | ❌ |
| **Best for** | Unions, mapped types, utility types | Object contracts, API shapes, class contracts |

#### 🔑 Interview Rule of Thumb

- **Use `interface`** for defining object shapes and class contracts (especially in libraries/APIs).
- **Use `type`** for everything else: unions, intersections, mapped types, tuples, function types.
- When in doubt, **`interface` for objects, `type` for everything else.**

---
