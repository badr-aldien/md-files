---
marp: true
paginate: true
---

![w:260](../assets/iti-logo.png)

# React: Day 2

### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## 1. Props

Yesterday our components were static — same output every time.

**Props** let a parent component pass data into a child component.

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

<Greeting name="Badr" />;
```

---

### Props are just an object

```jsx
function Greeting(props) {
  console.log(props); // { name: "Badr" }
  return <h1>Hello, {props.name}!</h1>;
}
```

We can destructure it right in the function parameters:

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

---

### Passing multiple props

```jsx
function ProfileCard({ name, job }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{job}</p>
    </div>
  );
}

<ProfileCard name="Sayeh" job="TA" />;
```

Same component, different data every time we use it.

---

## 2. useState

Props come from **outside**. But what about data a component needs to remember and change **itself**? That's **state**.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}
```

---

### Breaking it down

```jsx
const [count, setCount] = useState(0);
```

- `useState(0)` → starting value is `0`
- `count` → the current value
- `setCount` → the only way to update it

---

### Why not just change the variable directly?

```jsx
let count = 0;

function increase() {
  count = count + 1; // ❌ React never re-renders
}
```

React only re-renders the component when we call the **setter function**.
Changing a plain variable doesn't tell React anything happened.

```jsx
setCount(count + 1); // ✅ React knows to update the screen
```

---

## 3. Ternary Dynamic Values

Sometimes what we render depends on a condition. `if` statements don't work inside `{}`, but a **ternary** does.

```jsx
function StatusLabel({ isOnline }) {
  return <p>{isOnline ? "Online 🟢" : "Offline 🔴"}</p>;
}
```

`condition ? valueIfTrue : valueIfFalse`

---

### Combined with state

```jsx
function LoginButton() {
  const [loggedIn, setLoggedIn] = useState(false);

  return (
    <button onClick={() => setLoggedIn(!loggedIn)}>
      {loggedIn ? "Log Out" : "Log In"}
    </button>
  );
}
```

Clicking flips the state, and the ternary decides what text shows.

---

## 4. Reusing Components with map()

Say we have a list of tasks, and a `Card` component for one task.

```jsx
function Card({ text, priority, completed }) {
  return (
    <div className="card">
      <h3>{text}</h3>
      <p>Priority: {priority}</p>
      <p>{completed ? "✅ Done" : "⏳ Pending"}</p>
    </div>
  );
}
```

We don't want to write `<Card />` by hand for every single task.

---

### Rendering a list

```jsx
const tasks = [
  { id: 1, text: "Review pull requests", priority: "High", completed: false },
  {
    id: 2,
    text: "Prepare lecture slides",
    priority: "Medium",
    completed: true,
  },
];

function App() {
  return (
    <div>
      {tasks.map(task => (
        <Card
          key={task.id}
          text={task.text}
          priority={task.priority}
          completed={task.completed}
        />
      ))}
    </div>
  );
}
```

---

### Why the `key` prop?

```jsx
<Card key={task.id} text={task.text} priority={task.priority} />
```

- React uses `key` to tell items in a list apart
- Helps React know what changed, was added, or removed
- Should be something **unique and stable** (like an id) — not the array index if the list can change

---

## 5. Simple Forms

Input fields have their own value. We connect them to state so React is in control — this is called a **controlled input**.

```jsx
function NameForm() {
  const [name, setName] = useState("");

  return <input value={name} onChange={e => setName(e.target.value)} />;
}
```

---

### Breaking it down

- `value={name}` → the input always shows what's in state
- `onChange` → fires on every keystroke
- `e.target.value` → the current text inside the input

Without `onChange`, the input would be **read-only** — state never updates.

---

### Handling submit

```jsx
function NameForm() {
  const [name, setName] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    console.log("Submitted:", name);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={e => setName(e.target.value)} />
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

### Why `e.preventDefault()`?

By default, submitting a `<form>` **reloads the page**.

```jsx
function handleSubmit(e) {
  e.preventDefault(); // stops the reload
  console.log("Submitted:", name);
}
```

We want React to handle the submission ourselves, not the browser.

---

# Props are what you are given, state is what you remember 🧠

## **[badrsoliman.com](https://www.badrsoliman.com)**
