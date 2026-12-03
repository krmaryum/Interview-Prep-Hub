# Git — Interview 01 Notes (Roman Urdu)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Git (version control) — interview preparation |
| **Mode** | Single interview — validated with current official docs |
| **Video** | Edureka — Git Interview Questions (beginner, intermediate, advanced) — speaker: Arvind (Edureka) — link: Not provided |
| **Date checked** | 30 Nov 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance (ek nazar mein)

| Item | Details |
|---|---|
| **Speaker** | Arvind (Edureka) |
| **Interviewer** | Koi nahi — slides aur Jenkins screenshots wali Q&A teaching video |
| **Channel** | Edureka (YouTube) |
| **Date / length** | Transcript mein nahi bataya gaya |
| **Original sawal** | 50 sawal (beginner → intermediate → advanced) |
| **Is file mein** | 54 sawal (dohraye gaye mila diye; 7 current practice se add kiye) |
| **Har level ke sawal** | Beginner 20 · Intermediate 24 · Advanced 10 |
| **Validation natija** | Verified 31 · Updated 14 · Wrong in video 2 · Added 7 |
| **Main topics** | Git vs SVN/GitHub, repositories, staging, commit/amend, conflicts, pull vs fetch, stash, branching strategies, GitFlow, forking, HEAD/index, rebase vs merge, revert vs reset, squash, bisect, hooks, cherry-pick, reflog, Jenkins |

### Is file ko kaise parhein

- Sawal **Beginner → Intermediate → Advanced** tarteeb mein hain. Har sawal ke saath level aur video mein original sawal number (jaise *Video Q7*) hai, taa ke recording mein dhoond saken.
- **[Verified]** = aaj bhi durust · **[Updated]** = purana/deprecated, durust kiya · **[Wrong in video]** = sahi jawab diya · **[Added - not in video]** = ahem sawal jo video mein nahi tha.
- Har tabdeeli **Validation table** mein, har ghalat suna gaya lafz **Corrections table** mein. Transcript ke sponsor ads hata diye gaye.

## Overview Table (jaiza)

(Also saved as image: `Git-Interview01-Arvind-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | Git kya hai? | Distributed version control system; full history on every clone; no single point of failure | `git --version` | Verified |
| 2 | Beginner | Distributed version control system kya hai? | Every contributor has a full local clone; commit locally; pull to update, push to share | `git pull / git push` | Updated |
| 3 | Beginner | Version control system use karne ke kya fawaid hain? | Parallel work, merge changes, every version kept, message per change, who changed what, backup via clones | `git log` | Verified |
| 4 | Beginner | Git aur SVN mein kya farq hai? | Git = distributed, offline commits, fast; SVN = centralized, history on server, online commits only | `-` | Updated |
| 5 | Beginner | Git aur GitHub mein kya farq hai? | Git = the version control tool; GitHub = web hosting service for Git repos + collaboration features | `-` | Verified |
| 6 | Beginner | Git kis language mein likha gaya hai, aur kyun? | Mainly C — fast, low runtime overhead (plus shell/Perl scripts) | `-` | Verified |
| 7 | Beginner | Git repository hosting services ke kuch naam batayen. | GitHub, GitLab, Bitbucket, Azure Repos, SourceForge, Gitea; GitHub most popular | `-` | Updated |
| 8 | Beginner | Git mein repository kya hai? | Place where Git stores files and their full history — local (.git) or remote (e.g. origin on GitHub) | `git init` | Verified |
| 9 | Beginner | Bare repository kya hai? | Only version-control data (contents of .git at top level), no working files; used as central/server repos | `git init --bare project.git` | Verified |
| 10 | Beginner | Commit message kya hai? | Text describing what a commit changes and why; git commit -m "message" | `git commit -m "Fix login bug"` | Verified |
| 11 | Beginner | Git ki kuch bunyadi commands samjhayen. | init, status, clone, add, commit, push (plus pull, log, branch) | `git init; git add .; git commit -m "msg"; git push origin main` | Updated |
| 12 | Beginner | Toota hua (aakhri) commit kaise theek karein? | git commit --amend — edit the last commit's message and/or add staged changes | `git commit --amend` | Verified |
| 13 | Beginner | Git mein conflict kya hai, aur kaise hal karte hain? | Same lines edited in two branches, or edit vs delete; fix markers → git add → git commit | `git status; git add file; git commit` | Verified |
| 14 | Beginner | Jo commit push ho kar public ho chuka ho usay kaise revert karein? | Fix in a new commit, or git revert &lt;hash&gt; (new commit undoing it) — never rewrite public history | `git revert <commit-id>` | Verified |
| 15 | Beginner | git pull aur git fetch mein kya farq hai? | fetch downloads new commits into remote-tracking branches (origin/main) without changing your branch; pull = fetch + merge | `git fetch origin; git merge origin/main` | Updated |
| 16 | Beginner | Git mein staging area (index) kya hai? | Intermediate area where changes are prepared and reviewed before commit (git add) | `git add file; git diff --staged` | Verified |
| 17 | Beginner | SubGit kya hai? | Tool for SVN → Git migration; writable two-way Git mirror of an SVN repo | `subgit import --svn-url <url> repo.git` | Updated |
| 18 | Beginner | git instaweb kis liye use hota hai? | Starts a web server (gitweb) and opens a browser to browse the local repository | `git instaweb --httpd=python` | Verified |
| 19 | Beginner | .gitignore kya hai? | File listing patterns Git should not track (build output, logs, secrets, node_modules) | `echo "*.log" >> .gitignore` | Added - not in video |
| 20 | Beginner | Aaj Git se GitHub par authentication kaise karte hain? | No account passwords since Aug 2021 — use SSH keys or a personal access token (PAT) / credential manager | `ssh-keygen -t ed25519; ssh -T git@github.com` | Added - not in video |
| 21 | Intermediate | "git ls-tree" kya dikhata hai? (video mein "What is Git history?" ke naam se poocha gaya) | Lists a tree object — mode, type, SHA-1 and name of each item (blob or tree) | `git ls-tree HEAD` | Wrong in video |
| 22 | Intermediate | git stash kya hai? | Saves uncommitted (tracked + staged) changes on a stack so you can switch branches; reapply later | `git stash push -m "wip"` | Verified |
| 23 | Intermediate | git stash apply aur git stash drop kya karte hain? | apply = bring stashed changes back (stash stays); drop = delete a stash entry; pop = apply + drop | `git stash list; git stash apply stash@{1}; git stash drop` | Verified |
| 24 | Intermediate | Delete hui branch wapas lane par kaun sa kaam wapas aata hai? | The commits the branch pointed to (via reflog); uncommitted/untracked work is not part of a branch | `git reflog; git branch <name> <sha>` | Wrong in video |
| 25 | Intermediate | git status aur git diff mein kya farq hai? | status = which files are modified/staged/untracked (summary); diff = the exact line changes | `git status; git diff; git diff --staged` | Updated |
| 26 | Intermediate | git clone aur git remote mein kya farq hai? | remote = named URL entry in config; clone = copy an existing repo into a new directory (sets origin) | `git remote -v` | Verified |
| 27 | Intermediate | Kisi khaas commit mein badli hui files ki list kaise nikalein? | git diff-tree -r &lt;hash&gt;; --no-commit-id --name-only for just file paths; or git show --name-only | `git diff-tree --no-commit-id --name-only -r <hash>` | Updated |
| 28 | Intermediate | git config ka kaam kya hai? | Set Git settings (user.name, user.email, editor, default branch) at system/global/local level | `git config --global user.name "Your Name"` | Verified |
| 29 | Intermediate | Commit object mein kya hota hai? | Tree (snapshot of files), parent commit(s), author/committer, message; identified by a SHA-1 hash | `git cat-file -p HEAD` | Updated |
| 30 | Intermediate | Jo branching strategies aap ne use ki hain unhein bayan karein. | Feature branching, task branching (task key in name), release branching (only fixes, merge to master + develop, tag) | `git switch -c feature/login` | Verified |
| 31 | Intermediate | Forking workflow ke kya fawaid hain? | Each developer has their own server-side repo; only maintainers push to official repo; contributions via pull requests | `-` | Verified |
| 32 | Intermediate | Kaise pata chale ke koi branch master mein merge ho chuki hai? | git branch --merged / --no-merged | `git branch --merged main` | Verified |
| 33 | Intermediate | Mojooda commit amend karne ki bajaye naya commit banana kyun behtar hai? | Amend destroys the previous saved state; overused amend grows commits with unrelated changes; rewrites shared history | `-` | Verified |
| 34 | Intermediate | Hooks directory mein kya hota hai? | .git/hooks — scripts run automatically on Git events (pre-commit, commit-msg, post-commit, pre-push) | `ls .git/hooks` | Verified |
| 35 | Intermediate | File ko Git se kaise hatayen magar file system se nahi? | git rm --cached &lt;file&gt; + add to .gitignore; git restore --staged / git reset &lt;file&gt; only unstages | `git rm --cached secret.env` | Updated |
| 36 | Intermediate | Git workflow (GitFlow) samjhayen. | Two long-running branches — master (production-ready) and develop (integration); feature, release, hotfix branches | `-` | Verified |
| 37 | Intermediate | HEAD, working tree aur index mein farq samjhayen. | Working tree = files you edit; index = staging file (paths, SHA-1, timestamps); HEAD = last commit of the checked-out branch | `git status` | Verified |
| 38 | Intermediate | Fork, branch aur clone mein kya farq hai? | Fork = server-side copy on the hosting platform; clone = local copy of a repo; branch = separate line of development inside a repo | `git clone <url>; git branch feature-x` | Verified |
| 39 | Intermediate | Commit ka hawala dene ke kya mukhtalif tareeqe hain? | Full/short hash, branch and tag names (refs), HEAD, HEAD~2, HEAD^2, @{n} reflog, origin/main | `git show HEAD~2` | Updated |
| 40 | Intermediate | Rebase aur merge mein kya farq hai? | Rebase rewrites history into a straight line; merge joins histories with a merge commit | `git rebase main; git merge feature` | Verified |
| 41 | Intermediate | git revert aur git reset mein kya farq hai? | reset moves the branch pointer (soft/mixed/hard) and changes history; revert adds a new undo commit | `git reset --hard HEAD~1; git revert <hash>` | Updated |
| 42 | Intermediate | Git tags kya hain (lightweight vs annotated)? | Named pointer to a commit, used for releases; annotated tags store author, date, message | `git tag -a v1.0 -m "Release 1.0"; git push origin v1.0` | Added - not in video |
| 43 | Intermediate | git switch aur git restore kya hain? | Newer commands that split git checkout — switch = change branches; restore = restore files / unstage | `git switch -c feature; git restore --staged file` | Added - not in video |
| 44 | Intermediate | Pull request kya hai? | Request (on GitHub/GitLab = merge request) to merge a branch, with code review and CI checks | `gh pr create` | Added - not in video |
| 45 | Advanced | Aakhri N commits ko ek commit mein squash kaise karein? | git reset --soft HEAD~N + git commit (new message) — or keep old messages with git log --format=%B; or git rebase -i | `git reset --soft HEAD~3 && git commit` | Verified |
| 46 | Advanced | git bisect kya hai, aur bug ka sabab dhoondne ke liye kaise use karte hain? | Binary search between a good and a bad commit to find the commit that introduced the bug | `git bisect start; git bisect bad; git bisect good v1.0` | Verified |
| 47 | Advanced | Git ko Jenkins ke saath kaise integrate karte hain? | Install Git plugin (Manage Jenkins → Plugins), add credentials, set repo URL in job/Jenkinsfile, trigger by webhook | `-` | Updated |
| 48 | Advanced | Repository ko kaise configure karein ke commit se theek pehle code sanity-check tools chalein? | pre-commit hook script (linters, formatters); non-zero exit blocks the commit | `.git/hooks/pre-commit` | Verified |
| 49 | Advanced | git cherry-pick kya hai? | Apply one specific commit from another branch onto the current branch (e.g. backport a fix) | `git cherry-pick <commit-hash>` | Verified |
| 50 | Advanced | git reflog kya hai? | Local log of every move of branch tips and HEAD (commits, checkouts, resets) — the safety net | `git reflog` | Verified |
| 51 | Advanced | git reflog se delete hui branch kaise wapas layen? | git reflog → find the SHA where the branch was → git checkout -b &lt;branch&gt; &lt;sha&gt; | `git checkout -b preprod <sha>` | Updated |
| 52 | Advanced | git reflog ki kuch subcommands batayen. | show, expire, delete, exists (+ --help) | `git reflog show main` | Verified |
| 53 | Advanced | "git push --force-with-lease" kya hai aur kab use karein? | Safer force-push after rewriting history — fails if someone else pushed in the meantime | `git push --force-with-lease` | Added - not in video |
| 54 | Advanced | SHA-1 ya SHA-256 — Git kaun sa hash use karta hai? | SHA-1 (hardened) by default; SHA-256 repos supported (git init --object-format=sha256); Git 3.0 plans SHA-256 default | `git init --object-format=sha256` | Added - not in video |

## Hissa 1 — Beginner

### Q1. [Beginner] Git kya hai?

*Source: Video Q1 · Status: **[Verified]***

Git ek **distributed version control system (DVCS)** hai. Yeh files mein hone wali **tabdeeliyon ka record** rakhta hai aur aap ko **kisi bhi purani tabdeeli par wapas** jane deta hai.

SVN jaise centralised tools ke ulat, yeh saare versions ke liye **ek central server par munhasir nahi**. **Har developer repository clone karta hai aur poori history uski apni disk par hoti hai.** Server band ho jaye to kisi saathi ki local repository copy kar lein, code wapas mil jayega. Aam taur par ek central (cloud) repository phir bhi hoti hai jahan developers changes push kar ke team se share karte hain.

### Q2. [Beginner] Distributed version control system kya hai?

*Source: Video Q2 · Status: **[Updated]***

DVCS project aur uske saare versions rakhne ke liye **central server par munhasir nahi** hota. **Har contributor ke paas main repository ki local copy (clone)** hoti hai — poori history, sirf latest files nahi. Developers **apni local repository mein commit** karte hain baghair kisi pareshani ke (offline bhi). **Pull** se central server ka naya data local repository mein aata hai; **push** se apne local commits main repository mein bhejte hain.

> **Correction:** speaker ne kaha "pull … local repository se main repository mein changes karta hai". Yeh **push** hai. **Pull changes andar laata hai; push bahar bhejta hai.**

### Q3. [Beginner] Version control system use karne ke kya fawaid hain?

*Source: Video Q3 · Status: **[Verified]***

- Team ke saare members **kisi bhi waqt kisi bhi file par azadi se kaam** kar sakte hain.
- Sab ke changes **ek common version mein merge** kar sakte hain.
- **Saare purane versions aur variants** saleeqe se mehfooz; **koi bhi version kabhi bhi** le sakte hain — poore project ka snapshot.
- Har naye version ke saath tabdeeli ki **mukhtasar wazahat** (commit message) deni parti hai.
- Pata chalta hai **file ke content mein kya badla aur kis ne badla**.
- Git jaise DVCS mein sab ke paas **poori history** hoti hai, is liye central server kharab ho to kisi bhi saathi ki local repository use kar sakte hain.

### Q4. [Beginner] Git aur SVN mein kya farq hai?

*Source: Video Q4 · Status: **[Updated]***

| Git | SVN (Subversion) |
|---|---|
| **Decentralised / distributed** | **Centralised** |
| "Teesri nasal" ka version control | "Doosri nasal" |
| Clients **poori repository clone** karte hain (poori history) | Version history **server** par |
| **Offline commit** mumkin | Commit sirf **online** (server chahiye) |
| Push/pull **tez** | Nisbatan **dheema** |
| Changes **push** karne par share hote hain | Server par commit karte hi share |

> **Correction:** speaker ne kaha Git mein "commit command se kaam khud share ho jata hai" aur SVN mein "kuch khud share nahi hota". Ulta hai: **Git commit sirf local hota hai — share karne ke liye `git push` karna parta hai**; **SVN commit seedha central server par jata hai**, is liye doosre foran dekh lete hain.

### Q5. [Beginner] Git aur GitHub mein kya farq hai?

*Source: Video Q5 · Status: **[Verified]***

| Git | GitHub |
|---|---|
| **Distributed version control system** (aap ke computer par install tool) | **Git repositories ki hosting service** (website/company) |
| Source code (ya kisi bhi files) ki tabdeeliyan track karta hai; programmers ka kaam jorta hai | **Web-based graphical interface**, **access control**, collaboration features (pull requests, issues, code review), task management, CI (GitHub Actions) deta hai |
| Maqsad: **speed, data integrity, distributed non-linear workflows** | Kai hosts mein se ek (GitLab, Bitbucket…) |

### Q6. [Beginner] Git kis language mein likha gaya hai, aur kyun?

*Source: Video Q6 · Status: **[Verified]***

Git zyada tar **C** mein likha gaya hai. **Wajah** bhi batayen: Git tez hai, aur C **high-level languages ke runtime overhead se bacha kar** yeh mumkin banati hai. (Kuch madadgar commands shell scripts aur Perl mein hain; naye Git versions mein optional Rust hisse aana shuru ho rahe hain.)

### Q7. [Beginner] Git repository hosting services ke kuch naam batayen.

*Source: Video Q7 · Status: **[Updated]***

**GitHub** (sab se mashhoor), **GitLab**, **Bitbucket**, **SourceForge**, **GitHub Enterprise**; saath **Azure DevOps Repos**, **Gitea/Forgejo** (self-hosted).

> **Correction:** "Git Enterprise" → **GitHub Enterprise** (ya GitLab self-managed). Note: AWS CodeCommit 2024 mein naye customers ke liye band ho gaya.

### Q8. [Beginner] Git mein repository kya hai?

*Source: Video Q8 · Status: **[Verified]***

**Repository** woh jagah hai jahan Git project ki saari files **aur unki poori history** rakhta hai. Yeh **local** (aap ki machine par — chhupa hua `.git` folder history rakhta hai) ya **remote** (GitHub jaise server par, aam taur par `origin` kehlata hai) ho sakti hai.

### Q9. [Beginner] Bare repository kya hai?

*Source: Video Q9 · Status: **[Verified]***

| Bare repository | Aam (working) repository |
|---|---|
| **Sirf version-control ki maloomat, koi working files nahi** | Do cheezein: saari history wala **`.git` subdirectory**, aur **working tree** — project files ki checked-out copies |
| `.git` subfolder nahi — **`.git` ka content seedha main directory mein** | Files working tree mein edit hoti hain |
| **Central/server repository** jis par log push karte hain | Developers use karte hain |

Banane ke liye `git init --bare project.git`.

### Q10. [Beginner] Commit message kya hai?

*Source: Video Q10 · Status: **[Verified]***

Commit message woh **maloomat hai jo `git commit` ke saath** dete hain taa ke sab ko pata ho **change kya karta hai** (aur kyun). Syntax: **`git commit -m "message"`**. Achi aadat: chhoti summary line (taqreeban 50 characters), phir khali line aur zaroorat ho to tafseel.

### Q11. [Beginner] Git ki kuch bunyadi commands samjhayen.

*Source: Video Q11 · Status: **[Updated]***

| Command | Kaam |
|---|---|
| `git init` | Nayi local repository banana |
| `git status` | Badli hui files aur jo abhi add ya commit karni hain unki list |
| `git clone <url>` | Mojooda (aam taur par remote) repository ki working copy banana |
| `git add <file>` | Ek ya zyada files **staging area** mein daalna |
| `git commit -m "msg"` | `git add` ki gayi files commit karna (`-a` badli hui tracked files bhi) |
| `git push origin main` | Apne commits remote repository ki `main` branch par bhejna |
| `git pull` / `git log` / `git branch` | Updates lena / history dekhna / branches ki list |

> **Update:** speaker ne `git push origin master` use kiya. GitHub aur GitLab ab default branch ko **`main`** kehte hain (Git mein `init.defaultBranch` set kar sakte hain, aur Git 3.0 mein `main` default hone ka plan hai). "Local repository ki working copy" → clone aam taur par **remote** repository ki copy banata hai.

```bash
git init
git status
git add index.html
git commit -m "Add home page"
git remote add origin https://github.com/user/repo.git
git push -u origin main
```

### Q12. [Beginner] Toota hua (aakhri) commit kaise theek karein?

*Source: Video Q12 · Status: **[Verified]***

**`git commit --amend`** use karein. Yeh editor kholta hai taa ke **aakhri commit ka message theek** karein; jo changes pehle stage kiye hon woh bhi **usi commit mein shamil** ho jate hain. Message wahi rakhna ho to `--amend --no-edit`.

> **Note:** amend aakhri commit ko **dobara likhta** hai — jo commit shared branch par push ho chuka ho usay amend na karein (force-push karna parega).

### Q13. [Beginner] Git mein conflict kya hai, aur kaise hal karte hain?

*Source: Video Q13, Q14 · Status: **[Verified]***

Git zyada tar changes khud merge kar leta hai. **Conflict** tab hota hai jab **do branches ek file ki ek hi line badlein**, ya file **ek branch mein delete aur doosri mein edit** ho. Team ke kaam mein conflicts aam hain.

**Hal karne ke steps:**

1. **Conflict wali files pehchanein** (`git status` "both modified" dikhata hai).
2. **Files edit karein** — Git conflict ko `<<<<<<<`, `=======`, `>>>>>>>` se mark karta hai; sahi code rakhein aur markers hata dein.
3. Theek ki gayi files **add** karein: `git add <file>`.
4. **Commit** karein: `git commit`.

Merge cancel karna ho to: `git merge --abort`.

```text
<<<<<<< HEAD
color = "blue"
=======
color = "green"
>>>>>>> feature/theme
```

### Q14. [Beginner] Jo commit push ho kar public ho chuka ho usay kaise revert karein?

*Source: Video Q15, Q35 · Status: **[Verified]***

**Dono tareeqe** batayen — halaat ke mutabiq koi bhi sahi ho sakta hai:

1. **Ghalat file ko naye commit mein theek** kar ke push karein (`git commit -m "fix…"`, `git push`). Sab se seedha tareeqa.
2. **`git revert <commit-id>`** — ek **naya commit banata hai jo kharab commit ke saare changes ulat** deta hai. Ek ya zyada commits revert ho sakte hain.

Commit public ho chuka hai, is liye **history na badlein** (`reset`/force-push nahi). Doosra tareeqa: purane commit se file ki haalat checkout kar ke dobara commit karein.

### Q15. [Beginner] git pull aur git fetch mein kya farq hai?

*Source: Video Q17 · Status: **[Updated]***

- **`git pull`** central repository ki branch se naye commits laata hai **aur aap ki local branch update** karta hai (merge kar deta hai).
- **`git fetch`** naye commits laata hai **magar aap ki working branch ko nahi chhedta** — woh **remote-tracking branches** jaise `origin/main` mein rakhe jate hain. Apni branch mein lane ke liye phir **merge** (ya rebase) karein.

Yaad rakhein: **`git pull` = `git fetch` + `git merge`** (ya `git pull --rebase` se fetch + rebase).

> **Correction:** speaker ne kaha fetch "commits ko local repository ki nayi branch mein rakhta hai". Zyada durust: fetch **remote-tracking branch** (`origin/<branch>`) update karta hai, nayi local branch nahi.

### Q16. [Beginner] Git mein staging area (index) kya hai?

*Source: Video Q18 · Status: **[Verified]***

Commit se pehle changes ko **ek darmiyani jagah — staging area (ya index) — mein tayyar aur review** kiya ja sakta hai. `git add` changes is mein daalta hai; `git commit` bilkul wahi record karta hai jo staged ho. Flow: **working directory → (git add) → staging area → (git commit) → repository**.

### Q17. [Beginner] SubGit kya hai?

*Source: Video Q16 · Status: **[Updated]***

**SubGit** **SVN (Subversion) se Git par muntaqil** hone ka tool hai. Yeh local ya remote Subversion repository ka **writable Git mirror** banata hai, taa ke aap jab tak chahein **SVN aur Git dono** use karein.

Fawaid: SVN se Git mein **tez ek dafa ka import**; ya **do-tarfa Git–SVN mirror** — log Git par push ya SVN par commit karein, aur SubGit dono ko **sync** rakhta hai; Atlassian Bitbucket ke saath use ho sakta hai.

> **Note:** "Bitbucket Server" ki support 2024 mein khatam ho gayi (Bitbucket Data Center jaari hai). Git ka built-in **`git svn`** bhi migration ka ek tareeqa hai.

### Q18. [Beginner] git instaweb kis liye use hota hai?

*Source: Video Q19 · Status: **[Verified]***

**`git instaweb`** khud-ba-khud aap ki **local repository ke liye web interface (gitweb) wala web server chalata** hai aur browser mein kholta hai. Iske liye lighttpd jaisa web server chahiye, ya `--httpd=python` use karein. Band karne ke liye `git instaweb --stop`.

### Q19. [Beginner] .gitignore kya hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**`.gitignore`** repository ki ek file hai jis mein **woh file patterns** hote hain jinhein **Git nazarandaz kare** — jaise build outputs, logs, `node_modules/`, `.env` secrets, IDE folders. Ignore ki gayi files untracked mein nazar nahi aatin aur `git add .` se add nahi hotin. Yeh sirf un files par asar karti hai jo **pehle se track nahi** ho rahi; tracked files ke liye pehle `git rm --cached`.

```text
# .gitignore
*.log
node_modules/
.env
build/
```

### Q20. [Beginner] Aaj Git se GitHub par authentication kaise karte hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

GitHub Git operations ke liye **account password ab qabool nahi karta** (**13 August 2021** se). In mein se ek use karein:

- **SSH key** — `ssh-keygen -t ed25519`, public key GitHub par add karein (Settings → SSH and GPG keys), `git@github.com:user/repo.git` URLs use karein.
- **HTTPS + personal access token (PAT)** — password ki jagah token, behtar hai **Git Credential Manager** ya `gh auth login` se mehfooz.


## Hissa 2 — Intermediate

### Q21. [Intermediate] "git ls-tree" kya dikhata hai? (video mein "What is Git history?" ke naam se poocha gaya)

*Source: Video Q20 · Status: **[Wrong in video]***

Video ka jawab — "tree object jis mein har item ka mode aur naam aur blob ya tree ki SHA-1 value" — asal mein **`git ls-tree`** ki wazahat hai. Yeh **tree object** (directory ka snapshot) ka content dikhata hai: har entry ka **mode** (permissions), **type** (blob = file, tree = folder), **SHA-1 hash** aur **naam**.

> **Video mein ghalat:** sawal "What is Git history?" parha gaya, magar jawab `git ls-tree` ka hai. Git **history** commits ki zanjeer hai — **`git log`** se dekhein (`git log --oneline --graph --all`).

```text
$ git ls-tree HEAD
100644 blob a1b2c3...  README.md
040000 tree d4e5f6...  src
```

### Q22. [Intermediate] git stash kya hai?

*Source: Video Q21 · Status: **[Verified]***

**Zaroorat:** aap kaam ke beech mein hain, cheezein bikhri hain, aur kuch aur karne ke liye **branch badalni** hai — magar **adhoora kaam commit nahi karna**.

**`git stash`** aap ki **badli hui tracked files aur staged changes** le kar **adhoore changes ke stack** par rakh deta hai aur working directory saaf kar deta hai. Inhein **kabhi bhi dobara laga** sakte hain. (Untracked files bhi chahiye to `-u`.)

### Q23. [Intermediate] git stash apply aur git stash drop kya karte hain?

*Source: Video Q22, Q26 · Status: **[Verified]***

| Command | Kaam |
|---|---|
| `git stash apply` | Mehfooz changes current working directory mein wapas laata hai taa ke **jahan chhora tha wahan se** kaam karein; stash entry list mein **rehti** hai |
| `git stash drop` | Stash item **hata** deta hai — default mein **aakhri** wala, ya diya gaya khaas (jaise `stash@{2}`) |
| `git stash pop` | apply + drop ek qadam mein |
| `git stash list` | Saare stashes dikhata hai |

### Q24. [Intermediate] Delete hui branch wapas lane par kaun sa kaam wapas aata hai?

*Source: Video Q23 · Status: **[Wrong in video]***

Delete hui branch wapas lane par (`git reflog` + `git branch <name> <sha>` se) **woh saare commits wapas aate hain jin ki taraf branch ishara karti thi**. **Uncommitted changes aur untracked files branch mein mehfooz nahi hote**, is liye wapas nahi aate — isi liye **hamesha kaam commit (ya stash)** karein.

Kisi branch ya tag ke references ka log dekhne ke liye: `git reflog show <ref>`.

> **Video mein ghalat:** speaker ne kaha "stash index list mein mehfooz files wapas aa jayengi". Stashes branches se **alag** hain — branch delete ya wapas lane se in par asar nahi parta. Wapas aayi branch apna **committed** kaam laati hai.

### Q25. [Intermediate] git status aur git diff mein kya farq hai?

*Source: Video Q24 · Status: **[Updated]***

| `git status` | `git diff` |
|---|---|
| Dikhata hai **kaun si files** modified, staged ya untracked hain — working directory vs index vs aakhri commit ka **khulasa** | **Asal line-by-line changes** dikhata hai |
| Batata hai agla add ya commit kya karna hai | `git diff` = working dir vs index; `git diff --staged` = index vs aakhri commit; `git diff A B` = do commits ke darmiyan |

### Q26. [Intermediate] git clone aur git remote mein kya farq hai?

*Source: Video Q25 · Status: **[Verified]***

- **`git remote`** Git config mein ek entry banata hai jo kisi **URL ko naam** deta hai (jaise `git remote add origin <url>`); `git remote -v` list dikhata hai.
- **`git clone`** kisi URL se **mojooda repository copy kar ke nayi repository banata** hai, aur khud **`origin`** remote set kar deta hai.

### Q27. [Intermediate] Kisi khaas commit mein badli hui files ki list kaise nikalein?

*Source: Video Q27 · Status: **[Updated]***

**`git diff-tree -r <hash>`** us commit mein badli ya add hui saari files dikhata hai. **`-r`** files ko alag alag dikhata hai, sirf upar ki directories ke naam nahi.

Interviewer ko mutasir karne ke liye: do flags se extra output chhupayen — **`--no-commit-id`** output se commit hash hatata hai aur **`--name-only`** sirf files ke naam dikhata hai (mode/hash ki tafseel nahi). `git show --name-only <hash>` bhi chalta hai.

> **Correction:** speaker ne kaha `--name-only` "files ke naam dikhata hai, paths nahi" — yeh files ke **paths** (jaise `src/app.js`) dikhata hai, bas extra diff tafseel ke baghair.

```bash
git diff-tree -r 3f2a9c1
git diff-tree --no-commit-id --name-only -r 3f2a9c1
git show --name-only 3f2a9c1
```

### Q28. [Intermediate] git config ka kaam kya hai?

*Source: Video Q28 · Status: **[Verified]***

Git har commit ko ek **shanakht** (naam aur email) se jorta hai. **`git config`** aap ki Git configuration badalta hai — username aur email samet — taa ke sab ko pata ho har commit kis ne kiya. Levels: `--system`, `--global` (aap ka user), aur local (ek repository). `git config --list` settings dikhata hai.

```bash
git config --global user.name "Muhammad Khalid Khan"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```

### Q29. [Intermediate] Commit object mein kya hota hai?

*Source: Video Q29 · Status: **[Updated]***

| Hissa | Matlab |
|---|---|
| **Tree** | Files ke set ka pointer — us waqt **project ki haalat** |
| **Parent(s)** | Pichle commit(s) ka hawala (merge commit ke do) |
| **Author / committer** | Kis ne likha aur kis ne commit kiya, waqt ke saath |
| **Message** | Commit message |
| **SHA-1 naam** | **40 characters** ki hex string jo commit ki pehchan hai |

`git cat-file -p HEAD` se dekhein.

> **Update:** video ne teen hisse bataye (files, parents, SHA-1). Author/committer aur message add kiye. Nayi repositories chahein to **SHA-256** (64-character IDs) use kar sakti hain, aur Git 3.0 mein SHA-256 default karne ka plan hai.

### Q30. [Intermediate] Jo branching strategies aap ne use ki hain unhein bayan karein.

*Source: Video Q30 · Status: **[Verified]***

Yeh aap ka asal branching tajurba check karta hai.

| Strategy | Kaise kaam karti hai |
|---|---|
| **Feature branching** | Ek feature ke saare changes apni branch mein; feature mukammal test (automated tests) hone ke baad branch master/main mein merge |
| **Task branching** | Har task ki apni branch, naam mein **task key** (jaise `JIRA-123-login`), taa ke pata ho kaun sa code kis task ka hai |
| **Release branching** | Jab `develop` mein release ke liye kaafi features hon to **release branch** banayen; is ke baad **naye features nahi** — sirf bug fixes, docs aur release ke kaam. Tayyar ho to **master** mein merge, version number ka **tag**, aur wapas **develop** mein merge |

Aaj bohot si teams **trunk-based development** bhi use karti hain (chhoti branches jo rozana `main` mein merge hoti hain).

### Q31. [Intermediate] Forking workflow ke kya fawaid hain?

*Source: Video Q31 · Status: **[Verified]***

Ek central server repository ki bajaye **forking workflow har developer ko apni server-side repository (fork)** deta hai. **Public open-source projects** mein aam hai.

- Contributions ke liye sab ko ek central repository mein push nahi karna parta → **saaf project history**.
- Developers **apni** public repository mein push karte hain; **official repository mein sirf project maintainer push karta** hai.
- Tayyar hone par developer main repository par **pull request** kholta hai, maintainer ko batata hai ke update integrate karne ke liye tayyar hai.

### Q32. [Intermediate] Kaise pata chale ke koi branch master mein merge ho chuki hai?

*Source: Video Q32 · Status: **[Verified]***

- **`git branch --merged`** — woh branches jo current branch mein merge ho chuki hain (ya `git branch --merged main`).
- **`git branch --no-merged`** — woh branches jo **abhi merge nahi** hui.

> **Correction:** transcript mein "--now -merged" → **`--no-merged`**.

### Q33. [Intermediate] Mojooda commit amend karne ki bajaye naya commit banana kyun behtar hai?

*Source: Video Q33 · Status: **[Verified]***

1. **Amend commit mein pehle mehfooz haalat ko mita deta hai.** Sirf message badalna theek hai, magar **content** amend ho to koi ahem cheez zaya ho sakti hai.
2. **`git commit --amend` ka ghalat istemal** chhote commit ko **barha kar ghair-mutaliqa changes jama** kar deta hai.

Saath: push ho chuke commit ko amend karna shared history badalta hai aur doosron ko apni copies theek karni parti hain.

### Q34. [Intermediate] Hooks directory mein kya hota hai?

*Source: Video Q34 · Status: **[Verified]***

**`.git/hooks`** mein **scripts hote hain jo mutaliqa Git command chalne par khud chalte** hain. Misaal: commit karne ke baad Git **`post-commit`** script chalata hai. Aam hooks: `pre-commit`, `commit-msg`, `pre-push`, `post-merge`; server side: `pre-receive`, `post-receive`. Git `.sample` files deta hai jinhein rename kar ke on karte hain.

> **Note:** hooks **local hote hain aur clone nahi hote**, is liye teams wahi checks **CI** mein bhi chalati hain (ya `pre-commit` framework se share karti hain).

### Q35. [Intermediate] File ko Git se kaise hatayen magar file system se nahi?

*Source: Video Q36 · Status: **[Updated]***

`git add` mein ehtiyat karein warna ghair-zaroori files add ho jayengi. **`git rm <file>`** file ko Git se **aur** aap ki disk se bhi mita deta hai — aksar yeh nahi chahiye hota.

- Agar file **sirf staged hai (abhi commit nahi hui)**: **`git reset <file>`** ya **`git restore --staged <file>`** usay unstage karta hai — `git reset`, `git add` ka ulat hai.
- Agar **pehle se commit/track** ho rahi hai: **`git rm --cached <file>`** tracking band karta hai magar disk par rakhta hai; yeh change commit karein.
- Phir usay **`.gitignore`** mein daalein (`echo "file" >> .gitignore`) taa ke dobara add na ho.

> **Correction:** speaker ne sirf `git reset file` / `.gitignore` bataya. **Pehle se commit** hui file ke liye sahi command **`git rm --cached`** hai — sirf `.gitignore` tracked file ki tracking band nahi karta.

```bash
git rm --cached config/secret.env
echo "config/secret.env" >> .gitignore
git commit -m "Stop tracking secret.env"
```

### Q36. [Intermediate] Git workflow (GitFlow) samjhayen.

*Source: Video Q37 · Status: **[Verified]***

GitFlow history **do mutawazi lambi chalne wali branches** se rakhta hai:

| Branch | Maqsad |
|---|---|
| **master / main** | Hamesha **production-ready** — mukammal tested aur approved; tagged releases |
| **develop** | Saari feature branches yahan merge aur yahin tests; sab check hone par hi master mein merge |
| **feature/\*** | Har naye feature ki branch, **develop** se bani aur wapas usi mein merge |
| **release/\*** | develop se release tayyar karna (sirf fixes) |
| **hotfix/\*** | Production ko jaldi patch — release/feature jaisi magar develop ki bajaye **master se bani**; master aur develop dono mein merge |

### Q37. [Intermediate] HEAD, working tree aur index mein farq samjhayen.

*Source: Video Q38 · Status: **[Verified]***

| Term | Matlab |
|---|---|
| **Working tree** (working directory / workspace) | Source files jo aap **dekh aur edit** kar sakte hain |
| **Index** (staging area) | Ek bari binary file (`.git/index`) jis mein current branch ki saari files ki **SHA-1 checksums, timestamps aur naam** hain — files ki copies wali directory nahi |
| **HEAD** | **Abhi checkout ki hui branch ke aakhri commit** ki taraf ishara |

### Q38. [Intermediate] Fork, branch aur clone mein kya farq hai?

*Source: Video Q39 · Status: **[Verified]***

| Term | Matlab |
|---|---|
| **Fork** | Hosting platform (jaise GitHub) par **repository ki copy** taa ke original par asar dale baghair azadi se tajurba karein — kisi aur ke project mein changes tajweez karne ya usay apne project ki bunyad banane ke liye |
| **Clone** | **Mojooda repository ko nayi directory mein copy** karna — local file system ya remote machine se supported protocols ke zariye (`git clone`) |
| **Branch** | Ek repository ke andar **alag development line**; branches bilkul mukhtalif ya sirf kuch lines mein alag ho sakti hain |

### Q39. [Intermediate] Commit ka hawala dene ke kya mukhtalif tareeqe hain?

*Source: Video Q40 · Status: **[Updated]***

| Tareeqa | Misaal |
|---|---|
| Poora ya chhota **hash** | `git checkout 3f2a9c1` |
| **Refs** — branch names | `main`, `feature/login` |
| **Tags** (har tag ek ref hai) | `v1.2.0` |
| Khaas refs | `HEAD`, `ORIG_HEAD`, `FETCH_HEAD` |
| **Relative** (pichle) | `HEAD~1`, `HEAD~3` (N commits peeche) |
| **Merge ka parent** | `HEAD^1` / `HEAD^2` (pehla ya doosra parent) |
| **Remote-tracking** | `origin/main` |
| **Reflog** | `HEAD@{2}`, `main@{yesterday}` |

> **Correction:** "raise-to sign" → **caret `^`** (jaise `HEAD^2` merge commit ka doosra parent chunta hai).

### Q40. [Intermediate] Rebase aur merge mein kya farq hai?

*Source: Video Q41 · Status: **[Verified]***

Dono ek branch ke changes doosri mein laate hain.

- **`git rebase`** **commit history dobara likhta** hai taa ke commits ki **seedhi (linear)** tarteeb bane (aap ke commits doosri branch ke upar dobara lagata hai).
- **`git merge`** alag hui history ko **wapas jorta** hai — azad development lines ko ek branch mein milata hai, aam taur par **merge commit** ke saath, history badle baghair.

Aam usool: **jo commits doosre pull kar chuke hon unhein rebase na karein**.

### Q41. [Intermediate] git revert aur git reset mein kya farq hai?

*Source: Video Q42 · Status: **[Updated]***

| `git reset` | `git revert` |
|---|---|
| **Branch head ko doosre commit par le jata** hai — **mojooda history badalta** hai | **Naya commit banata hai jo** pichle commit ke changes **ulat deta** hai — history **barhata** hai, badalta nahi |
| **Private** branches par: commits ya uncommitted changes phenkne ke liye | **Public/shared** branches par mehfooz |
| File **unstage** karne ke liye bhi (`git reset <file>`) | — |

**Reset modes:** `--soft` (HEAD hatao, changes staged rahein), `--mixed` (default; changes unstaged rahein), `--hard` (index aur working tree ke changes khatam).

> **Correction:** speaker ne kaha reset "poore working tree ko aakhri committed haalat par le aata hai" — yeh sirf **`--hard`** karta hai. Saath "revert … undergoes the changes" → changes **ulat (undo)** karta hai.

### Q42. [Intermediate] Git tags kya hain (lightweight vs annotated)?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Tag** kisi commit ka tay-shuda, asaan naam hai — aam taur par **release version** (jaise `v1.0.0`). Branch ke ulat, yeh hilta nahi.

| Lightweight tag | Annotated tag |
|---|---|
| Sirf naam → commit | Poora object jis mein **tagger, date, message** (**sign** bhi ho sakta hai) |
| `git tag v1.0` | `git tag -a v1.0 -m "Release 1.0"` |

Tags default mein push nahi hote: `git push origin v1.0` ya `git push --tags`.

### Q43. [Intermediate] git switch aur git restore kya hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

Git 2.23 se bohot kaam karne wala `git checkout` do wazeh commands mein bant gaya:

| Nayi command | Purani barabar | Istemal |
|---|---|---|
| `git switch main` | `git checkout main` | Branch badalna |
| `git switch -c feature` | `git checkout -b feature` | Bana kar switch |
| `git restore file` | `git checkout -- file` | File ke changes khatam |
| `git restore --staged file` | `git reset file` | File unstage |

### Q44. [Intermediate] Pull request kya hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Pull request (PR)** — GitLab par **merge request** — maintainers se **aap ki branch** (ya fork) ko target branch mein **merge karne ki darkhwast** hai. Merge se pehle yahin **code review**, comments, **CI checks** aur approvals hote hain. Branch protection rules reviews aur pass hue checks lazmi kar sakte hain.


## Hissa 3 — Advanced

### Q45. [Advanced] Aakhri N commits ko ek commit mein squash kaise karein?

*Source: Video Q43 · Status: **[Verified]***

**Dono options** batayen:

1. **Naya message shuru se:** `git reset --soft HEAD~N` phir `git commit`.
2. **Purane messages jor kar shuru:** `git reset --soft HEAD~N` phir `git commit --edit -m "$(git log --format=%B --reverse HEAD..HEAD@{1})"`.

Interactive rebase (`git rebase -i HEAD~N`, commits ko `squash`/`fixup` mark karein) bhi aam tareeqa hai. Sirf woh commits squash karein jo **abhi share nahi** hue.

```bash
git reset --soft HEAD~3
git commit -m "One clean commit"

git reset --soft HEAD~3
git commit --edit -m "$(git log --format=%B --reverse HEAD..HEAD@{1})"
```

### Q46. [Advanced] git bisect kya hai, aur bug ka sabab dhoondne ke liye kaise use karte hain?

*Source: Video Q44 · Status: **[Verified]***

**`git bisect`** history mein **binary search** kar ke dhoondta hai **kis commit ne bug dala**. Syntax: `git bisect <subcommand> <options>`.

1. Ek **bad** commit (jis mein bug hai) aur ek **good** commit (bug se pehle ka) batayen.
2. Git **beech ka** commit checkout kar ke poochhta hai good hai ya bad.
3. Yeh **daira chhota karta rehta** hai jab tak sahi commit na mil jaye. Aakhir mein `git bisect reset`.

`git bisect run ./test.sh` se khud-ba-khud bhi chala sakte hain.

> **Correction:** "Git biset" → **`git bisect`**.

```bash
git bisect start
git bisect bad                 # current commit has the bug
git bisect good v1.0           # v1.0 was fine
# test, then mark each step: git bisect good | git bisect bad
git bisect reset
```

### Q47. [Advanced] Git ko Jenkins ke saath kaise integrate karte hain?

*Source: Video Q45 · Status: **[Updated]***

**Video mein dikhaye gaye steps (plugin install):**

1. Jenkins dashboard kholein → **Manage Jenkins**.
2. **Manage Plugins** (ab sirf **Plugins**) par jayen.
3. **Available plugins** mein **Git plugin** dhoond kar select karein.
4. **Install without restart** (ya **Download now and install after restart**) dabayen; phir yeh **Installed plugins** mein version number ke saath nazar aata hai.

**Integration mukammal karne ke liye:** Jenkins mein **credentials** (SSH key ya token) add karein, job ke *Source Code Management* hisse mein **repository URL aur branch** dein (ya **Jenkinsfile** mein `git url: …`), aur GitHub/GitLab ke **webhook** (ya SCM polling) se builds trigger karein.

> **Update:** naye Jenkins mein Git plugin aam taur par "suggested plugins" ke saath pehle se install hota hai, aur menu **Manage Jenkins → Plugins** hai.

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

### Q48. [Advanced] Repository ko kaise configure karein ke commit se theek pehle code sanity-check tools chalein?

*Source: Video Q46 · Status: **[Verified]***

Pehle **sanity checking** batayen: sanity (smoke) test tay karta hai ke testing jaari rakhna mumkin aur munasib hai ya nahi.

**`pre-commit` hook** use karein: `.git/hooks/pre-commit` mein script jo **commit hone se theek pehle chalti hai — commit message likhne se bhi pehle**. Yeh commit hone wali files par **linters** aur doosre checks chala sakti hai. Agar script **non-zero status se exit** kare to commit **ruk jata** hai.

Video ki misaal script check karti hai ke commit hone wali kisi **`.go` file** ko **`gofmt`** se formatting chahiye ya nahi.

> **Note:** `git clone` hooks share nahi karta; teams **pre-commit framework** use karti hain ya wahi checks CI mein chalati hain.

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

### Q49. [Advanced] git cherry-pick kya hai?

*Source: Video Q47 · Status: **[Verified]***

**`git cherry-pick <commit-hash>`** ek branch ka **ek khaas commit** **doosri branch** par lagata hai. Aam istemal: maintenance branch aur development branch ke darmiyan fixes ko **forward-port ya backport** karna. Yeh merge ya rebase se alag hai jo aam taur par **bohot se** commits laate hain.

### Q50. [Advanced] git reflog kya hai?

*Source: Video Q48 · Status: **[Verified]***

**`git reflog`** references — branch tips, HEAD aur tags — mein **local** tor par hone wali **har tabdeeli** ka record rakhta hai: branch kab bani, clone hui, checkout hui, rename hui, reset hui, ya us par commits hue. Is se woh commits mil jate hain jo ab kisi branch par nahi.

Isay usi repository mein chalayen **jahan khoi hui branch thi** — remote ki surat mein **us developer ki machine** par jis ke paas branch thi. Reflog entries purani ho kar khatam hoti hain (default taqreeban 90 din, unreachable commits ke liye 30).

### Q51. [Advanced] git reflog se delete hui branch kaise wapas layen?

*Source: Video Q49 · Status: **[Updated]***

1. Saare references ki history: **`git reflog`**.
2. Jis branch ko wapas lana hai uski **entry (timestamp/SHA)** dhoondein — jaise `preprod` branch.
3. Dobara banayen: **`git checkout -b <branch-name> <sha>`** (ya `git branch <name> <sha>`).

> **Correction:** video mein `git checkout -b <branch-name>` dikhaya — reflog se **commit SHA** (ya `HEAD@{n}`) bhi dena zaroori hai, warna nayi branch aap ke current commit se shuru hogi.

```bash
git reflog
# a1b2c3d HEAD@{5}: checkout: moving from preprod to main
git checkout -b preprod a1b2c3d
```

### Q52. [Advanced] git reflog ki kuch subcommands batayen.

*Source: Video Q50 · Status: **[Verified]***

| Command | Kaam |
|---|---|
| `git reflog --help` | Manual page kholna |
| `git reflog show <ref>` | Diye gaye reference ka log (default HEAD) |
| `git reflog expire` | **Purani** reflog entries saaf karna |
| `git reflog delete <entry>` | Reflog se akeli entries mitana |
| `git reflog exists <ref>` | Check karna ke ref (branch/tag) ki reflog entries hain ya nahi |

### Q53. [Advanced] "git push --force-with-lease" kya hai aur kab use karein?

*Source: Added (not in video) · Status: **[Added - not in video]***

Push ho chuki branch par history dobara likhne (rebase, amend, squash) ke baad aam push reject hota hai. **`git push --force`** remote ko overwrite karta hai — aur **saathiyon ke commits mita** sakta hai. **`--force-with-lease`** sirf tab overwrite karta hai jab remote branch **wahin ho jahan aap ne aakhri dafa dekhi**; agar beech mein kisi ne push kiya to **inkaar** kar deta hai. `main` jaisi shared branches par kabhi force-push na karein.

### Q54. [Advanced] SHA-1 ya SHA-256 — Git kaun sa hash use karta hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

Git har object ko hash se naam deta hai. Default **SHA-1** hai (40 hex characters) — 2017 ke "SHAttered" collision attack ke baad Git 2.13 se **hardened SHA-1**. Git **SHA-256 repositories** (64 characters) bhi support karta hai: `git init --object-format=sha256`. Git project ka plan hai ke **Git 3.0 mein nayi repositories ke liye SHA-256 default** ho (abhi release date nahi). Note: SHA-256 repositories purane Git versions nahi parh sakte, aur hosting support abhi mehdood hai — GitHub ke naye repository page par yeh *Preview* option hai.


## Important sayings (ahem baatein)

| # | Speaker | Saying |
|---|---|---|
| 1 | Arvind | "Sirf language ka naam na batayen, wajah bhi batayen." |
| 2 | Arvind | "Git pull barabar git fetch jama git merge — yeh formula yaad rakhein." |
| 3 | Arvind | "Do tareeqe ho sakte hain — jawab mein dono shamil karein." |
| 4 | Arvind | "Yeh optional baat shamil karne se interviewer mutasir hoga." |
| 5 | Arvind | "Pehle git stash ki zaroorat batayen, phir command samjhayen." |
| 6 | Arvind | "Behtar hai ke apna kaam hamesha stage aur commit karein, ya stash karein." |

## References (hawale)

| Type | Mentioned | Where |
|---|---|---|
| Version control tools | Git, SVN (Subversion), SubGit, git svn | Git vs SVN, SubGit |
| Hosting | GitHub, GitLab, Bitbucket, SourceForge, GitHub Enterprise | Hosting question |
| CI | Jenkins (Git plugin), Manage Jenkins → Plugins | Git + Jenkins |
| Tools in hooks | gofmt (Go formatter), linters | Pre-commit sanity check |
| Workflows | Feature, task, release branching; GitFlow; forking workflow; pull requests | Branching questions |
| Commands | init, status, clone, add, commit, push, pull, fetch, stash, diff, diff-tree, config, branch, rebase, merge, reset, revert, bisect, cherry-pick, reflog, instaweb | Throughout |
| Internals | SHA-1 hashes, tree/blob/commit objects, index (.git/index), HEAD, refs, tags | Commit object, HEAD/index, refer to commit |

## Validation table (tasdeeq)

Official documentation se check kiya, tareekh: 30 Nov 2026.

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

## Key Takeaways (khulasa)

1. **Git** = distributed VCS (C mein likha): har clone mein poori history; commits local hote hain, **push** share karta hai, **pull** changes laata hai.
2. Git vs SVN: distributed vs centralized, offline commits, tez. Git = tool; **GitHub** = hosting + PRs, access control.
3. Flow: working tree → `git add` → **index/staging** → `git commit` → repo → `git push`. **HEAD** = current branch ka aakhri commit.
4. Basics: `init`, `status`, `clone`, `add`, `commit -m`, `push origin main` (default branch ab `main`).
5. Aakhri commit theek: `git commit --amend` (push hue commits par nahi). Content amend karne se naya commit behtar.
6. Conflict: do branches mein wahi lines badlein → markers theek → `git add` → `git commit` (ya `git merge --abort`).
7. **pull = fetch + merge**; fetch sirf `origin/<branch>` update karta hai.
8. **stash** adhoora kaam mehfooz karta hai; `apply` (stash rehta hai), `pop`, `drop`, `list`.
9. Strategies: feature, task, release branching; **GitFlow** (main, develop, feature, release, hotfix); pull requests wala **forking** workflow; trunk-based.
10. **rebase** = seedhi line, history dobara likhta hai; **merge** = merge commit se jorta hai. **reset** branch hilata hai (soft/mixed/hard, history badalta); **revert** undo commit jorta hai (public branches par mehfooz).
11. File rakhni magar track nahi: `git rm --cached` + `.gitignore`. Merge check: `git branch --merged / --no-merged`.
12. Advanced: squash (`reset --soft HEAD~N` / `rebase -i`), `git bisect` (binary search), `cherry-pick`, `reflog` (`checkout -b <name> <sha>` se wapsi).
13. Hooks `.git/hooks` mein (jaise gofmt/linters chalane wala `pre-commit`); sirf local — wahi checks CI mein bhi.
14. GitHub ko SSH keys ya tokens chahiye (Aug 2021 se password nahi). `--force-with-lease` use karein, `main` par kabhi force-push nahi.
15. Objects SHA-1 (40 chars) se naam paate hain; SHA-256 repos mojood hain aur Git 3.0 mein default hone ka plan hai.

## Corrections table (durustiyan)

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
