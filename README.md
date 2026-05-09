# cpg-lab1: Branching, Git & Python Collaboration

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-Branching-orange?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Pull_Requests-black?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

---

## Scenario

Imagine you are part of a small development team building a shared Python application. Each team member is responsible for writing and owning at least one function. No one pushes directly to `main` - all changes flow through feature branches and Pull Requests. The goal is not just to build a working calculator, but to demonstrate that a team can collaborate on a single codebase without stepping on each other's work.

---

## What the Workflow Does

The collaborative Git workflow runs through 7 clear steps per contributor:

1. Accept the repository collaboration invitation from the repo owner (`@cloudfighter72`)
2. Clone the shared repository into a clean local working directory
3. Create a personal feature branch and switch into it
4. Write new Python functions and modify `calculator.py` locally
5. Stage all changes, commit, and push the branch to GitHub with upstream tracking set
6. Open a Pull Request from the feature branch into `main`
7. Have the PR reviewed and merged by a collaborator - completing the loop

---

## Repository Structure

```
cpg-lab1/
├── calculator.py     ← Shared calculator application (all contributors)
├── images/           ← Supporting image assets
├── .gitignore        ← Python gitignore (pycache, .pyc, venvs, etc.)
└── readme.md
```

---

## Application - Python Calculator

`calculator.py` is a console-based Python calculator that prompts the user to choose an arithmetic operation and enter two numbers. Each function was written by a specific contributor and is tagged in the source code.

### Functions in `calculator.py`

| Function | Operation | Contributor |
|---|---|---|
| `add(x, y)` | Returns `x + y` | cloudfighter72 |
| `subtract(x, y)` | Returns `x - y` | cloudfighter72 |
| `multiply(x, y)` | Returns `x * y` | cloudfighter72 |
| `divide(x, y)` | Returns `x / y` with zero-division guard | cloudfighter72 |
| `minus_one(x)` | Returns `x - 1` | rossislike |
| `modulo(x, y)` | Returns `x % y` with zero-division guard | mister_a ✅ |
| `power(x, y)` | Returns `x ** y` | mister_a ✅ |

### Running the Application

```bash
python calculator.py
```

The program prints a numbered menu, accepts a choice of `1` through `7`, takes two numeric inputs, and returns the result. Entering `q` exits the loop.

---

## Git Commands Used

### 1. `git clone`
**Definition:** Downloads a full copy of a remote repository, including all files, branches, and commit history - into a new local directory.  
**Why I used it:** The repository was owned by a teammate (`@cloudfighter72`). Cloning it was the first step to getting a local working copy I could branch off and make changes to.

---

### 2. `git branch <name>`
**Definition:** Creates a new branch at the current commit without switching to it.  
**Why I used it:** Created the `mister_a` branch locally before switching into it. Running `git branch` afterward confirmed both `main` and `mister_a` existed, with `main` still active at that point.

---

### 3. `git switch <branch>`
**Definition:** Switches the working directory to the named branch, making it the active branch for future commits.  
**Why I used it:** After creating `mister_a` with `git branch`, I used `git switch mister_a` to move onto it. The terminal prompt updated from `(main)` to `(mister_a)`, confirming the switch was successful.

---

### 4. `git status`
**Definition:** Displays the state of the working directory and staging area - showing which files are modified, staged, or untracked.  
**Why I used it:** Run twice: first to confirm `calculator.py` had unstaged modifications after editing it; second to confirm the file had moved to "Changes to be committed" after staging. It is the essential check-before-you-commit habit.

---

### 5. `git add -A`
**Definition:** Stages all changes in the repository - new files, modifications, and deletions - in one command. Equivalent to `git add --all`.  
**Why I used it:** Ensured that every change made to `calculator.py` on the `mister_a` branch was included in the upcoming commit, without needing to name the file explicitly.

---

### 6. `git commit -m "<message>"`
**Definition:** Records the staged snapshot to the local repository history with a short descriptive message.  
**Why I used it:** Committed the two new functions (`modulo` and `power`) as a single, clearly labelled checkpoint before pushing to the remote. Commit messages provide an auditable record of what changed and why.

---

### 7. `git push --set-upstream origin mister_a`
**Definition:** Pushes the local branch to the remote repository and sets it to track the corresponding remote branch. Only needed the first time a new branch is pushed; subsequent pushes on the same branch just need `git push`.  
**Why I used it:** The `mister_a` branch did not yet exist on GitHub. This command created it remotely and linked the local and remote branches together. GitHub responded in the terminal with a direct URL to open a Pull Request.

---

## Command Flags Summary

| Flag / Option | Command | Purpose |
|---|---|---|
| `-A` | `git add` | Stage all changes - new, modified, and deleted files |
| `--set-upstream` | `git push` | Create the remote branch and set local tracking on first push |
| `-m` | `git commit` | Attach an inline commit message without opening a text editor |

---

## Branching Summary

| Branch | Contributor | Status |
|---|---|---|
| `main` | cloudfighter72 (owner) | Default - protected, no direct pushes |
| `ross-branch` | rossislike | Active - PR #1 merged |
| `ernie-updates` | ernie-updates | Active |
| `mister_a` | Rastamonk01 (mister_a) | Merged via PR #3 ✅ |

Total branches visible on GitHub at time of submission: **5** (including `main`)

---

## Pull Request - mister_a update #3

| Field | Detail |
|---|---|
| PR title | `mister_a update #3` |
| URL | `github.com/cloudfighter72/cpg-lab1/pull/3` |
| From branch | `mister_a` |
| Into branch | `main` |
| Commits | 2 (`mister_a update` + `Merge branch 'main' into mister_a`) |
| Files changed | 1 (`calculator.py`) |
| Merged by | Rastamonk01 |
| Merge commit | `dd3fd1d` |
| Status | ✅ Merged and closed |

---

## My Contributions (mister_a)

Two functions were added to `calculator.py` on the `mister_a` branch:

```python
# ✅ mister_a: Modulo - returns the remainder of a division
def modulo(x, y):
    if y == 0:
        return "Error! Division by zero."
    return x % y

# ✅ mister_a: Power - raises x to the power of y
def power(x, y):
    return x ** y
```

Both functions were added to the interactive menu as options 6 and 7:

```python
print("6. Modulo (remainder)")   # ✅ mister_a
print("7. Power (x ^ y)")        # ✅ mister_a
```

---

## Git Workflow Used

```bash
# Step 1: Create a clean working directory and clone the shared repo
mkdir cpg_lab1_pull
cd cpg_lab1_pull
git clone https://github.com/cloudfighter72/cpg-lab1.git
cd cpg-lab1

# Step 2: Create and switch to the feature branch
git branch mister_a
git switch mister_a

# Step 3: Edit calculator.py - add modulo() and power() functions

# Step 4: Stage, verify, and commit
git status
git add -A
git status
git commit -m "mister_a update"

# Step 5: Push branch to GitHub and set upstream tracking
git push --set-upstream origin mister_a

# Step 6: Open Pull Request on GitHub and request merge into main
```

---

## Screenshots

| Screenshot | Description |
|---|---|
| `01_email_invite_cloudfighter.png` | GitHub collaboration invitation from `@cloudfighter72` for `cpg-lab1` |
| `02_calculator_edit.png` | VS Code showing `calculator.py` open with `modulo()` and `power()` functions added |
| `03_calculator_edit.png` | Close-up of `modulo()` and `power()` function definitions |
| `04_calculator_edit.png` | Menu options 6 and 7 added to the calculator UI loop |
| `05_calculator_clone.png` | Terminal - `git clone` output confirming successful repository download |
| `06_calculator_branch.png` | Terminal - `git branch mister_a` and `git switch mister_a` confirming branch creation and switch |
| `07_calculator_status_add.png` | Terminal - `git status` before and after `git add -A` showing staging progression |
| `08_calculator_push.png` | VS Code Source Control panel and terminal showing `git push --set-upstream origin mister_a` |
| `09_calculator_github_branches.png` | GitHub Branches page showing `main`, `mister_a`, `ernie-updates`, and `ross-branch` |
| `10_calculator_github_branches.png` | Close-up of the three active branches on GitHub |
| `11_calculator_github_branches.png` | GitHub Active Branches tab confirming all contributor branches are live |
| `12_calculator_compare_pull_request.png` | GitHub PR #3 open - ready to confirm merge into `main` |
| `13_calculator_merged_closed.png` | GitHub confirmation - PR successfully merged and closed |
| `14_calculator_confirmation.png` | Full PR #3 view showing merged status, 2 commits, and merge commit `dd3fd1d` |
