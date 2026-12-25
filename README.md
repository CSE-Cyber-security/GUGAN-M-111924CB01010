# GitHub Week 6 – Advanced Branching and History

This repository demonstrates advanced Git branching, commit manipulation, and history management techniques as part of the Week 6 lab activities.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Activities](#activities)
  - [1. Git Rebase vs Merge](#1-git-rebase-vs-merge)
  - [2. Git Cherry-Pick](#2-git-cherry-pick)
  - [3. Interactive Rebase](#3-interactive-rebase)
- [Best Practices](#best-practices)
- [Summary](#summary)

---

## Overview

Effective version control goes beyond basic commits and merges. Understanding how to rewrite, reorganize, and selectively apply commits helps maintain a clean, readable, and traceable project history—especially in collaborative software and cybersecurity workflows.

## Prerequisites

- Git installed locally (`git --version`)
- A GitHub account with access to this repository
- Basic familiarity with `git init`, `git add`, `git commit`, `git branch`, and `git checkout`

---

## Activities

### 1. Git Rebase vs Merge

Both `git merge` and `git rebase` integrate changes from one branch into another, but they handle commit history differently.

| Feature | `git merge` | `git rebase` |
| :--- | :--- | :--- |
| **History** | Preserves exact chronological history | Creates a linear, streamlined history |
| **Commit Type** | Creates a new merge commit | Rewrites commits onto the target branch |
| **Safety** | Safe for shared/public branches | Best used on local/private feature branches |

**Example – Merge:**
```bash
git checkout main
git merge feature-branch
