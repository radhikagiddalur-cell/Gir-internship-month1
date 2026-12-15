# Day 6 — Git Branching & Merging

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 8 Dec 2026  
**Topics:** Git Branching and Merging  

## We can understand the following :-

- Create, list, rename, and switch branches.
- Understand why teams use branches for parallel development.
- Merge development work into another branch.
- Recognize fast-forward and three-way merge outcomes.
- Understand Git's `ort` merge strategy at a practical level.
- Create and resolve a simple merge conflict safely.

## Focus

`git branch` · `git switch` · `git merge` · Merge conflicts · Fast-forward · Three-way merge · `ort`

---

## 1. What is a Git branch?

A **branch** is a movable name that points to a commit. It lets us work on a feature or experiment without immediately changing the main line of development.

Think of `main` as the stable version of a project and `dev` as a separate workspace where upcoming changes are prepared.

![Branching overview](images/branching-overview.png)

### Why branches are useful

- **Parallel work:** different people can work on different tasks.
- **Isolation:** unfinished work does not have to be placed directly on `main`.
- **Safer collaboration:** changes can be reviewed before integration.
- **Experimentation:** try an idea and keep or discard it later.

A branch does not make a second full copy of the repository. It is a lightweight pointer to a commit.

## 2. Important branch commands

| Command | Purpose |
|---|---|
| `git branch` | List local branches; `*` marks the current branch |
| `git branch <name>` | Create a branch |
| `git switch <name>` | Switch to an existing branch |
| `git switch -c <name>` | Create and switch to a new branch |
| `git branch -m <new-name>` | Rename the current branch |
| `git branch -d <name>` | Delete a branch that Git considers merged |
| `git branch -D <name>` | Force-delete a branch (use carefully) |

We may use `git checkout`. The modern, clearer command for switching branches is `git switch`.

## 3. Practical session: `git-demo`, `main`, and `dev`

The trainer created a repository named **`git-demo`** and used `main` and `dev` to demonstrate branch-based development.

### Step 1 — Create or open the repository
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 48 56 PM" src="https://github.com/user-attachments/assets/567487db-4fb4-4d05-a472-2bfd2da1d127" />

If you are creating it locally for the first time:

```bash
mkdir git-demo
cd git-demo
git init
```

If Git initializes the default branch with another name and you want it to be `main`:

```bash
git branch -M main
```

If the repository already exists on GitHub, clone it instead:

```bash
git clone <repository-url>
cd git-demo
```

Do **one** of these setup paths, not both.

### Step 2 — Add a first file and make the initial commit

<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 49 04 PM" src="https://github.com/user-attachments/assets/646b1b14-3c54-44a1-a09e-3cdc85764792" />



```bash
echo "# Git Demo" > README.md
git status
git add README.md
git commit -m "Add initial README"
```

A commit records a snapshot of staged changes. `git status` helps you see which files are modified, staged, or untracked.

### Step 3 — Create the `dev` branch

<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 49 13 PM" src="https://github.com/user-attachments/assets/9ae9d056-bc2a-4846-9e2d-6b89ea159367" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 49 13 PM" src="https://github.com/user-attachments/assets/6e0dfad7-e561-48cd-b297-a4287f48aa39" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 50 38 PM" src="https://github.com/user-attachments/assets/0ccf1c41-a78f-498d-b5c3-65d57bdc997a" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 50 38 PM" src="https://github.com/user-attachments/assets/ab0aca20-3adb-4e38-bf27-d972fc7303ff" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 6 30 07 PM" src="https://github.com/user-attachments/assets/54544b44-d74f-4e35-bdc1-3b469297107b" />

```bash
git switch -c dev
```

This creates `dev` from the current commit and switches to it.

Check the branches:

```bash
git branch
```

Expected idea (the `*` indicates the active branch):

```text
* dev
  main
```

### Step 4 — Make a development change

<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 50 45 PM" src="https://github.com/user-attachments/assets/bc4b8356-b36b-44da-9eed-fea4693b029a" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 50 45 PM" src="https://github.com/user-attachments/assets/094ca996-2050-4484-b764-bb20c755bde4" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 50 45 PM" src="https://github.com/user-attachments/assets/dc360eee-d0f3-4dcd-b13b-799f7c803048" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 30 58 PM" src="https://github.com/user-attachments/assets/d9abe8dc-6478-431c-a352-1706024586bc" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 31 09 PM" src="https://github.com/user-attachments/assets/a9957817-6a5d-4f22-9e72-3ac2f0390733" />

<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 50 52 PM" src="https://github.com/user-attachments/assets/054c2de1-7280-4901-936e-bfbd760116e7" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 51 02 PM" src="https://github.com/user-attachments/assets/8d5424e4-7592-4842-a502-dd1b19d1b5ce" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 51 02 PM" src="https://github.com/user-attachments/assets/c39eac71-f520-46b2-ad19-d2e56febf8df" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 3 51 08 PM" src="https://github.com/user-attachments/assets/84b46c1d-b18e-40f2-91f1-b54f143da3f4" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 6 30 18 PM" src="https://github.com/user-attachments/assets/12d655f3-74c0-4225-a665-7d65da43df5a" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 7 01 06 PM" src="https://github.com/user-attachments/assets/b0c95165-e731-41e0-b845-4807286c549a" />

```bash
echo "Development work in progress" > development.txt
git add development.txt
git commit -m "Add development notes"
```

The new commit belongs to `dev`. Switch back to `main`:

```bash
git switch main
```

You will not see `development.txt` on `main` yet because that commit is on `dev`.

### Step 5 — Merge `dev` into `main`



```bash
git merge dev
```

If `main` has not received a separate commit since `dev` branched, Git may perform a **fast-forward** merge. Verify the result:

```bash
git log --oneline --graph --decorate --all
git status
```

The file from `dev` should now be present on `main`.

> **Direction matters:** the command `git merge dev` means “merge the changes from `dev` into the branch I am currently on.” So switch to the intended destination branch first.

---

## 4. What is `git merge`?

Merging combines changes from one branch into the branch currently checked out.

General pattern:

```bash
git switch <destination-branch>
git merge <source-branch>
```

Example:

```bash
git switch main
git merge dev
```

Before merging, it is good practice to:

1. Save or commit your work.
2. Check the current branch using `git branch`.
3. Check the working tree using `git status`.
4. Update your local branches if you are collaborating with others.
5. Merge the intended source branch into the intended destination branch.

## 5. Merge types

### A. Fast-forward merge

A fast-forward is possible when the destination branch has not moved forward independently since the source branch was created. Git can simply move the destination branch pointer forward to the newer commit.

```bash
git switch main
git merge dev
```

**Key points:**

- No merge commit is needed.
- The history remains a straight line.
- It is possible only when the destination is an ancestor of the source tip.

### B. Three-way merge

If both branches have new commits since they diverged, Git combines the two lines of development using their common ancestor. A merge commit records the integration.

![Merge types](images/merge-types.png)

To request a merge commit even when fast-forward would be possible:

```bash
git switch main
git merge --no-ff dev
```

`--no-ff` means “do not use fast-forward”; it asks Git to create a merge commit.

### Quick comparison

| Fast-forward | Three-way merge |
|---|---|
| Destination pointer moves forward | Git combines diverged histories |
| No merge commit is created | Usually creates a merge commit |
| Straight-line history | Records the merge point |
| Works when destination has not diverged | Used when branches have diverged |

---

## 6. What is the `ort` merge strategy?

`ort` is Git's modern default strategy for ordinary two-branch merges in current Git versions. The name comes from **“Ostensibly Recursive's Twin.”** It is the successor to the older `recursive` strategy.

For a normal merge, Git generally selects `ort` automatically:

```bash
git switch main
git merge dev
```

You normally do not need to type the strategy name. To explicitly request it:

```bash
git merge -s ort dev
```

**Remember:**

- `ort` is a **merge strategy**—the algorithm Git uses to combine histories and file changes.
- Fast-forward is a **merge outcome**—Git can move a branch pointer without creating a merge commit.
- They are not competing names for the same thing. If a fast-forward is possible, Git can fast-forward without needing a three-way content merge.

---

## 7. Practical conflict demonstration: `branch-A` and `branch-B`

The trainer created `branch-A` and `branch-B` to show what happens when two branches edit the same part of a file differently.

Follow these steps in a **practice repository**. If your trainer's repository already has these branches, inspect it first rather than recreating them.

### Step 1 — Start from a common base

Make sure the working tree is clean:

```bash
git status
```

Create a shared file on `main`:

```bash
git switch main
echo "Project status: starting" > status.txt
git add status.txt
git commit -m "Add shared status file"
```

### Step 2 — Create `branch-A` and change the same line

```bash
git switch -c branch-A
echo "Project status: completed by A" > status.txt
git add status.txt
git commit -m "Update status from branch A"
```

### Step 3 — Create `branch-B` from the common base

Switch back to `main` (the common base), then create branch B:

```bash
git switch main
git switch -c branch-B
echo "Project status: completed by B" > status.txt
git add status.txt
git commit -m "Update status from branch B"
```

**Important:** `branch-B` must be created from `main` here, not from `branch-A`. This makes the two branches diverge from the same starting commit.

### Step 4 — Try merging branch-B into branch-A

```bash
git switch branch-A
git merge branch-B
```

Git detects that both branches changed the same line in different ways. It reports a **merge conflict** and pauses the merge so a person can decide the correct final content.

### Step 5 — Inspect the conflict

```bash
git status
```

Open `status.txt`. A conflicted file may contain markers like these:

```text
<<<<<<< HEAD
Project status: completed by A
=======
Project status: completed by B
>>>>>>> branch-B
```

What the markers mean:

- `<<<<<<< HEAD` — the version from the branch currently checked out (`branch-A`).
- `=======` — separates the two versions.
- `>>>>>>> branch-B` — the incoming version from `branch-B`.

These markers are temporary instructions for resolving the conflict. They must not remain in the final file.

### Step 6 — Resolve the conflict

Decide what the project should say. For this demonstration, edit `status.txt` to contain:

```text
Project status: completed by A and B
```

Save the file. In a real project, choose the correct content with your teammate; do not automatically choose one side without understanding the change.

### Step 7 — Mark it resolved and complete the merge

```bash
git add status.txt
git status
git commit -m "Merge branch-B into branch-A and resolve conflict"
```

For a conflicted merge, `git add` marks the file as resolved; the commit completes the merge.

### Step 8 — Verify the history

```bash
git log --oneline --graph --decorate --all
```

You should be able to see the two branch histories and the merge commit.

![Conflict resolution workflow](images/conflict-resolution.png)
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 7 01 06 PM" src="https://github.com/user-attachments/assets/c37f41a3-fc63-4b34-8ba0-c089a30a2cb2" />


### If you want to cancel the merge

If you are still in the middle of a merge and want to return to the pre-merge state:

```bash
git merge --abort
```

Use this before completing the merge. If you have already committed, `git merge --abort` is no longer the way to undo it.

---

## 8. Common mistakes and fixes

| Mistake | Better approach |
|---|---|
| Merging while on the wrong branch | Run `git branch` and switch to the destination first |
| Creating branch B from branch A by accident | Switch to the common base branch before creating B |
| Forgetting to stage a resolved file | Run `git add <file>` after editing |
| Leaving conflict markers in the file | Search for `<<<<<<<`, `=======`, and `>>>>>>>` before committing |
| Deleting a branch before confirming its work is integrated | Inspect the graph and verify the merge first |
| Assuming every merge creates a merge commit | Check whether Git can fast-forward |

## 9. Useful commands for revision

```bash
git branch
git branch -a
git switch main
git switch -c feature-name
git status
git log --oneline --graph --decorate --all
git merge dev
git merge --no-ff dev
git merge -s ort dev
git merge --abort
```

## 10. Short notes

**1. What is a branch in Git?**  
A branch is a lightweight, movable pointer to a commit that provides an independent line of development.

**2. Why do developers create branches?**  
To develop features, fix bugs, and experiment separately without directly disturbing the stable branch.

**3. What does `git switch -c dev` do?**  
It creates a branch named `dev` and switches to it.

**4. What is merging?**  
Merging integrates changes from one branch into the currently checked-out branch.

**5. What is a fast-forward merge?**  
Git moves the destination branch pointer forward when it can do so without combining diverged histories.

**6. What is a three-way merge?**  
Git uses the common ancestor and the two branch tips to combine changes, generally recording the result in a merge commit.

**7. What is a merge conflict?**  
A conflict occurs when Git cannot automatically decide how to combine changes—for example, when two branches make incompatible edits to the same lines.

**8. What is `ort`?**  
It is Git's modern default merge strategy for ordinary two-branch merges.

**9. How do you complete a merge conflict resolution?**  
Edit the conflicted file, stage it with `git add`, and commit the merge.

**10. How do you cancel an unfinished merge?**  
Use `git merge --abort`.

---

## 11. Final learning summary

- `main` is commonly used for the stable project history; `dev` can hold upcoming development work.
- `git switch` changes the active branch.
- `git merge` integrates another branch into the current branch.
- Fast-forward moves a branch pointer; a three-way merge combines diverged histories.
- `ort` is the modern default merge strategy in current Git.
- A merge conflict requires careful review, editing, staging, and completion.

## 12. Practice checklist

- [ ] Create a repository named `git-demo`.
- [ ] Create and switch to `dev`.
- [ ] Commit a change on `dev`.
- [ ] Merge `dev` into `main`.
- [ ] Inspect the graph using `git log --oneline --graph --decorate --all`.
- [ ] Create `branch-A` and `branch-B` from a common base.
- [ ] Edit the same line differently in both branches.
- [ ] Merge and observe the conflict.
- [ ] Resolve the file, stage it, and complete the merge.

---

**Day 6 complete — Git Branching & Merging**

