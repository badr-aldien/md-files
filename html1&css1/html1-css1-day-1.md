---
marp: true
paginate: true
---

# HTML - Day 1

### Badr Aldien Soliman

---

## 1. How to Create an HTML File

- Open a text editor (e.g., VS Code, Notepad++).
- Save the file with the extension `.html`.
- Example: `index.html`.

### Why `index.html`?
- Web servers look for `index.html` as the default homepage.
- It's the first page visitors see.

---

## 2. Basic HTML Structure

Every HTML page has a similar structure:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My First Page</title>
</head>
<body>
  <h1>Hello, World!</h1>
</body>
</html>
```

---

### Structure Explained

- `<!DOCTYPE html>`: Tells the browser what version of HTML to expect.
- `<html>`: Wraps all content on the page.
- `<head>`: Contains information about the page (title, metadata).
- `<body>`: Contains what users see.

---

## 3. What Are Tags?

Tags define elements in HTML. Most tags come in pairs:

```html
<tagname>Content</tagname>
```

Example:

```html
<p>This is a paragraph.</p>
```

---

## 4. Headings `<h1>` to `<h6>`

Used for titles and subtitles:

```html
<h1>Main Title</h1>
<h2>Subtitle</h2>
<h3>Smaller Heading</h3>
```

`<h1>` is the biggest, `<h6>` is the smallest.

---

## 5. Line Breaks and Horizontal Rules

```html
<p>This is line one.<br />This is line two.</p>
<hr />
<p>Content after a horizontal line.</p>
```

- `<br>`: Creates a line break.
- `<hr>`: Inserts a horizontal line.

---

## 6. Tooltip (`title` Attribute)

```html
<p title="This is a tooltip">Hover over me!</p>
```

---

## 7. Hyperlinks `<a>`

```html
<a href="https://example.com">Visit Example</a>
```

- `href`: URL to visit.

---

## 8. Images `<img>` and `alt`

```html
<img src="image.jpg" alt="Description of image" />
```

- `src`: Path to the image.
- `alt`: Shown if the image can't load (and for accessibility).

---

## 9. Text Formatting

```html
<b>Bold</b>
<i>Italic</i>
<small>Smaller Text</small>
<sub>Subscript</sub> (H<sub>2</sub>O)
<sup>Superscript</sup> (X<sup>2</sup>)
<ins>Inserted</ins>
<del>Deleted</del>
```

---

## 10. Lists

### Unordered List `<ul>`

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
```

---

### Ordered List `<ol>`

```html
<ol>
  <li>First</li>
  <li>Second</li>
</ol>
```

---

### Ordered List with Type

```html
<ol type="A">
  <li>Option A</li>
  <li>Option B</li>
</ol>

<ol type="i">
  <li>Roman 1</li>
  <li>Roman 2</li>
</ol>
```

---

## 11. Your First Complete Web Page

```html
<!DOCTYPE html>
<html>
<head>
  <title>My First HTML Page</title>
</head>
<body>
  <h1>Welcome to My Page</h1>
  <p>This is my first web page!</p>
  <a href="https://example.com">Visit Example</a>
  <hr />
  <img src="image.jpg" alt="Example Image" />
  <ul>
    <li>Learning HTML</li>
    <li>Having Fun</li>
  </ul>
</body>
</html>
```

---

## Key HTML Terms Review

- **Tag**: A markup keyword that defines an element (e.g., `<p>`, `<h1>`).
- **Element**: An opening tag, its content, and its closing tag together.
- **Attribute**: Extra info added inside a tag (e.g., `href`, `src`, `alt`, `title`).
- **Self-closing tag**: A tag with no content, like `<br />` and `<hr />`.
- **Nesting**: Placing one element inside another (e.g., `<li>` inside `<ul>`).

---

# Every website starts with a tag and an idea 🏷️

## **[badrsoliman.com](https://www.badrsoliman.com)**
