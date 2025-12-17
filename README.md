# Git & GitHub 

Prerequisites
- A computer with internet access.
- Basic command-line comfort (running a few commands in PowerShell or Terminal).

Quick setup (Windows PowerShell)
1. Install Git: https://git-scm.com/downloads and choose the defaults.
2. Create a free GitHub account: https://github.com/
3. Configure Git with your name and email:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.editor "code --wait"
```

Lesson outline (beginner-focused)
1. Version control concepts — what is VCS, why Git, local vs remote.
2. Git basics — `git init`, `git add`, `git commit`, `git status`, `git log`.
3. Branching & merging — create branches, switch, merge basics, simple conflicts.
4. Remotes & GitHub — `git remote`, `git push`, `git pull`, cloning a repo.
5. GitHub UI — repositories, README, issues, and creating a Pull Request (PR).
6. Pull Requests & reviews — open a PR, describe changes, basic review flow.


Essential commands (cheat-sheet)
- Initialize: `git init`
- Check status: `git status`
- Stage files: `git add <file>` or `git add .`
- Commit: `git commit -m "message"`
- See history: `git log --oneline --graph --all`
- Create branch: `git branch <name>`
- Switch branch: `git switch <name>` or `git checkout <name>`
- Merge branch: `git switch main` then `git merge <feature>`
- Clone remote: `git clone <url>`
- Add remote: `git remote add origin <url>`
- Push: `git push -u origin <branch>`
- Pull: `git pull`

Hands-on exercises (short, 20–40 minutes each)
1. Local repo basics
  - Create a new folder, run `git init`.
  - Create a file, `git add`, `git commit`.
  - Modify file, view `git status`, make another commit.

2. Branching practice
  - Create `feature` branch, switch to it, edit file, commit.
  - Switch back to `main`, merge `feature` into `main`.
  - Intentionally create a simple conflict and resolve it using an editor.

3. Remote + GitHub + PR
  - Create a new repo on GitHub (choose to initialize without README).
  - Locally: `git remote add origin <repo-url>` then `git push -u origin main`.
  - Create a branch, push it, then open a Pull Request on GitHub.
  - Merge the PR via the GitHub UI.

Assessment checklist (quick self-test)
- Can you initialize a repo and make commits?
- Can you create and switch branches, then merge them?
- Can you push a local repo to GitHub and open a PR?
- Can you resolve a simple merge conflict?


-feat: → new feature

-fix: → bug fix

-docs: → documentation

-style: → formatting changes

-refactor: → code changes without feature/bug impact

-test: → adding or updating tests

-chore: → maintenance tasks