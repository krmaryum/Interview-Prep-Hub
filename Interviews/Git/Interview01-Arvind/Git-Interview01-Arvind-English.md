# Git — Interview 01 Notes (English)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Git (version control) — interview preparation |
| **Mode** | Single interview — validated with current official docs |
| **Video** | Edureka — Git Interview Questions (beginner, intermediate, advanced) — speaker: Arvind (Edureka) — link: Not provided |
| **Date checked** | 30 Nov 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance

| Item | Details |
|---|---|
| **Speaker** | Arvind (Edureka) |
| **Interviewer** | None — a Q&A teaching video with slides and Jenkins screenshots |
| **Channel** | Edureka (YouTube) |
| **Date / length** | Not stated in the transcript |
| **Original questions** | 50 questions (beginner → intermediate → advanced) |
| **In this file** | 54 questions (repeats merged; 7 added from current practice) |
| **Questions per level** | Beginner 20 · Intermediate 24 · Advanced 10 |
| **Validation result** | Verified 31 · Updated 14 · Wrong in video 2 · Added 7 |
| **Main topics** | Git vs SVN/GitHub, repositories, staging, commit/amend, conflicts, pull vs fetch, stash, branching strategies, GitFlow, forking, HEAD/index, rebase vs merge, revert vs reset, squash, bisect, hooks, cherry-pick, reflog, Jenkins |

### How to read this file

- Questions go **Beginner → Intermediate → Advanced**. Each shows its level and its original question number in the video (e.g. *Video Q7*), so you can find it in the recording.
- **[Verified]** = still correct today · **[Updated]** = old/deprecated, corrected · **[Wrong in video]** = corrected answer · **[Added - not in video]** = important question the video did not cover.
- Every change is listed in the **Validation table**; every misheard word in the **Corrections table**. Sponsor ads in the transcript were removed.

## Overview Table

(Also saved as image: `Git-Interview01-Arvind-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | What is Git? | Distributed version control system; full history on every clone; no single point of failure | `git --version` | Verified |
| 2 | Beginner | What is a distributed version control system? | Every contributor has a full local clone; commit locally; pull to update, push to share | `git pull / git push` | Updated |
| 3 | Beginner | What are the advantages of using a version control system? | Parallel work, merge changes, every version kept, message per change, who changed what, backup via clones | `git log` | Verified |
| 4 | Beginner | What is the difference between Git and SVN? | Git = distributed, offline commits, fast; SVN = centralized, history on server, online commits only | `-` | Updated |
| 5 | Beginner | What is the difference between Git and GitHub? | Git = the version control tool; GitHub = web hosting service for Git repos + collaboration features | `-` | Verified |
| 6 | Beginner | Which language is Git written in, and why? | Mainly C — fast, low runtime overhead (plus shell/Perl scripts) | `-` | Verified |
| 7 | Beginner | Name some Git repository hosting services. | GitHub, GitLab, Bitbucket, Azure Repos, SourceForge, Gitea; GitHub most popular | `-` | Updated |
| 8 | Beginner | What is a repository in Git? | Place where Git stores files and their full history — local (.git) or remote (e.g. origin on GitHub) | `git init` | Verified |
| 9 | Beginner | What is a bare repository? | Only version-control data (contents of .git at top level), no working files; used as central/server repos | `git init --bare project.git` | Verified |
| 10 | Beginner | What is a commit message? | Text describing what a commit changes and why; git commit -m "message" | `git commit -m "Fix login bug"` | Verified |
| 11 | Beginner | Explain some basic Git commands. | init, status, clone, add, commit, push (plus pull, log, branch) | `git init; git add .; git commit -m "msg"; git push origin main` | Updated |
| 12 | Beginner | How do you fix a broken (last) commit? | git commit --amend — edit the last commit's message and/or add staged changes | `git commit --amend` | Verified |
| 13 | Beginner | What is a conflict in Git, and how do you resolve it? | Same lines edited in two branches, or edit vs delete; fix markers → git add → git commit | `git status; git add file; git commit` | Verified |
| 14 | Beginner | How do you revert a commit that has already been pushed and made public? | Fix in a new commit, or git revert &lt;hash&gt; (new commit undoing it) — never rewrite public history | `git revert <commit-id>` | Verified |
| 15 | Beginner | What is the difference between git pull and git fetch? | fetch downloads new commits into remote-tracking branches (origin/main) without changing your branch; pull = fetch + merge | `git fetch origin; git merge origin/main` | Updated |
| 16 | Beginner | What is the staging area (index) in Git? | Intermediate area where changes are prepared and reviewed before commit (git add) | `git add file; git diff --staged` | Verified |
| 17 | Beginner | What is SubGit? | Tool for SVN → Git migration; writable two-way Git mirror of an SVN repo | `subgit import --svn-url <url> repo.git` | Updated |
| 18 | Beginner | What is git instaweb used for? | Starts a web server (gitweb) and opens a browser to browse the local repository | `git instaweb --httpd=python` | Verified |
| 19 | Beginner | What is .gitignore? | File listing patterns Git should not track (build output, logs, secrets, node_modules) | `echo "*.log" >> .gitignore` | Added - not in video |
| 20 | Beginner | How do you authenticate to GitHub from Git today? | No account passwords since Aug 2021 — use SSH keys or a personal access token (PAT) / credential manager | `ssh-keygen -t ed25519; ssh -T git@github.com` | Added - not in video |
| 21 | Intermediate | What does "git ls-tree" show? (asked in the video as "What is Git history?") | Lists a tree object — mode, type, SHA-1 and name of each item (blob or tree) | `git ls-tree HEAD` | Wrong in video |
| 22 | Intermediate | What is git stash? | Saves uncommitted (tracked + staged) changes on a stack so you can switch branches; reapply later | `git stash push -m "wip"` | Verified |
| 23 | Intermediate | What do git stash apply and git stash drop do? | apply = bring stashed changes back (stash stays); drop = delete a stash entry; pop = apply + drop | `git stash list; git stash apply stash@{1}; git stash drop` | Verified |
| 24 | Intermediate | What work is restored when a deleted branch is recovered? | The commits the branch pointed to (via reflog); uncommitted/untracked work is not part of a branch | `git reflog; git branch <name> <sha>` | Wrong in video |
| 25 | Intermediate | What is the difference between git status and git diff? | status = which files are modified/staged/untracked (summary); diff = the exact line changes | `git status; git diff; git diff --staged` | Updated |
| 26 | Intermediate | What is the difference between git clone and git remote? | remote = named URL entry in config; clone = copy an existing repo into a new directory (sets origin) | `git remote -v` | Verified |
| 27 | Intermediate | How do you find the list of files changed in a particular commit? | git diff-tree -r &lt;hash&gt;; --no-commit-id --name-only for just file paths; or git show --name-only | `git diff-tree --no-commit-id --name-only -r <hash>` | Updated |
| 28 | Intermediate | What is the function of git config? | Set Git settings (user.name, user.email, editor, default branch) at system/global/local level | `git config --global user.name "Your Name"` | Verified |
| 29 | Intermediate | What does a commit object contain? | Tree (snapshot of files), parent commit(s), author/committer, message; identified by a SHA-1 hash | `git cat-file -p HEAD` | Updated |
| 30 | Intermediate | Describe the branching strategies you have used. | Feature branching, task branching (task key in name), release branching (only fixes, merge to master + develop, tag) | `git switch -c feature/login` | Verified |
| 31 | Intermediate | What are the advantages of the forking workflow? | Each developer has their own server-side repo; only maintainers push to official repo; contributions via pull requests | `-` | Verified |
| 32 | Intermediate | How do you know if a branch has already been merged into master? | git branch --merged / --no-merged | `git branch --merged main` | Verified |
| 33 | Intermediate | Why is it better to create an additional commit rather than amend an existing one? | Amend destroys the previous saved state; overused amend grows commits with unrelated changes; rewrites shared history | `-` | Verified |
| 34 | Intermediate | What does the hooks directory contain? | .git/hooks — scripts run automatically on Git events (pre-commit, commit-msg, post-commit, pre-push) | `ls .git/hooks` | Verified |
| 35 | Intermediate | How do you remove a file from Git without removing it from your file system? | git rm --cached &lt;file&gt; + add to .gitignore; git restore --staged / git reset &lt;file&gt; only unstages | `git rm --cached secret.env` | Updated |
| 36 | Intermediate | Explain the Git workflow (GitFlow). | Two long-running branches — master (production-ready) and develop (integration); feature, release, hotfix branches | `-` | Verified |
| 37 | Intermediate | Explain the difference between HEAD, the working tree and the index. | Working tree = files you edit; index = staging file (paths, SHA-1, timestamps); HEAD = last commit of the checked-out branch | `git status` | Verified |
| 38 | Intermediate | What is the difference between fork, branch and clone? | Fork = server-side copy on the hosting platform; clone = local copy of a repo; branch = separate line of development inside a repo | `git clone <url>; git branch feature-x` | Verified |
| 39 | Intermediate | What are the different ways to refer to a commit? | Full/short hash, branch and tag names (refs), HEAD, HEAD~2, HEAD^2, @{n} reflog, origin/main | `git show HEAD~2` | Updated |
| 40 | Intermediate | What is the difference between rebasing and merging? | Rebase rewrites history into a straight line; merge joins histories with a merge commit | `git rebase main; git merge feature` | Verified |
| 41 | Intermediate | What is the difference between git revert and git reset? | reset moves the branch pointer (soft/mixed/hard) and changes history; revert adds a new undo commit | `git reset --hard HEAD~1; git revert <hash>` | Updated |
| 42 | Intermediate | What are Git tags (lightweight vs annotated)? | Named pointer to a commit, used for releases; annotated tags store author, date, message | `git tag -a v1.0 -m "Release 1.0"; git push origin v1.0` | Added - not in video |
| 43 | Intermediate | What are git switch and git restore? | Newer commands that split git checkout — switch = change branches; restore = restore files / unstage | `git switch -c feature; git restore --staged file` | Added - not in video |
| 44 | Intermediate | What is a pull request? | Request (on GitHub/GitLab = merge request) to merge a branch, with code review and CI checks | `gh pr create` | Added - not in video |
| 45 | Advanced | How do you squash the last N commits into a single commit? | git reset --soft HEAD~N + git commit (new message) — or keep old messages with git log --format=%B; or git rebase -i | `git reset --soft HEAD~3 && git commit` | Verified |
| 46 | Advanced | What is git bisect, and how do you use it to find the source of a bug? | Binary search between a good and a bad commit to find the commit that introduced the bug | `git bisect start; git bisect bad; git bisect good v1.0` | Verified |
| 47 | Advanced | How do you integrate Git with Jenkins? | Install Git plugin (Manage Jenkins → Plugins), add credentials, set repo URL in job/Jenkinsfile, trigger by webhook | `-` | Updated |
| 48 | Advanced | How do you configure a repository to run code sanity-checking tools right before making commits? | pre-commit hook script (linters, formatters); non-zero exit blocks the commit | `.git/hooks/pre-commit` | Verified |
| 49 | Advanced | What is git cherry-pick? | Apply one specific commit from another branch onto the current branch (e.g. backport a fix) | `git cherry-pick <commit-hash>` | Verified |
| 50 | Advanced | What is git reflog? | Local log of every move of branch tips and HEAD (commits, checkouts, resets) — the safety net | `git reflog` | Verified |
| 51 | Advanced | How do you recover a deleted branch using git reflog? | git reflog → find the SHA where the branch was → git checkout -b &lt;branch&gt; &lt;sha&gt; | `git checkout -b preprod <sha>` | Updated |
| 52 | Advanced | Mention some git reflog subcommands. | show, expire, delete, exists (+ --help) | `git reflog show main` | Verified |
| 53 | Advanced | What is "git push --force-with-lease" and when should you use it? | Safer force-push after rewriting history — fails if someone else pushed in the meantime | `git push --force-with-lease` | Added - not in video |
| 54 | Advanced | SHA-1 or SHA-256 — which hash does Git use? | SHA-1 (hardened) by default; SHA-256 repos supported (git init --object-format=sha256); Git 3.0 plans SHA-256 default | `git init --object-format=sha256` | Added - not in video |

## Part 1 — Beginner

### Q1. [Beginner] What is Git?

*Source: Video Q1 · Status: **[Verified]***

Git is a **distributed version control system (DVCS)**. It **tracks changes** made to files and lets you **revert to any earlier change**.

Unlike centralised tools such as SVN, it **doesn't rely on one central server** to store all versions. **Every developer clones the repository and has the full project history on their own disk.** If the server goes down, you can copy a teammate's local repository and you have the code again. There is usually still one central (cloud) repository where developers push changes to share them with the team.

### Q2. [Beginner] What is a distributed version control system?

*Source: Video Q2 · Status: **[Updated]***

A DVCS **doesn't rely on a central server** to store the project and all its versions. **Every contributor has a local copy (clone) of the main repository** on their hard drive — the full history, not just the latest files. Developers **commit to their local repository** without any hassle (even offline). With **pull**, they update their local repository with new data from the central server; with **push**, they send their local commits to the main repository.

> **Correction:** the speaker said "pull … affects changes to the main repository from the local repository". That is **push**. **Pull brings changes in; push sends changes out.**

### Q3. [Beginner] What are the advantages of using a version control system?

*Source: Video Q3 · Status: **[Verified]***

- All team members can **work freely on any file at any time**.
- You can **merge everyone's changes** into a common version.
- **All previous versions and variants** are kept neatly; you can **get any version at any time** — a snapshot of the whole project.
- Every new version needs a **short description** of the change (commit message).
- You can see **what changed in a file's content and who changed it**.
- With a DVCS like Git, everyone has the **complete history**, so if the central server breaks down you can use any teammate's local repository.

### Q4. [Beginner] What is the difference between Git and SVN?

*Source: Video Q4 · Status: **[Updated]***

| Git | SVN (Subversion) |
|---|---|
| **Decentralised / distributed** | **Centralised** |
| "Third generation" version control | "Second generation" |
| Clients **clone the entire repository** (full history) | Version history is stored on the **server** |
| **Commits possible offline** | Commits only **online** (needs the server) |
| Push/pull operations are **faster** | Comparatively **slower** |
| Changes are shared when you **push** | Changes are shared when you commit to the server |

> **Correction:** the speaker said in Git "work is shared automatically by the commit command" and in SVN "nothing is shared automatically". It's the reverse: a **Git commit is local only — you must `git push` to share it**; an **SVN commit goes straight to the central server**, so others see it immediately.

### Q5. [Beginner] What is the difference between Git and GitHub?

*Source: Video Q5 · Status: **[Verified]***

| Git | GitHub |
|---|---|
| A **distributed version control system** (tool installed on your computer) | A **hosting service for Git repositories** (website/company) |
| Tracks changes in source code (or any set of files); coordinates work among programmers | Adds a **web-based graphical interface**, **access control**, collaboration features (pull requests, issues, code review), task management, CI (GitHub Actions) |
| Goals: **speed, data integrity, support for distributed non-linear workflows** | One of several hosts (GitLab, Bitbucket…) |

### Q6. [Beginner] Which language is Git written in, and why?

*Source: Video Q6 · Status: **[Verified]***

Git is written mainly in **C**. Mention the **reason** too: Git is fast, and C makes this possible by **avoiding the runtime overhead of high-level languages**. (Some helper commands use shell scripts and Perl; newer Git versions are starting to add optional Rust parts.)

### Q7. [Beginner] Name some Git repository hosting services.

*Source: Video Q7 · Status: **[Updated]***

**GitHub** (most popular), **GitLab**, **Bitbucket**, **SourceForge**, **GitHub Enterprise**; also **Azure DevOps Repos**, **Gitea/Forgejo** (self-hosted).

> **Correction:** "Git Enterprise" → **GitHub Enterprise** (or GitLab self-managed). Note: AWS CodeCommit closed to new customers in 2024.

### Q8. [Beginner] What is a repository in Git?

*Source: Video Q8 · Status: **[Verified]***

A **repository** is the place where Git stores all the files of a project **and their complete history**. It can be **local** (on your machine — the hidden `.git` folder holds the history) or **remote** (on a server such as GitHub, usually called `origin`).

### Q9. [Beginner] What is a bare repository?

*Source: Video Q9 · Status: **[Verified]***

| Bare repository | Normal (working) repository |
|---|---|
| Contains **only version-control information, no working files** | Two things: a **`.git` subdirectory** with all the revision history, and a **working tree** — checked-out copies of the project files |
| No `.git` subfolder — the **contents of `.git` sit directly in the main directory** | You edit files in the working tree |
| Used as the **central/server repository** people push to | Used by developers |

Create one with `git init --bare project.git`.

### Q10. [Beginner] What is a commit message?

*Source: Video Q10 · Status: **[Verified]***

A commit message is the **information you give with `git commit`** so everyone knows **what the change does** (and why). Syntax: **`git commit -m "message"`**. Good practice: a short summary line (about 50 characters), then a blank line and more detail if needed.

### Q11. [Beginner] Explain some basic Git commands.

*Source: Video Q11 · Status: **[Updated]***

| Command | Does |
|---|---|
| `git init` | Create a new local repository |
| `git status` | List files you changed and those you still need to add or commit |
| `git clone <url>` | Create a working copy of an existing (usually remote) repository |
| `git add <file>` | Add one or more files to the **staging area** |
| `git commit -m "msg"` | Commit the files added with `git add` (`-a` also commits changed tracked files) |
| `git push origin main` | Send your commits to the `main` branch of the remote repository |
| `git pull` / `git log` / `git branch` | Get updates / show history / list branches |

> **Update:** the speaker used `git push origin master`. GitHub and GitLab now name the default branch **`main`** (Git lets you set `init.defaultBranch`, and Git 3.0 plans `main` as the default). "Creates a working copy of a local repository" → clone usually copies a **remote** repository.

```bash
git init
git status
git add index.html
git commit -m "Add home page"
git remote add origin https://github.com/user/repo.git
git push -u origin main
```

### Q12. [Beginner] How do you fix a broken (last) commit?

*Source: Video Q12 · Status: **[Verified]***

Use **`git commit --amend`**. It opens the editor so you can **fix the last commit's message**; any changes you staged first are **added into that commit** too. Use `--amend --no-edit` to keep the message.

> **Note:** amending **rewrites** the last commit — don't amend a commit you've already pushed to a shared branch (you'd need a force-push).

### Q13. [Beginner] What is a conflict in Git, and how do you resolve it?

*Source: Video Q13, Q14 · Status: **[Verified]***

Git merges most changes automatically. A **conflict** arises when **two branches edit the same line of a file**, or when a file is **deleted in one branch but edited in the other**. Conflicts are common in team work.

**Steps to resolve:**

1. **Identify the files** causing the conflict (`git status` shows "both modified").
2. **Edit the files** — Git marks the conflict with `<<<<<<<`, `=======`, `>>>>>>>`; keep the right code and remove the markers.
3. **Add** the fixed files: `git add <file>`.
4. **Commit**: `git commit`.

To cancel the merge instead: `git merge --abort`.

```text
<<<<<<< HEAD
color = "blue"
=======
color = "green"
>>>>>>> feature/theme
```

### Q14. [Beginner] How do you revert a commit that has already been pushed and made public?

*Source: Video Q15, Q35 · Status: **[Verified]***

Mention **both approaches** — either may be right depending on the situation:

1. **Fix the bad file in a new commit** and push it (`git commit -m "fix…"`, `git push`). The most obvious way.
2. **`git revert <commit-id>`** — creates a **new commit that undoes all the changes** of the bad commit. You can revert one or more commits.

Because the commit is already public, **don't change history** (no `reset`/force-push). Alternatively you can check out the state of a file from an earlier commit and commit it again.

### Q15. [Beginner] What is the difference between git pull and git fetch?

*Source: Video Q17 · Status: **[Updated]***

- **`git pull`** downloads new commits from a branch of the central repository **and updates your local branch** (merges them in).
- **`git fetch`** downloads the new commits **but doesn't touch your working branch** — they are stored in **remote-tracking branches** like `origin/main`. To bring them into your branch you then **merge** (or rebase).

Remember: **`git pull` = `git fetch` + `git merge`** (or fetch + rebase with `git pull --rebase`).

> **Correction:** the speaker said fetch "stores the commits in a new branch in your local repository". More precisely, fetch updates the **remote-tracking branch** (`origin/<branch>`), not a new local branch.

### Q16. [Beginner] What is the staging area (index) in Git?

*Source: Video Q18 · Status: **[Verified]***

Before a commit is made, changes can be **prepared and reviewed in an intermediate area called the staging area (or index)**. `git add` moves changes into it; `git commit` records exactly what is staged. Flow: **working directory → (git add) → staging area → (git commit) → repository**.

### Q17. [Beginner] What is SubGit?

*Source: Video Q16 · Status: **[Updated]***

**SubGit** is a tool for **migrating from SVN (Subversion) to Git**. It creates a **writable Git mirror** of a local or remote Subversion repository, so you can use **both SVN and Git** as long as you like.

Advantages: a **fast one-time import** from SVN to Git; or a **bidirectional Git–SVN mirror** — people can push to Git or commit to SVN, and SubGit keeps them **synchronised**; it can be used with Atlassian Bitbucket.

> **Note:** "Bitbucket Server" reached end of support in 2024 (Bitbucket Data Center continues). Git's built-in **`git svn`** is another migration option.

### Q18. [Beginner] What is git instaweb used for?

*Source: Video Q19 · Status: **[Verified]***

**`git instaweb`** automatically **starts a web server with a web interface (gitweb) to your local repository** and opens it in a web browser. It needs a web server such as lighttpd, or you can use `--httpd=python`. Stop it with `git instaweb --stop`.

### Q19. [Beginner] What is .gitignore?

*Source: Added (not in video) · Status: **[Added - not in video]***

**`.gitignore`** is a file in the repository listing **file patterns Git should ignore** — e.g. build outputs, logs, `node_modules/`, `.env` secrets, IDE folders. Ignored files don't show up as untracked and aren't added by `git add .`. It only affects files that are **not already tracked** — for tracked files use `git rm --cached` first.

```text
# .gitignore
*.log
node_modules/
.env
build/
```

### Q20. [Beginner] How do you authenticate to GitHub from Git today?

*Source: Added (not in video) · Status: **[Added - not in video]***

GitHub **no longer accepts account passwords** for Git operations (since **13 August 2021**). Use one of:

- **SSH key** — `ssh-keygen -t ed25519`, add the public key to GitHub (Settings → SSH and GPG keys), use `git@github.com:user/repo.git` URLs.
- **HTTPS + personal access token (PAT)** — enter the token instead of the password, ideally stored by **Git Credential Manager** or `gh auth login`.


## Part 2 — Intermediate

### Q21. [Intermediate] What does "git ls-tree" show? (asked in the video as "What is Git history?")

*Source: Video Q20 · Status: **[Wrong in video]***

The answer given in the video — "represents a tree object including the mode and the name of each item and the SHA-1 value of the blob or the tree" — is the description of **`git ls-tree`**. It lists the contents of a **tree object** (a directory snapshot): for each entry the **mode** (permissions), **type** (blob = file, tree = folder), **SHA-1 hash** and **name**.

> **Wrong in video:** the question was read as "What is Git history?", but the answer describes `git ls-tree`. Git **history** is the chain of commits — view it with **`git log`** (`git log --oneline --graph --all`).

```text
$ git ls-tree HEAD
100644 blob a1b2c3...  README.md
040000 tree d4e5f6...  src
```

### Q22. [Intermediate] What is git stash?

*Source: Video Q21 · Status: **[Verified]***

**The need:** you're in the middle of work, things are messy, and you must **switch branches** to do something else — but you **don't want to commit half-done work**.

**`git stash`** takes your **modified tracked files and staged changes**, saves them on a **stack of unfinished changes**, and cleans your working directory. You can **reapply them at any time**. (Add `-u` to include untracked files.)

### Q23. [Intermediate] What do git stash apply and git stash drop do?

*Source: Video Q22, Q26 · Status: **[Verified]***

| Command | Does |
|---|---|
| `git stash apply` | Brings the saved changes back into your current working directory so you can **continue where you left off**; the stash entry **stays** in the list |
| `git stash drop` | **Removes** a stashed item — the **latest** one by default, or a specific one if given (e.g. `stash@{2}`) |
| `git stash pop` | apply + drop in one step |
| `git stash list` | Show all stashes |

### Q24. [Intermediate] What work is restored when a deleted branch is recovered?

*Source: Video Q23 · Status: **[Wrong in video]***

Recovering a deleted branch (with `git reflog` + `git branch <name> <sha>`) restores **all the commits the branch pointed to**. **Uncommitted changes and untracked files are not stored in a branch**, so they are not restored — which is why you should **always commit (or stash) your work**.

To see the log of references of a branch or tag: `git reflog show <ref>`.

> **Wrong in video:** the speaker said "the files which were stashed and saved in the stash index list will be recovered". Stashes are **separate** from branches — deleting or recovering a branch doesn't change them. What a recovered branch brings back is its **committed** work.

### Q25. [Intermediate] What is the difference between git status and git diff?

*Source: Video Q24 · Status: **[Updated]***

| `git status` | `git diff` |
|---|---|
| Shows **which files** are modified, staged or untracked — a **summary** of the working directory vs the index vs the last commit | Shows the **actual line-by-line changes** |
| Tells you what to add or commit next | `git diff` = working dir vs index; `git diff --staged` = index vs last commit; `git diff A B` = between commits |

### Q26. [Intermediate] What is the difference between git clone and git remote?

*Source: Video Q25 · Status: **[Verified]***

- **`git remote`** creates an entry in your Git config that gives a **name to a URL** (e.g. `git remote add origin <url>`); `git remote -v` lists them.
- **`git clone`** **creates a new repository by copying an existing one** from a URL, and automatically sets up the remote **`origin`**.

### Q27. [Intermediate] How do you find the list of files changed in a particular commit?

*Source: Video Q27 · Status: **[Updated]***

**`git diff-tree -r <hash>`** lists all files changed or added in that commit. **`-r`** makes it list individual files instead of collapsing them into top-level directory names.

To impress the interviewer: hide the extra output with two flags — **`--no-commit-id`** removes the commit hash from the output and **`--name-only`** prints only the file names (no mode/hash details). `git show --name-only <hash>` also works.

> **Correction:** the speaker said `--name-only` prints "the name of the files instead of their paths" — it prints the file **paths** (e.g. `src/app.js`), just without the extra diff details.

```bash
git diff-tree -r 3f2a9c1
git diff-tree --no-commit-id --name-only -r 3f2a9c1
git show --name-only 3f2a9c1
```

### Q28. [Intermediate] What is the function of git config?

*Source: Video Q28 · Status: **[Verified]***

Git associates every commit with an **identity** (name and email). **`git config`** changes your Git configuration — including your username and email — so everyone knows who made each commit. Levels: `--system`, `--global` (your user), and local (one repository). `git config --list` shows the settings.

```bash
git config --global user.name "Muhammad Khalid Khan"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```

### Q29. [Intermediate] What does a commit object contain?

*Source: Video Q29 · Status: **[Updated]***

| Part | Meaning |
|---|---|
| **Tree** | Pointer to the set of files — the **state of the project** at that moment |
| **Parent(s)** | Reference to the parent commit(s) (two for a merge commit) |
| **Author / committer** | Who wrote it and who committed it, with timestamps |
| **Message** | The commit message |
| **SHA-1 name** | A **40-character** hex string that uniquely identifies the commit |

See it with `git cat-file -p HEAD`.

> **Update:** the video listed three parts (files, parents, SHA-1). Author/committer and message were added. New repositories can optionally use **SHA-256** (64-character IDs), and Git 3.0 plans to make SHA-256 the default.

### Q30. [Intermediate] Describe the branching strategies you have used.

*Source: Video Q30 · Status: **[Verified]***

This tests your real branching experience.

| Strategy | How it works |
|---|---|
| **Feature branching** | All changes for one feature live in its own branch; after the feature is fully tested (automated tests), the branch is merged into master/main |
| **Task branching** | Each task gets its own branch with the **task key** in the name (e.g. `JIRA-123-login`), so you can see which code implements which task |
| **Release branching** | When `develop` has enough features, create a **release branch**; from then on **no new features** — only bug fixes, docs and release tasks. When ready, merge into **master**, **tag** with a version number, and merge back into **develop** |

Many teams today also use **trunk-based development** (short-lived branches merged to `main` daily).

### Q31. [Intermediate] What are the advantages of the forking workflow?

*Source: Video Q31 · Status: **[Verified]***

Instead of one central server repository, the **forking workflow gives every developer their own server-side repository (fork)**. It is common in **public open-source projects**.

- Contributions don't require everyone to push to one central repository → **clean project history**.
- Developers push to **their own** public repository; **only the project maintainer pushes to the official repository**.
- When ready, the developer opens a **pull request** to the main repository, telling the maintainer an update is ready to integrate.

### Q32. [Intermediate] How do you know if a branch has already been merged into master?

*Source: Video Q32 · Status: **[Verified]***

- **`git branch --merged`** — lists branches already merged into the current branch (or `git branch --merged main`).
- **`git branch --no-merged`** — lists branches **not yet** merged.

> **Correction:** "--now -merged" in the transcript → **`--no-merged`**.

### Q33. [Intermediate] Why is it better to create an additional commit rather than amend an existing one?

*Source: Video Q33 · Status: **[Verified]***

1. **Amend destroys the state previously saved in the commit.** Changing only the message is fine, but if the **contents** are amended, something important may be lost.
2. **Abusing `git commit --amend`** makes a small commit **grow and collect unrelated changes**.

Also: amending a commit that's already pushed rewrites shared history and forces others to fix their copies.

### Q34. [Intermediate] What does the hooks directory contain?

*Source: Video Q34 · Status: **[Verified]***

**`.git/hooks`** contains **scripts that run automatically when the matching Git command runs**. Example: Git runs the **`post-commit`** script after you make a commit. Common hooks: `pre-commit`, `commit-msg`, `pre-push`, `post-merge`; server side: `pre-receive`, `post-receive`. Git ships `.sample` files you can rename to enable.

> **Note:** hooks are **local and not cloned**, so teams also run the same checks in **CI** (or use the `pre-commit` framework to share them).

### Q35. [Intermediate] How do you remove a file from Git without removing it from your file system?

*Source: Video Q36 · Status: **[Updated]***

Be careful with `git add` or you may add files you didn't want. **`git rm <file>`** removes the file from Git **and** deletes it from your disk — usually not what you want.

- If the file is **only staged (not yet committed)**: **`git reset <file>`** or **`git restore --staged <file>`** unstages it — `git reset` is the opposite of `git add`.
- If it is **already committed/tracked**: **`git rm --cached <file>`** stops tracking it but keeps it on disk; commit that change.
- Then add it to **`.gitignore`** (`echo "file" >> .gitignore`) so it isn't added again.

> **Correction:** the speaker gave only `git reset file` / `.gitignore`. For a file that is **already committed**, the right command is **`git rm --cached`** — `.gitignore` alone doesn't untrack a tracked file.

```bash
git rm --cached config/secret.env
echo "config/secret.env" >> .gitignore
git commit -m "Stop tracking secret.env"
```

### Q36. [Intermediate] Explain the Git workflow (GitFlow).

*Source: Video Q37 · Status: **[Verified]***

GitFlow records history with **two parallel long-running branches**:

| Branch | Purpose |
|---|---|
| **master / main** | Always **production-ready** — fully tested and approved; tagged releases |
| **develop** | All feature branches merge here and tests run here; only when everything is checked is it merged into master |
| **feature/\*** | One branch per new feature, based on and merged back into **develop** |
| **release/\*** | Prepare a release from develop (only fixes) |
| **hotfix/\*** | Quickly patch production — like release/feature branches but **based on master** instead of develop; merged into master and develop |

### Q37. [Intermediate] Explain the difference between HEAD, the working tree and the index.

*Source: Video Q38 · Status: **[Verified]***

| Term | Meaning |
|---|---|
| **Working tree** (working directory / workspace) | The source files you can **see and edit** |
| **Index** (staging area) | A single large binary file (`.git/index`) listing all files of the current branch with their **SHA-1 checksums, timestamps and names** — not a directory with copies of files |
| **HEAD** | Points to the **last commit of the currently checked-out branch** |

### Q38. [Intermediate] What is the difference between fork, branch and clone?

*Source: Video Q39 · Status: **[Verified]***

| Term | Meaning |
|---|---|
| **Fork** | A **copy of a repository** (on the hosting platform, e.g. GitHub) so you can experiment freely without affecting the original — used to propose changes to someone else's project or start your own from it |
| **Clone** | **Copy an existing repository into a new directory** — from the local file system or a remote machine via supported protocols (`git clone`) |
| **Branch** | An independent **line of development inside one repository**; branches can differ completely or only in a few lines |

### Q39. [Intermediate] What are the different ways to refer to a commit?

*Source: Video Q40 · Status: **[Updated]***

| Way | Example |
|---|---|
| Full or short **hash** | `git checkout 3f2a9c1` |
| **Refs** — branch names | `main`, `feature/login` |
| **Tags** (every tag is a ref) | `v1.2.0` |
| Special refs | `HEAD`, `ORIG_HEAD`, `FETCH_HEAD` |
| **Relative** (ancestors) | `HEAD~1`, `HEAD~3` (go back N commits) |
| **Parent of a merge** | `HEAD^1` / `HEAD^2` (first or second parent) |
| **Remote-tracking** | `origin/main` |
| **Reflog** | `HEAD@{2}`, `main@{yesterday}` |

> **Correction:** "raise-to sign" → the **caret `^`** (e.g. `HEAD^2` selects the second parent of a merge commit).

### Q40. [Intermediate] What is the difference between rebasing and merging?

*Source: Video Q41 · Status: **[Verified]***

Both integrate changes from one branch into another.

- **`git rebase`** **rewrites the commit history** to produce a **straight, linear** sequence of commits (re-applies your commits on top of another branch).
- **`git merge`** puts a forked history **back together** — takes independent lines of development and integrates them into one branch, usually with a **merge commit**, without rewriting history.

Rule of thumb: **don't rebase commits that others have already pulled**.

### Q41. [Intermediate] What is the difference between git revert and git reset?

*Source: Video Q42 · Status: **[Updated]***

| `git reset` | `git revert` |
|---|---|
| **Moves the branch head** to another commit — **alters existing history** | **Creates a new commit that undoes** the changes of an earlier commit — **adds** history, doesn't modify it |
| Use on **private** branches: throw away commits or uncommitted changes | Safe on **public/shared** branches |
| Also used to **unstage** a file (`git reset <file>`) | — |

**Reset modes:** `--soft` (move HEAD, keep changes staged), `--mixed` (default; keep changes unstaged), `--hard` (discard changes in index and working tree).

> **Correction:** the speaker said reset "returns the entire working tree to the last committed state" — only **`--hard`** does that. Also "revert … undergoes the changes" → **undoes** the changes.

### Q42. [Intermediate] What are Git tags (lightweight vs annotated)?

*Source: Added (not in video) · Status: **[Added - not in video]***

A **tag** is a fixed, human-friendly name for a commit — usually a **release version** (e.g. `v1.0.0`). Unlike a branch, it doesn't move.

| Lightweight tag | Annotated tag |
|---|---|
| Just a name → commit | A full object with **tagger, date, message** (can be **signed**) |
| `git tag v1.0` | `git tag -a v1.0 -m "Release 1.0"` |

Tags are not pushed by default: `git push origin v1.0` or `git push --tags`.

### Q43. [Intermediate] What are git switch and git restore?

*Source: Added (not in video) · Status: **[Added - not in video]***

Since Git 2.23, the overloaded `git checkout` is split into two clearer commands:

| New command | Old equivalent | Use |
|---|---|---|
| `git switch main` | `git checkout main` | Change branch |
| `git switch -c feature` | `git checkout -b feature` | Create and switch |
| `git restore file` | `git checkout -- file` | Discard changes in a file |
| `git restore --staged file` | `git reset file` | Unstage a file |

### Q44. [Intermediate] What is a pull request?

*Source: Added (not in video) · Status: **[Added - not in video]***

A **pull request (PR)** — called a **merge request** on GitLab — asks the maintainers to **merge your branch** (or fork) into the target branch. It is where **code review**, comments, **CI checks** and approvals happen before merging. Branch protection rules can require reviews and passing checks.


## Part 3 — Advanced

### Q45. [Advanced] How do you squash the last N commits into a single commit?

*Source: Video Q43 · Status: **[Verified]***

Mention **both options**:

1. **Write a new message from scratch:** `git reset --soft HEAD~N` then `git commit`.
2. **Start from the old messages joined together:** `git reset --soft HEAD~N` then `git commit --edit -m "$(git log --format=%B --reverse HEAD..HEAD@{1})"`.

Interactive rebase (`git rebase -i HEAD~N`, mark commits as `squash`/`fixup`) is another common way. Only squash commits that are **not yet shared**.

```bash
git reset --soft HEAD~3
git commit -m "One clean commit"

git reset --soft HEAD~3
git commit --edit -m "$(git log --format=%B --reverse HEAD..HEAD@{1})"
```

### Q46. [Advanced] What is git bisect, and how do you use it to find the source of a bug?

*Source: Video Q44 · Status: **[Verified]***

**`git bisect`** uses a **binary search** through history to find **which commit introduced a bug**. Syntax: `git bisect <subcommand> <options>`.

1. Tell it a **bad** commit (known to have the bug) and a **good** commit (before the bug).
2. Git checks out a commit **in the middle** and asks whether it is good or bad.
3. It keeps **narrowing the range** until it finds the exact commit. Finish with `git bisect reset`.

You can automate it with `git bisect run ./test.sh`.

> **Correction:** "Git biset" → **`git bisect`**.

```bash
git bisect start
git bisect bad                 # current commit has the bug
git bisect good v1.0           # v1.0 was fine
# test, then mark each step: git bisect good | git bisect bad
git bisect reset
```

### Q47. [Advanced] How do you integrate Git with Jenkins?

*Source: Video Q45 · Status: **[Updated]***

**Steps shown in the video (plugin install):**

1. Open the Jenkins dashboard → **Manage Jenkins**.
2. Go to **Manage Plugins** (now just **Plugins**).
3. In **Available plugins**, search for the **Git plugin**, select it.
4. Click **Install without restart** (or **Download now and install after restart**); it then appears in **Installed plugins** with its version number.

**To complete the integration:** add **credentials** (SSH key or token) in Jenkins, set the **repository URL and branch** in the job's *Source Code Management* section (or in a **Jenkinsfile** with `git url: …`), and trigger builds with a **webhook** from GitHub/GitLab (or SCM polling).

> **Update:** in current Jenkins the Git plugin is usually installed already with the "suggested plugins", and the menu is **Manage Jenkins → Plugins**.

```groovy
pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { git url: 'https://github.com/user/app.git', branch: 'main', credentialsId: 'github-token' }
    }
    stage('Build') { steps { sh 'mvn -B clean package' } }
  }
}
```

### Q48. [Advanced] How do you configure a repository to run code sanity-checking tools right before making commits?

*Source: Video Q46 · Status: **[Verified]***

First explain **sanity checking**: a sanity (smoke) test decides whether it is possible and reasonable to continue testing.

Use the **`pre-commit` hook**: a script in `.git/hooks/pre-commit` that runs **right before a commit is made — even before you type the commit message**. It can run **linters** and other checks on the files being committed. If the script **exits with a non-zero status**, the commit is **blocked**.

The video's example script checks whether any **`.go` file** about to be committed needs formatting with **`gofmt`**.

> **Note:** hooks are not shared by `git clone`; teams use the **pre-commit framework** or run the same checks in CI.

```bash
#!/bin/sh
# .git/hooks/pre-commit  (chmod +x)
files=$(git diff --cached --name-only --diff-filter=ACM | grep '\.go$')
[ -z "$files" ] && exit 0
unformatted=$(gofmt -l $files)
[ -z "$unformatted" ] && exit 0
echo "Run gofmt on these files:"; echo "$unformatted"
exit 1
```

### Q49. [Advanced] What is git cherry-pick?

*Source: Video Q47 · Status: **[Verified]***

**`git cherry-pick <commit-hash>`** applies **one particular commit** from one branch onto **another branch**. Common use: **forward-port or backport** fixes between a maintenance branch and the development branch. This is unlike merge or rebase, which usually bring **many** commits.

### Q50. [Advanced] What is git reflog?

*Source: Video Q48 · Status: **[Verified]***

**`git reflog`** keeps track of **every change to references** — branch tips, HEAD and tags — that happened **locally**: when a branch was created, cloned, checked out, renamed, reset, or got commits. It lets you find commits that are no longer on any branch.

It must be run in the repository **where the lost branch existed** — for a remote situation, on the **developer's machine** that had the branch. Reflog entries expire (by default after about 90 days, 30 for unreachable commits).

### Q51. [Advanced] How do you recover a deleted branch using git reflog?

*Source: Video Q49 · Status: **[Updated]***

1. Get the history of all references: **`git reflog`**.
2. **Find the entry (timestamp/SHA)** of the branch you want — e.g. the `preprod` branch.
3. Recreate it: **`git checkout -b <branch-name> <sha>`** (or `git branch <name> <sha>`).

> **Correction:** the video showed `git checkout -b <branch-name>` — you must also give the **commit SHA** (or `HEAD@{n}`) from the reflog, otherwise the new branch starts from your current commit.

```bash
git reflog
# a1b2c3d HEAD@{5}: checkout: moving from preprod to main
git checkout -b preprod a1b2c3d
```

### Q52. [Advanced] Mention some git reflog subcommands.

*Source: Video Q50 · Status: **[Verified]***

| Command | Does |
|---|---|
| `git reflog --help` | Open the manual page |
| `git reflog show <ref>` | Show the log of the given reference (default HEAD) |
| `git reflog expire` | **Prune older** reflog entries |
| `git reflog delete <entry>` | Delete single entries from the reflog |
| `git reflog exists <ref>` | Check whether a ref (branch/tag) has reflog entries |

### Q53. [Advanced] What is "git push --force-with-lease" and when should you use it?

*Source: Added (not in video) · Status: **[Added - not in video]***

After rewriting history (rebase, amend, squash) on a branch you already pushed, a normal push is rejected. **`git push --force`** overwrites the remote — and can **delete teammates' commits**. **`--force-with-lease`** only overwrites if the remote branch is **still where you last saw it**; if someone pushed meanwhile, it **refuses**. Never force-push to shared branches like `main`.

### Q54. [Advanced] SHA-1 or SHA-256 — which hash does Git use?

*Source: Added (not in video) · Status: **[Added - not in video]***

Git names every object by a hash. By default it is **SHA-1** (40 hex characters) — a **hardened SHA-1** since Git 2.13, after the 2017 "SHAttered" collision attack. Git also supports **SHA-256 repositories** (64 characters): `git init --object-format=sha256`. The Git project plans to make **SHA-256 the default for new repositories in Git 3.0** (no release date yet). Note: SHA-256 repositories can't be read by older Git versions, and hosting support is still limited — GitHub's new-repository page shows it as a *Preview* option.


## Important sayings

| # | Speaker | Saying |
|---|---|---|
| 1 | Arvind | "Instead of just telling the name of the language, also mention the reason." |
| 2 | Arvind | "Git pull equals git fetch plus git merge — remember this equation." |
| 3 | Arvind | "There can be two approaches — include both in your answer." |
| 4 | Arvind | "Including this optional point will help you impress the interviewer." |
| 5 | Arvind | "First explain the need for git stash, then explain the command." |
| 6 | Arvind | "It is a good idea to always stage and commit your work, or stash it." |

## References

| Type | Mentioned | Where |
|---|---|---|
| Version control tools | Git, SVN (Subversion), SubGit, git svn | Git vs SVN, SubGit |
| Hosting | GitHub, GitLab, Bitbucket, SourceForge, GitHub Enterprise | Hosting question |
| CI | Jenkins (Git plugin), Manage Jenkins → Plugins | Git + Jenkins |
| Tools in hooks | gofmt (Go formatter), linters | Pre-commit sanity check |
| Workflows | Feature, task, release branching; GitFlow; forking workflow; pull requests | Branching questions |
| Commands | init, status, clone, add, commit, push, pull, fetch, stash, diff, diff-tree, config, branch, rebase, merge, reset, revert, bisect, cherry-pick, reflog, instaweb | Throughout |
| Internals | SHA-1 hashes, tree/blob/commit objects, index (.git/index), HEAD, refs, tags | Commit object, HEAD/index, refer to commit |

## Validation table

Checked against official documentation on 30 Nov 2026.

| No. | What the video said | Current correct information | Official source | Date checked |
|---|---|---|---|---|
| 1 | Pull affects changes to the main repository from the local repository | That is push; pull brings changes from the remote into your local branch | <https://git-scm.com/docs/git-push> | 30 Nov 2026 |
| 2 | In Git, work is shared automatically by the commit command; in SVN nothing is shared automatically | Reverse: a Git commit is local until you push; an SVN commit goes straight to the central server | <https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control> | 30 Nov 2026 |
| 3 | Hosting: GitHub, GitLab, Bitbucket, SourceForge, 'Git Enterprise' | GitHub Enterprise; also Azure Repos, Gitea/Forgejo; AWS CodeCommit closed to new customers (2024) | <https://docs.github.com/en/enterprise-server@latest> | 30 Nov 2026 |
| 4 | git push origin master | Default branch on GitHub/GitLab is now main; Git 3.0 plans main as the default for new repositories | <https://git-scm.com/docs/BreakingChanges> | 30 Nov 2026 |
| 5 | git fetch stores new commits in a new branch in your local repository | fetch updates remote-tracking branches (origin/&lt;branch&gt;); pull = fetch + merge | <https://git-scm.com/docs/git-fetch> | 30 Nov 2026 |
| 6 | SubGit can be used with Atlassian Bitbucket Server | Bitbucket Server reached end of support in Feb 2024 (Data Center continues); git svn is another migration option | <https://git-scm.com/docs/git-svn> | 30 Nov 2026 |
| 7 | 'What is Git history?' — a tree object with mode, name and SHA-1 of each item | That describes git ls-tree; history is the commit chain, viewed with git log | <https://git-scm.com/docs/git-ls-tree> | 30 Nov 2026 |
| 8 | When a deleted branch is recovered, the stashed files in the stash list are recovered | Recovering a branch restores its commits; stashes are separate, and uncommitted/untracked work is not part of a branch | <https://git-scm.com/docs/git-reflog> | 30 Nov 2026 |
| 9 | --name-only prints the name of files instead of their paths | --name-only prints the file paths, without diff details | <https://git-scm.com/docs/git-diff-tree> | 30 Nov 2026 |
| 10 | Commit object = files, parent reference, 40-char SHA-1 | Commit = tree, parent(s), author, committer, message; ID is SHA-1 (40 hex) or SHA-256 (64 hex) in SHA-256 repos | <https://git-scm.com/book/en/v2/Git-Internals-Git-Objects> | 30 Nov 2026 |
| 11 | Remove from Git but keep on disk: git reset file or add to .gitignore | git reset/restore --staged only unstages; for tracked files use git rm --cached, then .gitignore | <https://git-scm.com/docs/git-rm> | 30 Nov 2026 |
| 12 | git reset returns the entire working tree to the last committed state | Only reset --hard does that; --soft keeps changes staged, --mixed (default) keeps them unstaged | <https://git-scm.com/docs/git-reset> | 30 Nov 2026 |
| 13 | Recover deleted branch: git checkout -b &lt;branch-name&gt; | git checkout -b &lt;branch-name&gt; &lt;sha-from-reflog&gt; (or git branch &lt;name&gt; &lt;sha&gt;) | <https://git-scm.com/docs/git-reflog> | 30 Nov 2026 |
| 14 | Jenkins: Manage Jenkins → Manage Plugins → install Git plugin | Menu is now Manage Jenkins → Plugins; Git plugin is usually pre-installed; also add credentials, repo URL/Jenkinsfile and a webhook | <https://plugins.jenkins.io/git/> | 30 Nov 2026 |
| 15 | (not mentioned) authentication to GitHub | GitHub stopped accepting account passwords for Git operations on 13 Aug 2021 — use SSH keys or tokens | <https://github.blog/changelog/2021-08-12-git-password-authentication-is-shutting-down/> | 30 Nov 2026 |
| 16 | (not mentioned) hash algorithm | SHA-1 (hardened) by default; SHA-256 repositories supported; Git 3.0 plans SHA-256 as default for new repos | <https://git-scm.com/docs/hash-function-transition> | 30 Nov 2026 |

## Key Takeaways

1. **Git** = distributed VCS (written in C): every clone has full history; commits are local, **push** shares them, **pull** brings changes in.
2. Git vs SVN: distributed vs centralized, offline commits, faster. Git = tool; **GitHub** = hosting + PRs, access control.
3. Flow: working tree → `git add` → **index/staging** → `git commit` → repo → `git push`. **HEAD** = last commit of current branch.
4. Basics: `init`, `status`, `clone`, `add`, `commit -m`, `push origin main` (default branch now `main`).
5. Fix last commit: `git commit --amend` (not on pushed commits). Prefer a new commit over amending content.
6. Conflict: same lines changed in two branches → fix markers → `git add` → `git commit` (or `git merge --abort`).
7. **pull = fetch + merge**; fetch updates `origin/<branch>` only.
8. **stash** saves WIP; `apply` (keeps stash), `pop`, `drop`, `list`.
9. Strategies: feature, task, release branching; **GitFlow** (main, develop, feature, release, hotfix); **forking** workflow with pull requests; trunk-based.
10. **rebase** = linear, rewrites history; **merge** = joins with merge commit. **reset** moves branch (soft/mixed/hard, rewrites); **revert** adds an undo commit (safe on public branches).
11. Untrack but keep file: `git rm --cached` + `.gitignore`. Check merged: `git branch --merged / --no-merged`.
12. Advanced: squash (`reset --soft HEAD~N` / `rebase -i`), `git bisect` (binary search), `cherry-pick`, `reflog` (recover with `checkout -b <name> <sha>`).
13. Hooks in `.git/hooks` (e.g. `pre-commit` running gofmt/linters); local only — repeat checks in CI.
14. GitHub needs SSH keys or tokens (no passwords since Aug 2021). Use `--force-with-lease`, never force-push `main`.
15. Objects are named by SHA-1 (40 chars); SHA-256 repos exist and are planned as default in Git 3.0.

## Corrections table

| # | Wrong (transcript) | Correct | Reason |
|---|---|---|---|
| 1 | Git --amend / Git commit -- amend | git commit --amend | Option spelling |
| 2 | Git Enterprise | GitHub Enterprise | Hosting product |
| 3 | .Git subdirectory | .git subdirectory | Folder name is lowercase |
| 4 | hosting functions | hosting services | Question wording |
| 5 | subgit | SubGit | Tool name |
| 6 | Git Instaweb | git instaweb | Command |
| 7 | Git history (answer) | git ls-tree | The answer describes ls-tree |
| 8 | Git diff tree -r | git diff-tree -r | Command |
| 9 | no-commit ID / name only | --no-commit-id / --name-only | Options |
| 10 | Git config global, user.email | git config --global user.email | Command |
| 11 | Git branch --now -merged | git branch --no-merged | Option |
| 12 | Git reset file, or the echo filename and .gitignore | git rm --cached file; echo file &gt;&gt; .gitignore | Correct untrack command |
| 13 | raise-to sign | caret (^) | HEAD^2 parent selector |
| 14 | undergoes the changes | undoes the changes | git revert |
| 15 | last and commits | last N commits | Squash question |
| 16 | Git reset, softhead | git reset --soft HEAD~N | Command |
| 17 | Git commit edit -m | git commit --edit -m | Command |
| 18 | Git log format reverse | git log --format=%B --reverse HEAD..HEAD@{1} | Command |
| 19 | Git biset | git bisect | Command |
| 20 | Git space cherry hyphen pick | git cherry-pick | Command |
| 21 | Git checkout hyphen b | git checkout -b &lt;name&gt; &lt;sha&gt; | Command (SHA added) |
| 22 | Git reflog help | git reflog --help | Command |
| 23 | last branch | lost branch | Reflog sentence |
| 24 | pull operation affects changes to the main repository | push sends changes to the main repository | Meaning |
