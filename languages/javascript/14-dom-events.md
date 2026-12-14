# DOM Events

> ← Back to [JavaScript cheat sheet](../javascript.md)

## TL;DR

- Events travel in 3 phases: **capture** (down) → **target** → **bubble** (up). Listeners use bubbling by default.
- Third arg `true` / `{ capture: true }` listens during capture.
- `stopPropagation()` stops travel; `stopImmediatePropagation()` also blocks other listeners on the same element.
- `e.target` = element actually clicked; `e.currentTarget` = element the listener is attached to.
- **Event delegation**: one listener on the parent handles many children (including ones added later).

---

---

## Event Bubbling, Capturing (Trickling) & Event Delegation

### 1. The 3 Phases of DOM Event Propagation

When an event (like a `click`) occurs on a nested element, the browser does not just trigger the listener on that element alone. It propagates through three distinct phases:

```javascript
               | |  1. CAPTURING (TRICKLING) PHASE
               | |     window -> document -> <html> -> <body> -> <div#parent>
               v |
+-------------------------------------------------------------+
|  2. TARGET PHASE (e.target: the actual element clicked)     |
+-------------------------------------------------------------+
               ^ |
               | |  3. BUBBLING PHASE
               | |     <button#btn> -> <div#parent> -> <body> -> <html> -> window
```

1. **Capturing (Trickling) Phase:** The event travels down from `window` through ancestors to the target.
2. **Target Phase:** The event arrives at the innermost element that was clicked (`e.target`).
3. **Bubbling Phase:** The event bubbles back up from the target to `window`.

### 2. Event Bubbling vs. Capturing in Code

The 3rd argument of `addEventListener` is `useCapture` (a boolean, defaults to `false`):

- `false` (Default): Listens during the **Bubbling phase** (bottom $\to$ top).
- `true`: Listens during the **Capturing phase** (top $\to$ bottom).

```html
<div id="grandparent">
  <div id="parent">
    <button id="child">Click Me</button>
  </div>
</div>
```

#### A. Bubbling Mode (Default: `false`)

```javascript
document.querySelector("#grandparent").addEventListener("click", () => {
  console.log("Grandparent Clicked!");
}, false);

document.querySelector("#parent").addEventListener("click", () => {
  console.log("Parent Clicked!");
}, false);

document.querySelector("#child").addEventListener("click", () => {
  console.log("Child Clicked!");
}, false);

// Clicking #child prints bottom-up:
// => "Child Clicked!"
// => "Parent Clicked!"
// => "Grandparent Clicked!"
```

#### B. Capturing Mode (`true`)

```javascript
document.querySelector("#grandparent").addEventListener("click", () => {
  console.log("Grandparent Clicked!");
}, true);

document.querySelector("#parent").addEventListener("click", () => {
  console.log("Parent Clicked!");
}, true);

document.querySelector("#child").addEventListener("click", () => {
  console.log("Child Clicked!");
}, true);

// Clicking #child prints top-down (trickling):
// => "Grandparent Clicked!"
// => "Parent Clicked!"
// => "Child Clicked!"
```

### 3. Controlling Propagation: `stopPropagation()` vs. `stopImmediatePropagation()`

#### `e.stopPropagation()`

Halts event travel up or down the DOM hierarchy. Siblings attached to the **same** element still fire.

```javascript
document.querySelector("#child").addEventListener("click", (e) => {
  e.stopPropagation(); // Stops bubbling here!
  console.log("Child Clicked!");
});

// Clicking #child will NOT trigger #parent or #grandparent.
```

#### `e.stopImmediatePropagation()`

Halts propagation to ancestors **AND** prevents any other listeners registered on the **exact same element** from running.

```javascript
const btn = document.querySelector("#child");

btn.addEventListener("click", (e) => {
  e.stopImmediatePropagation();
  console.log("First listener executed");
});

btn.addEventListener("click", () => {
  console.log("Second listener executed"); // ❌ Will NOT run!
});
```

### 4. `target` vs. `currentTarget`

- **`e.target`:** The **actual element clicked** (where the event originated).
- **`e.currentTarget`:** The element **where the listener is attached** (equal to `this` in standard functions).

```javascript
document.querySelector("#parent").addEventListener("click", (e) => {
  console.log("Target:", e.target.id);               // "child" (what you clicked)
  console.log("CurrentTarget:", e.currentTarget.id); // "parent" (who caught it)
});
```

### 5. Event Delegation

Instead of attaching individual event listeners to hundreds of child elements, attach a **single listener to their common parent** and inspect `e.target`.

#### Practical Example: Dynamic List or Table

```html
<ul id="category-list">
  <li id="laptops">Laptops</li>
  <li id="phones">Phones</li>
  <li id="tablets">Tablets</li>
</ul>
```

```javascript
// ✅ Single listener handles all current AND future children:
document.querySelector("#category-list").addEventListener("click", (e) => {
  // Guard clause: ensure click was on an <li>
  if (e.target && e.target.nodeName === "LI") {
    console.log(`Navigating to /category/${e.target.id}`);
  }
});
```

#### Why Event Delegation Matters

1. **Memory Optimization:** 1 listener on the parent instead of 1,000 listeners on list items.
2. **Dynamic Elements:** Automatically works for items added to the DOM after page load (e.g., infinite scrolling, dynamic API rendering).
3. **Fewer DOM References:** Less cleanup overhead, reducing memory leak risks.

#### 🔑 Key Takeaways & Interview Gotchas

- **Default Phase:** `addEventListener` listens in the **bubbling** phase unless explicitly passed `{ capture: true }` or `true`.
- **Events That Do Not Bubble:** Not all DOM events bubble! `focus`, `blur`, `mouseenter`, `mouseleave`, `load`, and `unload` **do not bubble**. (Use `focusin` / `focusout` if bubbling is required).
- **React's SyntheticEvent Architecture:** React uses event delegation under the hood. In React 17+, React attaches root listeners to the **root DOM container (`#root`)**, intercepting bubbled events and dispatching synthetic events across components.
