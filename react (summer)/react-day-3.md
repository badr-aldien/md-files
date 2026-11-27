---
marp: true
paginate: true
---

![w:260](../assets/iti-logo.png)

# React: Day 3

### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## 1. useEffect

Sometimes a component needs to do something **outside** of just rendering — call an API, start a timer, log something.

That's called a **side effect**.

```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Component rendered!");
  });

  return <h1>Hello</h1>;
}
```

The function inside `useEffect` runs **after** the component renders.

---

## The Dependency Array

`useEffect` takes a second argument — an array that controls **when** it runs.

```jsx
useEffect(() => {
  console.log("runs on every render");
});

useEffect(() => {
  console.log("runs only once, on mount");
}, []);

useEffect(() => {
  console.log("runs once, then again whenever count changes");
}, [count]);
```

---

### Why does this matter?

```jsx
const [count, setCount] = useState(0);

useEffect(() => {
  console.log("Count changed to", count);
}, [count]);
```

- No array → runs after **every** render (rarely what you want)
- `[]` → runs **once**, when the component first appears
- `[count]` → runs once, and again **only** when `count` changes

---

## 2. Fetching Data

```jsx
function App() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => res.json())
      .then(data => setUsers(data));
  }, []);

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

### Why the empty `[]`?

```jsx
useEffect(() => {
  fetch("...")
    .then(res => res.json())
    .then(data => setUsers(data));
}, []);
```

We only want to fetch the data **once**, when the page loads.

Without `[]`, `setUsers` would trigger a re-render, which would run the effect again, which fetches again... forever. ♾️

---

### A quick note on `async`

```jsx
useEffect(() => {
  async function loadUsers() {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    const data = await res.json();
    setUsers(data);
  }

  loadUsers();
}, []);
```

The function passed to `useEffect` can't be `async` directly — so we define an `async` function **inside** it and call it right away.

---

## 3. Bootstrap

A CSS framework — pre-built classes for common UI pieces (buttons, grids, cards, spacing).

```bash
npm install bootstrap
```

```jsx
// main.jsx
import "bootstrap/dist/css/bootstrap.min.css";
```

One import, and every Bootstrap class becomes available across the app.

---

### Using Bootstrap classes

```jsx
function App() {
  return (
    <div className="container">
      <button className="btn btn-primary">Click me</button>
      <div className="row">
        <div className="col">Left</div>
        <div className="col">Right</div>
      </div>
    </div>
  );
}
```

Same `className` we already know — just classes someone else already wrote the CSS for.

---

## 4. React Icons

A library that gives us popular icon sets as ready-to-use React components.

```bash
npm install react-icons
```

```jsx
import { FaHeart } from "react-icons/fa";

function App() {
  return <FaHeart />;
}
```

---

### Styling icons

Icons behave like any other component — we can size and color them with props or CSS.

```jsx
import { FaHeart } from "react-icons/fa";

function App() {
  return <FaHeart size={40} color="red" />;
}
```

```jsx
<button className="btn btn-primary">
  <FaHeart /> Like
</button>
```

Mixing Bootstrap classes and React Icons together is a very common combo.

---

# Render first, fetch later: that is useEffect ⏳

## **[badrsoliman.com](https://www.badrsoliman.com)**
