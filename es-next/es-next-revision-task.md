---
marp: true
paginate: true
---

# ES Next (Revision) - Task

### Student Grades

##### Badr Aldien Soliman

---

## The Scenario

Build a small grade report split across **3 files**.

Use: arrow functions, modules, spread, rest, `map` and `filter`.

- `data.js` → the students
- `utils.js` → the helper functions
- `main.js` → prints the results

---

## Setup

```text
student-grades/
├── index.html
├── data.js
├── utils.js
└── main.js
```

```html
<!-- index.html -->
<script type="module" src="main.js"></script>
```

> Modules don't work with a double-click. Use **Live Server** or `npx serve`, then check the browser console.

---

## Step 1: Data

**`data.js`** → export this array as a **named export**.

```javascript
export const students = [
  { id: 1, name: "Sara", grade: 92 },
  { id: 2, name: "Omar", grade: 58 },
  { id: 3, name: "Lina", grade: 75 },
  { id: 4, name: "Ali", grade: 40 },
];
```

---

## Step 2: Helpers

**`utils.js`**

1. Arrow function `isPassing(student)` → `true` if grade is `60` or more (one line).
2. Arrow function `average(...)` using **rest parameters**: `average(90, 80, 70)` → `80`.
3. Export both as **named exports**.
4. Arrow function `label(student)` → `"Sara (92)"`. Export it as the **default export**.

---

## Step 3: Main

**`main.js`** → import everything you need.

```javascript
import { students } from "./data.js";
import label, { isPassing, average } from "./utils.js";
```

---

## Step 4: filter and map

In `main.js`, print:

1. The students who **passed** (`filter`).
2. Only the **names** of all students (`map`).
3. The **labels** of the students who passed (`filter` + `map` + `label`).

---

## Step 5: Spread

1. Create `allStudents`: all of `students` plus `{ id: 5, name: "Nour", grade: 88 }`. Do **not** use `push`.
2. Create `updatedSara`: a copy of Sara's object with her grade changed to `95`. The original must stay untouched.

---

## Step 6: Rest + Spread

Print the class average by spreading the grades into `average`.

```javascript
const grades = students.map((s) => s.grade);
console.log(average(...grades));
```

---

## Expected Output

```text
Passed: Sara, Lina
Names: Sara, Omar, Lina, Ali
Labels: Sara (92), Lina (75)
Average: 66.25
```

---

## Bonus

- Remove "Omar" using `filter`, without changing the original array.
- Print only the students whose grade is **above the class average**.

---

## Checklist

- ✅ `type="module"` is in the script tag
- ✅ Every import path starts with `./` and ends with `.js`
- ✅ Opened through a server, not `file://`
- ✅ `students` is never changed directly (no `push`, no `students[0].grade = ...`)

---

# Now go break something, then fix it.

## **[badrsoliman.com](https://www.badrsoliman.com)**
