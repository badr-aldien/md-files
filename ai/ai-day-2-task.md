# AI — Day 2 Task

**Goal:** Install Antigravity, give your agent its first real jobs, and teach it one rule.

---

## The Scenario

You have an empty project folder and an AI agent. Today you find out what that agent can actually do, one small step at a time.

---

## Part 1: Setup Check

Before you start, confirm:

- [ ] Antigravity is installed and you signed in with your Google account
- [ ] Autonomy is set to **Review-driven development** (it asks before big actions)
- [ ] You created a new, empty folder and opened it in Antigravity

---

## Part 2: Warm-Up (do all three, in order)

### Step A — Just talk

Ask the agent to introduce itself and say what it can do in your folder. Don't ask it to touch any files yet.

### Step B — Create a file

Ask it to create `hello.txt` containing a short greeting. Watch the file appear in the file explorer, then open it yourself to confirm.

### Step C — Write a function

Ask it to create `hello.js` with a `greet(name)` function that returns `"Hello, <name>!"`. Tell it not to run the file yet.

- [ ] Read the code it wrote
- [ ] If any line doesn't make sense, ask: **"Explain this code line by line."**

---

## Part 3: Build Something Small

Pick **one** and give the agent a single clear prompt with a goal, a limit, and what "done" looks like:

| Option | Build |
| :--- | :--- |
| A | A page that shows a random quote every time you click a button |
| B | A simple tip calculator (bill amount + tip % → total) |
| C | A page that counts up from 0 when you click "Start" |

Then send **two follow-up prompts** to improve it (one change per prompt).

- [ ] It runs without errors
- [ ] You can explain what each file does

---

## Part 4: Teach It a Rule

1. Create a file at `.agents/rules/style.md`
2. Add **three** specific, checkable rules, for example:
   - Use plain HTML, CSS and JavaScript. No frameworks.
   - Add a short comment above every function.
   - Explain each change in plain English.
3. Ask the agent to build something new and small
4. Check: did it follow your rules?

---

## What to Submit

- Your project folder (or a screen recording of Parts 2–4)
- The `style.md` file from Part 4
- One sentence: what surprised you about working with an agent?

---

## Bonus (optional)

Break something in your code on purpose, then ask the agent to fix it **without telling it what's wrong**. See if it finds the bug on its own.
