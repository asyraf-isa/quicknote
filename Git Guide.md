# Comprehensive Git Practical Guide & Cheat Sheet

---

## Part 1: Common Practical Scenarios

### 1. Wipe Out Current Branch & Overwrite with Another Branch
**Goal:** Completely replace your active branch (`asyraf`) with another branch (`akmalv2`).

> **Warning:** A hard reset permanently deletes any uncommitted changes, untracked files, or unique commits on your current branch.

#### Method A: Reset in Place
```bash
# 1. Switch to your target branch
git switch asyraf

# 2. Reset hard to the source branch
# If akmalv2 is a local branch:
git reset --hard akmalv2

# If akmalv2 is only on remote:
git fetch origin
git reset --hard origin/akmalv2

# 3. Clean up any leftover untracked files
git clean -fd

# 4. If asyraf was already pushed to remote, force-update remote safely:
git push origin asyraf --force-with-lease
```

#### Method B: Delete and Recreate
```bash
# 1. Switch away to the source branch
git switch akmalv2

# 2. Force delete the old local branch
git branch -D asyraf

# 3. Recreate it from the current position
git switch -c asyraf
```

---

### 2. Copy an Existing Branch into a New Branch
**Goal:** Duplicate `asyraf` into `newbranch`.

#### Step-by-Step Approach
```bash
# 1. Switch to the source branch
git switch asyraf

# 2. Create and switch to the new branch
git switch -c newbranch
```

#### One-Line Shortcut
From any branch, specify the base branch as the second argument:
```bash
git switch -c newbranch asyraf
```

#### Next Steps After Creating the Branch
```bash
# If you want to push and link it to remote (GitHub/GitLab):
git push -u origin newbranch

# If you just want to code locally:
# Make edits, then stage and commit:
git add .
git commit -m "feat: start working on new feature"
```

---

### 3. `git switch` vs. `git checkout`

`git switch` was introduced in Git 2.23 (2019) to resolve design issues with `git checkout`.

* **The Problem with `git checkout`:** It acted as a dual-purpose command handling both branch navigation and file restoration. A typo in a branch name could accidentally overwrite local files.
* **The Modern Solution:**
  * **`git switch`:** Dedicated purely to switching and creating branches.
  * **`git restore`:** Dedicated purely to undoing and restoring working tree files.

| Operation | Modern Git (Recommended) | Legacy Git |
| :--- | :--- | :--- |
| Switch branch | `git switch <branch>` | `git checkout <branch>` |
| Create and switch | `git switch -c <new-branch>` | `git checkout -b <new-branch>` |
| Discard unstaged file edits | `git restore <file>` | `git checkout -- <file>` |
| Unstage staged files | `git restore --staged <file>` | `git reset HEAD <file>` |

---

## Part 2: Git Command Cheat Sheet

### 1. Initial Setup & Identity
```bash
# Inspect active configuration
git config --list --show-origin

# Set global user identity
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Set default primary branch name to main
git config --global init.defaultBranch main
```

---

### 2. Standard Local Workflow
```bash
# Check repository status
git status

# Inspect unstaged changes in working tree
git diff

# Inspect staged changes prepared for commit
git diff --staged

# Stage specific file or all files
git add <file>
git add .

# Commit staged changes
git commit -m "feat: descriptive commit message"

# Modify the most recent local commit message or contents
git commit --amend -m "feat: updated message"
```

---

### 3. Branch Operations
```bash
# List local branches (* marks active branch)
git branch

# List all branches including remotes
git branch -a

# Switch to an existing branch
git switch <branch-name>

# Create and switch to a new branch from current HEAD
git switch -c <new-branch>

# Create and switch to a new branch from a specific base
git switch -c <new-branch> <base-branch>

# Rename current branch
git branch -m <new-branch-name>

# Safe delete branch (must already be merged)
git branch -d <branch-name>

# Force delete branch
git branch -D <branch-name>
```

---

### 4. Merging, Rebasing & Integration
```bash
# Merge a branch into your current branch
git merge <feature-branch>

# Abort a merge conflict
git merge --abort

# Rebase current branch commits on top of target branch
git rebase <base-branch>

# Abort an active rebase
git rebase --abort

# Continue rebase after resolving conflicts
git rebase --continue
```

---

### 5. Remote Repositories & Collaboration
```bash
# View remote URLs
git remote -v

# Fetch updates from remote without modifying local files
git fetch origin

# Pull updates and merge into current local branch
git pull origin <branch-name>

# Push and set upstream tracking for a new branch
git push -u origin <branch-name>

# Standard push for an already tracked branch
git push

# Safe force-push (refuses push if remote has unseen changes)
git push origin <branch-name> --force-with-lease
```

---

### 6. Undoing Mistakes, Cleaning & Resetting
```bash
# Discard unstaged changes in a file
git restore <file>

# Discard all unstaged changes in the working tree
git restore .

# Unstage a file (keep local modifications)
git restore --staged <file>

# Remove untracked files and directories (-f = force, -d = directories)
git clean -fd

# Soft reset (moves HEAD back, keeps all changes staged)
git reset --soft HEAD~1

# Mixed reset (default: moves HEAD back, keeps changes unstaged)
git reset HEAD~1

# Hard reset (completely discards commits and working directory changes)
git reset --hard HEAD~1

# Create a new commit that safely inverts a previous commit
git revert <commit-hash>
```

---

### 7. Stashing (Temporary Work Saving)
```bash
# Shelve uncommitted tracked changes
git stash

# Shelve uncommitted changes including untracked files with a message
git stash push -u -m "WIP: feature in progress"

# View stashed items
git stash list

# Re-apply latest stash and remove it from list
git stash pop

# Re-apply latest stash and keep it in the list
git stash apply

# Discard latest stash
git stash drop
```

---

### 8. Inspection, Log & Troubleshooting
```bash
# Clean one-line visual history tree
git log --oneline --graph --decorate --all

# View changes introduced by a specific commit
git show <commit-hash>

# Check line-by-line file authorship
git blame <path/to/file>

# View history of all HEAD movements (recovers "lost" reset commits)
git reflog
```
