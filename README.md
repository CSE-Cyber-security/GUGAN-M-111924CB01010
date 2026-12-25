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

## Overview

Effective version control goes beyond basic commits and merges. Understanding how to rewrite, reorganize, and selectively apply commits helps maintain a clean, readable, and traceable project history—especially in collaborative software and cybersecurity workflows.

## Prerequisites

- Git installed locally (`git --version`)
- A GitHub account with access to this repository
- Basic familiarity with `git init`, `git add`, `git commit`, `git branch`, and `git checkout`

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
```

**Example – Rebase:**
```bash
git checkout feature-branch
git rebase main
```

> **Note:** Never rebase commits that have already been pushed to a shared repository, as rewriting shared history can cause conflicts for collaborators.

### 2. Git Cherry-Pick

`git cherry-pick` allows you to take a specific commit from one branch and apply it directly to another without merging the entire branch. This is useful for applying urgent bug fixes or selectively moving features.

**Steps:**
1. Find the target commit hash:
   ```bash
   git log --oneline <source-branch>
   ```
2. Switch to the destination branch:
   ```bash
   git checkout main
   ```
3. Apply the specific commit:
   ```bash
   git cherry-pick <commit-hash>
   ```

**Conflict Handling:**
- After resolving conflicts and staging files: `git cherry-pick --continue`
- To cancel the operation: `git cherry-pick --abort`

### 3. Interactive Rebase

Interactive rebase (`git rebase -i`) gives you full control over your commit history before pushing or opening a pull request. It lets you clean up messy work-in-progress commits into logical, well-structured changes.

**Usage:**
To edit the last 3 commits:
```bash
git rebase -i HEAD~3
```

**Common Interactive Commands:**
- `pick` (`p`): Keep the commit as is.
- `reword` (`r`): Keep the commit changes, but edit the commit message.
- `edit` (`e`): Pause at the commit to amend its contents.
- `squash` (`s`): Combine the commit with the previous one and merge their commit messages.
- `fixup` (`f`): Combine with the previous commit, discarding this commit's message.
- `drop` (`d`): Remove the commit entirely.

## Best Practices

- **Rebase locally, merge publicly:** Use interactive rebase to clean up your feature branch before merging it into `main`.
- **Backup before rewriting:** Create a temporary branch before performing complex rebases (`git branch backup-branch`).
- **Use `--force-with-lease`:** If you must push a rebased branch, prefer `git push --force-with-lease` over `git push --force` to avoid overwriting teammates' work.

## Summary

By completing these activities, you gain hands-on experience with:
- Choosing between merging and rebasing based on collaboration needs.
- Selectively applying commits across branches with `cherry-pick`.
- Maintaining a clean and meaningful Git log using interactive rebase.
