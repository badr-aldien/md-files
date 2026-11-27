---
marp: true
paginate: true
---

# HTML - Day 2

### Badr Aldien Soliman

---

## 1. HTML Comments

Comments are notes in your code that the browser ignores. Useful for leaving reminders or disabling code temporarily.

```html
<!-- This is a comment, it won't be shown on the page -->
<p>This paragraph is visible.</p>
```

---

## 2. Character Entities

Some characters (like `<` or `>`) have special meaning in HTML, so they need a special code to be displayed.

| Entity   | Renders As | Meaning            |
| -------- | ---------- | ------------------ |
| `&lt;`   | `<`        | Less than          |
| `&gt;`   | `>`        | Greater than       |
| `&amp;`  | `&`        | Ampersand          |
| `&nbsp;` | (space)    | Non-breaking space |
| `&copy;` | `©`        | Copyright          |

---

## 3. `<div>` and `<span>`

Generic containers used to group content, mainly for organizing a page.

- `<div>`: A **block-level** container (starts on a new line).
- `<span>`: An **inline** container (stays in the flow of text).

```html
<div><span>This text</span> is inside a span, inside a div.</div>
```

---

## 4. Tables: Basic Structure

Tables organize data into rows and columns.

```html
<table border="1">
  <tr>
    <th>Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>20</td>
  </tr>
</table>
```

---

- `<table>`: Wraps the whole table.
- `<tr>`: Table row.
- `<th>`: Header cell (bold, centered).
- `<td>`: Regular data cell.

---

## 5. Tables: Merging Cells

Use `colspan` and `rowspan` to merge cells across columns or rows.

```html
<table border="1">
  <tr>
    <th colspan="2">Contact Info</th>
  </tr>
  <tr>
    <td>Phone</td>
    <td>Email</td>
  </tr>
</table>
```

- `colspan="2"`: Merges 2 columns into one cell.
- `rowspan="2"`: Merges 2 rows into one cell.

---

## 6. Iframe: Embedding External Content

An `<iframe>` embeds another web page inside your page.

```html
<iframe src="https://www.example.com" width="400" height="300"></iframe>
```

- `src`: The URL of the page to embed.
- `width` and `height`: Size of the frame.

---

## 7. Forms

Forms collect input from users.

```html
<form>
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" /><br />

  <label for="msg">Message:</label><br />
  <textarea id="msg" name="msg" rows="4" cols="30"></textarea><br />

  <input type="submit" value="Send" />
</form>
```

- `<label>`: Describes an input (clicking it focuses the input).
- `<form>`: Container for all form elements.

---

## 8. Common Input Types

```html
<input type="text" placeholder="Your name" />
<input type="password" placeholder="Your password" />

<input type="radio" name="gender" value="male" /> Male
<input type="radio" name="gender" value="female" /> Female

<input type="checkbox" name="subscribe" /> Subscribe to newsletter
```

- Radio buttons: Only **one** option can be selected (same `name`).
- Checkboxes: **Multiple** options can be selected.

---

## 9. Textarea and Select

```html
<textarea rows="4" cols="30">Write a message...</textarea>

<select>
  <option value="html">HTML</option>
  <option value="css">CSS</option>
  <option value="js">JavaScript</option>
</select>
```

- `<textarea>`: A multi-line text input.
- `<select>` + `<option>`: A dropdown list.

---

## 10. Buttons

```html
<input type="submit" value="Send" />
<input type="reset" value="Clear" />
<button type="button">Click Me</button>
```

- `submit`: Sends the form data.
- `reset`: Clears all form fields.
- `<button>`: A general-purpose clickable button.

---

## Key Day 2 Terms Review

- **Comment**: A note in the code ignored by the browser (`<!-- -->`).
- **Entity**: A special code for reserved characters (`&amp;`, `&lt;`).
- **Block vs Inline**: `<div>` starts a new line; `<span>` doesn't.
- **Table**: Organizes data using `<table>`, `<tr>`, `<th>`, `<td>`.
- **Iframe**: Embeds another web page inside your page.
- **Form**: Collects user input using `<form>` and `<input>`.
- **Label**: Connects descriptive text to a form field.

---

# Tables for data, divs for layout, forms for people 📝

## **[badrsoliman.com](https://www.badrsoliman.com)**
