# Day 7 — Git Collaboration: Fetch, Pull, Push & Pull Requests

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 9 December 2026  
**Topic:** Git Merge ,Conflict pull and push  

## Overview
This session focused on collaborating through remote Git repositories and structured code-review workflows. The practical used a repository named `git-demo`, with `main` and `dev` branches. The trainer also demonstrated merge conflicts using `branch-A` and `branch-B`.

## Learning outcomes
- Understand remote repositories.
- Differentiate `git fetch` and `git pull`.
- Push local commits to a remote repository.
- Understand and create GitHub pull requests.
- Merge branches and resolve merge conflicts.

## Topics
Git remote, Git fetch, Git pull, Git push, pull requests, Git merge, merge conflicts.

---

## 1. Local and remote repositories

A **local repository** is the Git project on your computer. A **remote repository** is a shared copy hosted on a service such as GitHub. Git commonly names the main remote `origin`.

```bash
git status
git remote -v
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

Replace the URL with your own repository URL. If `origin` already exists, do not add it again. Check it with `git remote -v`.

To update an existing remote URL:

```bash
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

## 2. Git push

`git push` sends committed local changes to a remote repository.

```bash
git status
git add .
git commit -m "Describe the changes"
git push origin main
```

To publish a new branch and set its upstream tracking branch:

```bash
git switch -c feature-name
# Make changes to project files
git add .
git commit -m "Add feature"
git push -u origin feature-name
```

After the upstream is configured, you can usually use `git push` while on that branch.

## 3. Git fetch

`git fetch` downloads new commits and branch information from the remote. It updates remote-tracking references such as `origin/main`, but does not merge those changes into your current branch or change your working files.

```bash
git fetch origin
git branch -r
git log --oneline --graph --all
```

Use fetch when you want to inspect remote updates before integrating them.

## 4. Git pull

`git pull` fetches remote updates and integrates them into the current branch. It is commonly described as fetch followed by merge, although Git can also be configured to rebase.

```bash
git switch main
git pull origin main
```

To explicitly request merge-based integration:

```bash
git pull --no-rebase origin main
```

### Fetch vs Pull

| Command | Meaning | Integrates into current branch? |
|---|---|---|
| `git fetch origin` | Downloads remote updates | No |
| `git pull origin main` | Fetches and integrates updates from `origin/main` | Yes, if there are changes |

**Memory tip:** Fetch = download and inspect. Pull = download and integrate.

## 5. Git merge

Merging combines the changes from one branch into the branch currently checked out. The current branch is the destination.

Example: merge `dev` into `main`.

```bash
git switch main
git pull origin main
git merge dev
git status
git push origin main
```

### Fast-forward merge
A fast-forward merge is possible when the destination branch has not advanced independently since the feature branch was created. Git can move the destination branch pointer forward to the newer commit. No separate merge commit is needed.

### ORT merge strategy
Modern Git uses the `ort` strategy by default for ordinary two-branch merges. When Git needs to combine diverged histories instead of fast-forwarding, this strategy performs the merge. The uploaded practical screenshots show Git reporting: `Merge made by the 'ort' strategy.`

## 6. Pull requests (PRs)

A **pull request** is a GitHub collaboration feature that proposes integrating changes from one branch into another. It allows teammates to review code, discuss changes, request updates, and approve the work before merging.

Typical workflow:

1. Create a feature branch from an up-to-date base branch.
2. Make changes and commit them.
3. Push the feature branch to GitHub.
4. Open the repository on GitHub.
5. Select **Compare & pull request**, or go to **Pull requests → New pull request**.
6. Select the base branch (for example, `main`) and compare branch (for example, `branch-A`).
7. Enter a clear title and description.
8. Create the pull request.
9. Review the changed files and address feedback if required.
10. After approval and required checks, merge the pull request using the repository's selected merge option.

Commands before opening a PR:

```bash
git switch -c feature-update
# Make and save changes
git add .
git commit -m "Update project"
git push -u origin feature-update
```

Then open a PR on GitHub from `feature-update` into `main`.

**Why pull requests are useful:** they provide a place for code review, discussion, feedback, and a record of proposed changes. A pull request is not the same thing as the `git pull` command.

## 7. Practical session — `git-demo`

The trainer demonstrated collaboration in `git-demo`, using `main` and `dev`, and then created `branch-A` and `branch-B` for conflict practice.

### A. Check repository state and remote


```bash
cd path/to/git-demo
git status
git branch
git remote -v
```

### B. Create and work on `dev`

```bash
git switch main
git pull origin main
git switch -c dev
```

Make a change in a file, then stage and commit it:

```bash
git status
git add .
git commit -m "Add development changes"
```

Publish the branch:

```bash
git push -u origin dev
```

If `dev` already exists locally, switch to it rather than creating it again:

```bash
git switch dev
```

### C. Fetch and inspect remote branches

```bash
git fetch origin
git branch -r
git log --oneline --graph --all
```

### D. Pull latest `main`

```bash
git switch main
git pull origin main
```

### E. Merge `dev` into `main`

```bash
git merge dev
git status
git log --oneline --graph --all
git push origin main
```

If the exercise requires a pull request, push `dev` and create a PR from `dev` into `main` on GitHub rather than merging locally.

### F. Create `branch-A` and `branch-B` for conflict practice

Start both branches from the same base commit. This is important because it lets the branches make separate edits to the same starting version.

```bash
git switch main
git pull origin main
git switch -c branch-A
```

Edit a line in a shared file such as `greetings.txt`, then commit:

```bash
git add greetings.txt
git commit -m "Update greeting from branch A"
```

Create the second branch from the common base:

```bash
git switch main
git switch -c branch-B
```

Edit the same line differently, then commit:

```bash
git add greetings.txt
git commit -m "Update greeting from branch B"
```

Try to merge branch A into branch B:

```bash
git merge branch-A
```

If both branches changed the same lines in incompatible ways, Git reports a merge conflict and pauses the merge until it is resolved.

## 8. Understanding and resolving a merge conflict

A merge conflict occurs when Git cannot automatically decide how to combine changes. Git marks the conflicting section in the file. It may look like this:

```text
<<<<<<< HEAD
Text from the branch currently checked out
=======
Text from the branch being merged
>>>>>>> branch-A
```

Resolution steps:

1. Run `git status` to identify conflicted files.
2. Open each conflicted file in VS Code or another editor.
3. Review both versions and decide what the final content should be.
4. Edit the file to contain the intended final text.
5. Remove all conflict marker lines (`<<<<<<<`, `=======`, and `>>>>>>>`).
6. Save the file.
7. Stage the resolved file and complete the merge.

```bash
git status
git add greetings.txt
git status
git commit
```

Git may open an editor for the merge commit message. Save and close it to finish the merge.

To cancel an unfinished merge:

```bash
git merge --abort
```

Use this only if you want to abandon the merge attempt. Check `git status` first.

## 9. Useful command reference

| Command | Purpose |
|---|---|
| `git remote -v` | View remote names and URLs |
| `git remote add origin URL` | Add a remote |
| `git fetch origin` | Download remote updates without merging |
| `git pull origin main` | Fetch and integrate `main` |
| `git push origin main` | Publish local `main` commits |
| `git push -u origin branch-name` | Publish a branch and set upstream |
| `git branch` | List local branches |
| `git switch branch-name` | Switch branches |
| `git switch -c branch-name` | Create and switch to a branch |
| `git merge branch-name` | Merge the named branch into the current branch |
| `git status` | Check repository state |
| `git log --oneline --graph --all` | View commit and branch history |
| `git merge --abort` | Cancel an unfinished merge |

## 10. Practical Implementation steps :-


### 1. Git merge dev
![Git merge dev](screenshots/01-git-merge-dev.png)

### 2. Create feature branch
![Create feature branch](screenshots/02-create-feature-branch.png)

### 3. Feature commits
![Feature commits](screenshots/03-feature-commits.png)

### 4. ORT merge
![ORT merge](screenshots/04-merge-feature-ort.png)

### 5. Verify merge history
![Merge history](screenshots/05-verify-merge-history.png)

### 6. Create branch A and B
![Create branches](screenshots/06-create-branch-a-branch-b.png)

### 7. Merge conflict
![Merge conflict](screenshots/07-merge-conflict-terminal.png)

### 8. Conflict editor
![Conflict editor](screenshots/08-conflict-editor-comparison.png)

### 9. Continue merge
![Continue merge](screenshots/09-merge-editor-continue.png)

### 10. Resolve conflict
![Resolve conflict](screenshots/10-resolve-conflict.png)

### 11. Complete merge
![Complete merge](screenshots/11-complete-conflict-merge.png)

### 12. Push branch
![Push branch](screenshots/12-push-branch-to-github.png)

### 13. GitHub branch view
![GitHub branch](screenshots/13-github-branch-view.png)

### 14. Resolved conflict on GitHub
![Resolved conflict](screenshots/14-github-resolved-conflict.png)

### 15. Verify final file
![Final file](screenshots/15-github-file-verification.png)

The `screenshots/` folder contains the practical images of Report 7 document. They are numbered in extraction order and show terminal commands, branch and merge output, conflict resolution in the editor, and GitHub branch / pull-request views.

The handwritten notes and diagrams on pages 1–3 of the uploaded report cover branch histories, fast-forward and ORT merge concepts, and conflict basics. Practical screenshots on pages 4–11 show the `git-demo` workflow, feature branch merges, `branch-A` / `branch-B` conflict handling, and GitHub branch / PR views.

## 11. What I learned

This session helped me understand how Git supports team collaboration. I learned that fetch downloads remote updates for inspection, pull integrates those updates into my current branch, and push publishes my commits. I also learned how pull requests support code review and how conflicts can be resolved by reviewing both versions and preparing one correct final file.

---

**Repository:** `git-demo`  
**Main branches:** `main`, `dev`  
**Conflict-practice branches:** `branch-A`, `branch-B`
