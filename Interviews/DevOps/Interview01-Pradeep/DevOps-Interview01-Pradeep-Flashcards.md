# DevOps Interview 01 — Flashcards (40)

**Prepared by:** Muhammad Khalid Khan · **Subject:** DevOps · Beginner → Intermediate → Advanced · Checked 2 Dec 2026

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

Interactive version (flip cards + quiz): [DevOps-Interview01-Pradeep-Flashcards.html](DevOps-Interview01-Pradeep-Flashcards.html)


## Beginner

### 1. What is a build artifact?

*Build artifact kya hota hai?*

Options: **A.** A Git branch · **B.** A Jira ticket · **C.** A monitoring alert · **D.** Deployable output of a build

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Deployable output of a build

**Answer:** The deployable output of a build — e.g. a JAR/WAR, .exe or Docker image — stored in Nexus/Artifactory/registry.

*Jawab:* Build ka deploy hone wala output — jaise JAR/WAR, .exe ya Docker image — Nexus/Artifactory/registry mein rakha jata hai.

</details>

### 2. Build vs deploy?

*Build vs deploy?*

Options: **A.** Build creates artifact, deploy runs it · **B.** Build installs on production · **C.** Deploy compiles code · **D.** Same thing

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Build creates artifact, deploy runs it

**Answer:** Build = create the artifact from code; deploy = install/run that artifact on an environment.

*Jawab:* Build = code se artifact banana; deploy = woh artifact kisi environment par chalana.

</details>

### 3. Main purpose of DevOps?

*DevOps ka asal maqsad?*

Options: **A.** Buying more servers · **B.** Faster, high-quality releases · **C.** Only writing documentation · **D.** Replacing developers with ops

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Faster, high-quality releases

**Answer:** Faster software releases with high quality, through collaboration, process and tools.

*Jawab:* Collaboration, process aur tools se high quality ke saath tez releases.

</details>

### 4. Agile vs DevOps in one line?

*Agile vs DevOps ek line mein?*

Options: **A.** Agile covers operations, DevOps doesn't · **B.** Agile methodology, DevOps end-to-end practice · **C.** Both are the same · **D.** DevOps is a Scrum role

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Agile methodology, DevOps end-to-end practice

**Answer:** Agile = development methodology (e.g. Scrum); DevOps = end-to-end practice incl. release and ops.

*Jawab:* Agile = development methodology (jaise Scrum); DevOps = release aur ops samet poori practice.

</details>

### 5. Four DORA metrics?

*Chaar DORA metrics?*

Options: **A.** Builds, tests, plugins, agents · **B.** CPU, RAM, disk, network · **C.** Deploy freq, lead time, change failure rate, restore time · **D.** Sprints, stories, points, velocity

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Deploy freq, lead time, change failure rate, restore time

**Answer:** Deployment frequency, lead time for changes, change failure rate, time to restore service.

*Jawab:* Deployment frequency, lead time for changes, change failure rate, time to restore service.

</details>

### 6. Artifact repository well integrated with Maven?

*Maven ke saath achi tarah jura artifact repository?*

Options: **A.** Jira · **B.** Nagios · **C.** Nexus · **D.** Selenium

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Nexus

**Answer:** Nexus (also Artifactory).

*Jawab:* Nexus (Artifactory bhi).

</details>

### 7. Git vs SVN?

*Git vs SVN?*

Options: **A.** Both centralized · **B.** Both distributed · **C.** Git centralized, SVN distributed · **D.** Git distributed, SVN centralized

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Git distributed, SVN centralized

**Answer:** Git is distributed (full repo copy on each machine); SVN is centralized (workspace only).

*Jawab:* Git distributed (har machine par poori repo); SVN centralized (sirf workspace).

</details>

### 8. What is Continuous Integration?

*Continuous Integration kya hai?*

Options: **A.** Build + test on every commit · **B.** Manual release every quarter · **C.** Monitoring production · **D.** One build every night

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Build + test on every commit

**Answer:** Every commit is integrated, built and tested automatically with fast feedback.

*Jawab:* Har commit khud integrate, build aur test, jaldi feedback ke saath.

</details>

### 9. Auto-release of every passing change to production is…

*Har pass hone wala change khud production par jaye, yeh…*

Options: **A.** Continuous delivery · **B.** Continuous deployment · **C.** Continuous integration · **D.** Nightly build

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Continuous deployment

**Answer:** Continuous deployment (continuous delivery = always releasable, prod by approval).

*Jawab:* Continuous deployment (continuous delivery = hamesha release-ready, prod approval se).

</details>

### 10. Which tool uses push by default?

*Kaun sa tool default mein push use karta hai?*

Options: **A.** Ansible · **B.** Chef · **C.** Nagios · **D.** Puppet

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Ansible

**Answer:** Ansible (Puppet and Chef agents pull).

*Jawab:* Ansible (Puppet aur Chef agents pull karte hain).

</details>

### 11. Containers vs VMs — key difference?

*Containers vs VMs — asal farq?*

Options: **A.** Containers each have their own kernel · **B.** Containers need a hypervisor · **C.** Containers share host kernel · **D.** VMs are smaller than containers

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Containers share host kernel

**Answer:** Containers share the host kernel; VMs run a full guest OS with their own kernel.

*Jawab:* Containers host kernel share karte hain; VMs ka apna kernel wala poora guest OS.

</details>

### 12. Infrastructure as Code means…

*Infrastructure as Code ka matlab…*

Options: **A.** Buying hardware online · **B.** Documenting servers in Word · **C.** Environments created from versioned code · **D.** Writing code on servers by hand

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Environments created from versioned code

**Answer:** Provisioning and managing environments from versioned code instead of manual work.

*Jawab:* Manual kaam ki bajaye versioned code se environments provision aur manage karna.

</details>


## Intermediate

### 13. What does 'build once, deploy many' mean?

*'Build once, deploy many' ka matlab?*

Options: **A.** Build only once a year · **B.** Deploy only to one server · **C.** Rebuild for every environment · **D.** Same artifact promoted to all envs

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Same artifact promoted to all envs

**Answer:** Build one artifact and promote the same one to test, staging and prod — never rebuild per environment.

*Jawab:* Ek artifact banao aur wahi test, staging aur prod mein promote karo — har environment ke liye dobara build nahi.

</details>

### 14. Undo a commit already pushed to a shared branch?

*Shared branch par push ho chuka commit undo kaise?*

Options: **A.** git reset --hard · **B.** git revert &lt;hash&gt; · **C.** git rm &lt;hash&gt; · **D.** git stash

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git revert &lt;hash&gt;

**Answer:** git revert &lt;hash&gt; — creates a new commit, doesn't rewrite history.

*Jawab:* git revert &lt;hash&gt; — naya commit banata hai, history nahi badalta.

</details>

### 15. List only the file names changed in a commit?

*Commit mein badli sirf files ke naam?*

Options: **A.** git blame · **B.** git diff-tree --no-commit-id --name-only -r · **C.** git log --all · **D.** git status -s

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. git diff-tree --no-commit-id --name-only -r

**Answer:** git diff-tree --no-commit-id --name-only -r &lt;hash&gt;

*Jawab:* git diff-tree --no-commit-id --name-only -r &lt;hash&gt;

</details>

### 16. Squash the last 4 commits?

*Aakhri 4 commits squash kaise?*

Options: **A.** git merge --squash main · **B.** git push --force-4 · **C.** git reset --soft HEAD~4 + commit · **D.** git revert HEAD~4

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. git reset --soft HEAD~4 + commit

**Answer:** git reset --soft HEAD~4, then git commit (or git rebase -i HEAD~4).

*Jawab:* git reset --soft HEAD~4, phir git commit (ya git rebase -i HEAD~4).

</details>

### 17. Is a nightly build Continuous Integration?

*Kya nightly build CI hai?*

Options: **A.** No · **B.** Only on weekends · **C.** Only with Bamboo · **D.** Yes

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. No

**Answer:** No — CI means every commit triggers a build.

*Jawab:* Nahi — CI ka matlab har commit par build.

</details>

### 18. Current Jenkins names for master and slave?

*Jenkins mein master aur slave ke naye naam?*

Options: **A.** Controller and agent · **B.** Hub and node · **C.** Leader and follower · **D.** Server and client

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Controller and agent

**Answer:** Controller and agent.

*Jawab:* Controller aur agent.

</details>

### 19. Jenkins setting to control who accesses which project?

*Kaun kis project tak pohanche, Jenkins setting?*

Options: **A.** Build Pipeline plugin · **B.** HTML Publisher · **C.** Parameterized Trigger · **D.** Project-based Matrix Authorization

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Project-based Matrix Authorization

**Answer:** Project-based Matrix Authorization Strategy.

*Jawab:* Project-based Matrix Authorization Strategy.

</details>

### 20. What to back up for a full Jenkins backup?

*Jenkins ke poore backup ke liye kya?*

Options: **A.** JENKINS_HOME · **B.** Only /tmp · **C.** The Git .git folder · **D.** The browser cache

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. JENKINS_HOME

**Answer:** The whole JENKINS_HOME (jobs, config, plugins, secrets, users).

*Jawab:* Poora JENKINS_HOME (jobs, config, plugins, secrets, users).

</details>

### 21. File that defines a Jenkins pipeline as code?

*Jenkins pipeline ko code mein define karne wali file?*

Options: **A.** Dockerfile · **B.** Jenkinsfile · **C.** ansible.cfg · **D.** pom.xml

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Jenkinsfile

**Answer:** Jenkinsfile.

*Jawab:* Jenkinsfile.

</details>

### 22. Order of Puppet's agent run?

*Puppet agent run ki tarteeb?*

Options: **A.** Apply → facts → catalog · **B.** Catalog → facts → report → apply · **C.** Facts → catalog → apply → report · **D.** Report → apply → facts

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Facts → catalog → apply → report

**Answer:** Agent sends facts → server compiles catalog → agent applies → reports back.

*Jawab:* Agent facts bhejta → server catalog banata → agent apply → report.

</details>

### 23. How do Chef nodes get configuration?

*Chef nodes configuration kaise lete hain?*

Options: **A.** Jenkins copies it · **B.** Nagios sends it · **C.** Server pushes over SSH only · **D.** chef-client pulls from server

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. chef-client pulls from server

**Answer:** chef-client on the node pulls it from the Chef server.

*Jawab:* Node par chef-client Chef server se pull karta hai.

</details>

### 24. Recipe starts service before installing package — result?

*Recipe package se pehle service start kare — natija?*

Options: **A.** Chef reorders automatically · **B.** It fails (order matters) · **C.** Package is skipped · **D.** Same result

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. It fails (order matters)

**Answer:** Fails — Chef runs resources in order; install first.

*Jawab:* Fail — Chef tarteeb se chalata hai; pehle install.

</details>

### 25. Dockerfile instruction to replace MAINTAINER?

*MAINTAINER ki jagah Dockerfile instruction?*

Options: **A.** AUTHOR · **B.** ENV · **C.** LABEL · **D.** OWNER

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. LABEL

**Answer:** LABEL org.opencontainers.image.authors="..."

*Jawab:* LABEL org.opencontainers.image.authors="..."

</details>

### 26. Start a multi-container app (web + db + cache)?

*Multi-container app (web + db + cache) kaise start?*

Options: **A.** docker build -m · **B.** docker compose up -d · **C.** docker run --all · **D.** docker swarm init

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. docker compose up -d

**Answer:** docker compose up -d (Compose v2).

*Jawab:* docker compose up -d (Compose v2).

</details>

### 27. Terraform command that shows changes before applying them?

*Apply se pehle changes dikhane wali Terraform command?*

Options: **A.** terraform destroy · **B.** terraform init · **C.** terraform plan · **D.** terraform show-all

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. terraform plan

**Answer:** terraform plan (then terraform apply).

*Jawab:* terraform plan (phir terraform apply).

</details>

### 28. Kubernetes object that keeps N replicas running and does rolling updates?

*Kaun sa Kubernetes object N replicas chalata aur rolling updates karta hai?*

Options: **A.** ConfigMap · **B.** Deployment · **C.** Namespace · **D.** Service

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Deployment

**Answer:** Deployment.

*Jawab:* Deployment.

</details>

### 29. Dockerfile: fixed program vs default arguments?

*Dockerfile: pakka program vs default arguments?*

Options: **A.** CMD program, ENTRYPOINT args · **B.** ENTRYPOINT program, CMD default args · **C.** RUN sets the program · **D.** They are identical

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. ENTRYPOINT program, CMD default args

**Answer:** ENTRYPOINT = fixed program; CMD = default args you can override.

*Jawab:* ENTRYPOINT = pakka program; CMD = default args jo badal sakte hain.

</details>


## Advanced

### 30. Push vs pull — when is pull better?

*Push vs pull — pull kab behtar?*

Options: **A.** Continuous enforcement on running servers · **B.** Never · **C.** One-time provisioning · **D.** Only on Windows

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Continuous enforcement on running servers

**Answer:** For running servers that must keep receiving updates / correcting drift.

*Jawab:* Chalte servers ke liye jinhein musalsal updates / drift correction chahiye.

</details>

### 31. Where does NRPE run?

*NRPE kahan chalta hai?*

Options: **A.** In Jenkins · **B.** In the browser · **C.** On the remote host · **D.** Only on the Nagios server

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. On the remote host

**Answer:** On the remote host; check_nrpe runs on the Nagios server. (NCPA is the modern agent.)

*Jawab:* Remote host par; check_nrpe Nagios server par. (NCPA naya agent.)

</details>

### 32. Active vs passive checks in Nagios?

*Nagios mein active vs passive checks?*

Options: **A.** Active by Nagios, passive by external app · **B.** Active by external app · **C.** Both run by users · **D.** Passive runs every minute

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Active by Nagios, passive by external app

**Answer:** Active = Nagios initiates on schedule; passive = external app submits results.

*Jawab:* Active = Nagios schedule par shuru; passive = bahar ki app natije bhejti.

</details>

### 33. Microservices — containers or VMs?

*Microservices — containers ya VMs?*

Options: **A.** Bare metal only · **B.** Containers · **C.** Mainframe · **D.** One VM per service

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Containers

**Answer:** Containers — lightweight, one service each.

*Jawab:* Containers — halke, har ek mein ek service.

</details>

### 34. Why still use Chef/Puppet when using Docker?

*Docker ke saath Chef/Puppet kyun?*

Options: **A.** They are not needed at all · **B.** To build Docker images only · **C.** To prepare and manage the hosts · **D.** To replace Jenkins

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. To prepare and manage the hosts

**Answer:** To provision and prepare hosts (Docker engine, prerequisites) — they work together.

*Jawab:* Hosts provision aur tayyar karne ke liye (Docker engine, zaroori cheezein) — dono saath.

</details>

### 35. Tool that orchestrates containers across a cluster?

*Cluster par containers orchestrate karne wala tool?*

Options: **A.** Jira · **B.** Kubernetes · **C.** Maven · **D.** Nagios

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Kubernetes

**Answer:** Kubernetes.

*Jawab:* Kubernetes.

</details>

### 36. Release to a small % of users first, then increase?

*Pehle thore % users ko release, phir barhana?*

Options: **A.** Big bang · **B.** Blue-green · **C.** Canary · **D.** Nightly build

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Canary

**Answer:** Canary deployment (blue-green switches all traffic at once).

*Jawab:* Canary deployment (blue-green saara traffic ek saath switch karta hai).

</details>

### 37. Shift-left security in a pipeline means…

*Pipeline mein shift-left security ka matlab…*

Options: **A.** Moving servers to the left rack · **B.** Removing all tests · **C.** Security checks early in every stage · **D.** Security only after production

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Security checks early in every stage

**Answer:** Running security checks (SAST, dependency, image, IaC scans) early in every stage.

*Jawab:* Har stage mein jaldi security checks (SAST, dependency, image, IaC scans).

</details>

### 38. In GitOps, how does the change reach the cluster?

*GitOps mein change cluster tak kaise pohanchta hai?*

Options: **A.** Agent in cluster pulls from Git · **B.** CI pushes with kubectl · **C.** Developers SSH into nodes · **D.** Email approval

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Agent in cluster pulls from Git

**Answer:** An agent in the cluster (Argo CD/Flux) pulls from Git and reconciles.

*Jawab:* Cluster ke andar agent (Argo CD/Flux) Git se pull kar ke reconcile karta hai.

</details>

### 39. SLO 99.9% over 30 days — error budget?

*30 din mein SLO 99.9% — error budget?*

Options: **A.** About 4 hours · **B.** About 43 minutes · **C.** About 7 hours · **D.** Zero

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. About 43 minutes

**Answer:** 0.1% ≈ 43 minutes of failure.

*Jawab:* 0.1% ≈ 43 minute nakami.

</details>

### 40. Production breaks right after a deploy — first step?

*Deploy ke foran baad production toot gaya — pehla qadam?*

Options: **A.** Debug live in production · **B.** Rebuild the cluster · **C.** Roll back first · **D.** Wait for the next release

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Roll back first

**Answer:** Restore service: roll back to the previous version, then investigate.

*Jawab:* Service bahal: pichle version par rollback, phir tehqeeq.

</details>
