# Conditionals, Optional Chaining & Sorting

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- The **ternary** is an expression; `if/else` is a statement.
- `&&` and `||` return an **operand**, not a boolean. `??` falls back only for `null`/`undefined` (keeps `0`, `''`, `false`).
- `?.` short-circuits to `undefined` instead of throwing; combine as `a?.b ?? default`.
- `sort()` without a comparator sorts as **strings** (`[10, 9, 1]` → `[1, 10, 9]`); use `(a, b) => a - b`.
- `sort()` **mutates** the array; copy first (`[...arr].sort()`), especially with React state.

**Contents**

- [Conditional & Logic Patterns (Ternary, Short-Circuiting & Optional Chaining)](#conditional--logic-patterns-ternary-short-circuiting--optional-chaining)
- [`Array.prototype.sort()` & Comparator Mechanics](#arrayprototypesort--comparator-mechanics)

---

## Conditional & Logic Patterns (Ternary, Short-Circuiting & Optional Chaining)

### 1. Ternary Operator (`condition ? expr1 : expr2`)

The ternary operator is an **expression** (evaluates directly to a value), whereas `if...else` is a **statement** (performs an action). Because return statements and UI templates (JSX) only accept expressions, ternaries are essential for inline branching.

```javascript
const isAuth = true;

// 1. Basic inline value assignment
const statusText = isAuth ? "Authenticated" : "Guest";

// 2. Inline UI / JSX pattern
const buttonMarkup = `<button>${isAuth ? "Log Out" : "Log In"}</button>`;

// 3. Multi-branch chaining (Keep flat to avoid unreadable code)
const role = "admin";
const badge =
  role === "admin"
    ? "red"
    : role === "moderator"
    ? "blue"
    : "gray";
```

### 2. Short-Circuit Logical Operators (`&&`, `||`, `??`)

Logical operators in JavaScript do **not** return boolean `true` or `false` by default—they return the **actual value of the operand that determined the halt**.

```javascript
A && B  --> If A is falsy, short-circuit and return A. Otherwise, return B.
A || B  --> If A is truthy, short-circuit and return A. Otherwise, return B.
A ?? B  --> If A is null or undefined, return B. Otherwise, return A.
```

#### Truthy vs. Falsy Values

- **Falsy:** `false`, `0`, `0`, `0n`, `""` (empty string), `null`, `undefined`, `NaN`.
- **Truthy:** Everything else, including `[]`, `{}`, and `"0"`.

#### A. Logical AND (`&&`) & The Evaluation Trap

`&&` moves left-to-right. It evaluates the right-hand operand **only if** the left-hand operand is truthy.

```javascript
const messages = ["Hello", "World"];

// Left side is truthy (2 > 0 -> true)
// Evaluates right side: logs message, returns console.log's return value -> undefined
messages.length > 0 && console.log("New messages!");
// Output: Logs "New messages!", overall expression evaluates to undefined
```

##### The Evaluation Trap: `array.length` vs. `array.length > 0`

| **Expression with [] (empty array)** | **Left-Hand Value** | **Left-Hand Type** | **Final Evaluated Value** | **UI DOM Result (React JSX)** |
| --- | --- | --- | --- | --- |
| `[].length && <Badge/>` | `0` | Number (Falsy) | `0` | **Renders `0` on screen!** |
| `[].length > 0 && <Badge/>` | `false` | Boolean (Falsy) | `false` | **Renders nothing (clean)** |

- **Why UI prints `0`:** When you write `items.length && <Badge/>`, `0` is falsy, so JS immediately returns the raw value `0`. UI frameworks like React ignore booleans (`false`), but render numbers (`0`) directly as text.

```javascript
// Clean Fixes:
// 1. Comparison operator (yields real boolean false):
items.length > 0 && renderBadge();

// 2. Double negation (casts to boolean false):
!!items.length && renderBadge();

// 3. Explicit Ternary (safest for rendering):
items.length ? renderBadge() : null;
```

#### B. Logical OR (`||`) — Fallback Values

Returns the first truthy value encountered, falling back to the right-hand side if the left is falsy.

```javascript
const input = "";
const username = input || "Anonymous";
console.log(username); // "Anonymous" (because "" is falsy)
```

#### C. Nullish Coalescing (`??`) — Strict Null/Undefined Guard

`||` treats `0`, `""`, and `false` as invalid, overwriting them. `??` checks strictly for **nullish** values (`null` or `undefined`).

```javascript
const score = 0; // 0 is a valid score, not a missing value!

// ❌ Bug: treats 0 as falsy and overwrites it
const resultA = score || 10;
console.log(resultA); // 10

// ✅ Correct: 0 is neither null nor undefined, so it preserves 0
const resultB = score ?? 10;
console.log(resultB); // 0
```

### 3. Optional Chaining (`?.`)

Stops object traversal immediately and safely returns `undefined` if the reference before `?.` is `null` or `undefined`, preventing `TypeError: Cannot read properties of undefined`.

```javascript
const user = {
  profile: null,
  getRole: () => "Developer",
  tags: ["javascript"]
};

// 1. Property access on null/undefined
console.log(user.profile?.avatar); // undefined (No TypeError thrown)

// 2. Method invocation
console.log(user.getRole?.());      // "Developer"
console.log(user.getPermissions?.()); // undefined (Safe: does not crash if function is missing)

// 3. Dynamic array index access
console.log(user.tags?.[0]);        // "javascript"
console.log(user.preferences?.[0]); // undefined
```

### 4. Production Pattern: `?.` Combined with `??`

Safely dig into an API response structure and provide a default fallback value in a single line:

```javascript
const apiResponse = {
  data: {
    settings: {
      itemsPerPage: 0
    }
  }
};

// Safely navigates path, keeps 0 because ?? only catches null/undefined:
const limit = apiResponse?.data?.settings?.itemsPerPage ?? 20;
console.log(limit); // 0
```

#### 🔑 Key Takeaways & Interview Gotchas

- **`&&` and `||` return operands, not booleans:** They return the specific value that ended the evaluation.
- **The `0` JSX Bug:** Never use raw counts `items.length && <Component/>` for conditional rendering. Always compare with `> 0` or cast using `Boolean()`.
- **`||` vs `??`:** Use `||` only when empty strings `""` and `0` should be replaced. Use `??` when `0`, `""`, or `false` are valid business values.
- **Root Variable Rule:** `undeclaredVar?.prop` throws a `ReferenceError`. Optional chaining only prevents `TypeError` on properties of already-declared variables.

## `Array.prototype.sort()` & Comparator Mechanics

The `sort()` method sorts elements in an array. By default, it sorts according to string Unicode code points, not numerical value.

### 1. The Default Sorting Trap

Calling `.sort()` without arguments converts all elements to strings before comparing them:

```javascript
const numbers = [40, 100, 1, 5, 25, 10];
numbers.sort();

console.log(numbers);
// ❌ Output: [1, 10, 100, 25, 40, 5]
```

- **Why it fails:** `"100"` comes before `"25"` because the character `'1'` has a lower Unicode value than `'2'`. `"5"` comes last because `'5'` is greater than `'1'`, `'2'`, and `'4'`.

### 2. Comparator Function Mechanics

To sort numbers or complex structures accurately, pass a comparator callback:

```javascript
arr.sort((a, b) => {
  // Returns < 0 : 'a' is sorted before 'b'
  // Returns === 0: 'a' and 'b' remain in their relative order
  // Returns > 0 : 'b' is sorted before 'a'
});
```

#### Numerical Sorting (Ascending vs. Descending)

```javascript
const scores = [40, 100, 1, 5, 25, 10];

// Ascending Order: (a - b)
scores.sort((a, b) => a - b);
console.log(scores); // [1, 5, 10, 25, 40, 100]

// Descending Order: (b - a)
scores.sort((a, b) => b - a);
console.log(scores); // [100, 40, 25, 10, 5, 1]
```

- **How `(a - b)` works:** If $a = 40$ and $b = 100$, then $40 - 100 = -60$ (negative). Because the result is $< 0$, $a$ stays before $b$.

### 3. In-Place Mutation & The React State Bug

`sort()` **mutates the original array in place** and returns a reference to that same array. It does not produce a copy.

```javascript
const original = [3, 1, 2];
const sortedRef = original.sort((a, b) => a - b);

console.log(original);  // [1, 2, 3] (Mutated!)
console.log(sortedRef === original); // true (Same memory reference!)
```

#### ⚠️ The React State Anti-Pattern

Mutating array state directly prevents React from detecting changes because the memory reference remains identical:

```javascript
// ❌ WRONG: Fails to trigger re-renders in React
const [items, setItems] = useState([3, 1, 2]);

function handleSort(){
  items.sort((a, b) => a - b); // Mutates existing state array directly!
  setItems(items);             // React compares oldRef === newRef -> Skips render
}

// ✅ CORRECT: Clone before sorting
function handleSort(){
  const sorted = [...items].sort((a, b) => a - b);
  setItems(sorted);
}

// ✅ MODERN (ES2023+): toSorted() returns a new array without mutation
function handleSortModern(){
  setItems(items.toSorted((a, b) => a - b));
}
```

### 4. Sorting Objects by Property

When working with API datasets or UI tables:

```javascript
const users = [
  { name: "John", age: 34 },
  { name: "Alice", age: 22 },
  { name: "Bob", age: 29 }
];

// Sort by numeric property (Age ascending):
users.sort((a, b) => a.age - b.age);

// Sort by string property (Alphabetical):
// Use localeCompare() to handle accents and casing correctly
users.sort((a, b) => a.name.localeCompare(b.name));
```

### 5. Summary & Gotchas

- **Default behavior:** Always converts elements to strings. Never rely on `.sort()` without a comparator function for numeric data.
- **Algorithm stability:** Since ECMAScript 2019, `Array.prototype.sort()` is guaranteed to be a **stable sort** (e.g., Timsort in V8). Elements with identical keys preserve their original insertion order.
- **Mutation rule:** Always use `[...arr].sort()` or `arr.toSorted()` when working with state management or immutable data pipelines.
