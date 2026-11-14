---
marp: true
paginate: true
---

![w:260](../assets/iti-logo.png)

# JavaScript - Revision

### Core Fundamentals

##### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## 1. Variables

Declare variables using `let` (can change) or `const` (fixed).

```js
let age = 20;
age = 21; // ✅ allowed

const country = "Egypt";
country = "Qatar"; // ❌ TypeError
```

- Prefer `const`. Use `let` only when the value must change.
- Avoid `var`.

---

## 2. Data Types

```js
let name = "Ali"; // string
let age = 20; // number
let isStudent = true; // boolean
let nothing = null; // empty on purpose
let notSet; // undefined

console.log(typeof name); // string
```

---

### Template Strings

Use backticks and `${ }` to put values inside text.

```js
let name = "Ali";
let age = 20;

// ❌ Old way
console.log("Hello " + name + ", you are " + age);

// ✅ Template string
console.log(`Hello ${name}, you are ${age}`);
```

---

## 3. Functions

Functions group code into **reusable** blocks.

```js
function multiply(a, b) {
  return a * b;
}

let result = multiply(3, 4);
console.log(result); // 12
```

- `a`, `b` → **parameters**
- `3`, `4` → **arguments**
- `return` → sends the value back

---

### Default Parameters

```js
function greet(name = "Guest") {
  return `Hello, ${name}!`;
}

greet(); // "Hello, Guest!"
greet("Ali"); // "Hello, Ali!"
```

---

## 4. Conditions

```js
let score = 75;

if (score >= 90) {
  console.log("Excellent");
} else if (score >= 60) {
  console.log("Pass");
} else {
  console.log("Fail");
}
```

---

### Comparison & Logical Operators

```js
5 === 5; // true  (same value AND type)
5 === "5"; // false
5 == "5"; // true  ❌ avoid, it converts types

age >= 18 && hasId; // AND → both must be true
isAdmin || isOwner; // OR → at least one true
!isLoggedIn; // NOT → flips the value
```

> Always use `===` and `!==`.

---

### Ternary Operator

A one-line `if / else`.

```js
let age = 20;

const status = age >= 18 ? "Adult" : "Minor";
// condition ? valueIfTrue : valueIfFalse
```

---

## 5. Loops

```js
// for: when you know how many times
for (let i = 0; i < 3; i++) {
  console.log(i); // 0, 1, 2
}

// while: when you loop until a condition changes
let count = 3;
while (count > 0) {
  console.log(count); // 3, 2, 1
  count--;
}
```

---

## 6. Objects

A collection of **key-value pairs**.

```js
const user = {
  name: "Ahmed",
  age: 30,
  address: { city: "Qena" },
};
```

---

### Working with Objects

```js
user.name; // dot notation → "Ahmed"
user["age"]; // bracket notation → 30
user.address.city; // nested → "Qena"

user.name = "Omar"; // update
user.job = "Developer"; // add
delete user.age; // remove
```

---

## 7. Arrays

An **ordered list** of values. Index starts at `0`.

```js
const fruits = ["Apple", "Banana", "Mango"];

fruits[0]; // "Apple"
fruits.length; // 3
```

---

### Adding & Removing

```js
fruits.push("Grapes"); // add to the end
fruits.pop(); // remove from the end
fruits.unshift("Kiwi"); // add to the start
fruits.shift(); // remove from the start
```

---

### Looping Through an Array

```js
const colors = ["red", "green", "blue"];

for (let i = 0; i < colors.length; i++) {
  console.log(colors[i]);
}

// Shorter
for (const color of colors) {
  console.log(color);
}
```

---

## 8. Strings

```js
const text = "Hello World";

text.length; // 11
text.toUpperCase(); // "HELLO WORLD"
text.includes("World"); // true
text.slice(0, 5); // "Hello"
text.replace("World", "JS"); // "Hello JS"
```

---

# console.log("You've got this");

## **[badrsoliman.com](https://www.badrsoliman.com)**
