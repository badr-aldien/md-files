---
marp: true
paginate: true
---

![w:260](../assets/iti-logo.png)

# ES Next (Revision)

### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## Why This Revision?

Seven JavaScript features you will use **all the time** in modern JS.

```javascript
import greet from "./greet.js";

const copy = { ...user };
const list = products.map((p) => p.name);
```

- Arrow functions `=>`
- `import` / `export`
- Spread `...` and rest `...`
- `map` and `filter`

---

## 1. Arrow Functions

A shorter way to write functions.

```javascript
// Traditional
function add(a, b) {
  return a + b;
}

// Arrow
const add = (a, b) => {
  return a + b;
};
```

---

### Implicit Return

No `{ }` means the value is returned automatically.

```javascript
const add = (a, b) => a + b;

const double = (n) => n * 2;
const greet = (name) => `Hello, ${name}!`;
const sayHi = () => "Hi!"; // no parameters → empty ( )
```

---

### Returning an Object

Wrap the object in `( )`, otherwise `{ }` is read as the function body.

```javascript
// ❌ Returns undefined
const makeUser = (name) => { name: name };

// ✅ Returns { name: "Badr" }
const makeUser = (name) => ({ name: name });
```

---

### Arrows as Callbacks

The most common place you will see them.

```javascript
const nums = [1, 2, 3];

nums.map((n) => n * 2);
nums.filter((n) => n > 1);
nums.forEach((n) => console.log(n));
```

---

## 2. Modules: export & import

A **module** is a file that shares code with other files.

- `export` → the file **shares** something.
- `import` → another file **takes** it.

---

### Named Export & Import

```javascript
// utils.js
export const add = (a, b) => a + b;
export const sub = (a, b) => a - b;
```

```javascript
// main.js
import { add, sub } from "./utils.js";
```

- A file can have **many** named exports.
- Names inside `{ }` must **match**.

---

### Default Export & Import

```javascript
// greet.js
const greet = (name) => `Hello, ${name}!`;

export default greet;
```

```javascript
// main.js
import greet from "./greet.js"; // no { }, any name works
```

- A file can have **only one** default export.
- Use it for the "main thing" the file offers.

---

### Named vs Default

|                   | Named      | Default  |
| ----------------- | ---------- | -------- |
| Per file          | Many       | One      |
| Import with `{ }` | ✅ Yes     | ❌ No    |
| Import name       | Must match | Any name |

---

### More Ways to Import

```javascript
// Rename with `as`
import { add as plus } from "./utils.js";

// Everything in one object
import * as utils from "./utils.js";
utils.add(1, 2);

// Default + named together
import greet, { shout } from "./greet.js";
```

> `'./greet.js'` → your own file (relative path).
> `'lodash'` → a package from `node_modules`.

---

## 3. Spread Operator

**Unpacks** the items of an array or object.

### Arrays

```javascript
const a = [1, 2];
const b = [3, 4];

const copy = [...a]; // [1, 2]
const merged = [...a, ...b]; // [1, 2, 3, 4]
const more = [...a, 99]; // [1, 2, 99]
```

---

### Objects

```javascript
const user = { name: "Badr", age: 30 };

const copy = { ...user };
const older = { ...user, age: 31 };
```

- Later values **override** earlier ones.
- `older` → `{ name: 'Badr', age: 31 }`

---

### Why Avoid Mutation?

Changing the original data can cause hidden bugs. Make a new copy instead.

```javascript
const products = [{ id: 1, name: "Phone" }];

// ❌ Mutates the original
products.push({ id: 2, name: "Laptop" });

// ✅ Creates a new array
const updated = [...products, { id: 2, name: "Laptop" }];
```

---

## 4. Rest Parameter

**Packs** many values into one array.

```javascript
function sum(...numbers) {
  return numbers.reduce((acc, n) => acc + n, 0);
}

sum(1, 2, 3); // 6
```

- `...numbers` → `[1, 2, 3]`
- It must be the **last** parameter.

---

### Spread vs Rest

Same `...`, opposite jobs.

|         | Spread            | Rest                      |
| ------- | ----------------- | ------------------------- |
| Does    | Unpacks           | Packs                     |
| Used in | Calls, `[]`, `{}` | Parameters, destructuring |
| Example | `[...a, 4]`       | `(...args) => {}`         |

---

### Rest in Destructuring

```javascript
const [first, ...others] = [1, 2, 3, 4];
// first = 1, others = [2, 3, 4]

const { name, ...rest } = { name: "Badr", age: 30, city: "Cairo" };
// name = 'Badr', rest = { age: 30, city: 'Cairo' }
```

---

## 5. map()

Transforms **every item** and returns a **new array** of the same length.

```javascript
const nums = [1, 2, 3];

const doubled = nums.map((n) => n * 2);

console.log(doubled); // [2, 4, 6]
console.log(nums); // [1, 2, 3] ← untouched
```

---

### map() with Objects

```javascript
const products = [
  { id: 1, name: "Phone", price: 500 },
  { id: 2, name: "Laptop", price: 1200 },
  { id: 3, name: "Mouse", price: 20 },
];

const names = products.map((p) => p.name);
// ['Phone', 'Laptop', 'Mouse']
```

---

## 6. filter()

Keeps only the items that **pass a test** and returns a **new array**.

```javascript
const nums = [1, 2, 3, 4, 5, 6];

const even = nums.filter((n) => n % 2 === 0);

console.log(even); // [2, 4, 6]
```

- The callback returns `true` → keep. `false` → drop.

---

### filter() with Objects

```javascript
const cheap = products.filter((p) => p.price < 600);
// Phone, Mouse

// Remove one item
const withoutLaptop = products.filter((p) => p.id !== 2);
```

---

### Chaining Everything

```javascript
const cheapNames = products.filter((p) => p.price < 600).map((p) => p.name);
// ['Phone', 'Mouse']

// Add a new product without mutating
const next = [...products, { id: 4, name: "Screen", price: 300 }];
```

---

# Don't mutate it, copy it. 🌱

## **[badrsoliman.com](https://www.badrsoliman.com)**
