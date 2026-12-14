# Higher-Order Functions & map/filter/reduce

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- A **higher-order function** takes a function as an argument, returns one, or both. First-class functions make it possible.
- Use HOFs to keep code DRY and modular instead of repeating loop boilerplate.
- `map` = 1:1 transform, `filter` = keep matches, `reduce` = fold to one value. None mutate the original array.
- In `reduce`, always **return the accumulator**, or it becomes `undefined` on the next step.

**Contents**

- [Higher-Order Functions & Functional Programming](#higher-order-functions--functional-programming)
- [`map()`, `filter()` & `reduce()`](#map-filter--reduce)

---

## Higher-Order Functions & Functional Programming

A **Higher-Order Function (HOF)** is a function that takes another function as an argument, returns a function from itself, or both. The function passed in is called a **Callback Function**.

```javascript
function x(){
  console.log("Namaste");
}

// y is a Higher-Order Function; x is a Callback Function
function y(fn){
  fn();
}

y(x);
```

#### Functional Programming Principles (DRY & Modular Code)

Writing idiomatic functional JavaScript requires adhering to:

- **Don't Repeat Yourself (DRY):** Never duplicate traversal or boilerplate logic.
- **Separation of Concerns:** Keep transformation logic in isolated, pure single-purpose functions.
- **Reusability & Modularity:** Higher-order functions handle the iteration structure; callbacks supply the specific transformation logic.

#### Anti-Pattern vs. Functional Pattern

##### ❌ Anti-Pattern: Duplicating Loop & Structure Boilerplate

```javascript
const radius = [3, 1, 2, 4];

// Duplicate loops for area, circumference, and diameter:
const calculateArea = function (arr){
  const output = [];
  for (let i = 0; i < arr.length; i++) {
    output.push(Math.PI * arr[i] * arr[i]);
  }
  return output;
};

const calculateCircumference = function (arr){
  const output = [];
  for (let i = 0; i < arr.length; i++) {
    output.push(2 * Math.PI * arr[i]);
  }
  return output;
};
```

##### ✅ Functional Refactor: Higher-Order Function Architecture

```javascript
const radius = [3, 1, 2, 4];

// 1. Pure single-purpose callback logic:
const area = (r) => Math.PI * r * r;
const circumference = (r) => 2 * Math.PI * r;
const diameter = (r) => 2 * r;

// 2. Generic Higher-Order Function (handles traversal):
const calculate = function (arr, logic){
  const output = [];
  for (let i = 0; i < arr.length; i++) {
    output.push(logic(arr[i]));
  }
  return output;
};

console.log(calculate(radius, area));
console.log(calculate(radius, circumference));
console.log(calculate(radius, diameter));
```

#### Building Polyfill / Method Chaining (`Array.prototype`)

By attaching our higher-order helper to `Array.prototype`, we write a custom polyfill that mirrors the built-in `Array.prototype.map()`:

```javascript
Array.prototype.calculate = function (logic){
  const output = [];
  // 'this' refers to the array instance the method is called upon:
  for (let i = 0; i < this.length; i++) {
    output.push(logic(this[i]));
  }
  return output;
};

// Calling directly via method chaining:
console.log(radius.calculate(area));

// Exactly identical to built-in map:
console.log(radius.map(area));
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Definition:** HOFs are enabled directly because functions in JavaScript are **first-class citizens** (can be passed as arguments and returned as values).
- **Interview Coding Standard:** In coding interviews, avoid repeating `for` loops across multiple functions that only differ by a mathematical formula; extract the formula into an independent callback and pass it into a generalized processor.
- **`Array.prototype` & `this` Context:** Adding custom utilities to the prototype requires using the `function` keyword (not arrow functions) so that `this` dynamically binds to the calling array instance.

#### First-Class Functions (Language Feature) Vs Higher Order Functions

**First-class functions** is a programming language feature, whereas **higher-order functions** are specific functions that take advantage of that feature.

#### First-Class Functions (Language Feature)

A programming language is said to support **first-class functions** when it treats functions as "first-class citizens." This means functions can be handled just like any other value (such as numbers, strings, or arrays).

If a language has first-class functions, you can:

- Assign a function to a variable.
- Store a function inside data structures (arrays, objects).
- Pass a function as an argument to another function.
- Return a function from another function.

```javascript
// 1. Assigning a function to a variable
const greet = function(name){
  return `Hello, ${name}!`;
};

// 2. Storing in an array
const actions = [greet];
console.log(actions[0]("Alice")); // "Hello, Alice!"
```

#### Higher-Order Functions (Function Category)

A **higher-order function (HOF)** is a specific function that does at least one of the following:

- Accepts one or more functions as arguments (often called callbacks).
- Returns another function as its result.

Higher-order functions are possible only in languages that support first-class functions.

```javascript
// Accepts a function as an argument (map is a built-in HOF)
const numbers = [1, 2, 3];
const doubled = numbers.map(num => num * 2);

// Returns a function (HOF creating a closure)
function multiplier(factor){
  return function(number){
    return number * factor;
  };
}

const double = multiplier(2);
console.log(double(5)); // 10
```

#### Comparison

| **Feature** | **First-Class Functions** | **Higher-Order Functions** |
| --- | --- | --- |
| **What it is** | A programming language property / concept | A specific type of function |
| **Scope** | Applies to the language as a whole | Applies to individual functions |
| **Relationship** | The prerequisite (the *capability*) | The implementation (the *usage*) |
| **Examples** | JavaScript, Python, Swift treat functions as values | `Array.prototype.map()`, `filter()`, `reduce()`, event listeners |

In short: JavaScript supports **first-class functions**, which enables you to write **higher-order functions**.

## `map()`, `filter()` & `reduce()`

These three Higher-Order Functions iterate through an array without mutating the original source array.

```javascript
const arr = [5, 1, 3, 2, 6];
```

#### 1. `map()` — 1:1 Transformation

Transforms each element in an array and returns a **new array of the exact same length**.

```javascript
// Double: [10, 2, 6, 4, 12]
const doubled = arr.map((x) => x * 2);

// Binary representation: ["101", "1", "11", "10", "110"]
const binary = arr.map((x) => x.toString(2));
```

#### 2. `filter()` — Conditional Filtering

Evaluates a predicate function returning `true` or `false`. Returns a **new array containing only elements that pass the condition**.

```javascript
// Odd numbers: [5, 1, 3]
const odds = arr.filter((x) => x % 2 !== 0);

// Numbers greater than 4: [5, 6]
const greaterThanFour = arr.filter((x) => x > 4);
```

#### 3. `reduce()` — Aggregate to a Single Value

Iterates over an array to compute and return a **single cumulative output** (number, string, object, or array).

$$\text{arr.reduce(callback(accumulator, current), initialValue)}$$

- **`accumulator` (`acc`)**: Stores the accumulated result from previous iterations.
- **`current` (`curr`)**: The current element being processed.
- **`initialValue`**: Starting value of `acc`.

```javascript
// Find Sum:
const sum = arr.reduce((acc, curr) => acc + curr, 0); // => 17

// Find Maximum:
const max = arr.reduce((acc, curr) => (curr > acc ? curr : acc), 0); // => 6
```

#### Real-World Interview Patterns: Complex Objects

```javascript
const users = [
  { firstName: "Akshay", lastName: "Saini", age: 26 },
  { firstName: "Donald", lastName: "Trump", age: 75 },
  { firstName: "Elon", lastName: "Musk", age: 50 },
  { firstName: "Deepika", lastName: "Padukone", age: 26 },
];

// Pattern A: Extract Full Names (map)
const fullNames = users.map((u) => `${u.firstName} ${u.lastName}`);
// => ["Akshay Saini", "Donald Trump", "Elon Musk", "Deepika Padukone"]

// Pattern B: Frequency Map / Group by Age (reduce)
const ageFrequency = users.reduce((acc, curr) => {
  acc[curr.age] = (acc[curr.age] || 0) + 1;
  return acc;
}, {});
// => { 26: 2, 50: 1, 75: 1 }

// Pattern C: Method Chaining (filter + map)
// First name of people younger than 30:
const youngUsers = users
  .filter((u) => u.age < 30)
  .map((u) => u.firstName);
// => ["Akshay", "Deepika"]

// Pattern D: Solving Pattern C with reduce alone (Single-pass):
const youngUsersReduce = users.reduce((acc, curr) => {
  if (curr.age < 30) acc.push(curr.firstName);
  return acc;
}, []);
// => ["Akshay", "Deepika"]
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Always return the accumulator:** In `reduce()`, omitting `return acc;` causes `acc` to become `undefined` on the subsequent iteration.
- **Provide `initialValue`:** If omitted, `reduce()` uses index `0` as the initial accumulator and starts iteration at index `1`. This breaks when reducing to objects or empty arrays.
- **Chaining vs. Single-Pass `reduce()`:** `filter().map()` is cleaner and more readable for pipelines, but it iterates the array twice. `reduce()` can do both in a single $O(N)$ pass.
