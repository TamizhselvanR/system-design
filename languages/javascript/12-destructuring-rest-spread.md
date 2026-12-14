# Destructuring, Rest & Spread

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- **Destructuring** unpacks object props (by name) or array items (by position), with defaults and renaming.
- Defaults apply only for `undefined`, not `null`.
- **Rest** (`...x`) *collects* remaining values and must be last; **spread** (`...x`) *expands* an iterable or object.
- Both spread and destructuring make **shallow** copies; nested objects still share references.

---

## Destructuring, Rest & Spread (ES6+)

### 1. Object Destructuring

Unpacks properties from objects into distinct variables by **key name**.

```javascript
const user = {
  id: 101,
  name: "Akshay",
  location: { city: "Bengaluru", country: "India" }
};

// 1. Basic unpacking + Alias (renaming) + Default Values
const { name: userName, role = "Developer" } = user;
console.log(userName); // "Akshay" (renamed from 'name')
console.log(role);     // "Developer" (fallback because 'role' is undefined)

// 2. Nested Destructuring
const { location: { city } } = user;
console.log(city); // "Bengaluru"
// Note: 'location' itself is NOT declared as a variable here; only 'city' is!

// 3. Destructuring in Function Parameters (Idiomatic in React Props)
function renderProfile({ name, role = "User" }){
  return `${name} - ${role}`;
}
```

#### ⚠️ Edge Cases & Gotchas

- **`null` vs `undefined` in Defaults:** Default values trigger **only** if the property is `undefined`. If the property is explicitly `null`, the default is ignored.JavaScript
  ```javascript
  const { theme = "dark" } = { theme: null };
  console.log(theme); // null (NOT "dark")
  ```
- **Destructuring into Existing Variables:** Parentheses are required around the assignment statement; otherwise, JS treats `{}` as a block statement:JavaScript
  ```javascript
  let a, b;
  // ❌ SyntaxError: unexpected token '='
  // { a, b } = { a: 1, b: 2 };

  // ✅ Correct:
  ({ a, b } = { a: 1, b: 2 });
  ```
- **Unpacking from `null` or `undefined`:** Throws a `TypeError`:JavaScript
  ```javascript
  // ❌ TypeError: Cannot destructure property 'x' of undefined
  const { x } = undefined;
  ```

### 2. Array Destructuring

Unpacks values from iterables based on **index position** rather than property names.

```javascript
const rgb = [255, 140, 0];

// 1. Position-based matching
const [red, green, blue] = rgb;

// 2. Skipping Elements (using commas)
const [r, , b] = rgb;
console.log(r, b); // 255, 0

// 3. Variable Swapping (Without a temporary variable)
let x = 10, y = 20;
[x, y] = [y, x];
console.log(x, y); // 20, 10

// 4. Default Values
const [first, second = 0] = [42];
console.log(second); // 0
```

### 3. Rest Operator (`...`) — "Condensing"

The **Rest syntax** collects multiple remaining values into a single array or object. It is used in **assignment targets** and **function parameter lists**.

```javascript
// 1. Function Rest Parameters (Replaces legacy 'arguments' object)
function sum(multiplier, ...numbers){
  // 'numbers' is a true JavaScript Array (not array-like)
  return numbers.map((n) => n * multiplier);
}
console.log(sum(2, 1, 2, 3)); // [2, 4, 6]

// 2. Array Rest
const [lead, coLead, ...teamMembers] = ["Alice", "Bob", "Charlie", "David", "Emma"];
console.log(teamMembers); // ["Charlie", "David", "Emma"]

// 3. Object Rest (Extracting specific keys and isolating the remainder)
const { id, ...sanitizedUser } = { id: 99, name: "Sam", email: "sam@dev.com" };
console.log(id);            // 99
console.log(sanitizedUser); // { name: "Sam", email: "sam@dev.com" }
```

#### ⚠️ Rules & Gotchas

- **Must be the Last Element:** Rest element must always be the final element in destructuring or parameters:JavaScript
  ```javascript
  // ❌ SyntaxError: Rest element must be last element
  const [...start, last] = [1, 2, 3];
  ```

### 4. Spread Operator (`...`) — "Expanding"

The **Spread syntax** unpacks iterable elements (arrays, strings, sets) or object key-value pairs into individual locations. It is used in **expressions** and **function call arguments**.

```javascript
// 1. Cloning & Merging Arrays (Shallow Copy)
const frontEnd = ["React", "Vue"];
const backEnd = ["Node", "Express"];
const fullStack = [...frontEnd, ...backEnd, "PostgreSQL"];
// => ["React", "Vue", "Node", "Express", "PostgreSQL"]

// 2. Spreading into Function Arguments
const scores = [88, 92, 79];
const topScore = Math.max(...scores); // Math.max(88, 92, 79) => 92

// 3. Cloning & Overriding Objects (Immutability Pattern in State)
const state = { count: 0, user: "Dev" };
const nextState = {
  ...state,
  count: state.count + 1 // Overwrites 'count' because it comes after
};
console.log(nextState); // { count: 1, user: "Dev" }
```

### 5. Summary: Rest vs. Spread

| **Feature** | **Syntax** | **Position** | **Purpose** |
| --- | --- | --- | --- |
| **Rest** | `...` | Left-hand side (Parameters / Destructuring targets) | **Condenses** multiple separate elements into one array/object |
| **Spread** | `...` | Right-hand side (Expressions / Function calls / Literals) | **Expands** an existing collection into individual elements |

### 6. Critical Interview Gotchas: Shallow vs. Deep Copy

Spread and Destructuring perform **shallow copies only**:

- Nested objects or arrays maintain references to their original memory addresses.

```javascript
const original = {
  name: "Project Alpha",
  tags: ["frontend", "react"]
};

const copy = { ...original };

// Mutating a nested reference:
copy.tags.push("performance");

console.log(original.tags);
// ⚠️ ["frontend", "react", "performance"] (Mutated original because memory pointer was shared!)

// Solution for deep copies:
// Modern browsers/Node: structuredClone(original)
```
