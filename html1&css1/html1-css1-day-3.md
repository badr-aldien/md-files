---
marp: true
paginate: true
---

# CSS - Day 3

### Badr Aldien Soliman

---

## 1. What is CSS?

CSS stands for **Cascading Style Sheets**. It controls the **look and feel** of your HTML elements.

- Colors, fonts, sizes, spacing.
- Layouts and positioning.
- Animations and effects.

CSS separates **content** (HTML) from **presentation** (CSS).

---

## 2. Three Ways to Add CSS

### Inline CSS

Apply styles directly to an element:

```html
<p style="color: red; font-size: 18px;">Red text</p>
```

---

### Internal CSS

Write styles in the `<head>` using `<style>`:

```html
<head>
  <style>
    p {
      color: blue;
    }
  </style>
</head>
```

### External CSS

Link a separate `.css` file:

```html
<link rel="stylesheet" href="styles.css" />
```

---

## 3. CSS Selectors

### Element Selector

Targets all elements of a type:

```css
p {
  color: green;
}
```

---

### Class Selector

Targets elements with a specific class:

```css
.highlight {
  background-color: yellow;
}
```

```html
<p class="highlight">This is highlighted.</p>
```

---

### ID Selector

Targets a single element with a specific ID:

```css
#header {
  font-size: 32px;
}
```

```html
<h1 id="header">Main Title</h1>
```

---

## 4. Common Properties: Text

```css
p {
  color: red; /* Text color */
  font-size: 18px; /* Text size */
  font-family: Arial; /* Font type */
  font-weight: bold; /* Bold, normal */
  text-align: center; /* center, left, right */
}
```

---

## 5. Common Properties: Box & Spacing

```css
div {
  width: 200px; /* Element width */
  height: 100px; /* Element height */
  background-color: blue; /* Background color */

  margin: 10px; /* Space outside the element */
  padding: 15px; /* Space inside the element */
  border: 2px solid black; /* Border around element */
}
```

---

## 6. The Box Model

Every element has:

```
┌─────────────────────────┐
│   Margin (outside)      │
│  ┌──────────────────┐   │
│  │ Border (frame)   │   │
│  │ ┌──────────────┐ │   │
│  │ │  Padding     │ │   │
│  │ │ ┌──────────┐ │ │   │
│  │ │ │ Content  │ │ │   │
│  │ │ └──────────┘ │ │   │
│  │ └──────────────┘ │   │
│  └──────────────────┘   │
└─────────────────────────┘
```

---

## 7. Box Model in CSS

```css
div {
  width: 100px; /* Content width */
  padding: 10px; /* Inside space */
  border: 5px solid gray; /* Border */
  margin: 20px; /* Outside space */
}
```

---

## 8. Display Property

Controls how an element is laid out:

- **`block`**: Takes full width, starts on new line (`<div>`, `<p>`).
- **`inline`**: Only takes needed width, flows with text (`<span>`, `<a>`).
- **`inline-block`**: Flows with text but can have width/height.

```css
span {
  display: block;
} /* Makes span act like a div */
div {
  display: inline;
} /* Makes div flow like text */
```

---

## 9. Colors

```css
p {
  color: red; /* Named color */
  background-color: #3498db; /* Hex color */
  border-color: rgb(255, 0, 0); /* RGB */
}
```

Common colors: `red`, `blue`, `green`, `black`, `white`, `gray`, `yellow`, etc.

---

# HTML is the skeleton, CSS is the wardrobe 👗

## **[badrsoliman.com](https://www.badrsoliman.com)**
