# Functions & First-Class Functions

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- Function **statement** (declaration) is hoisted with its body; function **expression** is not (it is `undefined` until assigned).
- A named function expression's name is only visible inside itself.
- **Parameters** are in the definition, **arguments** are the values passed.
- Functions are **first-class citizens**: assignable, passable, returnable like any value.

---

## Function Statements, Expressions & First-Class Functions

#### 1. Function Statement vs. Function Expression

A **Function Statement** (also known as a **Function Declaration**) defines a named function directly, whereas a **Function Expression** assigns a function (named or anonymous) to a variable.

```javascript
// 1. Function Statement (Function Declaration)
function a(){
  console.log("a called");
}

// 2. Function Expression
var b = function (){
  console.log("b called");
};
```

#### The Critical Difference: Hoisting

The fundamental difference between Statements and Expressions is **how they are hoisted during the Memory Creation Phase**.

```javascript
a(); // => "a called" (Hoisted with its full function body)
b(); // ❌ TypeError: b is not a function (b is allocated as 'undefined')

function a(){
  console.log("a called");
}

var b = function (){
  console.log("b called");
};
```

#### 2. Anonymous Functions

A function without a name. By ECMAScript specification, standalone anonymous functions are invalid as statements because function statements require a name.

```javascript
// ❌ Standalone statement:
function (){
  // SyntaxError: Function statements require a function name
}

// ✅ Used as values:
var greet = function (){
  console.log("Hello");
};
```

#### 3. Named Function Expression & The Identifier Gotcha

A function expression where the assigned function has its own identifier name.

```javascript
var b = function xyz(){
  console.log("Inside xyz");
  console.log(xyz); // ✅ Accessible inside its own local scope (useful for recursion)
};

b();   // => "Inside xyz"
xyz(); // ❌ ReferenceError: xyz is not defined (Not created in outer scope!)
```

#### 4. Parameters vs. Arguments

```javascript
// 'param1' & 'param2' are PARAMETERS (labels/identifiers in local function memory)
function add(param1, param2){
  return param1 + param2;
}

// 10 & 20 are ARGUMENTS (the actual values passed during invocation)
add(10, 20);
```

#### 5. First-Class Functions (First-Class Citizens)

In JavaScript, functions are treated as **first-class citizens**, meaning they can be handled just like any other value (numbers, strings, objects).

The ability to:

1. Assign functions to variables
2. Pass functions as arguments to other functions
3. Return functions from other functions

```javascript
// Passing and returning functions as values:
function greetCaller(fn){
  return function (){
    console.log("Caller wrapper:");
    fn();
  };
}

function sayHello(){
  console.log("Hello World!");
}

var run = greetCaller(sayHello);
run();
// Output:
// => "Caller wrapper:"
// => "Hello World!"
```

#### 🔑 Key Takeaways & Interview Gotchas

- **Function Statement == Function Declaration:** They are identical terms for `function name() {}`.
- **Hoisting Failure Mode:** Invoking a `var` function expression before its declaration throws a `TypeError: b is not a function`, because attempting to execute `undefined()` is an invalid type call. If declared with `let`/`const`, it throws a `ReferenceError` due to the Temporal Dead Zone (TDZ).
- **Named Function Expression Trap:** The inner name (`xyz`) is strictly scoped to the function's own body—calling `xyz()` from outer scopes will always throw `ReferenceError: xyz is not defined`.

```javascript
function xyz(){
  console.log("Inside xyz");
  console.log(xyz);
};
b = xyz;

b();   // => "Inside xyz", ƒ xyz() { ... }
xyz(); // => "Inside xyz", ƒ xyz() { ... } (WORKS fine!)
```

#### Why `xyz()` Works Here

You wrote a **Function Statement (Declaration)**, not a **Named Function Expression**:

- **Function Statement (`function xyz() { ... }`):**
  <p>
  The identifier `xyz` is registered directly in the **outer (enclosing) scope** during Phase 1 (Memory Creation Phase). Because it lives in the outer scope, you can call `xyz()` from anywhere in that scope.
  </p>

#### The Pattern That Actually Causes the `ReferenceError`

To get the behavior you were thinking of, the function must be assigned as a **Named Function Expression**:

```javascript
var b = function xyz(){
  console.log("Inside xyz");
  console.log(xyz); // ✅ Accessible inside its own local scope
};

b();   // => "Inside xyz"
xyz(); // ❌ ReferenceError: xyz is not defined
```

- **Why?** When you write `var b = function xyz()`, `b` is placed in the outer scope, but `xyz` is created **only inside the function's own local execution environment**. The outer scope has no identifier named `xyz`.
