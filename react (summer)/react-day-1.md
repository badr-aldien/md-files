---
marp: true
paginate: true
---

![w:260](../assets/iti-logo.png)

# React: Day 1

### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## 1. Creating a React App with Vite

```bash
npm create vite@latest my-app
```

- Choose **React**
- Choose **JavaScript**

```bash
cd my-app
npm install
npm run dev
```

`npm run dev` starts a local server so we can see our app in the browser.

---

## 2. The Starting Files

- **`index.html`** — the single HTML page our whole app lives in
- **`main.jsx`** — the entry point, it renders `<App />` into `index.html`
- **`App.jsx`** — our first (and root) component

```html
<div id="root"></div>
```

React takes over this empty `<div>` and fills it with our components.

---

### `package.json` & `node_modules`

- **`package.json`** — lists our project's dependencies and scripts
- **`node_modules`** — where those dependencies actually get installed

We won't go deep into these yet, just know they exist.

---

### Let's break it on purpose

1. Delete the `node_modules` folder
2. Run `npm run dev`

It fails ❌ — our code depends on packages living inside `node_modules`.

```bash
npm install
```

This reads `package.json` and reinstalls everything. Now it works again.

---

## 3. React Components

A **component** is just a function that returns something that looks like HTML.

```jsx
function App() {
  return <h1>Hello World</h1>;
}

export default App;
```

- The name **must start with a Capital letter** (`App`, not `app`)
- We always **export** our component so other files can use it

---

### Wait, that's not quite HTML...

That syntax is called **JSX**. It looks like HTML, but it's JavaScript underneath.

```jsx
function App() {
  return <div className="container">Hello</div>;
}
```

Notice **`className`**, not `class`.

`class` is a reserved word in JavaScript, so React uses `className` instead.

---

### Proof: inspect the page

If you open dev tools and inspect the rendered page, you'll see plain HTML:

```html
<div class="container">Hello</div>
```

`className` in our code → `class` in the actual HTML. React converts it for us.

---

## 4. Dynamic Values

Let's clean up `App.jsx` and start fresh.

```jsx
function App() {
  const name = "Badr";

  return <h1>Hello {name}</h1>;
}
```

Anything inside `{}` is regular JavaScript.

---

### Why can't we render objects?

```jsx
const user = { name: "Badr", age: 30 };

return <h1>{user}</h1>; // ❌ Error
```

React doesn't know how to turn an object into text on the screen.
We need to pick a specific value out of it:

```jsx
return <h1>{user.name}</h1>; // ✅ Works
```

---

### You don't need a variable at all

```jsx
return <h1>{2 + 2}</h1>; // 4

return <h1>{"Hello " + "World"}</h1>;
```

Anything that goes between `{}` is just evaluated as JavaScript.

---

## 5. Using Variables as Attribute Values

Attributes can also take dynamic values with `{}`:

```jsx
function App() {
  const imageUrl = "https://placekitten.com/200/200";

  return <img src={imageUrl} alt="A cat" />;
}
```

No quotes around `{imageUrl}` — quotes are for plain text, `{}` is for JS values.

---

## 6. Multiple Components

`App.jsx` is our **root component** — it holds everything else.

```jsx
// Navbar.jsx
function Navbar() {
  return <nav>My Website</nav>;
}

export default Navbar;
```

---

```jsx
// App.jsx
import Navbar from "./Navbar";

function App() {
  return (
    <div>
      <Navbar />
    </div>
  );
}
```

---

### Self-closing vs opening-closing tags

```jsx
<Navbar />
```

```jsx
<Navbar>
  <p>Some content inside</p>
</Navbar>
```

- No content inside → self-closing (`<Navbar />`)
- Content inside → opening and closing tags

---

## 7. Styling (CSS)

```jsx
// App.jsx
import "./App.css";
```

Whatever is in `App.css` gets injected into the `<head>` of the page as a `<style>` tag — for **every** page render.

---

### `index.css` vs `App.css`

- **`index.css`** — imported in `main.jsx`, meant for global/base styles (resets, fonts, body)
- **`App.css`** — imported in `App.jsx`, meant for the App component's own styles

Both end up as plain global CSS in the `<head>` — there's no real isolation between them by default.

---

### Inline styling

```jsx
function App() {
  return <h1 style={{ color: "red" }}>Hello</h1>;
}
```

- Outer `{}` → "this is a JS value"
- Inner `{}` → a JavaScript **object** of CSS properties

```jsx
const headingStyle = { color: "red", fontSize: "20px" };

<h1 style={headingStyle}>Hello</h1>;
```

---

## 8. Click Events

```jsx
function App() {
  function handleClick() {
    console.log("Button clicked!");
  }

  return <button onClick={handleClick}>Click me</button>;
}
```

We pass a **reference** to the function, `handleClick`, not `handleClick()`.

---

### Why not `handleClick()`?

```jsx
<button onClick={handleClick()}>Click me</button> // ❌
```

This **calls** the function immediately while rendering, not when clicked.

```jsx
<button onClick={handleClick}>Click me</button> // ✅
```

This just hands React the function to call **later**, on click.

---

### Passing arguments

```jsx
function handleClick(name) {
  console.log("Hello " + name);
}

<button onClick={() => handleClick("Badr")}>Click me</button>;
```

We wrap it in an arrow function so it only runs on click.

---

### The event object

```jsx
function handleClick(event) {
  console.log(event);
  console.log(event.target);
}

<button onClick={handleClick}>Click me</button>;
```

React automatically passes an **event object** with details about the click.

---

# Every app is components all the way down 🧱

## **[badrsoliman.com](https://www.badrsoliman.com)**
