---
marp: true
paginate: true
---

# AI: Day 2

### Vibe Coding & Antigravity

##### Badr Aldien Soliman

---

## 1. A Short History of AI Coding

Last time we learned that an LLM **predicts the next word**.

What if the text it predicts is **code**?

Let's see how that changed the way we build software.

---

### Stage 1: Autocomplete (2021)

**GitHub Copilot** suggests code as you type. Press `Tab` to accept.

```javascript
// add two numbers
function add(a, b) {
  return a + b; // 👈 suggested by the AI
}
```

You are still the driver. The AI just finishes your line.

---

### Stage 2: Chat (2022)

**ChatGPT** arrived. Now we could **describe a problem** and get code back.

The workflow:

1. Write the question in the chat
2. **Copy** the code
3. **Paste** it into your project
4. Something breaks, go back to step 1

The AI can't see your project, so **you** are the messenger.

---

### Stage 3: AI inside the editor (2023-2024)

Tools like **Cursor** put the chat **inside** the code editor.

- It can see the **files in your project**
- It can edit **several files** at once
- No more copy-paste

But you still guide it one step at a time.

---

### Stage 4: Agents (2024-2025)

You give a **goal**. The AI does the work:

1. **Plans** the steps
2. **Writes** and edits files
3. **Runs** commands
4. **Reads** the errors and **fixes** them

Tools like **Claude Code**, **Codex**, and **Antigravity** work this way.

---

### Your role changed at every stage

| Stage        | Year      | You               | The AI                   |
| :----------- | :-------- | :---------------- | :----------------------- |
| Autocomplete | 2021      | Write the code    | Finishes your line       |
| Chat         | 2022      | Copy and paste    | Answers questions        |
| In-editor    | 2023-2024 | Guide each step   | Edits your files         |
| **Agent**    | 2024-2025 | **Give the goal** | **Plans, builds, fixes** |

---

### An agent's tools

- 📄 **Read** files in your project
- ✏️ **Edit** and create files
- 💻 **Run commands** in the terminal
- 🌐 **Browse** the web and test your app

An LLM alone can only produce text. **Tools** let it **do** things.

---

## 3. Setting Up Antigravity

### Step 1: Download

Go to **antigravity.google/download**

Pick the version for your computer:

- **x64** → most Windows laptops and desktops
- **ARM64** → newer ARM-based laptops and Apple Silicon Macs

---

### Step 2: Install and sign in

1. Run the installer
2. Open Antigravity
3. **Sign in** with your Google account
4. Go with the **defaults** for the setup screens

---

### Step 3: Choose how much freedom the agent has

The agent can edit files and run commands. You decide **how much it asks first**.

Start with the **Review-driven development** option, so you **approve** important steps.

You can loosen it later, once you trust what it does.

---

### Step 4: Open a project folder

1. Create an **empty folder** on your computer
2. In Antigravity, **open that folder**
3. That's your **workspace**: the agent works inside it

---

### Stay safe

- The agent can **run commands** on your computer, so read what it wants to run
- Keep it inside **its own project folder**
- Never paste **passwords or API keys** into a prompt

---

## 4. Your First Agent Task

Your folder is empty. Let's start **tiny**.

Three small steps. Each one adds **one new idea**.

1. **Talk** to the agent
2. Make it **create a file**
3. Make it **write a function**

---

### Step 1: Just talk

Type this in the agent panel:

```text
Introduce yourself in two sentences.
What can you do in this folder?
```

No files, no commands. Just read the answer.

Does it mention **reading files**, **editing files**, and **running commands**?

---

### Step 2: Create a file

```text
Create a file called hello.txt that says:
Hello from my first agent!
```

Watch the **file explorer**: the file appears on its own. Open it and check.

If the agent **asks for approval**, read what it wants to do, then approve.

---

### Step 3: Write a function

```text
Create a file called hello.js.
Add a function greet(name) that returns "Hello, <name>!".
Don't run it yet.
```

Read the code. Can you understand what each line does?

If not, ask: **"Explain this code line by line."**

---

### Watch the loop happen

Each step was the same loop from earlier:

1. **Think**: what does the prompt need?
2. **Act**: create the file
3. **Observe**: check that it worked

Only the **size of the task** changed.

---

### Now iterate

The first result is never the last one. Try follow-ups:

- "Add a short comment above the function"
- "Add a second function `add(a, b)`"
- "Now run hello.js with Node and show me the output" (needs **Node.js**)

One change per prompt. Small steps are easier to check.

---

### Bonus: a small app

Ready for more? Give it a goal, limits, and what "done" looks like.

```text
Build a to-do list web page in this folder.
- Use only HTML, CSS and JavaScript (no libraries)
- I can add a task, mark it done, and delete it
- Keep the design clean and simple
When you finish, tell me how to open it.
```

---

### Check the work

- ✅ Does it **run**?
- ✅ Did you **read** the code it wrote?
- ✅ Can you **explain** what each file does?

If the answer to the last one is "no", **ask the agent to explain it**.

---

# Let the AI drive, but keep your hands near the wheel

## **[badrsoliman.com](https://www.badrsoliman.com)**
