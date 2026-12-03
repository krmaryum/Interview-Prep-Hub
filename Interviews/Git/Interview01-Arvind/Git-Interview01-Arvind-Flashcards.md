# Git Interview 01 — Flashcards (40)

**Prepared by:** Muhammad Khalid Khan · **Subject:** Git · Beginner → Intermediate → Advanced · Checked 30 Nov 2026

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

Interactive version (flip cards + quiz): [Git-Interview01-Arvind-Flashcards.html](Git-Interview01-Arvind-Flashcards.html)


## Beginner

### 1. Git is a…

*Git kya hai?*

Options: **A.** Build tool · **B.** Centralized version control system · **C.** Distributed version control system · **D.** Hosting website

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Distributed version control system

**Answer:** Distributed version control system — every clone has the full history.

*Jawab:* Distributed version control system — har clone mein poori history.

</details>

### 2. Which command sends your local commits to the remote?

*Local commits remote par kaun si command bhejti hai?*

Options: **A.** git commit · **B.** git fetch · **C.** git pull · **D.** git push

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. git push

**Answer:** git push (pull brings changes in).

*Jawab:* git push (pull changes andar laata hai).

</details>

### 3. Git vs SVN — which allows offline commits?

*Git vs SVN — offline commit kaun karne deta hai?*

Options: **A.** Both · **B.** Git · **C.** Neither · **D.** SVN

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Git

**Answer:** Git (SVN commits need the central server).

*Jawab:* Git (SVN commit ko central server chahiye).

</details>

### 4. Git vs GitHub?

*Git vs GitHub?*

Options: **A.** Git is a website · **B.** Git is the tool, GitHub hosts repos · **C.** GitHub is a Git command · **D.** Same thing

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Git is the tool, GitHub hosts repos

**Answer:** Git = the VCS tool; GitHub = hosting service with web UI, PRs, access control.

*Jawab:* Git = VCS tool; GitHub = web UI, PRs, access control wali hosting service.

</details>

### 5. Git is mainly written in…

*Git zyada tar kis language mein likha hai?*

Options: **A.** C · **B.** Go · **C.** Java · **D.** Python

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. C

**Answer:** C — fast, low runtime overhead.

*Jawab:* C — tez, kam runtime overhead.

</details>

### 6. A bare repository has…

*Bare repository mein kya hota hai?*

Options: **A.** No history · **B.** No working tree, only Git data · **C.** Only .gitignore · **D.** Only working files

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. No working tree, only Git data

**Answer:** Only version-control data, no working files — used on servers.

*Jawab:* Sirf version-control data, working files nahi — servers par use.

</details>

### 7. Command to add files to the staging area?

*Files staging area mein daalne ki command?*

Options: **A.** git add · **B.** git commit · **C.** git push · **D.** git stage-in

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. git add

**Answer:** git add &lt;file&gt;

*Jawab:* git add &lt;file&gt;

</details>

### 8. Fix the message of the last commit?

*Aakhri commit ka message theek karna?*

Options: **A.** git commit --amend · **B.** git fix · **C.** git reset --hard · **D.** git revert HEAD

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. git commit --amend

**Answer:** git commit --amend

*Jawab:* git commit --amend

</details>

### 9. Last step after editing conflict files?

*Conflict files edit karne ke baad aakhri qadam?*

Options: **A.** git add then git commit · **B.** git clone again · **C.** git push --force · **D.** git stash drop

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. git add then git commit

**Answer:** git add the files, then git commit.

*Jawab:* Files git add, phir git commit.

</details>

### 10. Safely undo a commit already pushed to main?

*main par push ho chuka commit mehfooz tareeqe se undo?*

Options: **A.** git amend · **B.** git reset --hard &lt;id&gt; + force push · **C.** git revert &lt;id&gt; · **D.** git rm &lt;id&gt;

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. git revert &lt;id&gt;

**Answer:** git revert &lt;commit-id&gt; — adds an undo commit.

*Jawab:* git revert &lt;commit-id&gt; — undo commit jorta hai.

</details>

### 11. git pull equals…

*git pull barabar…*

Options: **A.** add + commit · **B.** clone + fetch · **C.** fetch + merge · **D.** push + merge

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. fetch + merge

**Answer:** git fetch + git merge.

*Jawab:* git fetch + git merge.

</details>

### 12. Tool to migrate SVN to Git with a two-way mirror?

*SVN se Git do-tarfa mirror ke saath migrate karne ka tool?*

Options: **A.** GitFlow · **B.** Jenkins · **C.** SubGit · **D.** git instaweb

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. SubGit

**Answer:** SubGit (also git svn).

*Jawab:* SubGit (git svn bhi).

</details>

### 13. How to authenticate Git to GitHub today?

*Aaj Git ko GitHub par authenticate kaise?*

Options: **A.** Account password · **B.** Email only · **C.** No authentication · **D.** SSH key or token

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. SSH key or token

**Answer:** SSH key or personal access token — passwords not accepted since Aug 2021.

*Jawab:* SSH key ya personal access token — Aug 2021 se password nahi.

</details>


## Intermediate

### 14. Save half-done work to switch branches without committing?

*Adhoora kaam commit kiye baghair branch badalne ke liye mehfooz?*

Options: **A.** git branch -d · **B.** git commit --amend · **C.** git reset --hard · **D.** git stash

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. git stash

**Answer:** git stash (bring back with stash apply/pop).

*Jawab:* git stash (wapas stash apply/pop se).

</details>

### 15. stash apply vs stash pop?

*stash apply vs stash pop?*

Options: **A.** Same · **B.** apply deletes the stash · **C.** apply keeps it, pop removes it · **D.** pop only lists stashes

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. apply keeps it, pop removes it

**Answer:** apply keeps the stash entry; pop applies and removes it.

*Jawab:* apply stash entry rakhta hai; pop laga kar hata deta hai.

</details>

### 16. Command whose output shows mode, type, SHA-1 and name of each item?

*Kis command ka output har item ka mode, type, SHA-1 aur naam dikhata hai?*

Options: **A.** git log · **B.** git ls-tree · **C.** git reflog · **D.** git status

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git ls-tree

**Answer:** git ls-tree (history is git log).

*Jawab:* git ls-tree (history git log hai).

</details>

### 17. git status vs git diff?

*git status vs git diff?*

Options: **A.** Identical · **B.** diff lists branches · **C.** status lists files, diff shows lines · **D.** status shows commits

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. status lists files, diff shows lines

**Answer:** status = which files changed/staged; diff = the actual line changes.

*Jawab:* status = kaun si files badlin/staged; diff = asal line changes.

</details>

### 18. git remote vs git clone?

*git remote vs git clone?*

Options: **A.** Same · **B.** clone deletes remotes · **C.** remote = named URL, clone = copy repo · **D.** remote copies a repo

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. remote = named URL, clone = copy repo

**Answer:** remote names a URL in config; clone copies a whole repo.

*Jawab:* remote config mein URL ko naam deta hai; clone poori repo copy karta hai.

</details>

### 19. Show only file names changed in a commit?

*Commit mein badli sirf file names?*

Options: **A.** git branch -r · **B.** git diff-tree --no-commit-id --name-only -r · **C.** git log --all · **D.** git ls-files

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git diff-tree --no-commit-id --name-only -r

**Answer:** git diff-tree --no-commit-id --name-only -r &lt;hash&gt;

*Jawab:* git diff-tree --no-commit-id --name-only -r &lt;hash&gt;

</details>

### 20. Set the name used in your commits?

*Commits mein aap ka naam kaise set?*

Options: **A.** git commit --name · **B.** git config --global user.name · **C.** git init --user · **D.** git user --set

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git config --global user.name

**Answer:** git config --global user.name "Name"

*Jawab:* git config --global user.name "Name"

</details>

### 21. Length of a SHA-1 commit ID?

*SHA-1 commit ID ki lambai?*

Options: **A.** 16 · **B.** 32 · **C.** 40 · **D.** 64

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. 40

**Answer:** 40 hex characters (SHA-256: 64).

*Jawab:* 40 hex characters (SHA-256: 64).

</details>

### 22. In release branching, what goes into the release branch?

*Release branching mein release branch mein kya jata hai?*

Options: **A.** Experiments · **B.** New features · **C.** Nothing · **D.** Only fixes and release tasks

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Only fixes and release tasks

**Answer:** Only bug fixes, docs and release tasks — no new features.

*Jawab:* Sirf bug fixes, docs aur release kaam — naye features nahi.

</details>

### 23. In the forking workflow, who pushes to the official repo?

*Forking workflow mein official repo par kaun push karta hai?*

Options: **A.** CI server only · **B.** Every developer · **C.** Nobody · **D.** Only the maintainer

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Only the maintainer

**Answer:** Only the project maintainer; others send pull requests.

*Jawab:* Sirf project maintainer; baqi pull requests bhejte hain.

</details>

### 24. List branches NOT yet merged?

*Abhi merge na hui branches ki list?*

Options: **A.** git branch --merged · **B.** git branch --no-merged · **C.** git log --unmerged · **D.** git status -b

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git branch --no-merged

**Answer:** git branch --no-merged

*Jawab:* git branch --no-merged

</details>

### 25. Hook that runs right before a commit?

*Commit se theek pehle chalne wala hook?*

Options: **A.** post-commit · **B.** post-merge · **C.** pre-commit · **D.** pre-receive

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. pre-commit

**Answer:** pre-commit (in .git/hooks).

*Jawab:* pre-commit (.git/hooks mein).

</details>

### 26. Stop tracking a committed file but keep it on disk?

*Commit hui file ki tracking band magar disk par rakhein?*

Options: **A.** git clean -f · **B.** git reset --hard · **C.** git rm · **D.** git rm --cached

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. git rm --cached

**Answer:** git rm --cached &lt;file&gt; (+ .gitignore).

*Jawab:* git rm --cached &lt;file&gt; (+ .gitignore).

</details>

### 27. In GitFlow, hotfix branches are based on…

*GitFlow mein hotfix branches kis se banti hain?*

Options: **A.** develop · **B.** feature · **C.** master/main · **D.** release only

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. master/main

**Answer:** master/main (merged back to main and develop).

*Jawab:* master/main (wapas main aur develop mein merge).

</details>

### 28. What does HEAD point to?

*HEAD kis taraf ishara karta hai?*

Options: **A.** First commit ever · **B.** Last commit of current branch · **C.** The remote server · **D.** The staging area

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Last commit of current branch

**Answer:** The last commit of the currently checked-out branch.

*Jawab:* Abhi checkout branch ka aakhri commit.

</details>

### 29. Fork vs clone?

*Fork vs clone?*

Options: **A.** Clone is a branch · **B.** Fork is local · **C.** Fork on server, clone local · **D.** Same

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Fork on server, clone local

**Answer:** Fork = server-side copy on GitHub; clone = local copy of a repo.

*Jawab:* Fork = GitHub par server-side copy; clone = repo ki local copy.

</details>

### 30. HEAD^2 refers to…

*HEAD^2 kis ka hawala hai?*

Options: **A.** Second branch · **B.** Second parent of a merge · **C.** Second tag · **D.** Two commits back

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Second parent of a merge

**Answer:** The second parent of a merge commit (HEAD~2 = two commits back).

*Jawab:* Merge commit ka doosra parent (HEAD~2 = do commits peeche).

</details>

### 31. Which rewrites history into a straight line?

*Kaun history ko seedhi line mein dobara likhta hai?*

Options: **A.** git merge · **B.** git rebase · **C.** git revert · **D.** git tag

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git rebase

**Answer:** git rebase (merge keeps history with a merge commit).

*Jawab:* git rebase (merge merge commit ke saath history rakhta hai).

</details>

### 32. Which reset mode discards working-tree changes?

*Kaun sa reset mode working-tree changes khatam karta hai?*

Options: **A.** --hard · **B.** --keep-all · **C.** --mixed · **D.** --soft

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. --hard

**Answer:** --hard (--soft keeps staged, --mixed keeps unstaged).

*Jawab:* --hard (--soft staged rakhta, --mixed unstaged rakhta).

</details>

### 33. Modern command to create and switch to a new branch?

*Nayi branch bana kar switch karne ki nayi command?*

Options: **A.** git branch --go · **B.** git move · **C.** git restore -b · **D.** git switch -c

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. git switch -c

**Answer:** git switch -c &lt;name&gt; (old: git checkout -b).

*Jawab:* git switch -c &lt;name&gt; (purani: git checkout -b).

</details>


## Advanced

### 34. Squash the last 3 commits (new message)?

*Aakhri 3 commits squash (naya message)?*

Options: **A.** git merge --squash HEAD · **B.** git reset --soft HEAD~3 + commit · **C.** git revert HEAD~3 · **D.** git stash 3

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git reset --soft HEAD~3 + commit

**Answer:** git reset --soft HEAD~3 then git commit (or rebase -i).

*Jawab:* git reset --soft HEAD~3 phir git commit (ya rebase -i).

</details>

### 35. Find the commit that introduced a bug by binary search?

*Binary search se bug dalne wala commit dhoondna?*

Options: **A.** git bisect · **B.** git blame · **C.** git cherry-pick · **D.** git reflog

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. git bisect

**Answer:** git bisect (mark good and bad commits).

*Jawab:* git bisect (good aur bad commits mark karein).

</details>

### 36. Apply one specific commit from another branch?

*Doosri branch ka ek khaas commit lagana?*

Options: **A.** git cherry-pick · **B.** git fetch · **C.** git merge · **D.** git rebase

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. git cherry-pick

**Answer:** git cherry-pick &lt;hash&gt;.

*Jawab:* git cherry-pick &lt;hash&gt;.

</details>

### 37. Log of every local move of HEAD and branch tips?

*HEAD aur branch tips ki har local harkat ka log?*

Options: **A.** git history · **B.** git log --remote · **C.** git reflog · **D.** git status -v

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. git reflog

**Answer:** git reflog — used to recover lost commits/branches.

*Jawab:* git reflog — khoye commits/branches wapas lane ke liye.

</details>

### 38. Recreate a deleted branch from reflog SHA a1b2c3d?

*Reflog SHA a1b2c3d se delete hui branch dobara?*

Options: **A.** git checkout -b preprod a1b2c3d · **B.** git clone a1b2c3d · **C.** git revert a1b2c3d · **D.** git stash apply a1b2c3d

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. git checkout -b preprod a1b2c3d

**Answer:** git checkout -b preprod a1b2c3d

*Jawab:* git checkout -b preprod a1b2c3d

</details>

### 39. Prune old reflog entries?

*Purani reflog entries saaf karna?*

Options: **A.** git gc --reflog-only · **B.** git reflog exists · **C.** git reflog expire · **D.** git reflog show

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. git reflog expire

**Answer:** git reflog expire.

*Jawab:* git reflog expire.

</details>

### 40. Safer alternative to git push --force?

*git push --force ka mehfooz mutabadil?*

Options: **A.** --force-all · **B.** --force-with-lease · **C.** --no-verify · **D.** --set-upstream

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. --force-with-lease

**Answer:** git push --force-with-lease (fails if remote changed).

*Jawab:* git push --force-with-lease (remote badla ho to fail).

</details>
