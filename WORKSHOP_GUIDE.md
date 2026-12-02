# Git & GitHub Collaboration Workshop — Instructor Guide

**Companion to:** *Git & GitHub Collaboration: From local version control to team pull requests, branch protection, and automated CI/CD workflows.*

**Workshop repository:** `git-collaboration-workshop`  
**Suggested audience:** 5–8 beginners/intermediate students  
**Suggested duration:** 2–2.5 hours (protect the hands-on exercise if time is tight)

This is a presenter runbook, not a replacement for the slides. Use the slides for the visual explanation and this guide for what to say, type, demonstrate, and check.

---

## 1. Before participants arrive

### Your preparation checklist

- [ ] Create a **public, empty** GitHub repository named `git-collaboration-workshop` (do not initialise it with a README, licence, or `.gitignore`).
- [ ] Prepare the files in `starter-repository/` from this pack.
- [ ] Test the initialisation and push commands in Section 3.
- [ ] Push the starter files to `main` before participants fork the project.
- [ ] Confirm the GitHub Actions workflow passes on `main`.
- [ ] Create labels: `good first issue`, `documentation`, `enhancement`, `bug`, and `help wanted`.
- [ ] Prepare one profile issue per participant. Assign one issue to each person; do not assign all participants to one issue.
- [ ] Decide how you will handle participants who cannot authenticate or install Git. Pair them with someone who is ready, or let them follow the demonstration.
- [ ] Have your own terminal, browser, and GitHub repository open.

### Ask participants to bring

- A GitHub account they can sign into.
- Git installed on their computer.
- A terminal (Git Bash is a convenient choice on Windows).
- A reliable internet connection.
- A code editor, such as VS Code.

**Authentication note:** GitHub does not accept an account password for ordinary Git-over-HTTPS pushes. Git Credential Manager / browser sign-in or SSH keys are the preferred approaches. Do not ask anyone to share passwords, personal access tokens, or private keys with you.

---

## 2. Session flow and slide map

| Slide/page | Section | Presenter objective |
| ---: | --- | --- |
| 2 | Git vs GitHub | Explain local version control versus hosted collaboration. |
| 3 | Installation and identity | Get everyone's Git identity and authentication ready. |
| 4 | Empty remote and local init | Demonstrate creating a local repo and connecting it to GitHub. |
| 5 | Three Git stages | Explain working tree, staging area, and local history. |
| 6 | Markdown and branches | Create a branch, edit a Markdown file, and commit it. |
| 7 | Repository structure | Explain the README, overview, contributing guide, and profile template. |
| 8 | Git hygiene | Explain what belongs in Git and what belongs in `.gitignore`. |
| 9 | Forks and remotes | Introduce `origin`, `upstream`, and keeping a fork in sync. |
| 10 | Issues | Show task scope, acceptance criteria, assignees, and labels. |
| 11 | Group exercise | Have everyone create a profile branch and PR. |
| 12 | Merge conflicts | Explain why conflicts occur and resolve one. |
| 13 | Commits and recovery | Teach Conventional Commits and useful safety commands. |
| 14 | Branch rules | Demonstrate protecting `main`. |
| 15 | GitHub Actions | Show CI running automatically on a PR. |
| 16 | Wrap-up | Reinforce the difference between committing and collaborating. |

Suggested time split: introduction and setup 20 minutes; Git basics 30 minutes; repository and collaboration concepts 25 minutes; group exercise 30–40 minutes; conflicts, conventions, and CI 25–35 minutes. Adjust to your actual time slot.

---

## 3. Demonstration: create and connect an empty repository

Create the empty remote repository on GitHub first. Then, in your terminal, replace `YOUR-USERNAME` with your GitHub username (or organisation name).

```bash
mkdir git-collaboration-workshop
cd git-collaboration-workshop

git init -b main

echo "# Git & GitHub Collaboration Workshop" > README.md

git status
git add README.md
git diff --staged
git commit -m "docs: add initial README"

git log --oneline

git remote add origin https://github.com/YOUR-USERNAME/git-collaboration-workshop.git
git remote -v
git push -u origin main
```

### Talking points

- `git init` creates the local repository and its metadata; it does not create a GitHub repository.
- `git status` tells you what Git sees: untracked, modified, staged, and branch information.
- `git add` stages selected changes. `git add .` stages changes under the current directory; it is not a substitute for checking what you are staging.
- `git diff` shows unstaged changes; `git diff --staged` shows what is staged for the next commit.
- `git commit` records a snapshot in the local repository. It does not upload anything.
- `git push` sends local commits to a remote.
- `origin` is simply the conventional name for the remote you cloned from or initially connected to. It is not a reserved Git keyword.
- `-u` / `--set-upstream` sets the tracking relationship for that local branch. Later `git push` and `git pull` can infer the remote branch.

**Do not confuse `git init` and `git clone`:** `init` starts a new local repository; `clone` copies an existing repository and configures a remote (normally named `origin`).

### Explain the three stages

1. **Working tree / working directory:** files you are editing.
2. **Staging area / index:** the changes selected for the next commit.
3. **Local repository:** committed history.

A commit is not the same as a push. You can make several local commits while offline and push them later.

---

## 4. Installation, identity, and authentication

Have participants run:

```bash
git --version

git config --global user.name "Your Name"
git config --global user.email "your-verified-github-email@example.com"

git config --list --show-origin
```

Optional default branch setting:

```bash
git config --global init.defaultBranch main
```

Explain that `user.name` and `user.email` are the author identity recorded in commits. The email should be associated with their GitHub account if they want commits attributed to that account. Git identity is not the same thing as authentication; it does not sign the user into GitHub.

If someone uses SSH, they can test their connection with:

```bash
ssh -T git@github.com
```

If they use HTTPS, let Git Credential Manager or the GitHub CLI handle authentication. Avoid spending the whole session configuring SSH for every participant; use the method that is already working on their machine.

---

## 5. Branching and Markdown demonstration

Show that a branch is an independent line of development, not a separate repository. It lets people work on a change without immediately changing `main`.

```bash
git switch -c docs/improve-readme
```

Edit `README.md`, then run:

```bash
git status
git diff

git add README.md
git diff --staged
git commit -m "docs: improve workshop README"
git push -u origin docs/improve-readme
```

To finish the local branch demonstration and make the README change part of
`main`, merge it locally (this is a teaching demonstration before the later
GitHub fork-and-PR exercise):

```bash
git switch main
git merge docs/improve-readme
git push origin main
```

You can show the older equivalent:

```bash
git checkout -b docs/improve-readme
```

Do not create the same branch twice; choose one command for the live demonstration.

### Branch naming examples

```text
feat/add-login
fix/navbar-overflow
docs/improve-readme
refactor/user-service
chore/update-dependencies
ci/add-markdown-check
```

Explain that branch naming is a team convention, not something Git enforces automatically.

### Conventional Commit examples

```text
docs: add initial README
feat: add contributor profile
fix: correct broken documentation link
ci: add Markdown validation
chore: update dependencies
```

Format:

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

`feat` and `fix` have defined meanings in the Conventional Commits specification. Teams may use additional types such as `docs`, `test`, `ci`, and `chore`. A breaking change can be marked with `!` before the colon and/or a `BREAKING CHANGE:` footer.

Reference: <https://www.conventionalcommits.org/en/v1.0.0/>

---

## 6. Populate the starter repository

Use the matching files supplied in `starter-repository/`. Copy them into the root of your local repository so the directory structure matches:

```text
git-collaboration-workshop/
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── .markdownlint-cli2.jsonc
├── docs/
│   └── PROJECT_OVERVIEW.md
├── contributors/
│   └── template.md
└── .github/
    ├── ISSUE_TEMPLATE/
    │   └── add-contributor.md
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
        └── validate.yml
```

The responsibilities are different:

- `README.md`: the front door; explains what the project is and how to get started.
- `docs/PROJECT_OVERVIEW.md`: more detailed scope, learning outcomes, and repository layout.
- `CONTRIBUTING.md`: the rules and steps for making a contribution.
- `contributors/template.md`: the format participants copy to make their own profile.
- `.gitignore`: patterns for files Git should not track.
- `.github/ISSUE_TEMPLATE/`: reusable issue form/template.
- `.github/PULL_REQUEST_TEMPLATE.md`: a checklist inserted when a PR is opened.
- `.github/workflows/validate.yml`: an automated Markdown lint check.

If you already made a minimal README in Section 3, replace it with the supplied README now. Then commit and push the rest of the prepared files. For example:

```bash
git switch main
# Copy the starter files into this repository first.

git add .
git diff --staged
git commit -m "docs: add workshop contribution materials"
git push origin main
```

If you want to demonstrate a branch and merge before this point, create the branch, edit the README, commit it, switch back to `main`, and merge it locally before pushing. Do not ask participants to fork until the starter files are on the original repository's `main` branch.

---

## 7. What belongs in Git and what belongs in `.gitignore`

Usually commit:

- Source code and documentation.
- Configuration needed by the project.
- Lockfiles such as `package-lock.json`.
- `.gitignore` itself.
- GitHub Actions workflow files.
- `.env.example` with placeholder values only.

Usually ignore:

- Actual `.env` files and credentials.
- Dependency folders such as `node_modules/`.
- Generated build output such as `dist/` and `build/`.
- Logs, caches, and OS-generated clutter.
- Personal editor settings unless the team intentionally shares them.

Important: `.gitignore` only prevents untracked matching files from being added automatically. It does not remove a file that is already tracked. If a secret was committed, removing it in a later commit does not make the exposed secret safe; revoke/rotate it and follow the repository's incident process.

Useful checks:

```bash
git status
git check-ignore -v path/to/file
```

---

## 8. Forks, clones, `origin`, and `upstream`

### The mental model

- **Original repository:** the workshop repository you own. Participants propose changes to this repository.
- **Fork:** a GitHub-side copy under each participant's account.
- **Clone:** a local copy on a participant's computer.
- **`origin`:** the participant's fork, which is where they push their branches.
- **`upstream`:** the original workshop repository, from which they fetch updates.

After participants fork the original repository, each participant runs:

```bash
git clone https://github.com/PARTICIPANT-USERNAME/git-collaboration-workshop.git
cd git-collaboration-workshop

git remote add upstream https://github.com/ORIGINAL-OWNER/git-collaboration-workshop.git
git remote -v
```

Expected idea (the URLs will differ):

```text
origin    https://github.com/PARTICIPANT-USERNAME/git-collaboration-workshop.git
upstream  https://github.com/ORIGINAL-OWNER/git-collaboration-workshop.git
```

### Keep the fork's `main` current

For a newly forked repository, `main` should initially match the original repository. To bring it up to date later:

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

`--ff-only` is a safe teaching choice when the local `main` is simply behind upstream and has no separate commits. If Git refuses because histories have diverged, stop and inspect rather than immediately forcing a merge or reset.

The final `git push origin main` updates the GitHub fork's `main`. If the purpose is only to create a new feature branch from the updated local `main`, that push is not strictly required; it keeps the fork's visible default branch synchronised.

### The participant's contribution flow

```bash
# Start from an updated local main branch
git switch main
git fetch upstream
git merge --ff-only upstream/main

# Create a branch for one task
git switch -c feat/add-PARTICIPANT-USERNAME-profile

# Create contributors/PARTICIPANT-USERNAME.md in the editor

git status
git add contributors/PARTICIPANT-USERNAME.md
git diff --staged
git commit -m "feat: add PARTICIPANT-USERNAME profile"
git push -u origin feat/add-PARTICIPANT-USERNAME-profile
```

Then open a Pull Request on GitHub with:

- **Base repository:** the original workshop repository.
- **Base branch:** `main` (for this workshop).
- **Head repository / fork:** the participant's fork.
- **Compare branch:** their feature branch.

The participant pushes to their fork; the Pull Request proposes that the original repository merge those changes. A PR from a fork does not mean the participant pushes directly to the original repository.

### Do participants work on their fork's `main`?

For this workshop, teach them **not to use `main` for task work**. Keep their fork's `main` as a clean copy that can be synced from upstream. Create a new feature branch for each issue. This makes it easier to keep work separate, open multiple PRs, and update the fork without mixing unfinished changes into the default branch.

This is a recommended collaboration practice, not a technical restriction in Git. In a repository where someone has direct write access, they might work in a branch on that repository without forking. The key habit is to isolate work in a branch and send it for review rather than pushing task changes straight to the protected default branch.

### After a PR is merged

Before starting the next task:

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

Then create a fresh feature branch from the updated `main`.

---

## 9. Issues and the group exercise

Create one issue per participant. Suggested title:

```text
feat: add <github-username> contributor profile
```

Use the body in `extra-copy-paste/EXERCISE_ISSUE_BODY.md`, assign one person, and add labels such as `good first issue` and `documentation`.

### Acceptance criteria

Each participant must:

- Create a new file named `contributors/<github-username>.md`.
- Follow `contributors/template.md`.
- Use a descriptive feature branch.
- Make a Conventional Commit.
- Push the branch to their fork.
- Open a PR to the original repository's `main`.
- Link the issue with `Closes #<issue-number>` in the PR description.

**Conflict-reduction rule:** one participant, one new file. Do not have everyone edit the README or the same shared file during this exercise. Separate files make conflicts unlikely, though they do not make conflicts impossible in every possible change.

### Your review checklist

- Is the PR targeting the original repository's `main`?
- Does the branch name describe the task?
- Is the commit message understandable and conventional?
- Is the new file in the correct directory?
- Does it follow the template?
- Does the PR explain the change and link the issue?
- Did the automated check pass?

---

## 10. Demonstrate a real merge conflict safely

Do this in a disposable local repository, not in the live workshop repo. It creates two branches from the same starting point, changes the same line differently, and merges one branch before the other.

```bash
mkdir git-conflict-demo
cd git-conflict-demo
git init -b main

echo "Favourite language: not decided" > language.txt
git add language.txt
git commit -m "docs: add conflict demo file"

# Branch A
git switch -c change/java
echo "Favourite language: Java" > language.txt
git add language.txt
git commit -m "docs: set favourite language to Java"

# Branch B starts from the original main, not from change/java
git switch main
git switch -c change/python
echo "Favourite language: Python" > language.txt
git add language.txt
git commit -m "docs: set favourite language to Python"

# Merge the first branch, then attempt the second
git switch main
git merge change/java
git merge change/python
```

The final merge should report a conflict in `language.txt`.

Open the file and show the markers:

```text
<<<<<<< HEAD
Favourite language: Java
=======
Favourite language: Python
>>>>>>> change/python
```

Explain:

- `HEAD` is the version from the branch currently checked out (`main` in this example).
- The separator divides the competing versions.
- The final marker identifies the incoming branch/commit context.
- The markers are instructions for the human; they are not valid content to leave in the file.

Resolve the file to a sensible final version, for example:

```text
Favourite languages: Java and Python
```

Then:

```bash
git add language.txt
git status
git commit -m "docs: resolve language file merge conflict"
```

A conflict is not necessarily caused by two people editing the same file. Git often merges separate sections of one file automatically. Conflicts arise when Git cannot safely determine how overlapping changes should be combined.

---

## 11. Commands to explain, not necessarily practise

| Command | Plain-English purpose |
| --- | --- |
| `git status` | See the current branch and working-tree state. |
| `git diff` | Inspect unstaged changes. |
| `git diff --staged` | Inspect staged changes. |
| `git log --oneline --graph --decorate --all` | View a compact branch/commit history. |
| `git branch -a` | List local and remote-tracking branches. |
| `git fetch` | Download remote updates without integrating them into the current branch. |
| `git pull` | Fetch and then integrate remote changes (usually by merge or configured rebase). |
| `git merge <branch>` | Integrate another branch into the current branch. |
| `git restore <file>` | Discard unstaged changes to a file. Use carefully. |
| `git restore --staged <file>` | Unstage a file without discarding its working-tree changes. |
| `git stash` / `git stash pop` | Temporarily save and later reapply uncommitted changes. |
| `git revert <commit>` | Make a new commit that reverses an earlier commit. Often appropriate for shared history. |
| `git reset` | Move the current branch reference and, depending on options, alter the index/working tree. Explain carefully. |
| `git cherry-pick <commit>` | Apply one existing commit onto the current branch. |
| `git rebase <branch>` | Reapply commits on a different base; avoid rewriting shared published history casually. |
| `git tag` | Mark a commit, often for a version/release. |
| `git remote -v` | Show configured remotes. |

### `git revert` versus `git reset`

- `revert` preserves the shared history and adds a new commit that undoes a previous change.
- `reset` moves the current branch pointer. Depending on `--soft`, `--mixed` (default), or `--hard`, it also changes the index and/or working tree.
- `git reset --hard` can permanently discard uncommitted work. Do not run it casually, and do not use it to rewrite a shared branch that others rely on.

### `git checkout` versus `git switch`

- `git checkout <branch>` switches branches.
- `git checkout -b <branch>` creates a branch and switches to it.
- `git switch <branch>` switches branches.
- `git switch -c <branch>` creates a branch and switches to it.

`git checkout` is an older multi-purpose command: it can switch branches, check out commits (detached `HEAD`), and restore file contents. Git introduced `git switch` for the branch-switching job and `git restore` for the file-restoration job. `checkout` is still valid and widely used; `switch` is often clearer for teaching because its purpose is narrower.

---

## 12. Branch protection and repository rules

On the original GitHub repository, open **Settings → Rules → Rulesets** (or the repository's branch protection settings, depending on the interface available).

For `main`, demonstrate these controls where available:

- Require a pull request before merging.
- Require status checks to pass before merging (after the workflow has run and its check is available).
- Require approvals if you have enough reviewers and the repository plan/settings permit it.
- Block force pushes.
- Optionally require conversations to be resolved.

For a small workshop, avoid requiring an approval from another person if that would block the only maintainer from completing a demonstration. Explain the reason for the rule even if you leave it disabled during the session.

A fork PR may trigger workflow checks, but GitHub can require approval before running workflows for first-time contributors. Check the Actions tab and approve the run if GitHub presents that prompt.

---

## 13. GitHub Actions: CI demonstration

The supplied `.github/workflows/validate.yml` runs Markdownlint when a PR targets `main` and when changes are pushed to `main`.

Explain the workflow vocabulary:

- **Workflow:** the automation file under `.github/workflows/`.
- **Trigger / event:** what starts it, such as `pull_request` or `push`.
- **Runner:** the machine that executes the workflow.
- **Job:** a group of steps running on a runner.
- **Step:** an individual action or shell command.
- **Status check:** the result GitHub can display on a PR and, optionally, require before merging.

### Live demonstration

1. Open a participant PR.
2. Open its **Checks** tab or the repository's **Actions** tab.
3. Show the workflow start and the Markdown lint result.
4. To demonstrate failure, temporarily add a deliberately bad Markdown pattern to a test branch (for example, omit the blank line around a list or heading), push, and show the check fail.
5. Fix the formatting, commit, and push again. The workflow runs again.

Do not deliberately break a participant's actual profile or the original `main` branch. Use your own demo branch and then close it or discard it.

The included workflow is **CI**, not a full deployment pipeline. Explain CD conceptually. Deployment can be a separate demonstration; do not imply that linting Markdown deploys a site.

---

## 14. Troubleshooting quick reference

### `Author identity unknown`

```bash
git config --global user.name "Your Name"
git config --global user.email "your-verified-github-email@example.com"
```

### `src refspec main does not match any`

There may be no commit yet, or the branch may not be named `main`.

```bash
git status
git branch --show-current
git log --oneline
```

Create the first commit before pushing. Check the branch name.

### `remote origin already exists`

Inspect the remote first:

```bash
git remote -v
```

If it points to the wrong URL, update it:

```bash
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

### `fatal: ... upstream already exists`

The remote has already been added. Check:

```bash
git remote -v
```

Do not add it again. If the URL is wrong, use `git remote set-url upstream <URL>`.

### Push rejected / non-fast-forward

Do not immediately force push. First inspect the branch and fetch remote information:

```bash
git status
git fetch
git log --oneline --graph --decorate --all
```

Then integrate the correct remote branch, resolve conflicts if necessary, and push again.

### `Permission denied` / authentication failure

Check that the remote URL points to the participant's fork, that the participant is signed in with the expected account, and that their credential manager or SSH key is configured. Never ask them to paste credentials into chat or the terminal for you to inspect.

### Accidental changes on `main`

Do not panic. Inspect `git status` first. If the change is uncommitted, discuss `git stash` or moving it to a branch. If it has already been committed or pushed, choose a safe correction with `git revert` where appropriate. Avoid `reset --hard` unless you fully understand what will be discarded.

---

## 15. Final workshop outcomes

By the end, participants should be able to:

- Explain Git versus GitHub.
- Initialise and clone repositories.
- Inspect, stage, commit, and push changes.
- Create and switch branches.
- Explain `origin` and `upstream`.
- Fork a repository and keep the fork's `main` synchronised.
- Create and assign issues.
- Submit a PR from a feature branch in their fork to the original repository.
- Read and resolve a basic merge conflict.
- Follow basic Conventional Commit and branch naming conventions.
- Explain `.gitignore`, branch rules, and GitHub Actions CI.

The practical finish line: each participant has pushed a feature branch and opened a PR for their own profile file.

---

## Further reading

- Git downloads: <https://git-scm.com/downloads>
- Git book: <https://git-scm.com/book/en/v2>
- `git switch`: <https://git-scm.com/docs/git-switch>
- `git checkout`: <https://git-scm.com/docs/git-checkout>
- GitHub — writing code for a project: <https://docs.github.com/en/pull-requests/concepts/writing-code-for-a-project>
- GitHub — creating a pull request from a fork: <https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork>
- Conventional Commits: <https://www.conventionalcommits.org/en/v1.0.0/>
- GitHub Actions: <https://docs.github.com/en/actions>
