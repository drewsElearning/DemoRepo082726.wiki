# Module 1: Introduction to Git

> Learn the fundamentals of version control and discover why Git has become the world's most widely used version control system.

---

# Overview

Before teams can collaborate effectively on software, documentation, infrastructure, or configuration files, they need a reliable way to track changes.

Git is a **distributed version control system (DVCS)** that allows individuals and teams to manage changes to files over time. With Git, you can track revisions, compare changes, revert mistakes, create experimental branches, and collaborate with others without overwriting each other's work.

In this module, you will learn:

- What version control is
- Why version control is important
- What Git is
- How Git works
- Core Git terminology
- The Git lifecycle
- Basic Git commands
- How Git supports collaboration
- How Git relates to GitHub

---

# Learning Objectives

After completing this module, you will be able to:

✅ Explain the purpose of version control

✅ Describe the benefits of Git

✅ Understand distributed version control concepts

✅ Create and initialize a Git repository

✅ Track and commit changes

✅ Review repository history

✅ Use core Git commands

✅ Explain the relationship between Git and GitHub

---

# What Is Version Control?

Version control is a system that records changes to files over time.

Think of version control as:

> A complete history of your work that allows you to review, compare, restore, and collaborate on changes safely.

Without version control:

- Files become duplicated
- Team members overwrite each other's work
- It becomes difficult to identify who changed what
- Rolling back mistakes is challenging

Example:

```text
Project.docx
Project_v2.docx
Project_Final.docx
Project_Final_v2.docx
Project_Final_ReallyFinal.docx
```

Most people have experienced this problem.

Version control eliminates this confusion by maintaining a complete history of changes.

---

# Why Use Version Control?

Version control helps teams:

## Track Changes

Every modification is recorded.

```text
Who changed it?
When was it changed?
What was changed?
Why was it changed?
```

---

## Restore Previous Versions

If a bug is introduced, you can return to a previous working version.

```text
Monday → Working
Tuesday → Bug introduced
Wednesday → Issue discovered

Rollback to Monday
```

---

## Collaborate Safely

Multiple contributors can work simultaneously without overwriting one another.

```text
Developer A → New Feature
Developer B → Bug Fix

Both changes merged later
```

---

## Maintain History

Every version remains available for review.

Git provides a complete audit trail.

---

# What Is Git?

Git is an open-source distributed version control system created by Linus Torvalds in 2005.

Git tracks changes to files and directories over time.

Git allows developers to:

- Save changes
- Review history
- Compare versions
- Create branches
- Merge work
- Collaborate efficiently

Git is:

- Fast
- Distributed
- Reliable
- Widely adopted
- Free and open source

---

# Git vs GitHub

One of the most common questions in GH-900 is:

## Are Git and GitHub the same thing?

No.

### Git

Git is:

- A version control system
- Installed locally
- Tracks file changes
- Manages repositories

Examples:

```bash
git add
git commit
git branch
git merge
```

---

### GitHub

GitHub is:

- A cloud platform
- Built around Git
- Used for collaboration
- Repository hosting service
- Pull requests
- Issues
- Discussions
- Projects
- Actions
- Copilot

---

### Simple Analogy

| Item | Analogy |
|--------|--------|
| Git | Microsoft Word |
| GitHub | OneDrive / SharePoint |

Git manages the content.

GitHub helps people collaborate on that content.

---

# Centralized vs Distributed Version Control

## Centralized

Traditional systems rely on a central server.

```text
Server
  ↓
Users connect to server
```

If the server becomes unavailable, work is impacted.

---

## Distributed

Git stores a complete copy of the repository on every developer's machine.

```text
Developer A
Developer B
Developer C

Each has a complete repository
```

Benefits:

- Offline work
- Faster operations
- Improved resiliency
- Better collaboration

---

# Core Git Concepts

## Repository (Repo)

A repository contains:

- Files
- Folders
- Commit history
- Branches
- Configuration

Example:

```text
Website Repository

README.md
index.html
styles.css
images/
```

---

## Commit

A commit is a saved snapshot of your project.

Think of a commit as:

> A save point in your repository history.

Example:

```text
Commit 1
Created homepage

Commit 2
Added navigation menu

Commit 3
Updated branding
```

Each commit receives a unique identifier.

---

## Branch

A branch creates an independent line of development.

Example:

```text
main
 └─ feature-login
```

Benefits:

- Isolated work
- Experimentation
- Feature development
- Safe collaboration

---

## Merge

A merge combines changes from one branch into another.

Example:

```text
main
 └─ feature-login

Merge

main
```

---

# Git Architecture

Git uses three major areas:

## Working Directory

Where you actively edit files.

```text
README.md
```

Changes here have not yet been saved in Git.

---

## Staging Area

A preparation area.

Changes are selected before being committed.

```bash
git add README.md
```

---

## Local Repository

Where commits are permanently stored.

```bash
git commit
```

---

## Visual Flow

```text
Working Directory
       ↓
     git add
       ↓
 Staging Area
       ↓
   git commit
       ↓
 Local Repository
```

---

# Installing Git

Download Git from:

https://git-scm.com

Verify installation:

```bash
git --version
```

Example:

```text
git version 2.x.x
```

---

# First-Time Git Configuration

Configure your name:

```bash
git config --global user.name "Drew Ramos"
```

Configure your email:

```bash
git config --global user.email "you@example.com"
```

View configuration:

```bash
git config --list
```

---

# Creating a Repository

Initialize a repository:

```bash
git init
```

Output:

```text
Initialized empty Git repository
```

Git creates a hidden folder:

```text
.git
```

This folder stores repository metadata and history.

---

# Repository Status

Check repository status:

```bash
git status
```

Example:

```text
On branch main

No commits yet
```

This command is one of the most commonly used Git commands.

---

# Tracking Changes

Create a file:

```text
README.md
```

Run:

```bash
git status
```

Git identifies new files:

```text
Untracked files:
README.md
```

---

# Staging Changes

Add a single file:

```bash
git add README.md
```

Add all files:

```bash
git add .
```

Files move into the staging area.

---

# Committing Changes

Create a commit:

```bash
git commit -m "Add README file"
```

Example:

```text
[main] Add README file
```

Congratulations!

You have now created your first commit.

---

# Viewing History

View commit history:

```bash
git log
```

Example:

```text
commit a1b2c3
Author
Date

Add README file
```

---

# Useful Git Commands

## Initialize Repository

```bash
git init
```

---

## Repository Status

```bash
git status
```

---

## Stage Changes

```bash
git add .
```

---

## Create Commit

```bash
git commit -m "message"
```

---

## View History

```bash
git log
```

---

## Create Branch

```bash
git branch feature-demo
```

---

## Switch Branch

```bash
git switch feature-demo
```

---

## Display Branches

```bash
git branch
```

---

# Git Workflow Example

The typical Git workflow is:

```text
Create File
      ↓
git status
      ↓
git add
      ↓
git commit
      ↓
git log
```

---

# Real-World Scenario

Imagine a training team maintaining GH-900 course materials.

Without Git:

```text
Slides_Final.pptx
Slides_Final_v2.pptx
Slides_Final_Updated.pptx
```

With Git:

```text
Repository
 ├─ Commit History
 ├─ Branches
 └─ Full Audit Trail
```

Benefits:

- Full version history
- Easier collaboration
- Rollback capability
- Better visibility

---

# Common Beginner Mistakes

## Forgetting to Commit

Changes are not saved to repository history until committed.

---

## Skipping git status

Always check:

```bash
git status
```

before committing.

---

## Large Generic Commits

Avoid:

```text
Updated stuff
```

Prefer:

```text
Added Git workflow diagram
```

---

## Working Directly on Main

For team projects:

Create a branch first.

---

# Knowledge Check

1. What problem does version control solve?
2. What is the difference between Git and GitHub?
3. What is a repository?
4. What is a commit?
5. What is the purpose of the staging area?
6. What command displays repository status?
7. What command creates a commit?
8. Why are branches useful?
9. How is distributed version control different from centralized version control?
10. Why should commit messages be descriptive?

---

# Module Summary

In this module you learned:

- The purpose of version control
- How Git tracks changes
- Core Git terminology
- Repositories
- Commits
- Branches
- The staging area
- Essential Git commands
- Typical Git workflows
- The relationship between Git and GitHub

You now have the foundational Git knowledge needed to begin working with GitHub repositories, commits, branches, and collaborative workflows in the next module.

---

# Next Module

➡️ **Module 2: Introduction to GitHub**

In the next module, you'll discover how GitHub builds on Git by providing repository hosting, collaboration features, pull requests, issues, discussions, and project management capabilities.