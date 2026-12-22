---
name: marp-lecture
description: Write a Marp slide-deck lecture (Markdown, later exported to PDF) in Badr's teaching style from a short description of the lecture. Use when the user asks for a new lecture, day, slides, or deck on a topic (e.g. "React day 5 about useEffect"), or for a matching task/exercise file.
argument-hint: <course> day <n> — <topic and what to cover>
---

# Marp lecture writer

Turn a short lecture description into a ready-to-convert Marp `.md` deck that matches the existing lectures in this repo. The user converts it to PDF themselves, so **produce only the `.md` file** (never a PDF, never commit).

## 1. Gather context (quick, don't over-ask)

1. Parse the description for: course/folder, day number, topics, level, anything to include or skip.
2. Look at the target course folder (e.g. `react (summer)/`, `nodejs/`, `nextjs/`, `tailwind/`) and read the **previous 1–2 days**. This gives you: file naming, title format, what students already know, and the running example. Do not re-teach earlier material; build on it (open with "Yesterday we…" only if natural).
3. If the course has no folder yet, create one in kebab-case and name its files with the subject first (see section 2).
4. Only ask the user a question if the topic list is genuinely missing. Otherwise pick sensible defaults and state them.

## 2. File naming and location

Every file name starts with the folder's subject prefix, so a file is recognisable on its own (e.g. as an exported PDF). Prefixes in use:

| Folder | Prefix | Task location |
|---|---|---|
| `react (summer)/` | `react-` | same folder |
| `nodejs/` | `node-` | `tasks/` |
| `javascript/` | `javascript-` | `tasks/` |
| `html1&css1/`, `html5&css3/` | `html1-css1-`, `html5-css3-` | same folder |
| `es-next/`, `nextjs/`, `tailwind/`, `sass/`, `rwd/`, `firebase/`, `ai/` | `<folder>-` | same folder |
| `material-ui/` | `mui-` | same folder |
| `version-control/`, `vim/`, `checkpoint/`, `cult-of-done/`, `RAG/` | `<folder>-` (`rag-` lowercase) | same folder |

Check the actual folder first; follow what is there over this table.

The pattern (for existing and new folders):

| File | Name |
|---|---|
| Lecture | `<subject>-day-N.md` (e.g. `react-day-1.md`) |
| Task | `<subject>-day-N-task.md` |
| Intro | `<subject>-intro.md` |
| Revision | `<subject>-revision.md` (+ `<subject>-revision-task.md`) |

`<subject>` is short kebab-case (`react`, `node`, `es-next`). Always `day-N` with a hyphen (never `dayN`, `day_N` or `lecture-N`), and `-task` singular.

## 3. Deck structure (the house pattern)

**Front matter** (default; keep it minimal):

```markdown
---
marp: true
paginate: true
style: |
  section {
    box-shadow: inset 0 6px 0 #b4292e;
  }
  section::after,
  li::marker {
    color: #b4292e;
  }
  blockquote {
    border-left-color: #b4292e;
  }
---
```

**The `style:` block is the ITI red accent, required on every new lecture that carries the ITI logo.** It adds a thin red line across the top of every slide, and red bullets, list numbers, page numbers and note bars. `#b4292e` is sampled from the logo. Copy it exactly and keep it that subtle: don't colour headings, body text or code red, and don't add a border around the slide. Keep the line as a `box-shadow`, because Marp drops a `background-image` line when the deck sets `backgroundColor`. Intro and task files don't get the accent (see the exceptions below), and older decks only get it when asked.

Only add `theme:`, `backgroundColor: #f5f5f5`, `size: 16:9`, or more CSS if the sibling lectures in that folder use them (Node/Next.js decks use `backgroundColor: #f5f5f5`; RAG uses a custom style). Put any extra CSS after the accent rules in the same `style:` block, since a deck can only have one. Otherwise stay minimal.

**Title slide:**

```markdown
![w:260](../assets/iti-logo.png)

# <Course>: Day N

### Badr Aldien Soliman

##### Teaching Assistant at ITI
```

**Required on every day-lecture title slide:** the ITI logo image on top (the **local** file `assets/iti-logo.png` at the repo root, referenced as `../assets/iti-logo.png` from a lecture inside a course folder, `w:260`; never hotlink it from a website) and the position line `##### Teaching Assistant at ITI` under the name. This applies to every new lecture, whatever the folder's older decks look like. Don't retrofit older decks unless asked.

**Exceptions (no ITI logo, no position line, no red accent):** intro files (e.g. `react-intro.md`, `javascript-intro.md`) and task files (e.g. `react-day-N-task.md`, `es-next-revision-task.md`, anything ending in `-task.md`), even when a task is written as a Marp deck. These keep the plain title (`# <Title>` + `### Badr Aldien Soliman`, or no title slide for plain-Markdown tasks).

(Subtitle line as `### ` topic line above the name and the name as `#####` is used in some JavaScript decks. Follow the folder.)

**Body:** slides separated by a line containing only `---` with blank lines around it.

- Numbered `## 1. Section Title` for each main topic (Title Case).
- `### Sub-slide title` for continuation slides within a topic (no number).
- Roughly 12–24 slides for a normal day. One idea per slide.

**Closing slide (required, and it must carry a saying):** the last slide is always an H1 **saying or sentence** followed by the website link. Never end with just the link or a bare "Thank you". The saying is a short, punchy, slightly witty or motivational line, ideally tied to the lecture topic or the mindset of learning to code. **Make it creative and original every time, and tie it to that day's topic** (a pun, a twist on a technical idea, or a tiny truth about it): e.g. "Props are what you are given, state is what you remember 🧠", "Render first, fetch later: that is useEffect ⏳", "One page, many destinations 🗺️". Write it fresh for each lecture; never reuse a line from any existing deck in the repo (grep the last `# ` slide of sibling decks first), and never use generic sign-offs like "Happy coding!", "Thank you" or a famous quote. One line, at most one emoji. Check the wording for double meanings students could misread (e.g. bathroom or toilet jokes) and rephrase if there is any.

```markdown
---

# <sign-off line>

## **[badrsoliman.com](https://www.badrsoliman.com)**
```

## 4. Writing style

- **Beginner-friendly, conversational, short.** Slides are read on a projector: 1–2 short sentences of prose max, then code or a short list.
- **Concept, then code, then "breaking it down".** Introduce the problem in one line, show the smallest working example, then explain the important lines in a bullet list (`` `useState(0)` → starting value is `0` ``).
- **Bold** the key term the first time it appears (**props**, **state**, **middleware**).
- Use ❌ / ✅ comments to contrast wrong vs right code, and occasional emoji sparingly.
- Show "why", not just "how" (e.g. "Why the `key` prop?", "Why `e.preventDefault()`?").
- Use `>` blockquotes for a single crucial note; tables only for real comparisons.
- Reuse one running example across the deck (a `Card`, a products list, a Book API) and connect to earlier days ("Combining `map()`, template strings, and `Link` — everything we've learned so far.").
- Fenced code blocks always have a language tag (`jsx`, `javascript`, `bash`, `html`, `css`).
- Keep code blocks **short enough to fit one slide** (about 15 lines max; ~10 for jsx with big fonts). Split long code across slides ("### Rendering the router") instead of shrinking it.
- Format code like Prettier (2 spaces, double quotes in JSX/React decks, arrow params without parens `e => ...` as in the React decks; single quotes and semicolons in the Node decks). Match the folder.
- Don't write speaker notes, agenda slides, or "Summary" slides unless the description asks (a recap slide is fine for long/advanced decks such as Next.js).
- No filler slides ("Any questions?"). No slide with more than one code block plus long text.

## 5. Optional: task file

Only when the user asks for a task/exercise/homework. Task files are **plain Markdown, not Marp** (no front matter), structured as:

```markdown
# <Course> — Day N Task

**Goal:** one sentence.

---

## The Scenario
...

---

## Requirements
(numbered subsections, tables for endpoints/props, bullet checklists)

---

## Expected Testing Flow / Bonus
```

Where the folder has HTML task/showcase pages (as in `react (summer)/react-day-3-task.html`), only create those if asked.

## 6. Finish

1. Write the file with the Write tool.
2. Sanity check: front matter closes and has the red accent `style:` block, every slide is separated by `---`, all code fences are closed, and the deck starts with the title slide and ends with a saying-style H1 plus the `badrsoliman.com` link.
3. Reply briefly: file path, slide count, topic outline (one line each), and any assumptions made. Remind the user it is ready to export (e.g. via the Marp extension or `marp file.md --pdf`). Do not export or commit unless asked.
