# Jenkins Combined — Flashcards (40)

**Prepared by:** Muhammad Khalid Khan · **Subject:** Jenkins · Beginner → Intermediate → Advanced · Checked 2 Dec 2026

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

Interactive version (flip cards + quiz): [Jenkins-Combined-Flashcards.html](Jenkins-Combined-Flashcards.html)


## Beginner

### 1. Continuous Integration means…

*Continuous Integration ka matlab…*

Options: **A.** Building once at the end of the project · **B.** Deploying manually every month · **C.** Frequent merges, each commit auto built & tested · **D.** Writing code without version control

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Frequent merges, each commit auto built & tested

**Answer:** Developers merge code to a shared repo often; every commit is built and tested automatically.

*Jawab:* Developers code aksar shared repo mein merge karte hain; har commit khud build aur test hota hai.

</details>

### 2. Jenkins is written in…

*Jenkins kis language mein likha hai?*

Options: **A.** Go · **B.** Java · **C.** Python · **D.** Ruby

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Java

**Answer:** Java — an open-source automation server.

*Jawab:* Java — open-source automation server.

</details>

### 3. Jenkins was forked from…

*Jenkins kis se fork hua?*

Options: **A.** Bamboo · **B.** Hudson · **C.** TeamCity · **D.** Travis CI

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Hudson

**Answer:** Hudson (2011, after an Oracle dispute).

*Jawab:* Hudson (2011, Oracle se ikhtilaf ke baad).

</details>

### 4. Java version required by current Jenkins LTS (2.555.1+)?

*Mojooda Jenkins LTS (2.555.1+) ko kaun sa Java chahiye?*

Options: **A.** Any Java version · **B.** Java 11 · **C.** Java 21 or 25 · **D.** Java 8

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Java 21 or 25

**Answer:** Java 21 or Java 25 (Java 17 dropped).

*Jawab:* Java 21 ya Java 25 (Java 17 khatam).

</details>

### 5. Preferred way to run Jenkins today?

*Aaj Jenkins chalane ka pasandeeda tareeqa?*

Options: **A.** Inside a web browser · **B.** Only on Windows · **C.** Standalone / Docker / service · **D.** Tomcat 9 only

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Standalone / Docker / service

**Answer:** Standalone (package/service, Docker, java -jar jenkins.war) — not on Tomcat 9.

*Jawab:* Standalone (package/service, Docker, java -jar jenkins.war) — Tomcat 9 par nahi.

</details>

### 6. Where is the initial admin password?

*Pehla admin password kahan hota hai?*

Options: **A.** /etc/passwd · **B.** jenkins.war · **C.** secrets/initialAdminPassword · **D.** ~/.ssh/id_rsa

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. secrets/initialAdminPassword

**Answer:** /var/lib/jenkins/secrets/initialAdminPassword

*Jawab:* /var/lib/jenkins/secrets/initialAdminPassword

</details>

### 7. Simplest job type configured fully in the UI?

*Sab se saada job type jo poora UI mein configure hota hai?*

Options: **A.** Freestyle project · **B.** Multibranch pipeline · **C.** Organization folder · **D.** Shared library

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Freestyle project

**Answer:** Freestyle project.

*Jawab:* Freestyle project.

</details>

### 8. Jenkins pipelines are written in…

*Jenkins pipelines kis mein likhi jati hain?*

Options: **A.** Bash only · **B.** Groovy · **C.** XML · **D.** YAML only

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Groovy

**Answer:** Groovy (DSL).

*Jawab:* Groovy (DSL).

</details>


## Intermediate

### 9. Plugins are packaged as…

*Plugins kis shakal mein package hote hain?*

Options: **A.** .exe · **B.** .hpi / .jpi · **C.** .rpm · **D.** .zip only

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. .hpi / .jpi

**Answer:** .hpi / .jpi files written in Java.

*Jawab:* Java mein likhi .hpi / .jpi files.

</details>

### 10. Modern name for master/slave?

*Master/slave ka naya naam?*

Options: **A.** Controller / agent · **B.** Leader / follower · **C.** Primary / replica · **D.** Server / client

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Controller / agent

**Answer:** Controller / agent.

*Jawab:* Controller / agent.

</details>

### 11. Can controller and agents run different OSes?

*Kya controller aur agents ke OS alag ho sakte hain?*

Options: **A.** No, must be identical · **B.** Only Linux agents · **C.** Only Windows agents · **D.** Yes

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Yes

**Answer:** Yes — Linux, Windows, macOS can be mixed (Video 1 said otherwise).

*Jawab:* Haan — Linux, Windows, macOS mila sakte hain (Video 1 ne ulta kaha).

</details>

### 12. Replacement for JNLP/Java Web Start agents?

*JNLP/Java Web Start agents ka mutabadil?*

Options: **A.** FTP upload · **B.** Flash plugin · **C.** Inbound agent.jar / SSH · **D.** Java applet

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Inbound agent.jar / SSH

**Answer:** Inbound agent.jar from the command line (TCP or WebSocket) or SSH.

*Jawab:* Command line se inbound agent.jar (TCP ya WebSocket) ya SSH.

</details>

### 13. Recommended executors on the controller (built-in node)?

*Controller (built-in node) par recommended executors?*

Options: **A.** 0 · **B.** 10 · **C.** Equal to CPU × 4 · **D.** Unlimited

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. 0

**Answer:** 0 — run builds on agents.

*Jawab:* 0 — builds agents par.

</details>

### 14. Authorisation with per-user and per-job permissions?

*Har user aur har job ki permissions wali authorisation?*

Options: **A.** Anyone can do anything · **B.** Legacy mode · **C.** Logged-in users can do anything · **D.** Project-based matrix

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Project-based matrix

**Answer:** Project-based Matrix Authorization Strategy.

*Jawab:* Project-based Matrix Authorization Strategy.

</details>

### 15. Top block of a declarative pipeline?

*Declarative pipeline ka upar wala block?*

Options: **A.** build { } · **B.** job { } · **C.** node { } · **D.** pipeline { }

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. pipeline { }

**Answer:** pipeline { } (scripted uses node { }).

*Jawab:* pipeline { } (scripted mein node { }).

</details>

### 16. Scripted vs declarative — which is Groovy-based?

*Scripted vs declarative — kaun Groovy-based hai?*

Options: **A.** Both · **B.** Neither · **C.** Only declarative · **D.** Only scripted

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Both

**Answer:** Both.

*Jawab:* Dono.

</details>

### 17. Main benefit of a Jenkinsfile in Git?

*Git mein Jenkinsfile ka bara fayda?*

Options: **A.** Faster CPU · **B.** Free plugins · **C.** No need for agents · **D.** Versioned & reviewed pipeline

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Versioned & reviewed pipeline

**Answer:** Pipeline is versioned and code-reviewed (PRs), with an audit trail.

*Jawab:* Pipeline ka version aur code review (PRs), audit trail ke saath.

</details>

### 18. Where may the parameters directive appear?

*parameters directive kahan aa sakta hai?*

Options: **A.** Inside agent · **B.** Inside any stage · **C.** Inside post · **D.** Top level only

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Top level only

**Answer:** Only once, at the top level of the pipeline block.

*Jawab:* Sirf ek dafa, pipeline block ke top level par.

</details>

### 19. post condition that runs last, after all others?

*Kaun si post condition sab ke baad aakhir mein chalti hai?*

Options: **A.** always · **B.** changed · **C.** cleanup · **D.** success

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. cleanup

**Answer:** cleanup

*Jawab:* cleanup

</details>

### 20. Cron for every Monday at 11:59 PM?

*Har Monday raat 11:59 ka cron?*

Options: **A.** 23 59 * * 1 · **B.** 59 11 * * 0 · **C.** 59 11 * * 1 · **D.** 59 23 * * 1

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. 59 23 * * 1

**Answer:** 59 23 * * 1 (hour is 0–23).

*Jawab:* 59 23 * * 1 (hour 0–23).

</details>

### 21. What does H mean in Jenkins cron?

*Jenkins cron mein H ka matlab?*

Options: **A.** Halt · **B.** Hashed spread value · **C.** Holiday · **D.** Hour 0

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Hashed spread value

**Answer:** A hashed value that spreads jobs to avoid load spikes.

*Jawab:* Hashed value jo jobs phaila kar load spikes se bachata hai.

</details>

### 22. Best trigger to build on every push?

*Har push par build ka behtareen trigger?*

Options: **A.** Build periodically every minute · **B.** Email trigger · **C.** Manual Build Now · **D.** Webhook

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Webhook

**Answer:** A webhook from GitHub/GitLab (Poll SCM wastes resources).

*Jawab:* GitHub/GitLab ka webhook (Poll SCM resources zaya karta hai).

</details>

### 23. Environment variable with the build's sequence number?

*Build ka number batane wala environment variable?*

Options: **A.** BUILD_NUMBER · **B.** GIT_URL · **C.** JOB_URL · **D.** NODE_NAME

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. BUILD_NUMBER

**Answer:** BUILD_NUMBER

*Jawab:* BUILD_NUMBER

</details>

### 24. What does git config do in a job?

*Job mein git config kya karta hai?*

Options: **A.** Clones the repo · **B.** Deletes the workspace · **C.** Pushes to remote · **D.** Sets settings, doesn't clone

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Sets settings, doesn't clone

**Answer:** Sets identity/settings only — it does not clone; use SCM → Git or the git step.

*Jawab:* Sirf identity/settings set — clone nahi karta; SCM → Git ya git step use karein.

</details>

### 25. What should you back up to save Jenkins?

*Jenkins bachane ke liye kya backup karein?*

Options: **A.** /tmp · **B.** Browser cache · **C.** JENKINS_HOME · **D.** Only jenkins.war

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. JENKINS_HOME

**Answer:** JENKINS_HOME (config XML, jobs, plugins, secrets).

*Jawab:* JENKINS_HOME (config XML, jobs, plugins, secrets).

</details>

### 26. Second stage failed after first passed — fastest fix?

*Pehla stage pass, doosra fail — sab se tez hal?*

Options: **A.** Delete JENKINS_HOME · **B.** Rebuild all jobs · **C.** Reinstall Jenkins · **D.** Restart from Stage

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Restart from Stage

**Answer:** Fix the cause, then Restart from Stage (declarative).

*Jawab:* Wajah theek karein, phir Restart from Stage (declarative).

</details>

### 27. Where should secrets live?

*Secrets kahan rakhein?*

Options: **A.** Credentials store · **B.** In console output · **C.** In the job description · **D.** Inside the Jenkinsfile

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Credentials store

**Answer:** Jenkins Credentials store (withCredentials / credentials()).

*Jawab:* Jenkins Credentials store (withCredentials / credentials()).

</details>

### 28. Payload URL for a GitHub webhook to Jenkins?

*Jenkins ke liye GitHub webhook ka payload URL?*

Options: **A.** /api/json · **B.** /build-now · **C.** /git/notify · **D.** /github-webhook/

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. /github-webhook/

**Answer:** https://&lt;jenkins&gt;/github-webhook/ (trailing slash).

*Jawab:* https://&lt;jenkins&gt;/github-webhook/ (aakhir mein slash).

</details>

### 29. Option that keeps only recent builds to save disk?

*Disk bachane ke liye sirf haal ki builds rakhne wala option?*

Options: **A.** buildDiscarder · **B.** retry · **C.** skipDefaultCheckout · **D.** timeout

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. buildDiscarder

**Answer:** buildDiscarder(logRotator(numToKeepStr: '10')).

*Jawab:* buildDiscarder(logRotator(numToKeepStr: '10')).

</details>

### 30. Pass files between stages of the same run?

*Ek hi run ke stages mein files bhejna?*

Options: **A.** archiveArtifacts · **B.** cleanWs · **C.** git push · **D.** stash / unstash

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. stash / unstash

**Answer:** stash / unstash (archiveArtifacts keeps files after the build).

*Jawab:* stash / unstash (archiveArtifacts build ke baad files rakhta hai).

</details>


## Advanced

### 31. Job type that auto-discovers branches with a Jenkinsfile?

*Kaun sa job type Jenkinsfile wali branches khud dhoondta hai?*

Options: **A.** External job · **B.** Freestyle · **C.** Maven project · **D.** Multibranch Pipeline

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Multibranch Pipeline

**Answer:** Multibranch Pipeline.

*Jawab:* Multibranch Pipeline.

</details>

### 32. Job DSL is…

*Job DSL kya hai?*

Options: **A.** A Docker image · **B.** A YAML CI file · **C.** A test framework · **D.** Groovy DSL that creates jobs

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Groovy DSL that creates jobs

**Answer:** A Groovy-based DSL + plugin that creates/updates jobs from code.

*Jawab:* Groovy-based DSL + plugin jo code se jobs banata/update karta hai.

</details>

### 33. Deploy a custom plugin build today?

*Aaj custom plugin build deploy kaise?*

Options: **A.** Copy to /tmp · **B.** Edit jenkins.war · **C.** Plugins → Advanced → Deploy · **D.** git push to Jenkins

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Plugins → Advanced → Deploy

**Answer:** Manage Jenkins → Plugins → Advanced → Deploy plugin (.hpi), then restart.

*Jawab:* Manage Jenkins → Plugins → Advanced → Deploy plugin (.hpi), phir restart.

</details>

### 34. Plugin for dynamic build agents as pods?

*Pods ki shakal mein dynamic agents ka plugin?*

Options: **A.** Green Balls · **B.** Join plugin · **C.** Kubernetes plugin · **D.** Mailer

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Kubernetes plugin

**Answer:** Kubernetes plugin.

*Jawab:* Kubernetes plugin.

</details>

### 35. Status of Blue Ocean now?

*Blue Ocean ka ab kya haal hai?*

Options: **A.** Default UI · **B.** Deprecated · **C.** In alpha · **D.** Required plugin

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Deprecated

**Answer:** Deprecated (July 2026) — use Pipeline Graph View.

*Jawab:* Deprecated (July 2026) — Pipeline Graph View use karein.

</details>

### 36. Continuous delivery vs continuous deployment?

*Continuous delivery vs continuous deployment?*

Options: **A.** Delivery manual to prod, deployment automatic · **B.** Delivery skips tests · **C.** Deployment is manual · **D.** Same thing

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Delivery manual to prod, deployment automatic

**Answer:** Delivery: manual approval to prod; deployment: every passing change goes to prod automatically.

*Jawab:* Delivery: prod par manual approval; deployment: har pass change khud prod par.

</details>

### 37. Define whole controller config as YAML in Git?

*Poori controller config Git mein YAML se?*

Options: **A.** Blue Ocean · **B.** JCasC · **C.** Job DSL · **D.** ThinBackup

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. JCasC

**Answer:** Configuration as Code (JCasC).

*Jawab:* Configuration as Code (JCasC).

</details>

### 38. Pause a pipeline for human approval?

*Insani approval ke liye pipeline rokna?*

Options: **A.** input · **B.** parallel · **C.** sleep · **D.** stash

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. input

**Answer:** input step (wrap in timeout).

*Jawab:* input step (timeout ke andar).

</details>

### 39. Step that fails the pipeline if SonarQube quality gate fails?

*SonarQube quality gate fail ho to pipeline fail karne wala step?*

Options: **A.** input · **B.** junit · **C.** milestone · **D.** waitForQualityGate

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. waitForQualityGate

**Answer:** waitForQualityGate abortPipeline: true (needs a SonarQube webhook).

*Jawab:* waitForQualityGate abortPipeline: true (SonarQube webhook chahiye).

</details>

### 40. Open-source Jenkins controller goes down — what is true?

*Open-source Jenkins controller band ho jaye — kya sach hai?*

Options: **A.** Agents elect a new controller · **B.** Builds move to GitHub · **C.** No new builds until it is restored · **D.** Nothing changes

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. No new builds until it is restored

**Answer:** No built-in active-active HA: new builds stop; recover fast with backups + JCasC.

*Jawab:* Built-in active-active HA nahi: naye builds rukte hain; backups + JCasC se jaldi bahali.

</details>
