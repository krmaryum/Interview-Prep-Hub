# Jenkins — Combined Interview Notes (English)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Jenkins (CI/CD automation server) — interview preparation |
| **Mode** | Combined Mode — 2 videos merged, duplicates removed, validated with current official docs |
| **Video 1** | Edureka — Jenkins Tutorial: Continuous Integration overview with demo — speaker: Edureka trainer (name not stated) — link: https://youtu.be/p2MZdAP2lIg |
| **Video 2** | Edureka — Jenkins Interview Questions — speaker: Arvind (Edureka) — link: https://youtu.be/2AVp9kie6s8 |
| **Date checked** | 2 Dec 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance

| Item | Details |
|---|---|
| **Speakers** | Video 1: Edureka trainer (not named) · Video 2: Arvind (Edureka) |
| **Interviewer** | None — Q&A teaching videos with slides and live demos (CentOS install, freestyle job, Maven pipeline) |
| **Channel** | Edureka (YouTube) |
| **Date / length** | Not stated in the transcripts |
| **Original questions** | Video 1 ≈ 30 + Video 2 ≈ 50 questions |
| **In this file** | 60 questions (duplicates merged; 13 added from current practice) |
| **Questions per level** | Beginner 18 · Intermediate 27 · Advanced 15 |
| **Validation result** | Verified 18 · Updated 23 · Wrong in video 6 · Added 13 |
| **Main topics** | CI need & benefits, Jenkins vs Hudson/Bamboo, install & service, freestyle jobs, plugins, notifications, controller/agent, security, pipelines (scripted vs declarative), Jenkinsfile, post/parameters, Git, triggers & cron, env vars, JENKINS_HOME backup, Job DSL, multibranch, cloud, Kubernetes, Blue Ocean, CD; added: GitHub webhooks, options/when/stash, upstream/downstream, troubleshooting, CLI/REST API, Jenkins vs GitHub Actions/GitLab CI, end-to-end Jenkinsfile with SonarQube + Docker + K8s, Docker in pipelines, scaling & HA |
| **Video mapping** | Links matched to the transcript files in the order they were shared |

### How to read this file

- Questions go **Beginner → Intermediate → Advanced**. Each shows its level and its original question number in the video (e.g. *Video Q7*), so you can find it in the recording.
- **[Verified]** = still correct today · **[Updated]** = old/deprecated, corrected · **[Wrong in video]** = corrected answer · **[Added - not in video]** = important question the video did not cover.
- Every change is listed in the **Validation table**; every misheard word in the **Corrections table**. Sponsor ads in the transcript were removed.

## Overview Table

(Also saved as image: `Jenkins-Combined-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | Why do we need Continuous Integration? What problems existed before it? | Late integration of many developers' code, slow manual testing/debugging, infrequent releases | `-` | Verified |
| 2 | Beginner | What is Continuous Integration, and how does it work? | Merge every developer's work into the mainline often; each commit triggers automated build + tests + feedback | `-` | Updated |
| 3 | Beginner | What are the benefits of CI? (Amazon and Adobe examples) | Faster, frequent releases; automated build/test/deploy; instant notifications; Adobe 60% faster; Amazon deploys very frequently | `-` | Updated |
| 4 | Beginner | What is Jenkins? | Open-source automation server written in Java, plugin-based, for CI/CD; MIT licence; runs on any OS | `java -jar jenkins.war` | Updated |
| 5 | Beginner | What is the relation between Jenkins and Hudson? | Hudson was the earlier name; renamed Jenkins in 2011 after a dispute with Oracle | `-` | Verified |
| 6 | Beginner | What are the benefits of using Jenkins? | Catch build failures at integration stage, automatic build reports and notifications, CI/agile/TDD, early bug tracking | `-` | Verified |
| 7 | Beginner | What are the prerequisites for using Jenkins? | An accessible source code repository (e.g. Git) and a working build script (e.g. Maven) checked into it | `-` | Verified |
| 8 | Beginner | Which two components is Jenkins mainly integrated with, and which SCM tools does it support? | Version control (Git, SVN…) and build tools (Maven…); SCM — Git, SVN, Mercurial, Perforce, CVS, ClearCase, AccuRev, RTC | `-` | Updated |
| 9 | Beginner | Explain the Jenkins workflow (process). How is CI achieved using Jenkins? | Commit → Jenkins detects (webhook/poll) → build → notify → deploy to test → automated tests → feedback → prod | `-` | Updated |
| 10 | Beginner | What is Maven, and what is the benefit of integrating Maven with Jenkins? | Build management tool using pom.xml for dependencies and lifecycle; Jenkins runs mvn to build and test automatically | `mvn clean package` | Updated |
| 11 | Beginner | What is Groovy? | Apache language for the Java platform; Jenkins' scripting language (Pipeline, script console, Job DSL) | `-` | Verified |
| 12 | Beginner | What is the difference between Jenkins and Bamboo? | Jenkins = free, open source, huge plugin ecosystem and community; Bamboo = Atlassian, paid (per agent), fewer plugins | `-` | Updated |
| 13 | Beginner | Which other CI tools do you know? Is Jenkins better than them? | TeamCity, Bamboo, CircleCI, GoCD, Travis CI, GitLab CI, GitHub Actions — each has strengths; no single best | `-` | Updated |
| 14 | Beginner | What is DevOps, and where does Jenkins fit in? | Dev + Ops practice for fast, continuous delivery; Jenkins automates build, test and deploy (CI/CD stage) | `-` | Verified |
| 15 | Beginner | How do you install Jenkins? | Install Java 21/25 → add Jenkins repo → install package → start service → open :8080 → unlock with initialAdminPassword → suggested plugins → admin user | `sudo systemctl enable --now jenkins` | Updated |
| 16 | Beginner | How do you start, stop and restart Jenkins manually? | Windows service — jenkins.exe start/stop/restart; Linux — systemctl; or URLs /safeRestart, /restart | `sudo systemctl restart jenkins` | Updated |
| 17 | Beginner | How do you set up (create) a Jenkins job? What are the elements of a freestyle job? | New Item → Freestyle project → SCM, triggers, build steps, post-build (archive, Javadoc, tests), notifications → Build Now → Console Output | `echo "hello from Jenkins"` | Updated |
| 18 | Beginner | What are the types of jobs (projects) in Jenkins? | Freestyle, Pipeline, Multibranch Pipeline, Folder/Organization folder, Multi-configuration (matrix), Maven project | `-` | Updated |
| 19 | Intermediate | What are plugins in Jenkins? How do you manage them, and which are useful? | Jenkins is plugin-based; Manage Jenkins → Plugins (Updates, Available, Installed, Advanced); Git, Pipeline, Maven, Docker, Kubernetes, credentials… | `jenkins-plugin-cli --plugins git workflow-aggregator` | Wrong in video |
| 20 | Intermediate | How does Jenkins send notifications (Mailer)? | Mailer / Email Extension plugin — email on success, failure, unstable; also Slack, Teams, SMS, ITSM | `post { failure { mail to: 'team@x.com', subject: 'Failed', body: env.BUILD_URL } }` | Verified |
| 21 | Intermediate | Explain the Jenkins master–slave (controller–agent) architecture. How do you add an agent, and how does it connect? | Controller schedules, agents run builds; any OS, on-prem or cloud; add via Manage Jenkins → Nodes; connect by SSH or inbound agent.jar | `java -jar agent.jar -url http://jenkins:8080/ -secret <s> -name agent1` | Wrong in video |
| 22 | Intermediate | What can you configure in Manage Jenkins → System (Configure System)? | Executors, Jenkins URL, admin email, SMTP, global properties/env vars, tool locations | `-` | Updated |
| 23 | Intermediate | How does Jenkins authenticate and authorise users (security realms and authorisation strategies)? | Authentication — Jenkins user DB, servlet container, LDAP/AD (+SAML/OIDC); Authorisation — matrix, project-based matrix, role-based; avoid "anyone can do anything" | `-` | Updated |
| 24 | Intermediate | How will you secure Jenkins? | Enable security, company directory (LDAP/SSO), (project) matrix auth, scripted rights, protect JENKINS_HOME, audits, updates, credentials store | `-` | Updated |
| 25 | Intermediate | What is a pipeline in Jenkins, and what is it used for? | Series of stages (build, test, package, deploy) as code; durable, can pause for approval, parallel, supports complex CD | `-` | Verified |
| 26 | Intermediate | What is the difference between scripted and declarative pipelines? What types of pipeline are there? | Both are Groovy-based and can live in a Jenkinsfile; declarative = pipeline {} block, simpler, structured (recommended); scripted = node {} block, full Groovy | `pipeline { agent any; stages { ... } }` | Wrong in video |
| 27 | Intermediate | What is a Jenkinsfile, and what are the benefits of keeping it in source control? | Text file with the pipeline definition, checked into Git; code review via PRs, audit trail, single source of truth | `Pipeline script from SCM → Script Path: Jenkinsfile` | Verified |
| 28 | Intermediate | What are the agent directive and the post section in a declarative pipeline? | agent = where to run (any, label, docker, none); post = steps after the run with conditions always, success, failure, unstable, changed, fixed, aborted, cleanup | `post { always { junit '**/target/*.xml' } }` | Updated |
| 29 | Intermediate | What are parameters in Jenkins, and how do you define them for a build? | Inputs to a build (string, choice, boolean, file…); "This project is parameterized" or the parameters directive at the top level of a pipeline | `parameters { choice(name: 'SUITE', choices: ['smoke','full']) }` | Wrong in video |
| 30 | Intermediate | How do you integrate Git with Jenkins and clone a repository in a job? | Git plugin → job Source Code Management → Git → repo URL + credentials + branch (or git/checkout step in a Jenkinsfile) | `git url: 'https://github.com/org/app.git', branch: 'main', credentialsId: 'gh'` | Wrong in video |
| 31 | Intermediate | What are build triggers, and in which ways can a build be scheduled? | SCM change (webhook / Poll SCM), Build periodically (cron), after other projects (upstream/downstream), manual, remote API | `triggers { pollSCM('H/5 * * * *') }` | Updated |
| 32 | Intermediate | What syntax does Jenkins use to schedule a build or SCM polling? (cron) | Five fields MINUTE HOUR DOM MONTH DOW; 59 23 \* \* 1 = Monday 11:59 PM; use H to spread load | `59 23 * * 1` | Wrong in video |
| 33 | Intermediate | Name some Jenkins environment variables you have used in a shell script or batch file. | JOB_NAME, BUILD_NUMBER, BUILD_URL, JOB_URL, NODE_NAME, WORKSPACE; Git plugin adds GIT_COMMIT, GIT_URL, GIT_BRANCH | `echo "$JOB_NAME` | Verified |
| 34 | Intermediate | What is the Jenkins home directory? How do you back up Jenkins (and copy or migrate jobs)? | JENKINS_HOME holds config XML, jobs, plugins, build history, secrets; back it up regularly; copy a job folder to clone it; ThinBackup / JCasC | `tar czf jenkins-home.tgz -C /var/lib jenkins` | Updated |
| 35 | Intermediate | What do you do when you see a broken build? | Read console output, check recent changes, reproduce locally with a clean workspace, fix or revert | `-` | Verified |
| 36 | Intermediate | Can you run automated tests in Jenkins? | Yes — unit tests via Maven/Gradle, UI tests via Selenium; Jenkins shows results (JUnit) and notifies | `junit '**/target/surefire-reports/*.xml'` | Verified |
| 37 | Intermediate | In a pipeline the first job succeeded but the second failed. What do you do? | Fix the cause, then "Restart from Stage" (declarative pipelines) instead of re-running everything | `-` | Updated |
| 38 | Intermediate | How can you use a third-party tool in Jenkins? | Install the tool → install its plugin → configure in Manage Jenkins (Tools/System) → use it in jobs/pipelines | `-` | Verified |
| 39 | Intermediate | How do you manage credentials and secrets in Jenkins? | Credentials store (username/password, secret text, SSH key, file), scoped by folder; withCredentials / credentials() in pipelines; masked in logs | `withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) { ... }` | Added - not in video |
| 40 | Intermediate | How do you set up a GitHub webhook so every push triggers Jenkins? What if builds don't trigger? | GitHub repo → Settings → Webhooks → https://&lt;jenkins&gt;/github-webhook/ ; job → "GitHub hook trigger for GITScm polling"; check Recent Deliveries, URL, reachability | `https://jenkins.example.com/github-webhook/` | Added - not in video |
| 41 | Intermediate | What do the options and when directives do? How do stash/unstash and archiveArtifacts differ? | options = timeout, retry, buildDiscarder, disableConcurrentBuilds, timestamps; when = run a stage only if (branch, env, expression); stash = pass files between stages in one run; archiveArtifacts = keep files after the build | `options { timeout(time: 30, unit: 'MINUTES'); buildDiscarder(logRotator(numToKeepStr: '10')) }` | Added - not in video |
| 42 | Intermediate | How do you trigger one job from another and pass parameters (upstream/downstream)? | build job: 'deploy-app', parameters: [string(name: 'VERSION', value: ...)], wait: true/false; or 'Build after other projects are built' trigger | `build job: 'deploy-app', parameters: [string(name: 'VERSION', value: env.BUILD_NUMBER)]` | Added - not in video |
| 43 | Intermediate | Troubleshooting: Jenkins is slow, the disk is full, an agent is offline, or a build is stuck. What do you check? | Slow → controller executors, heap/CPU, too many plugins/builds; disk → buildDiscarder, cleanWs, old workspaces/artifacts; agent offline → node log, Java version, network/secret; stuck → thread dump, timeout | `df -h /var/lib/jenkins` | Added - not in video |
| 44 | Intermediate | How do you use the Jenkins CLI and REST API to trigger builds from scripts? | API token (not password); POST /job/&lt;name&gt;/build or /buildWithParameters; /api/json for status; jenkins-cli.jar -webSocket build &lt;job&gt; | `curl -X POST -u user:API_TOKEN https://jenkins.example.com/job/app/buildWithParameters?VERSION=1.4.2` | Added - not in video |
| 45 | Intermediate | Jenkins vs GitHub Actions vs GitLab CI — why would you still choose Jenkins? | Jenkins = self-hosted, any SCM, 1,800+ plugins, full control, on-prem/air-gapped; but you maintain it. Actions/GitLab CI = built into the Git platform, YAML, hosted runners, less upkeep | `-` | Added - not in video |
| 46 | Advanced | Demo: create a pipeline that pulls code from Git, builds it with Maven and produces a JAR. | New Item → Pipeline → script with Preparation (git) → Build (mvn package, tests) → Results (archive JAR, junit) | `-` | Updated |
| 47 | Advanced | What is "pipeline as code"? What is a multibranch pipeline and an organization folder? | Pipeline defined in a Jenkinsfile in the repo; multibranch auto-discovers branches/PRs with a Jenkinsfile; organization folders discover all repos | `-` | Verified |
| 48 | Advanced | What is the Jenkins Job DSL? | Job DSL plugin — Groovy DSL to describe jobs as code + plugin that creates/updates them | `pipelineJob('app') { definition { cpsScm { ... } } }` | Verified |
| 49 | Advanced | How do you deploy a custom build of a core plugin? | Stop Jenkins → copy custom .hpi/.jpi to $JENKINS_HOME/plugins → delete expanded directory → (old - create .pinned) → start; or upload via Plugins → Advanced | `cp my-plugin.hpi $JENKINS_HOME/plugins/` | Updated |
| 50 | Advanced | Do you know cloud computing? How does Jenkins fit into a cloud environment? | On-demand compute/storage over the internet; Jenkins automates CI/CD to the cloud; plugins for AWS (EC2, ECS), Azure, GCP; cloud agents | `-` | Verified |
| 51 | Advanced | What is Kubernetes, and can it be used with Jenkins? | Container orchestration; Jenkins deploys to K8s (kubectl/Helm/Argo CD) and runs dynamic agents as pods (Kubernetes plugin) | `kubectl apply -f deploy.yaml` | Updated |
| 52 | Advanced | What is Blue Ocean in Jenkins? | Redesigned pipeline UI (visual editor, clear stage view); deprecated July 2026 — use Pipeline Graph View / Stage View | `-` | Updated |
| 53 | Advanced | What is continuous testing? | Automated tests run in every stage of the delivery pipeline for fast feedback on business risk | `-` | Verified |
| 54 | Advanced | What is the difference between continuous delivery and continuous deployment? | Delivery = always releasable, manual approval to production; deployment = every passing change goes to production automatically | `-` | Verified |
| 55 | Advanced | What is Jenkins Configuration as Code (JCasC)? | Define the whole controller configuration (security, agents, tools, credentials refs) in YAML kept in Git | `CASC_JENKINS_CONFIG=/var/jenkins_home/casc.yaml` | Added - not in video |
| 56 | Advanced | What are Jenkins shared libraries? | Reusable Groovy pipeline code in a separate Git repo (vars/, src/), loaded with @Library | `@Library('my-shared-lib') _` | Added - not in video |
| 57 | Advanced | How do you run stages in parallel and add a manual approval step? | parallel { } block inside a stage; input step / input directive to pause for approval before prod | `input message: 'Deploy to prod?'` | Added - not in video |
| 58 | Advanced | Scenario: write an end-to-end Jenkinsfile — Git → Maven → SonarQube quality gate → Docker build & push → deploy to Kubernetes. | checkout → mvn verify (tests) → withSonarQubeEnv + waitForQualityGate → docker build/push with credentials → kubectl/helm deploy (or update GitOps repo) → post notify & cleanup | `waitForQualityGate abortPipeline: true` | Added - not in video |
| 59 | Advanced | How do you use Docker in Jenkins pipelines (Docker agents, building images, Docker-in-Docker)? | agent { docker { image ... } } or dockerfile — clean, reproducible tools per build; build images with docker build or Kaniko/Buildah; host socket vs DinD trade-offs | `agent { docker { image 'maven:3-eclipse-temurin-21' } }` | Added - not in video |
| 60 | Advanced | How do you scale Jenkins, and what happens if the controller goes down (high availability)? | Scale out with agents (labels, cloud/K8s ephemeral agents), 0 executors on controller, split into several controllers per team; open-source Jenkins has no active-active HA → backups, JCasC, fast rebuild, durable pipelines | `-` | Added - not in video |

## Part 1 — Beginner

### Q1. [Beginner] Why do we need Continuous Integration? What problems existed before it?

*Source: Video 1 Q1; Video 2 Q1 (background) · Status: **[Verified]***

**Without CI** (both videos describe the same pain):

| Problem | What happened |
|---|---|
| **Integration** | Many developers work on different components (Developer A on 1.0, B on 1.2, 1.3…). Combining everyone's code into one proper release was the biggest challenge |
| **Fragmented workflow** | People coded alone, often outside version control, and dropped large changes into the code base at the end |
| **Infrequent releases** | Releases took months — e.g. **6 months** to build, test and make a product bug-free |
| **Debugging** | Thousands of lines merged at once → complex bugs that took days, weeks or months to find |
| **Manual testing** | A separate team tested manually; testing could take a whole quarter |
| **Business impact** | Products not delivered on time → the business saw no value from IT and questioned the investment; profits suffered |

CI fixes this by integrating small changes often and automating build, test and feedback.

### Q2. [Beginner] What is Continuous Integration, and how does it work?

*Source: Video 1 Q3, Q4, Q5; Video 2 Q41 · Status: **[Updated]***

**Continuous Integration (CI)** is the practice of **merging all developers' working copies into a shared mainline frequently** (many times a day) and **automatically building and testing every change**.

**How it works:**

1. Developers commit code to a version control system — **Git, GitHub, GitLab, Bitbucket, SVN**.
2. A CI tool (e.g. Jenkins) **pulls the code** whenever a new commit happens (or on a schedule).
3. It **compiles, tests and reviews** the code automatically and can deploy it to a **lower environment** (dev/QA).
4. Developers get **instant feedback** (success/failure). Once the pipeline is set up there is **very little human intervention**.

There is no limit to the size — tens of thousands of lines can be built many times a day.

> **Corrections:** Video 1 said the term CI was first proposed "in 1991 as part of extreme programming". **Grady Booch** first used the term in 1991; **Extreme Programming (XP)** adopted and popularised CI later in the 1990s. Video 2 said CI tests code "on a daily basis" — true CI builds and tests **every commit**, not once a day (a nightly build is not CI).

### Q3. [Beginner] What are the benefits of CI? (Amazon and Adobe examples)

*Source: Video 1 Q2, Q6 · Status: **[Updated]***

- **Speed:** build, package, test and deploy **with one click in seconds**; many releases a day in parallel.
- **Instant notifications** of success/failure (email, SMS, ITSM tools, push) — so you know **exactly where** a build failed.
- **Integration with build tools** (Maven, Ant, Gradle) automates packaging, code review, deployment and unit testing — work developers used to spend half their time on.
- Saves time and effort, makes releases frequent, streamlines the process.

**Case studies (as told in Video 1):**

- **Adobe** took up to **6 months** per update while competitors released often and won market share. After adopting CI, response time improved, updates shipped with every change, and they became **about 60% faster**.
- **Amazon** deploys code **every 11.6 seconds** on average.

> **Note:** the Amazon "every 11.6 seconds" figure is from a **2011** talk — Amazon deploys far more often today. Treat the Adobe percentage as the speaker's example.

### Q4. [Beginner] What is Jenkins?

*Source: Video 1 Q7; Video 2 Q1 · Status: **[Updated]***

**Jenkins** is an **open-source automation server written in Java**, with **plugins** built for CI. It **builds and tests software continuously**, so developers can integrate changes easily and users can get a fresh build. By integrating with many testing and deployment tools it also supports **continuous delivery**.

- Automates development, build, testing, packaging and deployment.
- Works with VCS tools (**Git, Bitbucket, SVN**) and build tools (**Maven, Ant, Gradle**).
- **Free and open source** under the **MIT licence**; runs on **Windows, Linux and macOS**.
- It is the most widely used CI tool in the industry (competitors: GitLab CI, GitHub Actions, others).

> **Corrections:** Video 1 said Jenkins "runs on software such as Apache Tomcat" — Jenkins normally runs **standalone** with its bundled **Jetty (Winstone)** server (`java -jar jenkins.war` or the OS packages). Tomcat is optional, largely untested, and needs **Tomcat 10.1+** for current versions. "First released in 2011" — Jenkins was **renamed/forked from Hudson** in 2011; Hudson itself started around 2004–2005. "GitLab Jenkins" → **GitLab CI**.

### Q5. [Beginner] What is the relation between Jenkins and Hudson?

*Source: Video 2 Q6 · Status: **[Verified]***

**Hudson** was the earlier name and version of Jenkins (created by Kohsuke Kawaguchi at Sun Microsystems). After Oracle acquired Sun, a dispute over the project name and control arose, and in **2011** the community **renamed the project to Jenkins**. Hudson was later discontinued.

### Q6. [Beginner] What are the benefits of using Jenkins?

*Source: Video 2 Q4 · Status: **[Verified]***

- **Build failures are caught at the integration stage.**
- For every source-code change, an **automatic build report and notification** is generated (integrated with the LDAP/mail server to notify developers of success or failure).
- Supports **continuous integration, agile development and test-driven development**.
- Automates the main release project with simple steps.
- **Bugs are found early** in the development environment, not in production.
- Free, huge plugin ecosystem and community.

### Q7. [Beginner] What are the prerequisites for using Jenkins?

*Source: Video 2 Q5 · Status: **[Verified]***

1. A **source code repository** that Jenkins can access — e.g. a Git repository.
2. A **working build script** checked into that repository — e.g. a Maven `pom.xml`, Gradle or Ant script.

(For the server itself you also need a supported **Java** version — see the installation question.)

### Q8. [Beginner] Which two components is Jenkins mainly integrated with, and which SCM tools does it support?

*Source: Video 2 Q9, Q12 · Status: **[Updated]***

**Two main components:**

1. **Version control systems** — Git, SVN.
2. **Build tools** — Apache Maven (also Gradle, Ant).

**Supported SCM tools (through plugins):** **Git, Subversion (SVN), Mercurial, Perforce, CVS, ClearCase, AccuRev, RTC**.

> **Corrections:** "SVM" → **SVN**; "AccuWeb" → **AccuRev**. Today Git is by far the most used; CVS and ClearCase are legacy.

### Q9. [Beginner] Explain the Jenkins workflow (process). How is CI achieved using Jenkins?

*Source: Video 1 Q18; Video 2 Q3, Q42 · Status: **[Updated]***

1. Developers **commit code** to a shared repository (Git, Bitbucket, SVN — any VCS).
2. **Jenkins detects the change** — by checking the repository at intervals (poll SCM) or, better, via a **webhook**.
3. Jenkins **pulls the code and starts a new build** (compile, package, code review…) on the Jenkins server or an agent (any OS).
4. If the build **fails**, the team is **notified** (mailer).
5. If it **succeeds**, Jenkins **deploys the build to a test/QA server** (lower environment first — standard practice) and runs **automated tests** (e.g. Selenium).
6. Jenkins generates **feedback** and notifies developers of build and test results.
7. The clean, tested build is then deployed to **production**.
8. Jenkins keeps watching the repository and the cycle repeats.

> **Correction:** Video 2 said the build is deployed "on a test server like Selenium". Selenium is a **testing tool** (Selenium Grid runs browsers), not a test server.

### Q10. [Beginner] What is Maven, and what is the benefit of integrating Maven with Jenkins?

*Source: Video 2 Q10 · Status: **[Updated]***

**Maven** is a **build management tool**. It uses a simple **`pom.xml`** to declare all **dependencies** needed to build, test and run the code, and manages the **full build lifecycle** of a project (validate, compile, test, package, install, deploy).

**With Jenkins:** Jenkins runs Maven goals (e.g. `mvn clean package`) on every change, so the project is **built and all tests are executed automatically**, and test reports are shown in Jenkins.

> **Correction:** "Maven web driver" in the transcript is unclear — Jenkins uses the **Maven** tool / Maven Integration plugin (WebDriver is part of Selenium).

### Q11. [Beginner] What is Groovy?

*Source: Video 2 Q15 · Status: **[Verified]***

**Apache Groovy** is a language for the **Java platform** and the **native scripting language of Jenkins** — used in **Pipelines (Jenkinsfile)**, the **Script Console**, Job DSL and shared libraries. Groovy-based plugins enhance Jenkins with rich interfaces and consistent, dynamic build reports.

### Q12. [Beginner] What is the difference between Jenkins and Bamboo?

*Source: Video 2 Q2 · Status: **[Updated]***

| Parameter | Jenkins | Bamboo |
|---|---|---|
| Open source | **Yes** | No (Atlassian, commercial) |
| Cost | **Completely free** | Paid — priced by number of build agents |
| Platforms | Windows, Ubuntu, Red Hat, macOS… | Windows, Linux, Solaris (as stated) |
| Plugins | **Very many** | Fewer |
| Community support | **Large** | Smaller |
| Integration | Any tool via plugins | Tight with Jira and Bitbucket |

> **Updates:** browser support listed in the video (Internet Explorer) is outdated — IE is retired. **Bamboo Server reached end of life in February 2024**; only **Bamboo Data Center** is sold now.

### Q13. [Beginner] Which other CI tools do you know? Is Jenkins better than them?

*Source: Video 2 Q39 (+ Video 1 competitors) · Status: **[Updated]***

Other CI tools: **TeamCity**, **Bamboo**, **CircleCI**, **GoCD** (by ThoughtWorks), **Travis CI**, Integrity — and today very commonly **GitHub Actions**, **GitLab CI/CD** and **Azure Pipelines**.

You **can't say Jenkins is simply better** — each has unique features. E.g. TeamCity has great .NET support but is complex and costly; Bamboo builds efficiently but isn't free; Travis CI has good documentation. Jenkins' strengths are that it is free, self-hosted and extremely extensible with plugins.

> **Corrections:** "TeamCT" → **TeamCity**; "Bambu" → **Bamboo**; "Go, ThoughtWorks" → **GoCD (ThoughtWorks)**; Perforce is a version-control system, not a CI tool. Travis CI is **no longer generally free** (it changed its pricing in 2020).

### Q14. [Beginner] What is DevOps, and where does Jenkins fit in?

*Source: Video 2 Q38 · Status: **[Verified]***

**DevOps** is a practice that **blends software development with IT operations**, making the lifecycle **shorter and simpler** by continuously delivering builds, fixes, updates and features. **Jenkins** plays the key role in the **CI/CD stage**: it automates **build, test and deployment**, connecting code (Git) to environments (servers, cloud, Kubernetes).

### Q15. [Beginner] How do you install Jenkins?

*Source: Video 1 Q19; Video 2 Q8 · Status: **[Updated]***

**Video 2 (5 steps):** install **Java 8** → install **Apache Tomcat 9** → **deploy the Jenkins WAR** on Tomcat → open Jenkins → **install suggested plugins** → dashboard.

**Video 1 (CentOS 7 demo):**

1. Install Java (`yum install -y java-1.8.0…`).
2. From **jenkins.io/download**, choose the **stable (LTS)** release and your OS, add the Jenkins **RPM repository** and key.
3. `yum install -y jenkins`, then `service jenkins start`.
4. Open **`http://<server-ip>:8080`** — Jenkins' **default port is 8080** (open it in the firewall/cloud security group).
5. **Unlock Jenkins** with the key from **`/var/lib/jenkins/secrets/initialAdminPassword`**.
6. Choose **Install suggested plugins** (or select your own).
7. **Create the first admin user**, confirm the Jenkins URL → **Start using Jenkins**.

Jenkins is ~95% managed through the **web GUI**; you rarely log in to the server.

> **Updates (important):**
> - **Java 8 is long unsupported.** Jenkins **2.555.1 LTS (April 2026) and later need Java 21 or Java 25**; Java 17 support ended.
> - **Tomcat is not the recommended way** — run Jenkins standalone (packages, `java -jar jenkins.war`, Docker). If you do use a servlet container, current Jenkins (Jakarta EE 9) needs **Tomcat 10.1+**; Tomcat 9 no longer works.
> - **CentOS 7 is end-of-life** — use RHEL/Rocky/Alma, Ubuntu or the Docker image `jenkins/jenkins:lts-jdk21`; use **`systemctl`** instead of `service`.
> - "Jenkins 2.2.490.3" in the transcript → **2.249.3** (a 2020 LTS); always pick the latest LTS.

```bash
# RHEL / Rocky / Alma (LTS repo)
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key   # use the current key from jenkins.io
sudo dnf install -y fontconfig java-21-openjdk jenkins
sudo systemctl enable --now jenkins
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# or with Docker
docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk21
```

### Q16. [Beginner] How do you start, stop and restart Jenkins manually?

*Source: Video 2 Q11 · Status: **[Updated]***

**Video 2 (Windows):** open a command prompt in the Jenkins installation directory and run **`jenkins.exe start`**, **`jenkins.exe stop`**, **`jenkins.exe restart`**.

**Linux (most servers):** `sudo systemctl start jenkins`, `stop`, `restart`, `status`.

**From the browser:** `http://<jenkins>/safeRestart` (waits for running builds to finish) or `/restart`; also `/quietDown` to stop new builds.

### Q17. [Beginner] How do you set up (create) a Jenkins job? What are the elements of a freestyle job?

*Source: Video 1 Q24, Q25; Video 2 Q17 · Status: **[Updated]***

**Create:** Dashboard → **New Item** → name (e.g. `job1`) → **Freestyle project** → OK. (Item, job and project mean the same thing in Jenkins.)

**Elements of a freestyle job:**

1. **Optional SCM** — where the source code lives (Git, SVN…).
2. **Optional build triggers** — when Jenkins should build.
3. **Build steps** — the real work: shell script, batch command, Maven, Ant…
4. **Optional post-build steps** to collect information — **archive artifacts**, record **Javadoc** and **test results**.
5. **Optional notifications** — email, chat/IM, update an issue tracker…

**Demo (Video 1):** build step *Execute shell* → `echo hello from Eduvika` → Save → **Build Now** → open the build → **Console Output** shows the message. A second job ran `echo hello; date > /tmp/eduvika`; the file appeared on the Jenkins server — **jobs really run on the Jenkins server (or agent)** in the job's **workspace** directory (`/var/lib/jenkins/workspace/<job>`).

> **Corrections:** "Build a Free Software style project" → **Freestyle project**; "Java talk" → **Javadoc**; "IAMs" → **IMs (instant messages)**.

### Q18. [Beginner] What are the types of jobs (projects) in Jenkins?

*Source: Video 2 Q45 · Status: **[Updated]***

| Type | Use |
|---|---|
| **Freestyle project** | Simple, GUI-configured jobs |
| **Pipeline** | A pipeline defined in code (Jenkinsfile) |
| **Multibranch Pipeline** | One pipeline per branch that has a Jenkinsfile |
| **Organization folder** (GitHub organization / Bitbucket team) | Discover all repos of an organisation |
| **Multi-configuration (matrix) project** | Same build on many configurations (OS, JDK…) |
| **Maven project** | Maven-specific job (needs Maven Integration plugin; Pipeline is preferred today) |
| **External job** | Monitor a process run outside Jenkins (legacy) |


## Part 2 — Intermediate

### Q19. [Intermediate] What are plugins in Jenkins? How do you manage them, and which are useful?

*Source: Video 1 Q8, Q23; Video 2 Q7 · Status: **[Wrong in video]***

Jenkins is **plugin-based**: plugins connect it to version control systems, build tools, clouds, databases and add features — unit testing, compiling, packaging, reports, logging, notifications.

**Manage:** **Manage Jenkins → Plugins**, with tabs **Updates**, **Available plugins** (search, e.g. "Azure" or "AWS" shows many cloud plugins), **Installed plugins** (includes the "suggested plugins" from setup) and **Advanced** (upload a plugin file, update site). You can also **write your own plugin**; once published and approved it becomes available to the whole community.

**Useful plugins (Video 2):** Maven Integration (old name "Maven 2 Project"), **Git**, Amazon EC2, **HTML Publisher**, **Copy Artifact**, Join, Green Balls. Today also: **Pipeline**, **Pipeline Graph View**, **Credentials Binding**, **Docker Pipeline**, **Kubernetes**, **Configuration as Code**, **Role-based Authorization Strategy**, **Email Extension**.

> **Wrong in video:** Video 1 said Jenkins plugins are "primarily released in languages other than Java". Plugins are **written in Java** (packaged as `.hpi`/`.jpi` files), often with Groovy/Jelly for UI. Join and Green Balls are old plugins rarely used now.

### Q20. [Intermediate] How does Jenkins send notifications (Mailer)?

*Source: Video 1 Q9 · Status: **[Verified]***

The **Mailer** component (and the more powerful **Email Extension (email-ext)** plugin) sends **email notifications** — e.g. when a build succeeds, fails or becomes unstable — so the developer knows which code broke and must fix it. Configure the SMTP server and the "from" address in **Manage Jenkins → System**. Plugins also notify **Slack, Microsoft Teams, SMS, ITSM tools**, etc. In pipelines use the `post` section with `mail` or `emailext`.

### Q21. [Intermediate] Explain the Jenkins master–slave (controller–agent) architecture. How do you add an agent, and how does it connect?

*Source: Video 1 Q10, Q11, Q22, Q29; Video 2 Q33 · Status: **[Wrong in video]***

**Why:** in an organisation many teams run their own pipelines and don't want their code built on another team's server. Jenkins runs on server X (the **master/controller**), and you connect other servers as **slaves/agents**; pipelines execute on those agents. It also spreads the load.

- Jenkins runs on **any OS** (Windows, Linux, macOS), and controller and agents **can be different operating systems**.
- Agents can be **on-premises or cloud VMs** (AWS, Azure, both) — no limit on the number of agents, and no licence cost.

**Add an agent:** **Manage Jenkins → Nodes (and Clouds) → New Node** → name, remote root directory, labels, launch method.

**Connection methods:**

| Method | Typical use |
|---|---|
| **Launch agents via SSH** | Linux agents — the controller connects over SSH |
| **Inbound agent** ("launch agent by connecting it to the controller") — run **`agent.jar`** on the agent from the command line (TCP or **WebSocket**) | Windows agents, agents behind firewalls |
| Launch via execution of a command on the controller | Special setups |
| **Cloud agents** (Docker, Kubernetes, EC2 plugins) | Created on demand |

> **Wrong in video:** Video 1 said "both master and slave need to be of the same operating system" — this contradicts its own earlier point; they **can differ**.
>
> **Updates:** Jenkins now uses the terms **controller** and **agent**. Video 2's "launch from a browser via **JNLP / Java Web Start**" is obsolete — Java Web Start was removed from Java 11+; use the **inbound `agent.jar`** method. Agents must run the **same Java version** as the controller (Java 21/25 today).

### Q22. [Intermediate] What can you configure in Manage Jenkins → System (Configure System)?

*Source: Video 1 Q20 · Status: **[Updated]***

**Manage Jenkins** is where all administration happens — security, configuration, status information, tools and actions, Jenkins CLI. In **System** (formerly "Configure System") you edit global settings such as:

- **Number of executors** — how many builds run in parallel on a node (2, 3…).
- **Jenkins URL** and the **system admin email address** used as the sender of notifications.
- **Email/SMTP** settings.
- **Global properties** — environment variables available to all jobs.
- Tool locations (JDK, Maven, Git) are set in **Tools** (Global Tool Configuration).

> **Update:** the port is not changed here — it is set in the service configuration (e.g. `JENKINS_PORT` / `systemctl edit jenkins`). Best practice: set **executors on the built-in (controller) node to 0** and run builds on agents.

### Q23. [Intermediate] How does Jenkins authenticate and authorise users (security realms and authorisation strategies)?

*Source: Video 1 Q13, Q21; Video 2 Q34 · Status: **[Updated]***

In **Manage Jenkins → Security** you choose an **authentication** method (security realm) and an **authorisation** strategy.

**Authentication (who are you?):**

1. **Jenkins' own user database** (default).
2. **Delegate to the servlet container** (application server).
3. **LDAP / Active Directory** — most common in companies (plus SSO plugins such as SAML or OIDC).

**Authorisation (what can you do?):**

| Strategy | Meaning | Use today? |
|---|---|---|
| **Matrix-based security** | Grant global permissions per user/group — e.g. user A admin, user B read-only; fine-grained rights (agent, job, view, SCM…) | Yes |
| **Project-based Matrix Authorization** | Matrix + per-job permissions — a job/pipeline accessible only to its team | Yes |
| Role-based strategy (plugin) | Roles mapped to users/groups | Common |
| Logged-in users can do anything | Every logged-in user is effectively admin | Not recommended |
| Anyone can do anything | Even anonymous users are admin | Never |
| Legacy mode | Old admin-or-read-only model | Not used |

> **Correction:** "metrics-based" in Video 1 → **matrix-based**.

### Q24. [Intermediate] How will you secure Jenkins?

*Source: Video 2 Q19 · Status: **[Updated]***

1. Make sure **global security is turned on** (no anonymous admin access).
2. Integrate Jenkins with the **company user directory** (LDAP/AD/SSO) through the right plugin.
3. Enable **matrix / project-based matrix** authorisation to fine-tune access.
4. **Automate setting rights** with a custom version-controlled script (today: **Configuration as Code**).
5. **Limit physical access** to Jenkins data and folders (`JENKINS_HOME`).
6. **Run security audits** periodically.

Modern additions: keep **Jenkins and plugins updated** (security advisories), store secrets in the **Credentials** store, **don't run builds on the controller**, use **HTTPS**, and enable CSRF protection (on by default).

### Q25. [Intermediate] What is a pipeline in Jenkins, and what is it used for?

*Source: Video 1 Q15; Video 2 Q23 · Status: **[Verified]***

Deploying code has many steps — build, compile, code review, package, deploy. A **pipeline** **combines these steps** so they run automatically in one go instead of manually. The **Pipeline plugin** shows the **stages** one after another.

**Features (Video 2):**

- Models a **series of related tasks**; the team can **review, edit and iterate** on them.
- **Durable** — survives a Jenkins restart.
- Can **pause and wait for human approval** (`input`) before the next task.
- **Extensible** and can run work **in parallel**.
- Supports **complex CD requirements**.

### Q26. [Intermediate] What is the difference between scripted and declarative pipelines? What types of pipeline are there?

*Source: Video 1 Q16; Video 2 Q36 · Status: **[Wrong in video]***

| | **Declarative** | **Scripted** |
|---|---|---|
| Era | Modern (recommended) | Traditional / original |
| Top block | **`pipeline { … }`** | **`node { … }`** |
| Style | Structured, predefined sections (`agent`, `stages`, `steps`, `post`, `environment`, `parameters`) — easier to read and validate | Free-form Groovy code — very flexible, more complex |
| Language | Groovy DSL | Groovy |
| Stored in | Jenkinsfile (in Git) or the job | Jenkinsfile (in Git) or the job |

**"Types of pipelines" (Video 2):** CI/CD pipeline, scripted pipeline, declarative pipeline — strictly there are **two syntaxes** (scripted and declarative); a CI/CD pipeline can be written in either.

> **Wrong in video:** Video 1 said "in scripted pipeline the syntax was strict, while declarative uses Groovy syntax", implying only declarative uses Groovy or Git. In fact **both** are Groovy-based and **both** can be stored in a Jenkinsfile in Git. **Declarative** is the stricter, more structured one; scripted is the more flexible one.

```groovy
// Declarative
pipeline {
  agent any
  stages {
    stage('Build') { steps { sh 'mvn -B package' } }
  }
}

// Scripted
node {
  stage('Build') {
    echo 'Hello pipeline'
    sh 'mvn -B package'
    sh 'ls -l target'
  }
}
```

### Q27. [Intermediate] What is a Jenkinsfile, and what are the benefits of keeping it in source control?

*Source: Video 1 Q17; Video 2 Q24 (Jenkinsfile part) · Status: **[Verified]***

A **Jenkinsfile** is a **text file that contains the whole pipeline definition**, checked into the project's **source control** (Git). In the job you just give the **Git repo path** (and credentials for a private repo); Jenkins pulls the Jenkinsfile and runs it — the modern way to run pipelines.

**Benefits:**

- **Code review / iteration** — the Jenkinsfile lives in Git, so teammates review changes through **pull requests** before they run.
- **Audit trail** — every change is versioned, and each step's output is logged.
- **Single source of truth** — the whole organisation follows one Jenkinsfile approach instead of scattered, hand-made jobs.

### Q28. [Intermediate] What are the agent directive and the post section in a declarative pipeline?

*Source: Video 2 Q13, Q24 · Status: **[Updated]***

**`agent`** tells Jenkins **where** to run the whole pipeline or one stage — `any`, a **label** (`agent { label 'linux' }`), a **Docker image** (`agent { docker { image 'maven:3-eclipse-temurin-21' } }`), Kubernetes, or `none`.

**`post`** contains **extra steps that run at the end** of the pipeline (or a stage) — notifications, cleanup, publishing reports. Which steps run depends on the **result**, using condition blocks:

| Condition | Runs when |
|---|---|
| `always` | Always |
| `success` / `failure` / `unstable` / `aborted` | Build has that status |
| `changed` | Status differs from the previous run |
| `fixed` / `regression` | Back to success / newly failing |
| `unsuccessful` | Not successful |
| `cleanup` | Last, after all other post conditions |

> **Update:** the video listed changed, success, always, failure, unstable, aborted; `fixed`, `regression`, `unsuccessful` and `cleanup` were added.

```groovy
pipeline {
  agent { label 'linux' }
  stages {
    stage('Test') { steps { sh 'mvn -B test' } }
  }
  post {
    always  { junit '**/target/surefire-reports/*.xml' }
    failure { mail to: 'team@example.com', subject: "Failed: ${env.JOB_NAME}", body: env.BUILD_URL }
    cleanup { cleanWs() }
  }
}
```

### Q29. [Intermediate] What are parameters in Jenkins, and how do you define them for a build?

*Source: Video 2 Q14, Q32 · Status: **[Wrong in video]***

A build can take **input parameters**. Example: you have several test suites but want to run only one — add a **parameter** to choose which. Parameters can be a **string, choice, boolean, password, file**, etc. Jenkins then shows **"Build with Parameters"**.

- **Freestyle job:** tick **"This project is parameterized"** and add parameters.
- **Declarative pipeline:** use the **`parameters`** directive and read values as `params.NAME`.

> **Wrong in video:** Video 2 said parameters "are supported by the agent section and can be defined at the top level or inside an individual stage". In declarative pipelines the **`parameters` directive is allowed only once, at the top level of the `pipeline` block** — not inside a stage or the agent section.

```groovy
pipeline {
  agent any
  parameters {
    choice(name: 'SUITE', choices: ['smoke', 'regression'], description: 'Test suite')
    booleanParam(name: 'DEPLOY', defaultValue: false)
  }
  stages {
    stage('Test') { steps { sh "mvn -B test -Dsuite=${params.SUITE}" } }
  }
}
```

### Q30. [Intermediate] How do you integrate Git with Jenkins and clone a repository in a job?

*Source: Video 1 Q26; Video 2 Q16, Q49 · Status: **[Wrong in video]***

1. Make sure the **Git plugin** is installed: **Manage Jenkins → Plugins** → search "Git" → install (it is normally included in the suggested plugins; GitHub Branch Source adds GitHub integration).
2. In the job → **Configure** → **Source Code Management → Git**:
   - **Repository URL**.
   - **Credentials** for a private repo (username + token, or SSH key).
   - **Branch** to build (you can add several).
3. In a pipeline use the **`git`** or **`checkout scm`** step.

> **Wrong in video:** Video 2 said to clone a repository you "enter the email and username for your Jenkins system, then switch into your job directory and execute `git config`". `git config` only sets the commit author identity — it **does not clone** anything. Cloning is done by the **Git SCM configuration / `git` step** above.

### Q31. [Intermediate] What are build triggers, and in which ways can a build be scheduled?

*Source: Video 1 Q27, Q28; Video 2 Q22, Q31 · Status: **[Updated]***

**Triggers** define **when and how a job/pipeline runs**.

| Way | How |
|---|---|
| **SCM commits** | **Poll SCM** — Jenkins checks the repo on a schedule and builds **only if there's a new commit**; or better, a **webhook** from GitHub/GitLab triggers instantly |
| **Build periodically** | On a **cron** schedule — every 5 min, hourly, daily… |
| **After other projects are built** | Upstream/downstream chaining — e.g. build `job1` after `job2`, **only if `job2` is stable** (or also unstable/failed) → a simple pipeline of dependent jobs |
| **Manual** | **Build Now** / Build with Parameters |
| **Remote** | Trigger builds remotely via URL/token or the REST API |

> **Update:** prefer **webhooks** over Poll SCM — polling wastes resources and adds delay.

### Q32. [Intermediate] What syntax does Jenkins use to schedule a build or SCM polling? (cron)

*Source: Video 2 Q37 · Status: **[Wrong in video]***

Jenkins uses **cron syntax**: **five fields separated by spaces** — **minute, hour (0–23), day of month, month, day of week** (0/7 = Sunday, 1 = Monday). Tool to check: **crontab.guru**.

| Expression | Runs |
|---|---|
| `59 23 * * 1` | **Every Monday at 11:59 PM** |
| `59 11 * * 1` | Every Monday at 11:59 **AM** |
| `H/15 * * * *` | Every 15 minutes (Jenkins **`H`** spreads load) |
| `H 2 * * 1-5` | Once between 02:00–02:59 on weekdays |

> **Wrong in video:** the speaker wrote `59 11 * * 1` for "Monday at **11:59 PM**". The hour field uses the **24-hour clock**, so 11 = 11 AM; **11:59 PM is `59 23 * * 1`**.

### Q33. [Intermediate] Name some Jenkins environment variables you have used in a shell script or batch file.

*Source: Video 2 Q40 · Status: **[Verified]***

Many environment variables are available by default in every build: **`JOB_NAME`**, **`NODE_NAME`**, **`WORKSPACE`**, **`BUILD_URL`**, **`JOB_URL`**, **`BUILD_NUMBER`**, `BUILD_ID`, `JENKINS_URL`. As plugins are added, **more appear** — e.g. the Git plugin adds **`GIT_COMMIT`**, **`GIT_URL`**, `GIT_BRANCH`. See the full list at `http://<jenkins>/env-vars.html`; in a pipeline use `env.BUILD_NUMBER`.

### Q34. [Intermediate] What is the Jenkins home directory? How do you back up Jenkins (and copy or migrate jobs)?

*Source: Video 2 Q18, Q29, Q30 · Status: **[Updated]***

**`JENKINS_HOME`** (e.g. `/var/lib/jenkins`) stores **all settings, logs and configuration** — what you set in Manage Jenkins is saved as **XML files** — plus **jobs** (`jobs/`), **agent (node) configurations**, **build history**, **plugins**, **users** and **secrets**.

**Backup:** periodically **back up the whole `JENKINS_HOME`** (stop Jenkins or use a consistent snapshot). To **clone or rename a job**, copy or rename its directory under `jobs/` and reload configuration.

**Backup plugin (Video 2):** a plugin that backs up critical settings so you don't lose them after a failure.

> **Update:** the old "Backup" plugin is no longer maintained; use **ThinBackup**, file-system/volume snapshots, and keep configuration as code (**JCasC**, Jenkinsfiles in Git) so a new controller can be rebuilt quickly.

### Q35. [Intermediate] What do you do when you see a broken build?

*Source: Video 2 Q21 · Status: **[Verified]***

1. Open the **Console Output** of the broken build and look for the error and for **missed file changes**.
2. Check **what changed** since the last good build (Changes, commit list).
3. If that doesn't explain it, **clean and update the local workspace** and **reproduce the problem locally**, then fix it.
4. Fix or revert quickly — a broken main build blocks the whole team.

### Q36. [Intermediate] Can you run automated tests in Jenkins?

*Source: Video 2 Q27 · Status: **[Verified]***

**Yes, easily.** Run tests with tools such as **Maven** (unit tests via Surefire) or **Selenium** (UI/functional). Tests can be **scheduled** or run on every commit; Jenkins **displays the test results** (JUnit report, trends) and **sends a report** to developers.

### Q37. [Intermediate] In a pipeline the first job succeeded but the second failed. What do you do?

*Source: Video 2 Q28 · Status: **[Updated]***

Find and fix the cause of the failure, then **restart the pipeline from the stage that failed** using **"Restart from Stage"** — no need to re-run the successful stages.

> **Note:** "Restart from Stage" works for **declarative** pipelines (not scripted), and the earlier stages' outputs must be available (e.g. via `stash`/`preserveStashes`).

### Q38. [Intermediate] How can you use a third-party tool in Jenkins?

*Source: Video 2 Q35 · Status: **[Verified]***

1. **Install the third-party software** (e.g. SonarQube scanner, Maven, Node).
2. **Install the plugin** that supports the tool.
3. **Configure the tool** in the admin console (Manage Jenkins → Tools / System — path, server URL, credentials).
4. **Use the plugin** from the build job or pipeline.

The exact steps vary slightly per tool because of different configuration settings.

### Q39. [Intermediate] How do you manage credentials and secrets in Jenkins?

*Source: Added (not in videos) · Status: **[Added - not in video]***

Store secrets in Jenkins' **Credentials** store (Manage Jenkins → Credentials), never in the Jenkinsfile. Types: **username + password/token**, **secret text**, **SSH private key**, **secret file**, certificate. Credentials can be **scoped** to folders. In pipelines use **`withCredentials`** or `environment { X = credentials('id') }`; values are **masked** in console logs. For bigger setups connect an external vault (HashiCorp Vault, AWS Secrets Manager) through plugins.

```groovy
pipeline {
  agent any
  environment { DOCKER = credentials('dockerhub-creds') }   // DOCKER_USR / DOCKER_PSW
  stages {
    stage('Push') {
      steps {
        sh 'echo $DOCKER_PSW | docker login -u $DOCKER_USR --password-stdin'
        withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) {
          sh 'curl -H "Authorization: Bearer $TOKEN" https://api.example.com/deploy'
        }
      }
    }
  }
}
```

### Q40. [Intermediate] How do you set up a GitHub webhook so every push triggers Jenkins? What if builds don't trigger?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**Setup:**

1. In Jenkins, make sure the **GitHub plugin** is installed (and Jenkins URL is set in Manage Jenkins → System).
2. In the job, tick **"GitHub hook trigger for GITScm polling"** (pipeline: `triggers { githubPush() }`). Multibranch pipelines use the GitHub Branch Source plugin and react to webhooks automatically.
3. In GitHub → repo → **Settings → Webhooks → Add webhook** → Payload URL **`https://<jenkins>/github-webhook/`** (trailing slash), content type `application/json`, event **push** (and pull requests if needed).

**If builds don't trigger — check:**

- GitHub → webhook → **Recent Deliveries**: response code (200 = OK; 403/404 = wrong URL or CSRF/auth; timeout = Jenkins not reachable from the internet — use a reverse proxy or a relay such as smee.io for local Jenkins).
- The **branch and repo URL** in the job match the push.
- The trigger option is enabled, and the job ran **once manually** so Jenkins knows the repo.

### Q41. [Intermediate] What do the options and when directives do? How do stash/unstash and archiveArtifacts differ?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**`options`** — pipeline (or stage) settings:

| Option | Use |
|---|---|
| `timeout(time: 30, unit: 'MINUTES')` | Abort stuck builds |
| `retry(3)` | Retry on failure |
| `buildDiscarder(logRotator(numToKeepStr: '10'))` | Keep only recent builds → saves disk |
| `disableConcurrentBuilds()` | One run at a time (good for deploy jobs) |
| `timestamps()`, `skipDefaultCheckout()` | Timestamps in logs; skip automatic checkout |

**`when`** — run a stage **only if** a condition is true: `branch 'main'`, `environment name: 'DEPLOY', value: 'true'`, `expression { … }`, `changeRequest()` (PRs), combined with `allOf`/`anyOf`/`not`.

| `stash` / `unstash` | `archiveArtifacts` |
|---|---|
| Pass files **between stages/agents in the same run** | **Keep files after the build** on the build page |
| Deleted when the run ends | Downloadable later; Copy Artifact plugin can reuse them |
| Small files only | Final outputs (JAR, reports) — big binaries belong in Nexus/Artifactory |

```groovy
pipeline {
  agent any
  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '10'))
    disableConcurrentBuilds()
  }
  stages {
    stage('Build') {
      steps {
        sh 'mvn -B package'
        stash name: 'jar', includes: 'target/*.jar'
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
      }
    }
    stage('Deploy') {
      when { branch 'main' }
      steps { unstash 'jar'; sh './deploy.sh' }
    }
  }
}
```

### Q42. [Intermediate] How do you trigger one job from another and pass parameters (upstream/downstream)?

*Source: Added (not in videos) · Status: **[Added - not in video]***

- **Upstream** job = the one that runs first; **downstream** job = the one it triggers.
- In a pipeline use the **`build`** step: `build job: 'deploy-app', parameters: [string(name: 'VERSION', value: "${env.BUILD_NUMBER}")]`.
  - `wait: true` (default) — wait for the downstream result and fail if it fails; `wait: false` — fire and forget; `propagate: false` — don't fail the upstream.
- The downstream job must be **parameterized** with the same parameter names.
- Freestyle: **"Build after other projects are built"** trigger, or the Parameterized Trigger plugin.
- Share files with **archiveArtifacts + Copy Artifact**, or better, push artifacts to a repository.

### Q43. [Intermediate] Troubleshooting: Jenkins is slow, the disk is full, an agent is offline, or a build is stuck. What do you check?

*Source: Added (not in videos) · Status: **[Added - not in video]***

| Problem | Check / fix |
|---|---|
| **Jenkins slow** | Builds running **on the controller** (set executors to 0); Java heap/CPU (Manage Jenkins → System Information, monitoring plugin); too many old builds or heavy plugins; Poll SCM on many jobs (use webhooks) |
| **Disk full** | `df -h` / `du -sh $JENKINS_HOME/jobs/*`; add **`buildDiscarder`**, **`cleanWs()`** after builds, delete old workspaces and artifacts, move big artifacts to Nexus/Artifactory |
| **Agent offline** | Node page → **agent log**; agent **Java version** must match the controller (21/25); network/firewall, SSH key or inbound secret; disk space on the agent |
| **Build stuck** | Waiting for an executor/label? An `input` step? Hung process → **thread dump**, then abort; prevent with **`timeout`** |
| **After upgrade** | Plugin errors in **Manage Jenkins → System Log**; update plugins together, keep a backup of `JENKINS_HOME` |

### Q44. [Intermediate] How do you use the Jenkins CLI and REST API to trigger builds from scripts?

*Source: Added (not in videos) · Status: **[Added - not in video]***

- Create an **API token** (user → Security → API Token) — use it instead of the password.
- **REST API:** add `/api/json` to almost any page for data (e.g. `/job/app/lastBuild/api/json` → result, number, duration). Trigger with **POST** `/job/<name>/build` or `/buildWithParameters?KEY=value`.
- **CLI:** download `jenkins-cli.jar` from `https://<jenkins>/jnlpJars/jenkins-cli.jar` and run `java -jar jenkins-cli.jar -s https://<jenkins>/ -webSocket -auth user:TOKEN build app -p VERSION=1.4.2 -s` (`-s` waits for the result). Other commands: `list-jobs`, `install-plugin`, `safe-restart`.
- Python users often use the `python-jenkins` library.

### Q45. [Intermediate] Jenkins vs GitHub Actions vs GitLab CI — why would you still choose Jenkins?

*Source: Added (not in videos) · Status: **[Added - not in video]***

| | **Jenkins** | **GitHub Actions** | **GitLab CI/CD** |
|---|---|---|---|
| Hosting | Self-hosted (you run it) | Built into GitHub; hosted or self-hosted runners | Built into GitLab; SaaS or self-managed |
| Config | Jenkinsfile (Groovy) | YAML in `.github/workflows` | `.gitlab-ci.yml` |
| Extend | 1,800+ plugins, shared libraries | Marketplace actions | Templates, components |
| Upkeep | **You** patch controller, plugins, agents | Low | Low (SaaS) |

**Choose Jenkins when:** you need **on-prem / air-gapped** or strict data control, **many SCMs** (Git, SVN, Perforce, Bitbucket), complex or long-running pipelines, special hardware agents, or the company already has big Jenkins investments (shared libraries, hundreds of jobs).
**Choose Actions/GitLab CI when:** the code already lives there and you want **less maintenance** and quick setup.

Good interview answer: "The tool matters less than the practice — I'd pick based on where the code lives, security rules and who maintains it."


## Part 3 — Advanced

### Q46. [Advanced] Demo: create a pipeline that pulls code from Git, builds it with Maven and produces a JAR.

*Source: Video 1 Q30 · Status: **[Updated]***

**Steps (Video 1):** make sure **Maven** is installed/configured → **New Item** → name (e.g. `code`) → **Pipeline** → OK → in **Pipeline script** paste the script → Apply → Save → **Build Now**.

The scripted pipeline had **three stages**:

1. **Preparation** — clone the code from a **Git repository** (public, so no credentials needed).
2. **Build** — run **Maven** (`mvn`) using the Maven tool configured in Jenkins; Maven's compiler and **Surefire** plugins compiled the code and ran **6 test cases with no failures**.
3. **Results** — package an **artifact (JAR)**; any format can be produced (JAR, WAR, ZIP…).

The **stage view** showed each stage; the **console output** showed the clone, compile, tests and the JAR in the workspace. The whole run took only **seconds** (the speaker quoted 2.785 s) — Jenkins automated pulling, compiling, testing and packaging.

> **Correction:** "bin mv" → the **`mvn`** command; "main showfire plugin" → **Maven Surefire plugin**; "VCS subversion control system" → it pulled from **Git**. Today you'd usually write this as a **declarative** Jenkinsfile stored in the repo.

```groovy
// Scripted (as in the demo)
node {
  def mvnHome
  stage('Preparation') {
    git 'https://github.com/jglick/simple-maven-project-with-tests.git'
    mvnHome = tool 'M3'
  }
  stage('Build') {
    sh "'${mvnHome}/bin/mvn' -Dmaven.test.failure.ignore clean package"
  }
  stage('Results') {
    junit '**/target/surefire-reports/TEST-*.xml'
    archiveArtifacts 'target/*.jar'
  }
}
```

### Q47. [Advanced] What is "pipeline as code"? What is a multibranch pipeline and an organization folder?

*Source: Video 2 Q44, Q47 · Status: **[Verified]***

**Pipeline as code** = features that let you **define the pipeline in code stored and versioned in the source repository**. Jenkins can then **discover, manage and run** jobs for many repositories and branches automatically — **no manual job creation**.

Requirements: the project contains a **`Jenkinsfile`** in the repository root, and one of these job types is configured:

- **Multibranch Pipeline** — Jenkins **automatically discovers branches** (and pull requests) that contain a Jenkinsfile, and creates/runs a pipeline per branch; each branch can have a different Jenkinsfile.
- **Organization Folder** — scans a **GitHub organization or Bitbucket team/project** to discover all repositories and creates multibranch pipelines for them automatically.

### Q48. [Advanced] What is the Jenkins Job DSL?

*Source: Video 2 Q43 · Status: **[Verified]***

The **Job DSL plugin** has two parts:

1. A **domain-specific language** (Groovy-based) to **describe jobs in code**.
2. A **Jenkins plugin** that runs those scripts and **creates and updates the jobs** they describe ("seed job").

It lets you manage hundreds of jobs as code — "Jenkins infrastructure as code" for jobs.

> **Correction:** "GRU-based language" → **Groovy-based**.

```groovy
pipelineJob('my-app') {
  definition {
    cpsScm {
      scm { git { remote { url('https://github.com/org/my-app.git') } branch('main') } }
      scriptPath('Jenkinsfile')
    }
  }
}
```

### Q49. [Advanced] How do you deploy a custom build of a core plugin?

*Source: Video 2 Q20 · Status: **[Updated]***

**Steps (Video 2):**

1. **Stop Jenkins.**
2. **Copy the custom `.hpi`** file to **`$JENKINS_HOME/plugins`**.
3. **Delete the previously expanded plugin directory.**
4. Make an **empty file `<plugin>.hpi.pinned`** so Jenkins doesn't overwrite it with the bundled version.
5. **Start Jenkins.**

> **Update:** "pinning" was needed for old Jenkins 1.x bundled plugins; modern Jenkins doesn't bundle/overwrite plugins that way, so the `.pinned` file is no longer required. The simplest way now: **Manage Jenkins → Plugins → Advanced → Deploy plugin** (upload the `.hpi`), then restart. "penned" in the transcript → **pinned**.

### Q50. [Advanced] Do you know cloud computing? How does Jenkins fit into a cloud environment?

*Source: Video 2 Q25 · Status: **[Verified]***

**Cloud computing** is the **on-demand availability of computing resources** — especially storage and compute power — without the user managing them directly; data centres available to many users over the internet.

**Example — AWS:** cloud services use the **CI/CD model** to push work to customers and get constant feedback. **Jenkins automates the CI/CD pipeline**: builds, tests and deploys to the cloud. Many plugins exist for AWS services such as **Amazon EC2** (on-demand build agents) and **ECS**, plus Azure and Google Cloud.

### Q51. [Advanced] What is Kubernetes, and can it be used with Jenkins?

*Source: Video 2 Q26 · Status: **[Updated]***

**Kubernetes** is a **container orchestration** tool — it runs many container instances across a cluster for **fault tolerance**, scaling and self-healing.

**With Jenkins:**

- **Deploy** applications to Kubernetes from a pipeline (`kubectl`, Helm, or hand off to GitOps tools such as Argo CD).
- Run **dynamic build agents as pods** with the **Kubernetes plugin** — each build gets a fresh container that is deleted afterwards.
- Jenkins itself can run on Kubernetes (Helm chart / operator).

> **Update:** the video mentions the "Kubernetes deploy plugin" (Kubernetes Continuous Deploy) — that plugin is no longer maintained; use `kubectl`/Helm steps or GitOps instead.

### Q52. [Advanced] What is Blue Ocean in Jenkins?

*Source: Video 2 Q46 · Status: **[Updated]***

**Blue Ocean** was a project to **rethink the Jenkins user experience** — modelling and presenting software delivery with the information teams need, in as few clicks as possible, while staying extensible. It added clear pipeline visualisation, per-stage logs and a visual pipeline editor, installed side by side with the classic UI as a plugin.

> **Update:** the video says Blue Ocean is "in the alpha stage" — that is very outdated. Blue Ocean stopped receiving new features years ago, and the Jenkins docs say it has been **deprecated since July 2026** (no further security fixes or functionality updates). Use the **Pipeline Graph View** plugin (actively maintained) or **Pipeline: Stage View** instead.

### Q53. [Advanced] What is continuous testing?

*Source: Video 2 Q48 · Status: **[Verified]***

**Continuous testing** means **automated tests are executed as part of the software delivery pipeline**, to get **feedback on business risks as early as possible**. It evolves and extends test automation to handle the complexity and pace of modern development. "Continuous" means without disruption: in a DevOps process a change moves continuously from **development → testing → deployment** — code is continuously developed, delivered, tested and deployed.

### Q54. [Advanced] What is the difference between continuous delivery and continuous deployment?

*Source: Video 2 Q50 · Status: **[Verified]***

| Continuous delivery | Continuous deployment |
|---|---|
| Software is built so it **can be released to production at any time** — integrate continuously, run automated tests, push to **production-like environments** | **Every change** that passes all tests is **deployed to production automatically** |
| **Manual deployment to production** (approval) | **Automated** deployment to production |
| Not every change has to be deployed | Every change is deployed |
| — | Release quality depends completely on the **quality of the test suite** |

### Q55. [Advanced] What is Jenkins Configuration as Code (JCasC)?

*Source: Added (not in videos) · Status: **[Added - not in video]***

The **Configuration as Code (JCasC)** plugin lets you describe the **entire Jenkins controller configuration in a YAML file** — system message, security realm, authorisation, agents/clouds, tools, credentials references, plugins' settings. Keep it in Git; a new controller can be rebuilt automatically and identically. Combine with **Job DSL / multibranch** for jobs and a plugins list for a fully code-defined Jenkins.

```yaml
# casc.yaml
jenkins:
  systemMessage: "Managed by JCasC"
  numExecutors: 0
  securityRealm:
    local:
      users:
        - id: admin
          password: ${ADMIN_PASSWORD}
  authorizationStrategy: loggedInUsersCanDoAnything   # use matrix/role-based in production
```

### Q56. [Advanced] What are Jenkins shared libraries?

*Source: Added (not in videos) · Status: **[Added - not in video]***

A **shared library** is a separate Git repository of **reusable pipeline code** (folders `vars/` for global steps, `src/` for classes, `resources/`). Configure it in Manage Jenkins → System → Global Pipeline Libraries, then load it in a Jenkinsfile with **`@Library('name') _`**. Teams keep Jenkinsfiles short (e.g. `buildJavaApp()`) and fix logic in one place.

```groovy
// vars/buildJavaApp.groovy (in the library repo)
def call() {
  pipeline {
    agent any
    stages { stage('Build') { steps { sh 'mvn -B package' } } }
  }
}

// Jenkinsfile (in the app repo)
@Library('my-shared-lib') _
buildJavaApp()
```

### Q57. [Advanced] How do you run stages in parallel and add a manual approval step?

*Source: Added (not in videos) · Status: **[Added - not in video]***

- **Parallel:** put several stages inside a **`parallel { }`** block — e.g. unit tests and integration tests at the same time — to shorten the pipeline.
- **Approval:** the **`input`** step/directive **pauses** the pipeline until an authorised person clicks *Proceed* — typical before deploying to production (continuous delivery). Use a `timeout` so it doesn't wait forever, and don't hold an agent while waiting.

```groovy
pipeline {
  agent none
  stages {
    stage('Tests') {
      parallel {
        stage('Unit')        { agent any; steps { sh 'mvn -B test' } }
        stage('Integration') { agent any; steps { sh 'mvn -B verify -Pit' } }
      }
    }
    stage('Approve') {
      steps { timeout(time: 1, unit: 'HOURS') { input message: 'Deploy to production?' } }
    }
    stage('Deploy') { agent any; steps { sh './deploy.sh prod' } }
  }
}
```

### Q58. [Advanced] Scenario: write an end-to-end Jenkinsfile — Git → Maven → SonarQube quality gate → Docker build & push → deploy to Kubernetes.

*Source: Added (not in videos) · Status: **[Added - not in video]***

This is the most common practical question. Walk through it stage by stage:

1. **Checkout** — `checkout scm` (Multibranch) from Git.
2. **Build & test** — `mvn -B verify`; publish JUnit results.
3. **Code quality** — `withSonarQubeEnv('sonar') { sh 'mvn sonar:sonar' }`, then **`waitForQualityGate abortPipeline: true`** inside a `timeout`. SonarQube must have a **webhook** to `https://<jenkins>/sonarqube-webhook/`.
4. **Image** — `docker build` tagged with the commit/build number, log in with **credentials**, `docker push`.
5. **Deploy** — only on `main`: `kubectl set image` / `helm upgrade --install`, or (GitOps) commit the new tag to the deploy repo and let Argo CD sync.
6. **post** — notify on failure, `cleanWs()`.

```groovy
pipeline {
  agent any
  environment { IMAGE = "myrepo/app:${env.BUILD_NUMBER}" }
  options { timeout(time: 45, unit: 'MINUTES'); buildDiscarder(logRotator(numToKeepStr: '20')) }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build & Test') {
      steps { sh 'mvn -B verify' }
      post { always { junit '**/target/surefire-reports/*.xml' } }
    }
    stage('SonarQube') {
      steps { withSonarQubeEnv('sonar') { sh 'mvn -B sonar:sonar' } }
    }
    stage('Quality Gate') {
      steps { timeout(time: 10, unit: 'MINUTES') { waitForQualityGate abortPipeline: true } }
    }
    stage('Docker Build & Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'U', passwordVariable: 'P')]) {
          sh 'docker build -t $IMAGE . && echo $P | docker login -u $U --password-stdin && docker push $IMAGE'
        }
      }
    }
    stage('Deploy to K8s') {
      when { branch 'main' }
      steps {
        withKubeConfig([credentialsId: 'kubeconfig']) {
          sh 'kubectl set image deployment/app app=$IMAGE && kubectl rollout status deployment/app'
        }
      }
    }
  }
  post {
    failure { mail to: 'team@example.com', subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}", body: env.BUILD_URL }
    cleanup { cleanWs() }
  }
}
```

### Q59. [Advanced] How do you use Docker in Jenkins pipelines (Docker agents, building images, Docker-in-Docker)?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**1. Run the build inside a container (Docker agent)** — needs the **Docker Pipeline** plugin and Docker on the agent:
`agent { docker { image 'maven:3-eclipse-temurin-21'; args '-v $HOME/.m2:/root/.m2' } }` — every build gets the **same, clean toolchain**; no need to install Maven/JDK on agents. `agent { dockerfile true }` builds the image from the repo's Dockerfile.

**2. Build and push images** — `sh 'docker build …'` + `docker push`, or the `docker.build()` / `docker.withRegistry()` helpers.

**3. Where does `docker build` run?**

| Way | Notes |
|---|---|
| Mount the host **Docker socket** (`/var/run/docker.sock`) | Simple and fast, but the job effectively gets **root on the host** |
| **Docker-in-Docker (DinD)** | Isolated daemon, but needs `--privileged` |
| **Kaniko / Buildah / BuildKit rootless** | Build images **without a Docker daemon** — preferred on Kubernetes agents |

### Q60. [Advanced] How do you scale Jenkins, and what happens if the controller goes down (high availability)?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**Scaling:**

- **Scale out with agents**, not a bigger controller: static agents with **labels**, plus **ephemeral cloud agents** (Kubernetes plugin pods, EC2 plugin) created per build and destroyed after.
- Keep **0 executors** on the controller; use webhooks instead of polling; limit build history.
- Very large organisations split into **several controllers** (per team or business unit) instead of one giant one.

**High availability:**

- Open-source Jenkins has **one controller and no built-in active-active HA**. If it goes down, **no new builds start**; running builds on agents may continue and **durable pipelines resume** after restart.
- Plan for **fast recovery**: regular `JENKINS_HOME` backups/snapshots, **JCasC** + Job DSL/Jenkinsfiles in Git, plugins list pinned → rebuild a controller in minutes (e.g. on Kubernetes with a persistent volume, restarted automatically).
- Commercial **CloudBees CI** offers more HA options.


## Important sayings

| # | Speaker | Saying |
|---|---|---|
| 1 | Video 1 trainer | "Jenkins is the heart of DevOps — it connects all the tools in the pipeline." |
| 2 | Video 1 trainer | "With CI, every commit is built and tested, so you know exactly which commit broke the code." |
| 3 | Arvind | "Don't just list the plugins — tell the interviewer what each one does." |
| 4 | Arvind | "When you see a broken build, first open the console output." |
| 5 | Arvind | "Pipeline as code means no manual job creation — the Jenkinsfile in the repo is enough." |

## References

| Type | Mentioned | Where |
|---|---|---|
| CI/CD tools | Jenkins, Hudson, Bamboo, TeamCity, Travis CI, GitLab CI, CircleCI, GitHub Actions | CI tools questions |
| SCM | Git, SVN, CVS, Mercurial, Perforce, ClearCase, AccuRev, RTC | Two components / SCM |
| Build & test | Maven (Surefire), Ant, Gradle, JUnit, Selenium | Maven, automated tests, demo |
| Plugins | Git, Pipeline, Maven Integration, Mailer/Email Extension, Amazon EC2, HTML Publisher, Copy Artifact, Join, Green Balls, Kubernetes, Job DSL, JCasC, ThinBackup, Blue Ocean → Pipeline Graph View | Plugins questions |
| Platforms | CentOS/RHEL (dnf/yum), Docker, Kubernetes, AWS (EC2, ECS), Azure, Tomcat | Install, cloud, K8s |
| Case studies | Amazon (deploy every 11.6 s, 2011 figure), Adobe | CI benefits |
| Docs | jenkins.io — Pipeline syntax, Managing nodes, Java support policy, Servlet containers, Blue Ocean | Validation |
| Added tools | GitHub Actions, GitLab CI, SonarQube, Docker Pipeline plugin, Kaniko, Buildah, Kubernetes CLI plugin, Argo CD, CloudBees CI, smee.io | Added questions (not in videos) |

## Validation table

Checked against official documentation on 2 Dec 2026.

| No. | What the video said | Current correct information | Official source | Date checked |
|---|---|---|---|---|
| 1 | Prerequisite: Java 8 (JDK/JRE); Java 8 or Java 11 recommended | Jenkins LTS 2.555.1 (Apr 2026) and later require Java 21 or Java 25; Java 17 support was dropped | <https://www.jenkins.io/doc/book/platform-information/support-policy-java/> | 2 Dec 2026 |
| 2 | Jenkins runs in a servlet container such as Apache Tomcat | Standalone (java -jar jenkins.war / packages / Docker) is preferred; Tomcat 9 no longer works — Tomcat 10.1+ (Jakarta EE) needed and is largely untested | <https://www.jenkins.io/doc/book/platform-information/support-policy-servlet-containers/> | 2 Dec 2026 |
| 3 | Blue Ocean is in the alpha stage | Blue Ocean is deprecated since July 2026 (no security or feature updates); use Pipeline Graph View | <https://www.jenkins.io/doc/book/blueocean/> | 2 Dec 2026 |
| 4 | Connect agent: launch from a browser via JNLP (Java Web Start) | Java Web Start was removed; use inbound agent.jar (TCP or WebSocket) or SSH; terms are controller/agent | <https://www.jenkins.io/doc/book/managing/nodes/> | 2 Dec 2026 |
| 5 | Master and slave must be the same operating system | Controller and agents can run different operating systems (Linux, Windows, macOS) | <https://www.jenkins.io/doc/book/scaling/architecting-for-scale/> | 2 Dec 2026 |
| 6 | Plugins are released in languages other than Java | Plugins are Java (.hpi/.jpi), with Jelly/Groovy views | <https://www.jenkins.io/doc/developer/plugin-development/> | 2 Dec 2026 |
| 7 | Scripted syntax is strict; declarative uses Groovy (and Git) | Both are Groovy-based and both can be stored in a Jenkinsfile; declarative is the more structured syntax | <https://www.jenkins.io/doc/book/pipeline/syntax/> | 2 Dec 2026 |
| 8 | Parameters can be defined at top level or inside a stage (agent section) | The parameters directive appears only once, at the top level of the pipeline block | <https://www.jenkins.io/doc/book/pipeline/syntax/#parameters> | 2 Dec 2026 |
| 9 | post conditions: changed, success, always, failure, unstable, aborted | Also fixed, regression, unsuccessful and cleanup | <https://www.jenkins.io/doc/book/pipeline/syntax/#post> | 2 Dec 2026 |
| 10 | Monday 11:59 PM = 59 11 \* \* 1 | Hour is 0–23: 11:59 PM = 59 23 \* \* 1 (use H to spread load) | <https://www.jenkins.io/doc/book/pipeline/syntax/#cron-syntax> | 2 Dec 2026 |
| 11 | Clone a repo: set email/username, then run git config in the job directory | git config does not clone; use Source Code Management → Git or the git/checkout step with credentials | <https://plugins.jenkins.io/git/> | 2 Dec 2026 |
| 12 | Custom core plugin: create an empty .hpi.pinned file | Pinning was for Jenkins 1.x bundled plugins; upload via Manage Jenkins → Plugins → Advanced → Deploy plugin | <https://www.jenkins.io/doc/book/managing/plugins/> | 2 Dec 2026 |
| 13 | Bamboo is a commercial CI tool (Server) | Bamboo Server reached end of support Feb 2024; only Bamboo Data Center is sold | <https://www.atlassian.com/migration/assess/journey-to-cloud> | 2 Dec 2026 |
| 14 | Travis CI is a free CI tool | Travis CI is no longer generally free for private or most open-source use (paid plans) | <https://www.travis-ci.com/pricing/> | 2 Dec 2026 |
| 15 | Manage Plugins / Configure System / Manage Nodes | Menus renamed: Manage Jenkins → Plugins, System, Nodes (and Clouds), Tools, Security | <https://www.jenkins.io/doc/book/managing/> | 2 Dec 2026 |
| 16 | (not mentioned) SonarQube quality gate | waitForQualityGate needs a SonarQube webhook to &lt;jenkins&gt;/sonarqube-webhook/ (trailing slash mandatory) | <https://www.jenkins.io/doc/pipeline/steps/sonar/> | 2 Dec 2026 |
| 17 | (not mentioned) pipeline options | options: timeout, retry, buildDiscarder, disableConcurrentBuilds, timestamps, skipDefaultCheckout | <https://www.jenkins.io/doc/book/pipeline/syntax/#options> | 2 Dec 2026 |

## Key Takeaways

1. **CI** = merge code to a shared repo often; every commit is built and tested automatically → bugs found early, fast feedback.
2. **Jenkins** = open-source automation server written in Java (forked from Hudson in 2011) with 1,800+ plugins; the CI/CD engine of DevOps.
3. Today Jenkins needs **Java 21 or 25** (LTS 2.555.1+); run it as a package/service, Docker image `jenkins/jenkins:lts-jdk21` or `java -jar jenkins.war` — not on Tomcat 9.
4. Jobs: **Freestyle** (UI), **Pipeline**, **Multibranch**, Organization Folder; Maven job needs the Maven Integration plugin.
5. **Controller/agent** (old: master/slave): controller schedules, agents build; any OS mix; connect by SSH or inbound `agent.jar` (no Java Web Start). Keep **0 executors** on the controller.
6. Security: realm (Jenkins DB, LDAP/AD, SSO) + authorisation (**matrix**, project-based matrix, role-based); never 'anyone can do anything'.
7. Pipelines: **declarative** `pipeline {}` (recommended, structured) vs **scripted** `node {}` — both Groovy, both can live in a **Jenkinsfile** in Git.
8. Declarative sections: `agent`, `stages/steps`, `environment`, **`parameters` (top level only)**, `post` (always/success/failure/unstable/changed/fixed/cleanup).
9. Triggers: **webhook** (best), Poll SCM, cron (`59 23 * * 1` = Monday 11:59 **PM**, use `H`), upstream jobs, manual, remote.
10. `JENKINS_HOME` holds config XML, jobs, plugins, history, secrets → back it up (ThinBackup/snapshots) and keep config as code (**JCasC**).
11. Secrets go in the **Credentials** store (`withCredentials`), never in the Jenkinsfile.
12. Advanced: **Job DSL**, multibranch & org folders, **shared libraries**, `parallel` + `input` approval, Kubernetes dynamic agents.
13. **Blue Ocean is deprecated** (July 2026) — use Pipeline Graph View / Stage View.
14. **Continuous delivery** = always releasable, manual push to prod; **continuous deployment** = every green change goes to prod automatically.
15. Webhook URL `https://<jenkins>/github-webhook/`; pipeline hygiene: `options` (timeout, buildDiscarder, disableConcurrentBuilds), `when { branch 'main' }`, `stash` vs `archiveArtifacts`.
16. End-to-end: checkout → `mvn verify` → SonarQube + `waitForQualityGate` → Docker build/push → K8s deploy (or GitOps) → `post` notify/cleanup. Scale with agents; no built-in HA → backups + JCasC.

## Corrections table

| # | Wrong (transcript) | Correct | Reason |
|---|---|---|---|
| 1 | check-ins | Jenkins | Speech-to-text |
| 2 | Eduvika / Medureka / Edurica | Edureka | Channel name |
| 3 | Java talk | Javadoc | Plugin / report |
| 4 | metrics-based security | matrix-based security | Authorisation strategy |
| 5 | EM install | yum install | Command |
| 6 | AccuWeb | AccuRev | SCM tool |
| 7 | SVM | SVN (Subversion) | SCM tool |
| 8 | TeamCT | TeamCity | CI tool |
| 9 | Bambu | Bamboo | CI tool |
| 10 | .hpi.penned | .hpi.pinned | Plugin pin file |
| 11 | main showfire plugin | Maven Surefire plugin | Test plugin |
| 12 | bin mv | mvn | Maven command |
| 13 | WAV file | WAR file | Package type |
| 14 | 2.2.490.3 | 2.249.3 | Jenkins version in demo |
| 15 | GRU-based language | Groovy-based language | Job DSL |
| 16 | sleeve | slave (now agent) | Speech-to-text |
| 17 | retention | integration | Continuous integration |
| 18 | 59 11 \* \* 1 for 11:59 PM | 59 23 \* \* 1 | 24-hour clock |
| 19 | Repeated channel intro / subscribe outro | Removed | Not interview content |
