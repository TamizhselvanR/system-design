# Practical TypeScript

> ← Back to [TypeScript cheat sheet](../typescript.md)

## TL;DR

- React: always type props with `interface`/`type`; type event handlers and hooks (`useState<T>`, `useRef<T>`).
- `tsconfig.json`: turn on `strict: true` (non-negotiable); also `noUncheckedIndexedAccess`.
- Common mistakes: overusing `any`, wrong assertions, ignoring `null`/`undefined`; fixes are listed in the file.
- Ends with a learning roadmap checklist.

**Contents**

- [TypeScript with React — Common Patterns](#typescript-with-react--common-patterns)
- [tsconfig.json — Essential Compiler Options](#tsconfigjson--essential-compiler-options)
- [Common TypeScript Mistakes & Fixes](#common-typescript-mistakes--fixes)

---

## TypeScript with React — Common Patterns

```ts
// ==================== COMPONENT PROPS ====================

// Define props using interface or type:
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary" | "danger"; // Optional with literal union
  disabled?: boolean;
  children?: React.ReactNode; // Accepts any renderable content
}

const Button: React.FC<ButtonProps> = ({ label, onClick, variant = "primary", disabled }) => {
  return (
    <button onClick={onClick} disabled={disabled} className={variant}>
      {label}
    </button>
  );
};

// ==================== EVENT TYPES ====================

const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};

const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};

const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  console.log("Clicked!");
};

// ==================== useState WITH TYPES ====================

const [count, setCount] = useState<number>(0);
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<string[]>([]);

// When initial value makes the type obvious, no annotation needed:
const [isOpen, setIsOpen] = useState(false); // TypeScript infers: boolean

// ==================== useRef WITH TYPES ====================

// DOM element ref (initialized to null):
const inputRef = useRef<HTMLInputElement>(null);

// Mutable value ref (not tied to DOM):
const countRef = useRef<number>(0);
countRef.current = 42; // ✅ Mutable

// ==================== GENERIC COMPONENTS ====================

// A component that works with ANY item type:
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}

function GenericList<T>({ items, renderItem }: ListProps<T>) {
  return <ul>{items.map((item, i) => <li key={i}>{renderItem(item)}</li>)}</ul>;
}

// Usage:
<GenericList
  items={["Apple", "Banana"]}
  renderItem={(item) => <span>{item.toUpperCase()}</span>} // TypeScript knows: item is string
/>;
```

#### 🔑 Key Takeaways

- **Always type your props** with `interface` or `type`.
- **React event types** follow the pattern: `React.[Event]Event<HTMLElement>`.
- **`useRef<T>(null)`** for DOM refs, **`useRef<T>(initialValue)`** for mutable values.
- **Generic components** let you build reusable UI with full type safety.

---

## tsconfig.json — Essential Compiler Options

```json
{
  "compilerOptions": {
    // ==================== TARGET & MODULE ====================
    "target": "ES2022",           // What JS version to compile down to
    "module": "ESNext",           // Module system: ESNext, CommonJS, ES2020
    "moduleResolution": "bundler", // How modules are resolved

    // ==================== STRICTNESS (Always enable these!) ====================
    "strict": true,               // Enables ALL strict checks below:
    //   "strictNullChecks": true,   — null/undefined are their own types
    //   "strictFunctionTypes": true — Stricter function type checking
    //   "noImplicitAny": true       — Error on implicit 'any' types
    //   "strictPropertyInitialization": true — Class properties must be initialized

    // ==================== TYPE CHECKING ====================
    "noUnusedLocals": true,       // Error on unused variables
    "noUnusedParameters": true,   // Error on unused function parameters
    "noFallthroughCasesInSwitch": true, // Error on switch fallthrough
    "noUncheckedIndexedAccess": true,   // arr[0] returns T | undefined

    // ==================== OUTPUT ====================
    "outDir": "./dist",           // Where compiled JS goes
    "declaration": true,          // Generate .d.ts files
    "sourceMap": true,            // Generate .map files for debugging

    // ==================== REACT (JSX) ====================
    "jsx": "react-jsx",           // Use React 17+ JSX transform
    //  "jsx": "react"             // Classic: requires 'import React' everywhere

    // ==================== PATHS & RESOLUTION ====================
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]          // Import alias: @/components/Button
    },
    "esModuleInterop": true,      // Allows default import from CommonJS modules
    "skipLibCheck": true          // Skip type checking .d.ts files (faster builds)
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

#### 🔑 Must-Know Settings

- **`strict: true`** — Non-negotiable. Always enable this. It catches the most bugs.
- **`noUncheckedIndexedAccess`** — Forces you to handle `undefined` when accessing array/object indices.
- **`jsx: "react-jsx"`** — Modern React: no need to `import React` in every file.

---

## Common TypeScript Mistakes & Fixes

```ts
// ❌ Mistake 1: Using 'any' instead of proper types
function process(data: any) {} // BAD
function process(data: unknown) {} // GOOD — forces type narrowing

// ❌ Mistake 2: Not handling null/undefined
const el = document.getElementById("app"); // HTMLElement | null
// el.className = "active"; // ❌ el might be null!
if (el) el.className = "active"; // ✅

// ❌ Mistake 3: Using type assertions instead of type guards
const val = someValue as string; // ❌ Dangerous — no runtime check
if (typeof someValue === "string") { /* ✅ Safe */ }

// ❌ Mistake 4: Not using discriminated unions for state
// BAD:
type State = { loading: boolean; data: string | null; error: string | null };
// GOOD (impossible invalid states):
type State =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: string }
  | { status: "error"; error: string };

// ❌ Mistake 5: Mutating readonly/const types
const config = { theme: "dark" } as const;
// config.theme = "light"; // ❌ Error
const newConfig = { ...config, theme: "light" as const }; // ✅ Create new object

// ❌ Mistake 6: Forgetting async function return types
async function fetchData(): Promise<User[]> { // ✅ Always annotate async returns
  const res = await fetch("/api/users");
  return res.json();
}
```

---

#### 🎯 Learning Roadmap Checklist

| # | **Topic** | **Status** |
| --- | --- | --- |
| 1 | Primitive Types & Annotations | ⬜ |
| 2 | Arrays & Tuples | ⬜ |
| 3 | Object Types & Type Aliases | ⬜ |
| 4 | Interfaces | ⬜ |
| 5 | Union & Literal Types | ⬜ |
| 6 | Type Narrowing & Guards | ⬜ |
| 7 | Generics | ⬜ |
| 8 | Utility Types | ⬜ |
| 9 | Enums | ⬜ |
| 10 | Type Assertions | ⬜ |
| 11 | Mapped & Conditional Types | ⬜ |
| 12 | TypeScript + React Patterns | ⬜ |
| 13 | Advanced Interview Patterns | ⬜ |
| 14 | tsconfig.json | ⬜ |
| 15 | Common Mistakes | ⬜ |
