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

# Git Fundamentals: Day 1

### Badr Aldien Soliman

##### Teaching Assistant at ITI

---

## 1. What is Git?

**Git** is a distributed **version control system** that tracks changes in your code over time.

Think of it as a time machine for your projects: you can see what changed, when it changed, and who changed it.

---

### Why Use Git?

- **Track & Revert**: Monitor changes and travel back in time.
- **Collaboration**: Coordinate seamlessly with other developers.
- **Experimentation**: Safely test new ideas without breaking code.
- **Reliability**: A permanent, secure backup of your progress.

---

### Git History

- **Created by**: Linus Torvalds (also creator of Linux)
- **Released**: April 2005
- **Why created**: The Linux kernel needed a fast, distributed version control system after issues with existing tools

> **Git ≠ GitHub**: Git is the version control system on your computer. GitHub is a cloud platform that hosts Git repositories (we'll cover it tomorrow).

---

## 2. Installation and Setup

- **Windows**: Download from [git-scm.com](https://git-scm.com)
- **Mac**: `brew install git` or download from [git-scm.com](https://git-scm.com)
- **Linux**: `sudo apt install git` (Ubuntu/Debian) or `sudo yum install git` (RHEL/CentOS)

---

### Initial Configuration

After installation, set up your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

- `--global` → applies to every project on your computer
- `user.name` and `user.email` → attached to every commit you make

---

### Verify Your Configuration

```bash
git config --list
```

Output:

```bash
init.defaultbranch=master
user.name=Your Name
user.email=your.email@example.com
```

---

## 3. What is a Repository?

A **repository** (repo) is like a special folder that:

- Stores all versions of your code
- Tracks every change you make
- Contains the complete history of your project
- Can exist locally (on your computer) and remotely (on servers)

---

## 4. Creating Your First Repository

Create a project folder:

```bash
mkdir my-first-project
cd my-first-project
```

Then initialize Git inside it:

```bash
git init
```

This creates a hidden `.git` folder that stores all version control information.

---

### Change the Default Branch Name

Modern practice uses `main` instead of `master`:

```bash
git branch -M main
```

- `-M` → renames the current branch, even if the new name already exists

---

## 5. Tracking Files and Making Commits

Start by asking Git what is going on:

```bash
git status
```

This shows:

- **Untracked files**: New files Git doesn't know about
- **Modified files**: Changed files Git is watching
- **Staged files**: Files ready to be committed

---

### Add Files to Tracking

`git add` moves files to the **staging area**, where they wait before being committed.

```bash
# Add a specific file
git add filename.txt

# Add all files in current directory
git add .

# Add all files of a specific type
git add *.js
```

---

### What is a Commit?

A **commit** is like taking a snapshot of your project at a specific moment. Each commit:

- Records what changed
- Includes a message describing the change
- Gets a unique ID (**hash**)
- Becomes part of your project's permanent history

---

### Making Your First Commit

```bash
git commit -m "Add initial project files"
```

- `git commit` → saves everything in the staging area as a snapshot
- `-m` → the message that describes the change

---

### Commit Message Best Practices

Write commit messages in the **imperative mood** (like giving commands):

✅ **Good Examples**:

- "Add user authentication"
- "Fix login bug"
- "Update navigation menu"

❌ **Bad Examples**:

- "Added user authentication" (past tense)
- "Adding user authentication" (present continuous)
- "Fixed stuff" (not descriptive)

---

## 6. Viewing Project History

```bash
git log
```

This shows:

- **Commit Hash**: Unique identifier (most important!)
- **Author**: Who made the commit
- **Date**: When it was made
- **Message**: Description of changes

> `git log --oneline` shows a compact version: a short hash and the message.

---

## 7. Time Travel with Git

Go back to a previous commit using its hash:

```bash
git checkout [commit-hash]

# Example:
git checkout a1b2c3d
```

---

### Understanding Detached HEAD

Checking out a specific commit puts you in a **Detached HEAD** state.

![w:1120 HEAD moved from the latest commit on main to an older commit](git-detached-head.svg)

- You are viewing a past snapshot, not the current branch.
- **Caution**: Any new commits will be lost unless you start a new branch.

---

### Return to the Latest Version

```bash
git checkout main
```

Or force the return and discard your changes:

```bash
git checkout -f main
```

> ⚠️ **Warning**: `-f` discards any uncommitted changes!

---

## 8. Working with Branches

**Branches** let you work on different features simultaneously:

- **main**: Your stable, production-ready code
- **feature branches**: Experimental or new feature development

---

### Branching Off `main`

![w:1120 A new-feature branch splitting off main](git-branch.svg)

---

### Merging Back into `main`

![w:1120 A new-feature branch merging back into main](git-merge.svg)

---

### View and Create Branches

```bash
# View all branches
git branch

# Create a new branch and switch to it
git checkout -b new-feature

# Create a branch without switching
git branch new-feature

# Create a branch from a specific branch
git branch new-feature main
```

- `-b` → creates the branch before switching to it

---

### Branch Naming Conventions

Use **kebab-case** (lowercase with hyphens):

- ✅ `user-authentication`
- ✅ `fix-login-bug`
- ❌ `UserAuthentication` (PascalCase - not for branches)
- ❌ `user_authentication` (snake_case - not preferred)

---

### Switch Between Branches

```bash
git checkout branch-name
```

A new branch starts from wherever you are when you create it:

- Create from `main` to start fresh
- Create from another branch to build upon that work

---

## 9. Deleting Files with Git

**Method 1**: Delete from your computer, then tell Git.

```bash
rm filename.txt
git add filename.txt # Stage the deletion
git commit -m "Remove filename.txt"
```

---

### Method 2: Use Git to Delete

```bash
# Delete single file
git rm filename.txt

# Delete directory
git rm -r directory-name

git commit -m "Remove files"
```

> ⚠️ Avoid `rm -rf`: it's dangerous and can delete everything!

---

## 10. Typical Workflow Summary

1. **Start**: `git init` (once per project)
2. **Work**: Make changes to your files
3. **Check**: `git status` (see what changed)
4. **Stage**: `git add .` (prepare changes)
5. **Save**: `git commit -m "Descriptive message"`
6. **Repeat**: Steps 2-5 for each logical change
7. **Branch**: `git checkout -b feature-name` (for new features)
8. **History**: `git log` (review your progress)

---

## 11. Key Concepts Review

- **Repository**: Project folder with version control
- **Commit**: Snapshot of your project at a point in time
- **Hash**: Unique identifier for each commit
- **Branch**: Parallel version of your code
- **HEAD**: Pointer to your current location
- **Staging Area**: Where files wait before being committed

---

# Commit early, commit often, time travel at will 🕰️

## **[badrsoliman.com](https://www.badrsoliman.com)**
