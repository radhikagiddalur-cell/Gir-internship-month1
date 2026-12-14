# Day 5 · Git Fundamentals — Four Stages and Version Control

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 4 December 2026  
**Topic:** Git Basics  

## Overview
This session introduced version control and the fundamental Git workflow. During the practical, we created a repository named `git-demo`, added files, committed the changes, and pushed them to `origin main`.

## Learning outcomes
- Initialize Git repositories.
- Understand the working directory and staging area.
- Commit changes to the local repository.
- Push commits to a remote repository.

## 1. What is version control?
Version control records changes to project files over time. It helps developers track progress, review history, recover earlier committed work, and collaborate with others.

<img width="1000" height="500" alt="IMG_20261213_235628" src="https://github.com/user-attachments/assets/ba9e7127-4116-4599-a708-4d0e3da0dd56" />
<img width="1000" height="600" alt="IMG_20261213_235647" src="https://github.com/user-attachments/assets/203e7a52-edb6-413a-9e39-19500319c6e0" />

### Why version control is useful
- **History:** review how a project changed over time.
- **Recovery:** return to an earlier committed version when needed.
- **Collaboration:** share project history with other contributors.
- **Traceability:** commits include messages describing changes.

## 2. What is Git?
Git is a distributed version control system. It tracks changes in a project and stores commits in a local repository. Developers can exchange commits with a remote repository such as GitHub.

<img width="800" height="1000" alt="IMG_20261213_235601" src="https://github.com/user-attachments/assets/f30d2a9b-d8b2-4209-8b70-51db87198f8a" />


## 3. The four stages of Git

![Git four stages](images/git-four-stages.png)

### Stage 1 — Working directory
The working directory is the project folder where files are created, edited, or deleted. Changes here are not automatically included in a commit.

```bash
git status
```
This command shows the current branch and the state of files.

### Stage 2 — Staging area
The staging area is where we select changes to include in the next commit.

```bash
git add filename
```
Stages one selected file.

```bash
git add .
```
Stages all changes in the current directory and its subdirectories.

```bash
git status
```
Checks which changes are staged.

### Stage 3 — Local repository (commit)
A commit records the staged changes in the local Git repository.

```bash
git commit -m "Add project files"
```

Use a meaningful message that describes the changes. To view commit history:

```bash
git log --oneline
```

### Stage 4 — Remote repository (push)
A remote repository is hosted elsewhere, for example on GitHub. In this practical, the remote was named `origin` and the branch was `main`.

```bash
git push origin main
```
This sends local commits on `main` to the remote named `origin`.

## 4. Practical — Creating and pushing `git-demo`

The following sequence documents the practical performed during the workshop. If you have already created this repository, use the commands as a record and do not repeat steps unnecessarily.

### Step 1 — Create a project folder

```bash
mkdir git-demo
cd git-demo
```

### Step 2 — Initialize Git

```bash
git init
```
This initializes a new local Git repository in the current folder.

### Step 3 — Create or add project files

For a simple example, create a README:

```bash
echo "# Git Demo" > README.md
```
During the workshop, we added project files to the `git-demo` repository.

### Step 4 — Check the working directory

```bash
git status
```
New files may appear as untracked.

### Step 5 — Stage the files

```bash
git add .
git status
```
The selected files should now appear under changes to be committed.

### Step 6 — Commit the changes

```bash
git commit -m "Initial commit"
```
This records the staged changes in the local repository.

### Step 7 — Connect the GitHub remote

Create the GitHub repository, copy its HTTPS or SSH URL, and connect it:

```bash
git remote add origin <YOUR-GITHUB-REPOSITORY-URL>
```
Replace the placeholder with your actual repository URL. Do not type the angle brackets. If `origin` is already configured, do not add it again.

Check the remote:

```bash
git remote -v
```

### Step 8 — Push to `origin main`

If your branch is already named `main`:

```bash
git push -u origin main
```

If your branch has another name and the workshop requires `main`, rename it first:

```bash
git branch -M main
git push -u origin main
```

The `-u` option sets the upstream tracking relationship for future pushes.

### Step 9 — Verify the result

```bash
git status
git log --oneline
git remote -v
```
Open your GitHub repository and confirm that the files and commit are visible.

## 5. Important Git commands — quick reference

| Command | Purpose |
|---|---|
| `git init` | Initialize a local repository |
| `git status` | Check repository and file states |
| `git add filename` | Stage a selected file |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Record staged changes locally |
| `git log --oneline` | View compact commit history |
| `git remote -v` | View configured remotes |
| `git push origin main` | Push the `main` branch to `origin` |
| `git pull` | Fetch and integrate remote changes |

## 6. Important terms
- **Repository:** the project and its Git-tracked history.
- **Working directory:** where files are created and edited.
- **Staging area:** selected changes prepared for the next commit.
- **Commit:** a saved checkpoint in local Git history.
- **Remote:** a linked repository hosted elsewhere.
- **`origin`:** the conventional name often given to the main remote.
- **`main`:** the branch used in this practical.


## 7. Practical steps :-

1. Creating or opening the `git-demo` folder.
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 2 25 17 PM" src="https://github.com/user-attachments/assets/03ae5623-89bb-49c9-ab45-42e97dc7555e" />


2. Running `git init`.
3. Creating or adding project files.
4. Running `git status` before staging.
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 2 25 29 PM" src="https://github.com/user-attachments/assets/952198e2-2e54-407f-ac41-fd8a130c59f4" />

5. Running `git add` and checking staged changes.
6. Successful `git commit`.
7. Viewing history with `git log --oneline`.
8. Checking the remote with `git remote -v`.
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 2 25 39 PM" src="https://github.com/user-attachments/assets/9ef7f226-bd0f-478a-b406-1091f6bc7641" />


9. Successful `git push origin main`.
10. GitHub repository showing the pushed files and commit.
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 2 28 21 PM" src="https://github.com/user-attachments/assets/33f20aca-4c42-4d22-977c-98ebdb2920cb" />

Suggested filenames:
- `01-git-init.png`
- `02-working-directory-status.png`
- `03-staging-area.png`
- `04-commit.png`
- `05-remote-origin.png`
- `06-git-push-success.png`
- `07-github-repository.png`

## 8. What I learned
During the practical, I created a repository named `git-demo`, added project files, staged the changes, committed them, and pushed the commits to `origin main`. This helped me understand how changes move through the four stages and how Git supports version control.

