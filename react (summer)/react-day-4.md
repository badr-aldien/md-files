---
marp: true
paginate: true
---

![w:260](../assets/iti-logo.png)

# React: Day 4

### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## 1. Why Do We Need Routing?

So far, our app has been a **single page**.

Real apps have multiple pages: `/`, `/products`, `/about`...

**React Router** lets us switch "pages" without ever reloading the browser.

---

## 2. Installing React Router

```bash
npm install react-router-dom
```

This gives us the tools to define routes and navigate between them entirely on the client side.

---

## 3. The Basic Setup

Two pieces: `createBrowserRouter` (defines the routes) and `RouterProvider` (renders them).

```jsx
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import App from "./App.jsx";
import Products from "./Products.jsx";

const router = createBrowserRouter([
  { path: "/", element: <App /> },
  { path: "/products", element: <Products /> },
]);
```

---

### Rendering the router

```jsx
import { createRoot } from "react-dom/client";

createRoot(document.getElementById("root")).render(
  <RouterProvider router={router} />,
);
```

Notice we're no longer rendering `<App />` directly — `RouterProvider` decides **which** component to render based on the current URL.

---

## 4. A Shared Layout

Most pages share things like a navbar. We don't want to repeat it in every component.

```jsx
// components/Layout.jsx
import { Outlet } from "react-router-dom";

function Layout() {
  return (
    <div>
      <nav>My Website</nav>
      <Outlet />
    </div>
  );
}

export default Layout;
```

`<Outlet />` is a placeholder — React Router renders the matching **child** route there.

---

### Nesting routes under the Layout

```jsx
const router = createBrowserRouter([
  {
    element: <Layout />,
    children: [
      { path: "/", element: <App /> },
      { path: "/products", element: <Products /> },
    ],
  },
]);
```

- `Layout` renders on **every** route
- Whichever `children` route matches the URL shows up inside its `<Outlet />`

---

## 5. Handling 404s

What if the URL matches nothing?

```jsx
const router = createBrowserRouter([
  {
    element: <Layout />,
    errorElement: (
      <div style={{ color: "red", fontSize: 48, marginTop: 100 }}>
        404! Not Found!
      </div>
    ),
    children: [
      { path: "/", element: <App /> },
      { path: "/products", element: <Products /> },
    ],
  },
]);
```

---

## 6. Navigating Between Pages

Inside the app, we don't use `<a>` — that still causes a full reload.

```jsx
import { Link } from "react-router-dom";

function Layout() {
  return (
    <div>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/products">Products</Link>
      </nav>
      <Outlet />
    </div>
  );
}
```

---

## 7. Dynamic Routing

What about a page per product, like `/products/1`, `/products/2`?

We don't want to write a route for every single id.

```jsx
const router = createBrowserRouter([
  {
    element: <Layout />,
    children: [
      { path: "/", element: <App /> },
      { path: "/products", element: <Products /> },
      { path: "/products/:id", element: <ProductDetails /> },
    ],
  },
]);
```

`:id` is a **placeholder** — it matches any value in that spot of the URL.

---

### Reading the param with useParams

```jsx
// ProductDetails.jsx
import { useParams } from "react-router-dom";

function ProductDetails() {
  const { id } = useParams();

  return <h1>Product #{id}</h1>;
}
```

Visiting `/products/7` renders `<h1>Product #7</h1>`.

---

### Linking to a dynamic route

```jsx
function Products() {
  const products = [
    { id: 1, name: "Keyboard" },
    { id: 2, name: "Mouse" },
  ];

  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>
          <Link to={`/products/${product.id}`}>{product.name}</Link>
        </li>
      ))}
    </ul>
  );
}
```

Combining `map()`, template strings, and `Link` — everything we've learned so far.

---

# It doesn't have to be perfect, it never will be

## **[badrsoliman.com](https://www.badrsoliman.com)**
