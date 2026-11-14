---
marp: true
paginate: true
---

# AI: Day 2 (Part 2)

### Customizing the Agent

##### Badr Aldien Soliman

---

## 1. Rules and AGENTS.md

Every new chat starts **blank**. The agent doesn't know your style, your project, or your preferences.

So you end up repeating yourself:

> "Use plain JavaScript. No libraries. Keep it simple."

Again. And again.

---

### Rules: teach it once

A **rule** is a Markdown file of **standing instructions**. The agent reads it before it works.

```markdown
# Project rules

- Use plain HTML, CSS and JavaScript. No frameworks.
- Keep every file under 100 lines.
- Explain each change in simple English.
```

---

### Where rules live

- **Project rules** → the `.agents/rules/` folder in your project
- **Global rules** → `~/.gemini/GEMINI.md`, applied to **all** your projects
- **`AGENTS.md`** → a simple file in the project root, used by many agent tools

Each rule file is limited to **12,000 characters**, so keep them short.

---

### Good rules vs bad rules

❌ `Write good code`

✅ `Name variables in camelCase and add a short comment above each function`

Be **specific** and **checkable**. If you can't tell whether the agent followed it, the rule is too vague.

---

### Try it

1. Create `.agents/rules/style.md` with 3 rules
2. Ask the agent to build something small
3. Check: did it follow your rules?
4. Delete the file and ask again, and compare

---

## 2. Skills

Rules are **always in the agent's head**. But some know-how is only needed **sometimes**:

- How to write a lecture deck
- How to review code
- How to deploy the app

We don't want all of that filling the agent's memory all the time.

---

### A skill = a folder with instructions

A **skill** is a reusable set of instructions the agent loads **only when it's relevant**.

```text
.agents/
└── skills/
    └── code-reviewer/
        └── SKILL.md
```

Optional extras: `scripts/`, `examples/`, `resources/`.

---

### Inside SKILL.md

```markdown
---
name: code-reviewer
description: Reviews code for bugs and readability. Use when the user asks for a review.
---

# Code reviewer

1. Read the changed files
2. List bugs first, then readability issues
3. Suggest a fix for each, in plain English
```

---

### How the agent uses it

1. At the start, it only sees each skill's **name and description**
2. You ask: "Can you review my code?"
3. The description **matches**, so it loads the **full instructions**
4. It follows the steps

A skill can also be run as a **slash command**.

---

### The description is everything

❌ `Helps with code`

✅ `Reviews code for bugs and readability. Use when the user asks for a review.`

The agent picks a skill by reading its **description**. Say **what it does** and **when to use it**.

---

### Rules vs skills

|          | **Rules**                  | **Skills**              |
| :------- | :------------------------- | :---------------------- |
| Loaded   | always (or when matched)   | when the task needs it  |
| Good for | short standing constraints | step-by-step procedures |
| Example  | "No frameworks"            | "How to review code"    |

---

### The same skill works in other tools

`SKILL.md` is an **open format**. The same folder can work in Claude, Codex, OpenCode, and Antigravity.

Learn it once, and it follows you from tool to tool.

---

### Try it

1. Create `.agents/skills/code-reviewer/SKILL.md`
2. Paste the example and adjust it
3. Ask: "Review my to-do app"
4. Did it use your steps? If not, **improve the description**

---

## 3. MCP

Your agent can read files and run commands. But it **can't reach** your GitHub, your database, or the latest docs.

**MCP** (Model Context Protocol) is a standard way to **plug new tools** into an agent.

---

### Think of it like USB

Any device works with any computer, because **USB** is a standard.

Any tool works with any agent, because **MCP** is a standard.

- The **MCP server** → offers the tools
- The **agent** → uses them

---

### Only install servers you trust

An MCP server is **code running on your computer**, and its results go **straight to the agent**.

- Use servers from **known** sources
- Give the least access it needs (a token that can only **read**, not delete)
- Never put **secrets** in a shared config

---

# Teach the agent once, thank yourself forever

## **[badrsoliman.com](https://www.badrsoliman.com)**
