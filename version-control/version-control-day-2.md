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

![w:260](../assets/iti-logo.png)

# GitHub and Remote Repositories: Day 2

### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## Learning Objectives

- Understand the difference between **Git** and **GitHub**.
- Manage **Remote Repositories** (Create, Push, Pull).
- Work with **Branches** on GitHub.
- Master **Pull Requests** and **Merge Conflicts**.
- Collaborate effectively in teams.

---

## 1. What is GitHub?

**GitHub** is a cloud platform for hosting Git repositories.

- **Cloud Storage**: "Google Drive" for your code.
- **Collaboration**: Social network for developers to share/edit code.
- **Portfolio**: Showcase your projects to potential employers.

---

### Why Remote Repositories?

- **Safety**: Code is safe even if your hardware fails.
- **Teamwork**: Multiple people working on the same codebase.
- **Mobility**: Access and work on your code from any device.
- **Sync**: A central "Source of Truth" for the project.

---

## 2. Local vs Remote Repositories

| **Local Repository** (Your PC) | **Remote Repository** (GitHub) |
| :--- | :--- |
| Contains `.git` folder | Copy of `.git` folder |
| Your commits & history | Shared commits & history |

---

### The Connection

![w:1120 git push uploads commits from your PC to GitHub, git pull downloads them](git-push-pull.svg)

- `git push` → uploads your commits to GitHub
- `git pull` → downloads new commits to your PC

---

## 3. Getting Started

First, sign up:

- Go to [github.com](https://github.com).
- Choose a **professional username** (it's part of your portfolio!).

Then create a repository:

1. Click **+** → **New repository**.
2. Name it (e.g., `my-first-repo`).
3. Choose **Public** or **Private**.

---

### Public vs Private Repositories

**Public**

- ✅ Visible to everyone (Great for portfolios).
- ✅ Required for open source contributions.
- ❌ Code is open to public.

**Private**

- ✅ Only you (and invited guests) can see it.
- ✅ Safe for experimentation/secret projects.
- ✅ Ideal for proprietary code or company projects.
- ❌ Doesn't build public visibility.

---

## 4. What is "Origin"?

**Origin** is just a nickname for your remote repository URL.

```bash
git remote add origin https://github.com/user/repo.git
```

- **Convention**: Everyone uses this name.
- **Efficiency**: Faster than typing the full URL every time.
- **Standard**: Git picks this name by default when you clone a repository.

---

## 5. Connecting Local to Remote

Add the remote:

```bash
git remote add origin https://github.com/user/repo.git
```

Then push for the first time:

```bash
git push -u origin main
```

---

### Breaking Down the First Push

```bash
git push -u origin main
```

- `push` → sends commits to GitHub
- `-u` → sets **upstream** tracking (links local to remote)
- `origin` → the remote nickname
- `main` → the branch name

---

### Why the `-u`?

By setting a **tracking relationship**, you save time:

| **Without `-u`** (Every time) | **With `-u`** (One-time setup) |
| :--- | :--- |
| `git push origin main` | `git push` |
| `git pull origin main` | `git pull` |

Git now "knows" exactly where to send and receive data for that branch.

---

## 6. Working with Branches

1. **Create locally**: `git checkout -b feature-login`
2. **Make changes**: `git add .` → `git commit -m "Add login form"`
3. **Push to GitHub**: `git push -u origin feature-login`

> After the first push, simply use `git push` while on that branch.

---

## 7. Syncing Your Repo

Others may have pushed code while you were working. `git pull` brings their changes to you in two steps:

1. **Fetch**: Downloads new data.
2. **Merge**: Integrates it into your local files.

> **Best Practice**: Always `git pull` before starting new work.

---

### Pulling a Specific Branch

```bash
# Pull main specifically
git pull origin main

# Pull a specific feature
git pull origin feature-login
```

> The changes are merged into the branch you are currently on.

---

## 8. Pull Requests

A **Pull Request** (PR) is a request to merge your changes into the main branch.

1. **Push** your branch to GitHub.
2. Click **"Compare & pull request"** on GitHub.
3. **Review** changes and add a description.
4. **Merge**: Once approved, the code is combined into `main`.
5. **Cleanup**: Delete the feature branch.

---

## 9. Handling Merge Conflicts

Why does a **merge conflict** happen?

- Two people edit the **same line**.
- Git can't decide which version is correct.

So Git stops and asks you to choose.

---

### Reading Conflict Markers

```text
<<<<<<< HEAD
Your local version (Hello World)
=======
The incoming version (Hello Universe)
>>>>>>> feature-branch
```

- `<<<<<<< HEAD` → your version starts here
- `=======` → separates the two versions
- `>>>>>>> feature-branch` → the incoming version ends here

---

### Resolving Conflicts Step by Step

1. **Identify**: Run `git status` to see conflicted files.
2. **Choose**: Manually edit the file to keep the correct code.
3. **Clean**: Delete the `<<<<<<<`, `=======`, and `>>>>>>>` markers.
4. **Stage**: `git add file.html`
5. **Commit**: `git commit -m "Resolve conflict"`
6. **Push**: `git push`

---

## 10. Complete Team Workflow

1. `git pull` (Get latest code).
2. `git checkout -b feature-name` (Start work).
3. `git add .` → `git commit -m "Add feature"` (Save work).
4. `git push -u origin feature-name` (Share branch).
5. **Open PR** on GitHub.
6. **Resolve Conflicts** if necessary.
7. **Merge** and `git pull` back on `main`.

---

# Local is your notebook, remote is the whiteboard 🌍

## **[badrsoliman.com](https://www.badrsoliman.com)**
