# git-practice

A practice repository for learning core Git and GitHub workflows, including branching, committing, pull requests, and stashing.

## Useful Git Notes

### 1. Basic Workflow
- `git status` — Check modified, staged, and untracked files.
- `git add .` — Stage all changes in the working directory for the next commit.
- `git commit -m "message"` — Save staged changes to the local repository history.
- `git push origin <branch-name>` — Upload local commits to the remote GitHub repository.

### 2. Branching & Pull Requests
- `git checkout -b <branch-name>` — Create a new branch and switch to it immediately.
- `git branch` — List all local branches and highlight the active branch.
- Always work on a feature branch instead of committing directly to `main`, then open a Pull Request for review.

### 3. Saving Temporary Work
- `git stash` — Temporarily save uncommitted changes without committing them.
- `git stash list` — View all saved stashes.
- `git stash pop` — Reapply the most recent stash and remove it from the stash list.
