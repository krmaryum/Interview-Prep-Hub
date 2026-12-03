# DevOps — Interview 01 Notes (English)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | DevOps (general interview preparation) |
| **Mode** | Single interview — validated with current official docs |
| **Video** | Edureka — DevOps Interview Preparation webinar — speaker: Pradeep (Edureka; ~15 years in IT) — link: Not provided |
| **Date checked** | 2 Dec 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance

| Item | Details |
|---|---|
| **Speaker** | Pradeep (Edureka) — 15 years in IT, worked on DevOps transformation programmes |
| **Interviewer** | None — a webinar where the speaker asks and answers questions, plus live audience questions |
| **Channel** | Edureka (YouTube webinar) |
| **Date / length** | Not stated in the transcript |
| **Original questions** | 2 intro topics + 54 questions (incl. audience questions) |
| **In this file** | 71 questions (5 merged; 20 added from current practice) |
| **Questions per level** | Beginner 15 · Intermediate 35 · Advanced 21 |
| **Validation result** | Verified 31 · Updated 19 · Wrong in video 1 · Added 20 |
| **Main topics** | DevOps basics, DevOps vs Agile, tool stack, Git, CI/CD & Jenkins, configuration management (Puppet, Chef, Ansible, push vs pull), IaC, Nagios monitoring, containers & Docker, Docker Compose; added: Terraform, Kubernetes objects & Helm, Docker in depth, cloud basics (AWS), artifact repositories, observability, secrets, GitOps/Argo CD, SRE (SLO, error budgets), scenario questions |
| **Legacy topics** | Puppet, Chef and Nagios are still asked but used less today — learn them after Ansible, Terraform, Kubernetes and Prometheus |

### How to read this file

- Questions go **Beginner → Intermediate → Advanced**. Each shows its level and its original question number in the video (e.g. *Video Q7*), so you can find it in the recording.
- **[Verified]** = still correct today · **[Updated]** = old/deprecated, corrected · **[Wrong in video]** = corrected answer · **[Added - not in video]** = important question the video did not cover.
- Every change is listed in the **Validation table**; every misheard word in the **Corrections table**. Sponsor ads in the transcript were removed.

## Overview Table

(Also saved as image: `DevOps-Interview01-Pradeep-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | Why is DevOps in demand (agility, quality, market, salaries, adoption)? | Speed (30x more deployments) + quality (50% fewer failures); growing market and roles | `-` | Updated |
| 2 | Beginner | Which tools are used in each phase of the SDLC (the DevOps tool stack)? | Plan→Code→Build→Test→Release→Deploy→Operate→Monitor with a tool per phase | `-` | Updated |
| 3 | Beginner | What is DevOps? | Culture + practices joining dev, QA and ops for fast, reliable releases | `-` | Verified |
| 4 | Beginner | How is DevOps different from Agile? | Agile = methodology for development (e.g. Scrum sprints); DevOps = end-to-end practice incl. ops | `-` | Verified |
| 5 | Beginner | What is the need for DevOps? Does every company need it? | More deployments, lower failure rate, shorter lead time, faster recovery (MTTR) | `-` | Verified |
| 6 | Beginner | Name some DevOps tools and explain how they work together (if you could choose any tools, which would you pick?) | Git → Maven → Nexus → Jenkins → Selenium → Puppet/Chef/Ansible or Docker → monitoring | `-` | Verified |
| 7 | Beginner | What function does Git perform in DevOps? | Stores and shares code; every commit can trigger CI build → test → deploy → monitor | `git push origin main` | Verified |
| 8 | Beginner | Explain Git's distributed architecture. How is Git different from SVN? | Git = distributed (full repo copy on each machine); SVN = centralized (workspace only) | `git clone <url>` | Verified |
| 9 | Beginner | What is a "build" in DevOps, and how is it different from release and deploy? | Turn source code into a deployable artifact (checkout → deps → compile → test → package → store) | `mvn -B clean package` | Added - not in video |
| 10 | Beginner | What is Continuous Integration (CI)? | Every commit is integrated into mainline, built and tested automatically with fast feedback | `-` | Updated |
| 11 | Beginner | What is the difference between Continuous Integration, Continuous Delivery and Continuous Deployment? | CI = build+test each commit; Delivery = always releasable (manual approval to prod); Deployment = auto to prod | `-` | Wrong in video |
| 12 | Beginner | What do you understand by Infrastructure as Code (IaC)? | Provision and manage dev/test/prod environments from versioned code, not manual work | `terraform apply / ansible-playbook` | Verified |
| 13 | Beginner | What is the difference between push and pull configuration management? | Push = server sends changes (Ansible); Pull = nodes poll the server (Puppet, Chef, SaltStack minions by default) | `-` | Verified |
| 14 | Beginner | What are containers, and how are they different from virtual machines? | App + dependencies packaged; share host kernel; small, fast; VMs have full guest OS | `docker run -d -p 80:80 nginx` | Updated |
| 15 | Beginner | What are the DORA metrics? | Deployment frequency, lead time for changes, change failure rate, time to restore (+ rework rate) | `-` | Added - not in video |
| 16 | Intermediate | In Git, how do you revert a commit that has already been pushed and made public? | git revert &lt;hash&gt; creates a new commit that undoes it — safe for shared history | `git revert <commit-hash>` | Verified |
| 17 | Intermediate | How do you find the list of files changed in a particular commit? | git diff-tree -r &lt;hash&gt;; add --no-commit-id --name-only for just file names | `git diff-tree --no-commit-id --name-only -r <hash>` | Verified |
| 18 | Intermediate | How do you squash the last N commits into a single commit? Can it be undone? | git reset --soft HEAD~N then git commit (or git rebase -i); undo via reflog | `git reset --soft HEAD~4 && git commit` | Verified |
| 19 | Intermediate | Can two people collaborate in Git without pushing to a remote repository? | Possible (push/pull between each other's repos, bundles, patches) but pushing to a shared remote is best | `git pull ../colleague-repo main` | Verified |
| 20 | Intermediate | What is git bisect? | Binary search through history to find the commit that introduced a bug | `git bisect start / bad / good` | Verified |
| 21 | Intermediate | Is a nightly build part of Continuous Integration? | No — CI means every commit triggers a build | `-` | Verified |
| 22 | Intermediate | Mention some commonly used Jenkins plugins. | Git, SSH, Pipeline, Email Extension, HTML Publisher, Parameterized Trigger, Docker, AWS, Job DSL | `-` | Updated |
| 23 | Intermediate | Explain the Jenkins distributed architecture. Why is it needed? | Controller (master) schedules; agents (slaves) run jobs on different OS/environments | `agent { label 'linux' }` | Updated |
| 24 | Intermediate | How will you secure Jenkins? | Enable security, no anonymous access, LDAP/AD, matrix authorization, restrict JENKINS_HOME, audits | `-` | Updated |
| 25 | Intermediate | How can you create a backup and copy files in Jenkins (or migrate Jenkins)? | Back up JENKINS_HOME (jobs/ folder etc.); copy/clone to another instance | `tar czf jenkins-backup.tgz $JENKINS_HOME` | Updated |
| 26 | Intermediate | What is a Jenkinsfile (pipeline as code)? | Text file in the repo defining the pipeline stages (declarative or scripted) | `Jenkinsfile` | Added - not in video |
| 27 | Intermediate | What is the difference between git merge and git rebase? | merge keeps history + merge commit; rebase rewrites commits onto new base for linear history | `git rebase main` | Added - not in video |
| 28 | Intermediate | What Git branching strategies are common? | Trunk-based (short-lived branches, CI-friendly), GitHub Flow, GitFlow (release/hotfix branches) | `git switch -c feature/login` | Added - not in video |
| 29 | Intermediate | Explain the components (phases) of configuration management. | Identification → change control → status accounting → audit; info stored in CMDB | `-` | Updated |
| 30 | Intermediate | What is the difference between asset management and configuration management? | Asset = finance/ownership/licensing/lifecycle cost; Config = operations/ITIL, deploy to retire | `-` | Verified |
| 31 | Intermediate | How does Puppet work? | Agent sends facts over SSL → server compiles catalog → agent applies it → reports back | `puppet agent -t` | Updated |
| 32 | Intermediate | What are modules and manifests in Puppet? | Manifest = .pp file of Puppet code; module = reusable bundle of manifests, files, templates, facts | `puppet module install puppetlabs-apache` | Verified |
| 33 | Intermediate | Explain the Chef architecture. | Workstation (knife, cookbooks) → Chef Server (central store) ← Nodes run chef-client and pull | `knife cookbook upload apache` | Updated |
| 34 | Intermediate | Write a Chef recipe to install httpd and copy index.html to the default document root. | package → service (enable, start) → file with content; recipe ≈ manifest, cookbook ≈ module | `chef-client --local-mode recipe.rb` | Verified |
| 35 | Intermediate | What happens when you don't specify a resource's action in Chef? Is install the default action for package? | Default action is used — file → :create, package → :install, service → :nothing | `action :create` | Updated |
| 36 | Intermediate | Are these two Chef recipes the same (package before service vs service before package)? | No — Chef applies resources in order; must install the package before starting the service | `-` | Verified |
| 37 | Intermediate | Is Ansible a push-based or pull-based CM tool, and how does it work? | Push over SSH, agentless; inventory lists hosts; ansible-pull exists for pull mode | `ansible-playbook -i inventory site.yml` | Updated |
| 38 | Intermediate | You have 50 Linux servers reachable by SSH and must install an application on all of them. How? | Put hosts in inventory, write a small playbook, run it once | `ansible-playbook -i hosts.ini apache.yml` | Verified |
| 39 | Intermediate | Explain the Ansible architecture. | Automation engine runs playbooks (modules, APIs, plugins) against an inventory; CMDB/cloud integration | `-` | Verified |
| 40 | Intermediate | What is the difference between Chef/Ansible/Puppet and Docker? | CM tools keep servers/environments consistent; Docker packages apps into containers | `-` | Updated |
| 41 | Intermediate | Why is continuous monitoring necessary? | Find problems early, proactively; reduce cost and business/reputation damage | `-` | Verified |
| 42 | Intermediate | Write a Dockerfile to create a MongoDB image. | FROM base image → RUN install → EXPOSE 27017 → ENTRYPOINT mongod; MAINTAINER deprecated | `docker build -t my-mongo .` | Updated |
| 43 | Intermediate | What is Docker Compose? | YAML file defining multiple containers (web + db + cache) started with one command | `docker compose up -d` | Updated |
| 44 | Intermediate | What is Terraform, and how does it work (plan, apply, state, modules)? | Declarative IaC tool (HCL) — write → init → plan → apply; state file maps code to real resources; modules for reuse; OpenTofu = open-source fork | `terraform init && terraform plan && terraform apply` | Added - not in video |
| 45 | Intermediate | Explain the main Kubernetes objects — Pod, Deployment, Service, ConfigMap, Secret — and Helm. | Pod = smallest unit; Deployment = replicas + rolling updates; Service = stable network address; ConfigMap/Secret = config; Helm = package manager (charts) | `kubectl get pods; kubectl describe pod <name>; kubectl logs <pod>` | Added - not in video |
| 46 | Intermediate | Docker in depth — what are image layers, multi-stage builds, and CMD vs ENTRYPOINT? | Each instruction = cached layer; multi-stage = build in one stage, copy only output to a small runtime image; ENTRYPOINT = fixed program, CMD = default args | `docker build -t app:1.0 .` | Added - not in video |
| 47 | Intermediate | What cloud basics should a DevOps engineer know (AWS example)? | Compute (EC2), storage (S3), identity (IAM, least privilege), network (VPC, subnets, security groups), managed containers (EKS/ECS), pay-as-you-go | `aws s3 ls` | Added - not in video |
| 48 | Intermediate | What is an artifact repository, and why do we use one? | Stores versioned build outputs (JAR, npm, Docker images) — Nexus, Artifactory, ECR, GHCR; build once, deploy many; also a proxy cache for dependencies | `docker push registry.example.com/app:1.4.2` | Added - not in video |
| 49 | Intermediate | What are the three pillars of observability (logs, metrics, traces)? | Metrics = numbers over time (Prometheus); logs = event records (ELK, Loki); traces = one request across services (Jaeger, Tempo); OpenTelemetry collects all three | `-` | Added - not in video |
| 50 | Intermediate | How do you manage secrets in DevOps? | Never in Git; central vault (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault); CI credentials store; short-lived credentials; rotate; secret scanning | `vault kv get secret/app/db` | Added - not in video |
| 51 | Advanced | Can a Puppet module be deployed directly on a Puppet agent? | Yes — modules hold classes (main class = module name); apply directly, e.g. puppet apply | `puppet apply -e "include apache"` | Verified |
| 52 | Advanced | For provisioning infrastructure on a cloud, which is better — Puppet or Chef? | Both capable; choose by team skills; today Terraform/cloud-native tools usually provision | `-` | Updated |
| 53 | Advanced | Which is better — push or pull configuration management? | It depends — push for one-time provisioning/on-demand; pull for continuous enforcement | `-` | Verified |
| 54 | Advanced | How does Nagios work? | Central server + scheduler runs plugins → plugins check & return results → web UI + alerts | `check_disk / check_load / check_http` | Verified |
| 55 | Advanced | What is NRPE (Nagios Remote Plugin Executor)? | Agent on remote host runs local plugins; Nagios server calls it via check_nrpe over TLS; NCPA is the modern agent | `check_nrpe -H host -c check_load` | Updated |
| 56 | Advanced | When does Nagios check for external commands? | At intervals set by command_check_interval, and right after event handlers run | `command_check_interval=-1` | Verified |
| 57 | Advanced | What is the difference between active and passive checks in Nagios? | Active = Nagios initiates on schedule; Passive = external app submits results (async, behind firewalls) | `-` | Verified |
| 58 | Advanced | What is flapping, and how does Nagios detect it? | Frequent state changes; Nagios uses last 21 checks → % state change vs high/low thresholds | `enable_flap_detection=1` | Verified |
| 59 | Advanced | Which is better — Nagios or Splunk? | Different jobs — Nagios = availability monitoring (complex setup); Splunk = log analytics (easier, paid) | `-` | Updated |
| 60 | Advanced | A large application is broken into microservices, each with its own dependencies. Would you run them in containers or virtual machines? | Containers — lightweight, one service each, no VM per service | `-` | Verified |
| 61 | Advanced | Explain how Docker is used across the SDLC (consistent environments). | Dockerfile + code in Git → Jenkins builds image → test container → same image to staging/prod | `docker build -t app:1.0 . && docker run app:1.0` | Verified |
| 62 | Advanced | For a LAMP stack, should you use Chef/Puppet or Docker? If you use Docker, why still need tools like Chef/Puppet? | Both work; Docker for lightweight images; CM tools for existing servers and to prepare Docker hosts — best together | `-` | Verified |
| 63 | Advanced | Was DevOps introduced to facilitate microservice architecture? | Not only — DevOps came from CM/IaC ideas; needed for all architectures, mandatory for microservices | `-` | Verified |
| 64 | Advanced | What is Kubernetes and why is it used with Docker? | Container orchestration — scheduling, scaling, self-healing, rolling updates, service discovery | `kubectl apply -f deployment.yaml` | Added - not in video |
| 65 | Advanced | What are Prometheus and Grafana (modern monitoring / observability)? | Prometheus pulls time-series metrics + alerting; Grafana dashboards; observability = metrics, logs, traces | `rate(http_requests_total[5m])` | Added - not in video |
| 66 | Advanced | What is DevSecOps / shift-left security? | Security built into every pipeline stage — SAST, dependency scan, image scan, IaC scan, secrets | `trivy image app:1.0` | Added - not in video |
| 67 | Advanced | What are blue-green and canary deployments? | Blue-green = switch all traffic between two identical envs; canary = send a small % first, then increase | `-` | Added - not in video |
| 68 | Advanced | What is GitOps, and how does Argo CD work? | Git = single source of truth for desired state; an agent in the cluster pulls and reconciles (pull-based); Argo CD / Flux; rollback = git revert | `argocd app sync my-app` | Added - not in video |
| 69 | Advanced | What are SLI, SLO, SLA and error budgets? How do SRE teams handle incidents? | SLI = measured metric; SLO = internal target; SLA = contract with penalty; error budget = 100% − SLO; incident → mitigate first → blameless postmortem | `-` | Added - not in video |
| 70 | Advanced | Scenario: production is down right after a deployment. What do you do? | Confirm impact → roll back first (previous artifact / helm rollback / revert) → communicate → investigate logs, metrics, diff → fix forward with a test → postmortem | `kubectl rollout undo deployment/web` | Added - not in video |
| 71 | Advanced | Scenario: design a CI/CD pipeline for a microservice application. | PR → build + unit tests + scans → image to registry → deploy to dev/staging (GitOps) → integration/smoke tests → approval or canary → prod → monitor & rollback | `-` | Added - not in video |

## Part 1 — Beginner

### Q1. [Beginner] Why is DevOps in demand (agility, quality, market, salaries, adoption)?

*Source: Intro (demands of DevOps) · Status: **[Updated]***

Two main drivers:

| Driver | What the webinar said |
|---|---|
| **Agility / speed** | With DevOps practices, code is deployed about **30 times more frequently** |
| **Reliability / quality** | About **50% fewer failures** of new releases |

**Market:** the speaker said the DevOps market grows about 20% (his wording was unclear), with strong growth since 2015–2016 — a good opportunity for DevOps professionals.

**Salaries (as stated in the webinar):** in the US, starting around **100,000–120,000 USD per year**; also well paid in the UK and Australia, and in the UAE close to UK levels; Singapore and Hong Kong are also trending. Roles: DevOps engineer, senior DevOps engineer, DevOps lead, DevOps architect, AWS/cloud engineer, cloud support engineer.

**Adoption (survey quoted in the webinar):** many organisations are adopting DevOps company-wide; about **31%** for a particular business unit; some projects/teams adopt it independently with their own tools; about **12%** not yet — but they likely will, because DevOps brings speed, agility and quality.

> **Note:** these numbers come from an older webinar/survey (the "30x" and "50%" figures are from the early Puppet *State of DevOps* reports). Market size and salaries change every year — check a current source (e.g. the latest DORA report or salary sites) before quoting them in an interview.

### Q2. [Beginner] Which tools are used in each phase of the SDLC (the DevOps tool stack)?

*Source: Intro (SDLC tool stack) · Status: **[Updated]***

The SDLC: **plan → code → build → test → release → deploy → operate → monitor**.

| Phase | Tools mentioned | Notes |
|---|---|---|
| Track work | **Jira** (Atlassian) | Issue / defect / requirement tracking; e.g. a task "design login screen" is assigned with an estimate, developer codes it and closes it. Free for small teams, paid licence for larger ones |
| Code (IDE) | **Eclipse**, IntelliJ IDEA | Write, compile, debug; shows syntax errors (Java/.NET with plugins) |
| Version control | **Git**, SVN (Subversion) | "Source code management", "version control" — same meaning |
| Build | **Ant**, **Maven**, **Gradle** | Ant = oldest; Maven = popular for Java; Gradle = modern, less code thanks to built-in conventions |
| Test | **Selenium** (GUI/functional), **JUnit** (unit tests for Java) | |
| CI | **Jenkins** (free, open source), **Bamboo** (Atlassian, licensed) | Automates build + test (+ deploy) |
| Provision / configure / deploy | **Puppet, Chef, Ansible, SaltStack** | Make servers consistent and deploy apps |
| Monitor | **Nagios** (open source), Splunk, **Sensu**, New Relic | Some need licences |

> **Update:** today you will also commonly hear **GitHub/GitLab, GitHub Actions/GitLab CI, Docker, Kubernetes, Terraform, Prometheus + Grafana, Datadog** in this stack. The webinar's speaker said Gradle can need "10 lines where Maven needs 100" — that is an illustration, not an exact rule.

### Q3. [Beginner] What is DevOps?

*Source: Video Q1 · Status: **[Verified]***

There is no single official definition — everyone defines it in their own way. The speaker's definition: **DevOps is a practice that brings development, operations, testing (and other teams) together in a collaborative way, using proper processes, tools and techniques, to achieve fast and reliable software releases.** The ultimate purpose is **faster releases with high quality** — that is where the return on investment comes from.

**DevOps practice areas:**

| Area |
|---|
| Source code management |
| Continuous integration |
| Continuous testing |
| Configuration management (incl. Infrastructure as Code) |
| Continuous monitoring |

### Q4. [Beginner] How is DevOps different from Agile?

*Source: Video Q2 · Status: **[Verified]***

| | Agile | DevOps |
|---|---|---|
| What it is | A **methodology** / framework (e.g. **Scrum**) with defined processes and rules | A **practice** (and culture) |
| Scope | Mainly **development** — from development start to development end, in repeatable **sprints** with tasks | **Whole SDLC end to end** — development, testing, release, operations and production support |
| Testing / release / ops | Not covered | Covered |
| Shape | Development must fit the framework | Each organisation defines its own DevOps practices to meet its needs |

They work well together: Agile organises how the team builds; DevOps makes sure what is built is delivered and run quickly and reliably.

### Q5. [Beginner] What is the need for DevOps? Does every company need it?

*Source: Video Q3, Q12 · Status: **[Verified]***

| Benefit | Explanation |
|---|---|
| **Increased deployment frequency** | Traditional companies released 2–4 times a year; today you must respond to market change quickly — every change is a new release |
| **Lower failure rate of new releases** | More releases could mean more risk; DevOps practices reduce it drastically |
| **Shorter lead time between fixes** | Find an issue fast and fix it fast |
| **Faster mean time to recovery** | Continuous monitoring after release finds small issues proactively, before they cause business or reputational damage |

**Does every company need DevOps?** The speaker's view: yes — to survive in the market. Even companies that don't call it "DevOps" usually follow some of its practices.

### Q6. [Beginner] Name some DevOps tools and explain how they work together (if you could choose any tools, which would you pick?)

*Source: Video Q4 · Status: **[Verified]***

This question may also come as: *"You are the DevOps lead and can choose any tools and budget — what would you choose?"*

1. **Git** — distributed version control for the source code.
2. **Maven** — build and compile (most code here is Java); stores artifacts properly.
3. **Nexus** — artifact repository, well integrated with Maven; built artifacts are stored here.
4. **Jenkins** — CI server (open source, many plugins) that ties everything together.
5. **Selenium** — web/functional tests, triggered from Jenkins.
6. **Puppet / Chef / Ansible** — provision servers, deploy the application, keep environments consistent.
7. **Docker** — for microservice apps: containers give a consistent environment through the whole SDLC (it is one approach, not just an alternative).
8. **Monitoring** (e.g. Nagios) after deployment.

### Q7. [Beginner] What function does Git perform in DevOps?

*Source: Video Q5 · Status: **[Verified]***

After planning, developers start coding. Git is used to **store the code in a repository and share it** with colleagues working on the same project. Git is then **integrated with the CI tool**: every time a commit is made, the CI server pulls it, **compiles it, runs tests, applies configuration changes and deploys it** to a test server, where it can be monitored. So Git is the starting point of the automated pipeline.

### Q8. [Beginner] Explain Git's distributed architecture. How is Git different from SVN?

*Source: Video Q6 · Status: **[Verified]***

| | Git | SVN (Subversion) |
|---|---|---|
| Type | **Distributed** version control | **Centralized** (client–server) version control |
| What a developer gets | A **full copy of the entire repository** (all history) on their laptop | Only a **workspace** — the files/branch they need, not the whole repository |
| Working | Commit locally, then **push** to the remote; others **pull** | Commit directly to the central server |
| Offline | Most work (commit, log, diff, branch) works offline | Needs the server for most operations |

In Git there is a remote/central ("origin") repository, but every collaborator clones the whole repo, works and commits locally, then pushes — so the repository exists in **many copies**. That is what "distributed" means.

### Q9. [Beginner] What is a "build" in DevOps, and how is it different from release and deploy?

*Source: Added (not in video — asked in chat) · Status: **[Added - not in video]***

A **build** turns **source code into something that can run or be deployed** — e.g. a JAR/WAR file, an `.exe`, or a Docker image. That output is called an **artifact**.

**Steps of a build:**

| Step | What happens | Example |
|---|---|---|
| 1. Checkout | Get the latest code from Git | `git clone` / `git pull` |
| 2. Dependencies | Download required libraries | Maven `pom.xml`, npm `package.json` |
| 3. Compile | Convert code to machine/bytecode form | `.java` → `.class` |
| 4. Unit tests | Run fast automated tests | JUnit, pytest |
| 5. Package | Bundle everything into one artifact | `app.jar`, `app.war`, Docker image |
| 6. Store | Put the artifact in a repository | Nexus, Artifactory, Docker Hub / ECR |

**Common build tools:**

| Language | Tool | Command |
|---|---|---|
| Java | Maven, Gradle (Ant = old) | `mvn clean package`, `gradle build` |
| JavaScript | npm, yarn | `npm run build` |
| Python | build / pip | `python -m build` |
| .NET | dotnet / MSBuild | `dotnet build` |
| Containers | Docker | `docker build -t app:1.0 .` |

**Where it sits in the pipeline:** Code (Git) → **Build** → Test → Artifact store → Deploy (test/staging) → Deploy (prod) → Monitor. A CI server (Jenkins, GitHub Actions, GitLab CI) runs the build automatically on every commit — that is Continuous Integration.

**Build vs release vs deploy:**

| Term | Meaning |
|---|---|
| **Build** | Create the artifact from code (e.g. `app-1.4.jar`) |
| **Release** | Give a specific build a version and approve it for release (e.g. v1.4) |
| **Deploy** | Install/run that artifact on a server or environment |

**A good build is:** automated (every commit), fast (ideally under ~10 minutes), repeatable (same code → same artifact), versioned (build number for easy rollback), and follows **"build once, deploy many"** — the same artifact goes to test, staging and production; never rebuild per environment.

**Common follow-ups:** *Build failed — what do you do?* Read the logs, find the commit that broke it, fix or revert; fixing a broken build is the team's top priority. *`mvn clean install` vs `mvn clean package`?* `package` creates the JAR in `target/`; `install` also copies it into the local `~/.m2` repository.

```groovy
// Jenkinsfile — build stage
stage('Build') {
  steps {
    sh 'mvn -B clean package'
    archiveArtifacts artifacts: 'target/*.jar'
  }
}
```

> **Interview tip:** Say "build once, deploy many" — interviewers like hearing that the same artifact is promoted through every environment.

### Q10. [Beginner] What is Continuous Integration (CI)?

*Source: Video Q13 · Status: **[Updated]***

CI means **every commit/change is immediately integrated, compiled, built and tested** so you get fast feedback (pass/fail).

**Why "integration":** a developer works on a feature branch and the code compiles fine on their desktop — but does it work with **other developers' code**? CI integrates your change with everyone else's, then builds and tests it.

**Best practice (from Jez Humble's work):** commit to the **trunk / main / master** branch often; the main branch is connected to a CI server (Jenkins, Bamboo) which, **for each commit**, triggers a **build**, then **automated tests**, and optionally a **deployment**.

> **Correction:** the speaker said the book is "Continuous Integration by Jess Humble". The famous book is ***Continuous Delivery*** by **Jez Humble and David Farley** (2010). (A separate book, *Continuous Integration*, is by Paul Duvall.)

### Q11. [Beginner] What is the difference between Continuous Integration, Continuous Delivery and Continuous Deployment?

*Source: Video Q20 (audience question) · Status: **[Wrong in video]***

| Term | Meaning |
|---|---|
| **Continuous Integration** | Each commit triggers a build and tests to get feedback as quickly as possible |
| **Continuous Delivery** | Every successful build produces an artifact (e.g. a JAR) that is automatically deployed to test/staging and tested, so it is **always ready to release**; the release to production is a **business decision / manual approval** |
| **Continuous Deployment** | Goes one step further: every change that passes all automated tests is **deployed to production automatically**, with no manual step |

**Example (webinar):** Netflix-style flow — each commit → CI build → artifact → auto-deploy to a test environment → automated tests → if they pass, promoted to production; if they fail, feedback goes back to the developer.

> **Correction:** in the webinar, "continuous deployment" was described as deploying to a *test* environment, and the Netflix flow (auto-promoted to production) was called "continuous delivery". By the standard definitions it is the reverse: **automatic release to production = continuous deployment**; **always releasable, production release by approval = continuous delivery**.

### Q12. [Beginner] What do you understand by Infrastructure as Code (IaC)?

*Source: Video Q23 · Status: **[Verified]***

IaC means **provisioning and managing environments starting from code**. To create a dev, test or production environment you run code, and the code builds the environment — the infrastructure is stored as code in a central (version-controlled) place.

Definition from the webinar: IaC is **automation of IT operations (build, deploy, manage) by provisioning through code rather than manual processes.**

The speaker noted that DevOps itself grew out of the principles of configuration management and IaC. Tools: Terraform, CloudFormation (provisioning); Ansible, Puppet, Chef (configuration).

### Q13. [Beginner] What is the difference between push and pull configuration management?

*Source: Video Q24 · Status: **[Verified]***

A central server stores the desired configuration of all nodes (what node A, B, C should contain). When a node needs a change:

| | Push | Pull |
|---|---|---|
| How | The **central server pushes** the change to the node | The **node polls** the central server regularly and updates itself |
| Tools | **Ansible** | **Puppet, Chef** (agents check in periodically) |

> **Note:** SaltStack is often listed as pull, but it actually works mainly as **push** (master sends commands to minions over a message bus), with an optional pull mode. Ansible can also pull with `ansible-pull`.

### Q14. [Beginner] What are containers, and how are they different from virtual machines?

*Source: Video Q47 · Status: **[Updated]***

**Virtualization:** split one big physical machine (many CPUs, lots of RAM) into several virtual machines; each VM needs its own CPU, memory, disk and a **full guest operating system**.

**Container:** a runtime environment for an application with **all its dependencies — libraries, binaries, configuration files — bundled into one package**. Containerising removes differences between OS distributions and infrastructure.

**Example:** your host runs Red Hat Linux but an app needs Ubuntu. Without containers you build a separate Ubuntu VM. With containers you just run an **Ubuntu-based container** on the same host — you only need a **container engine** (e.g. Docker) on the host.

| | Container | Virtual machine |
|---|---|---|
| OS | **Shares the host's kernel** | Full guest OS with its own kernel |
| Size | MBs (e.g. ~10–100 MB images) | Hundreds of MB to many GB |
| Start time | Seconds | Minutes |
| Typically runs | One main process/service | Many services |

> **Correction:** the speaker said each container has "its own Linux kernel" and that this works through "a bootloader". That is wrong: containers **share the host kernel** and are isolated with kernel features (**namespaces and cgroups**). Only VMs have their own kernel.

### Q15. [Beginner] What are the DORA metrics?

*Source: Added (not in video) · Status: **[Added - not in video]***

The DORA (DevOps Research and Assessment) metrics are the standard way to **measure DevOps performance** — they match the "need for DevOps" benefits the webinar described:

| Metric | Measures |
|---|---|
| **Deployment frequency** | How often you deploy to production (speed) |
| **Lead time for changes** | Time from commit to running in production (speed) |
| **Change failure rate** | % of deployments that cause a failure (stability) |
| **Time to restore service** (failed deployment recovery time) | How fast you recover from a failure (stability) |

Newer DORA reports also track **rework rate** (unplanned deployments to fix issues).


## Part 2 — Intermediate

### Q16. [Intermediate] In Git, how do you revert a commit that has already been pushed and made public?

*Source: Video Q7 · Status: **[Verified]***

Use **`git revert <commit-hash>`**. Every commit has a hash (a mix of letters and numbers). `git revert` creates a **new commit that undoes the changes** of that commit, then you push it. This is safe for public branches because it does **not rewrite history** (unlike `git reset`, which you should not use on commits others have already pulled).

```bash
git commit -m "commit message"
git push origin main
# later, undo that pushed commit:
git revert 3f2a9c1
git push origin main
```

### Q17. [Intermediate] How do you find the list of files changed in a particular commit?

*Source: Video Q8 · Status: **[Verified]***

Use **`git diff-tree -r <hash>`** (`-r` = recursive; the hash is the commit ID). It shows the changes for that commit. To get **only the file names** — no commit ID, no other details — add `--no-commit-id --name-only`. (`git show --name-only <hash>` also works.)

```bash
git diff-tree -r 3f2a9c1
git diff-tree --no-commit-id --name-only -r 3f2a9c1
```

### Q18. [Intermediate] How do you squash the last N commits into a single commit? Can it be undone?

*Source: Video Q9, Q11 (audience question) · Status: **[Verified]***

**Squashing** = combining several commits into one. Traditional version control systems don't let you change history; Git does.

**Example:** you made 4 commits that should have been one (e.g. to share one commit with someone). Run **`git reset --soft HEAD~N`** — `HEAD` is the latest commit, `~N` means the last N commits (e.g. `HEAD~4` = last 4). Your changes stay staged; then run `git commit` with a new message. The new single commit contains all files from the 4 commits.

To **keep the old commit messages**, build the new message from them with `git log --format=%B --reverse HEAD..HEAD@{1}` (shown below). Interactive rebase (`git rebase -i HEAD~4`, mark commits as `squash`) is another common way.

**Audience question — can a squash be reversed / can you go back to an older commit?** Yes: you can revert or move to any earlier commit using its hash, and right after a squash you can return to the old commits with `git reflog` + `git reset`.

> Only squash commits that are **not yet pushed/shared**, or you will rewrite shared history.

```bash
git reset --soft HEAD~4
git commit -m "One combined commit"

# keep the old messages:
git reset --soft HEAD~4
git commit --edit -m "$(git log --format=%B --reverse HEAD..HEAD@{1})"

# alternative
git rebase -i HEAD~4
```

### Q19. [Intermediate] Can two people collaborate in Git without pushing to a remote repository?

*Source: Video Q10 (audience question) · Status: **[Verified]***

To share changes you must push or pull **somewhere**. Without the central origin you can push/pull directly to/from a **colleague's repository** (added as another remote), or exchange `git bundle` / patch files. It is possible but tricky and can make things messy — **the best way is to push to a shared remote repository**.

### Q20. [Intermediate] What is git bisect?

*Source: Video Q18 (audience question) · Status: **[Verified]***

`git bisect` uses a **binary search** through your commit history to **find which commit introduced a bug**. You mark one commit as *bad* and an older one as *good*; Git checks out the middle commit, you test and mark it, and it keeps halving until it finds the first bad commit.

> **Correction:** in the transcript this was "by set domains" — it is **`git bisect`**.

```bash
git bisect start
git bisect bad                 # current version has the bug
git bisect good v1.2           # this version was fine
# test each commit Git checks out, then:
git bisect good   # or: git bisect bad
git bisect reset
```

### Q21. [Intermediate] Is a nightly build part of Continuous Integration?

*Source: Video Q19 (audience question) · Status: **[Verified]***

**No.** Continuous integration means **each commit triggers a build** (and tests). Jez Humble's work clearly says nightly builds are not CI. Almost all organisations follow those principles, and the speaker agrees: the answer is **no**.

### Q22. [Intermediate] Mention some commonly used Jenkins plugins.

*Source: Video Q14 · Status: **[Updated]***

Jenkins is just a shell without plugins — you need plugins to do real work.

| Plugin | Use |
|---|---|
| **Git** (or Subversion) plugin | Connect to source control and watch for changes — essential |
| **SSH** plugin | Log in to remote machines, run commands, copy files |
| **Build Pipeline** plugin | Upstream/downstream job dependencies; view build → deploy to staging → production |
| **Email Extension (email-ext)** | Send notifications with build results |
| **HTML Publisher** | Publish HTML reports |
| **Multi-slave config** plugin | Let admins configure many agents |
| **Parameterized Trigger** | Trigger builds with parameters |
| Chef / **AWS** / **Docker** plugins | Provisioning, cloud, container builds |
| Environment / release **dashboards** | Overview views |
| **Job DSL** | Define jobs as code — "Jenkins infrastructure as code" |

> **Update:** today the standard is **Pipeline** (`Jenkinsfile`, "pipeline as code") with the **Pipeline / Blue Ocean / Pipeline Stage View** views, rather than the old *Build Pipeline* plugin. "Slave" is now called **agent** and "master" **controller**. Configuration as Code (**JCasC**) is used to configure Jenkins itself.

### Q23. [Intermediate] Explain the Jenkins distributed architecture. Why is it needed?

*Source: Video Q15 · Status: **[Updated]***

Jenkins has a **controller (master)** that holds all job configuration, and **agents (slaves/nodes)** that run the jobs.

**Why:** you may need to build or deploy the same code on a Linux box, a Windows box, or a different Linux distribution. Instead of logging in manually, install a Jenkins agent on each of those nodes and run jobs there. Each environment can be its own set of agents. One controller is not enough at scale — add as many agents as you need (it's open source, no per-agent cost). It also spreads the load.

> **Update:** Jenkins renamed **master → controller** and **slave → agent**. Agents are often created on demand (Docker or Kubernetes agents).

### Q24. [Intermediate] How will you secure Jenkins?

*Source: Video Q16 · Status: **[Updated]***

| Practice | Detail |
|---|---|
| Turn on **global security** | Block anonymous users |
| Integrate with the **company directory** | Active Directory / LDAP (or SSO) |
| Enable **Project-based Matrix Authorization** | Choose who can access which project |
| Automate rights | Set rights/privileges with a custom version-controlled script |
| Limit **physical access** to Jenkins data | Only the Jenkins user can access the data folder (`JENKINS_HOME`, `jobs/`) |
| **Run security audits periodically** | Check who has access and what changed (manually or with a script) |

Modern additions: keep Jenkins and plugins **updated**, store secrets in the **Credentials** store, don't run builds on the controller, use HTTPS.

> **Correction:** "project metrics" in the transcript is **Project-based Matrix Authorization Strategy**.

### Q25. [Intermediate] How can you create a backup and copy files in Jenkins (or migrate Jenkins)?

*Source: Video Q17 · Status: **[Updated]***

All jobs are stored in the **`jobs` folder** inside `JENKINS_HOME`. Take a **copy of the jobs folder** to back up jobs, or copy/clone it to another machine to **migrate** Jenkins to a new instance. When you rename a job, make sure its folder is renamed too.

> **Update:** for a full backup copy the whole **`JENKINS_HOME`** (config files, `jobs/`, `plugins/`, `secrets/`, `users/`), or use a backup plugin such as ThinBackup, and keep configuration as code (JCasC + Job DSL / Jenkinsfiles in Git).

### Q26. [Intermediate] What is a Jenkinsfile (pipeline as code)?

*Source: Added (not in video) · Status: **[Added - not in video]***

A **Jenkinsfile** is a text file kept in the project's Git repository that **defines the CI/CD pipeline as code** — stages such as checkout, build, test, deploy. It is versioned and reviewed like any other code. Two syntaxes: **declarative** (simpler, recommended) and **scripted** (Groovy).

```groovy
pipeline {
  agent any
  stages {
    stage('Build')  { steps { sh 'mvn -B clean package' } }
    stage('Test')   { steps { sh 'mvn test' } }
    stage('Deploy') { steps { sh 'ansible-playbook deploy.yml' } }
  }
  post { failure { mail to: 'team@example.com', subject: 'Build failed', body: "${env.BUILD_URL}" } }
}
```

### Q27. [Intermediate] What is the difference between git merge and git rebase?

*Source: Added (not in video) · Status: **[Added - not in video]***

| `git merge` | `git rebase` |
|---|---|
| Joins two branches with a **merge commit** | **Re-applies** your commits on top of another branch |
| Keeps the full, true history | Makes a **clean, linear** history |
| Safe on shared branches | **Rewrites history** — don't rebase commits others already pulled |

### Q28. [Intermediate] What Git branching strategies are common?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Strategy | Idea |
|---|---|
| **Trunk-based development** | Everyone merges small changes into `main` at least daily; short-lived branches; best fit for CI/CD (matches the webinar's "commit to trunk" advice) |
| **GitHub Flow** | Branch from `main` → pull request → review + CI → merge → deploy |
| **GitFlow** | `develop`, `feature/*`, `release/*`, `hotfix/*` branches; suits scheduled releases, heavier |

### Q29. [Intermediate] Explain the components (phases) of configuration management.

*Source: Video Q21 · Status: **[Updated]***

Configuration management means managing the **configuration information of each resource/asset** (e.g. a server) properly.

| Phase | Meaning |
|---|---|
| **Configuration identification** | Identify each item's configuration — CPUs, memory, installed packages, config files, purpose. Traditionally stored in a **CMDB** (Configuration Management Database). Tools like Chef, Puppet, Ansible now collect much of this automatically into a central server |
| **Change control / management** | Every change is deployed properly and **rolled back** if it fails |
| **Configuration status accounting** | Reports whether each configuration item is working properly |
| **Configuration audit** | Verifies the documentation matches the actual product |

This is the theory; real tools work a bit differently.

> **Correction:** "CMDD" → **CMDB**; "Puppet and Split" → **Puppet and Chef**.

### Q30. [Intermediate] What is the difference between asset management and configuration management?

*Source: Video Q22 · Status: **[Verified]***

| Asset management | Configuration management |
|---|---|
| About **money and logistics** — cost, ownership, purchasing/leasing, licensing, maintenance | About **operations** (ITIL-based) — how items are configured and relate, for troubleshooting |
| Finance perspective | Deployment and operations perspective; life cycle from deploy to retirement |

### Q31. [Intermediate] How does Puppet work?

*Source: Video Q25 · Status: **[Updated]***

Puppet has a **server (master)** — the central store of configuration for all nodes — and **agents (slaves)** installed on the managed nodes (web, app, DB servers).

1. The agent connects to the server over **SSL** (HTTPS, port 8140).
2. The agent sends its **facts** — CPU, memory, installed packages and much more.
3. The server compiles a **catalog** — the packages and configuration that node should have — and sends it to the agent.
4. The agent compares the catalog with its current state; if something differs (e.g. one line in a config file), it **makes the change**.
5. The agent **reports back** the result, visible in the Puppet dashboard.

> **Update:** Puppet now uses the terms **server / agent** instead of master / slave. Agents pull the catalog on a schedule (every 30 minutes by default).

### Q32. [Intermediate] What are modules and manifests in Puppet?

*Source: Video Q26 · Status: **[Verified]***

- **Manifest:** a file of Puppet code (**`.pp` extension**, Puppet's own language) describing what to do on a node — e.g. install Apache.
- **Module:** a **collection of manifests plus data** (facts, files, templates) in a **fixed directory structure**. E.g. manifests to install Apache, MariaDB and Tomcat combined into one reusable module. Modules organise code well and let you choose which manifests to use.

**Puppet Forge** (forge.puppet.com) is the community site where people share modules — use an existing one instead of writing your own.

```ruby
node 'host2' {
  class { 'apache': }
  apache::vhost { 'example.com':
    port    => 80,
    docroot => '/var/www/html',
  }
}
```

### Q33. [Intermediate] Explain the Chef architecture.

*Source: Video Q27 · Status: **[Updated]***

| Part | Role |
|---|---|
| **Chef Server** | Central store of all infrastructure configuration (like the Puppet server) |
| **Chef Node** | A managed server (running Apache, your app…), runs **chef-client** |
| **Chef Workstation** | Your desktop/VM where you write and test code and run commands; has a local Chef repo and the **knife** tool |

- A **cookbook** stores configuration (recipes, templates, files) written in **Chef's Ruby-based DSL** — which packages to install, which services to start.
- Upload it from the workstation with **`knife upload`** / `knife cookbook upload`.
- Test it first on the workstation (**ChefSpec**, **Test Kitchen**, **InSpec**).
- **chef-client** on each node gets its configuration from the server and **converges** the node to the defined state. chef-client and knife talk to the server through its API; knife can also reach nodes over SSH (e.g. bootstrap).

> **Correction:** the speaker said the "Chef server pushes the information to the nodes". By default it is **pull**: **chef-client on the node pulls** its configuration from the server. Also "Chef inspect" → **InSpec / ChefSpec**; "kitchen" → **Test Kitchen**.

### Q34. [Intermediate] Write a Chef recipe to install httpd and copy index.html to the default document root.

*Source: Video Q28 · Status: **[Verified]***

**Recipe vs cookbook:** a **recipe** (like a Puppet *manifest*) contains the resources to bring a server to a state; a **cookbook** (like a Puppet *module*) combines recipes with templates, attributes and files.

- `package 'httpd'` — a predefined **resource**; installs httpd.
- `service 'httpd'` — a resource to enable/start/stop a service; `do … end` is like opening/closing brackets; `action [:enable, :start]`.
- `file` — writes `/var/www/html/index.html` with content "Welcome to Apache in Chef".

```ruby
package 'httpd'

service 'httpd' do
  action [:enable, :start]
end

file '/var/www/html/index.html' do
  content '<html>Welcome to Apache in Chef</html>'
end
```

### Q35. [Intermediate] What happens when you don't specify a resource's action in Chef? Is install the default action for package?

*Source: Video Q29, Q38 (audience question) · Status: **[Updated]***

Each resource has a **default action**, used when you don't write one. Both snippets below do the same thing — create `settings.ini` with "greeting = hello world" — because **`:create` is the default action for `file`**.

**Is install the default for `package`?** Yes — `:install` is the default action of the `package` resource.

> **Correction:** the speaker said for `service` "action start is default". In Chef the `service` resource's default action is **`:nothing`** — you must specify `:start` / `:enable` explicitly.

```ruby
file 'C:\Users\Administrator\chef-repo\settings.ini' do
  content 'greeting=hello world'
end

file 'C:\Users\Administrator\chef-repo\settings.ini' do
  action :create
  content 'greeting=hello world'
end
```

### Q36. [Intermediate] Are these two Chef recipes the same (package before service vs service before package)?

*Source: Video Q30 · Status: **[Verified]***

**No.** Chef applies resources **in order, top to bottom**. Recipe 1 installs the httpd package, then enables/starts the service — correct. Recipe 2 tries to configure/start the service first, then installs the package — wrong, it fails because the service doesn't exist yet.

```ruby
# Recipe 1 (correct)
package 'httpd'
service 'httpd' do
  action [:enable, :start]
end

# Recipe 2 (wrong order)
service 'httpd' do
  action [:enable, :start]
end
package 'httpd'
```

### Q37. [Intermediate] Is Ansible a push-based or pull-based CM tool, and how does it work?

*Source: Video Q31, Q34 (audience question) · Status: **[Updated]***

**Push.** You keep your **playbooks** (version-controlled) on an Ansible control server and run Ansible commands to push changes to the nodes. By default it connects over **SSH**.

Famous interview point: there is **no Ansible agent** on the managed nodes — only Ansible on the control node. If the server can SSH to a box and run commands, it can manage it; you just list the hosts in the **inventory**.

**Audience question — does Ansible only push?** The speaker answered "push" because that is what interviewers expect and how most people use it.

> **Update:** Ansible also supports pull mode with the built-in **`ansible-pull`** command (each node pulls a Git repo and runs the playbook locally). So the accurate answer is: "**push by default; pull is possible with ansible-pull**."

### Q38. [Intermediate] You have 50 Linux servers reachable by SSH and must install an application on all of them. How?

*Source: Video Q32 · Status: **[Verified]***

Use **Ansible**: list the 50 hosts in the inventory, write a **small playbook** that installs the app (e.g. Apache/httpd), and run it once. Ansible connects over SSH, installs the package on all hosts and reports the status. (Ansible *playbooks* ≈ Chef *cookbooks*.)

```yaml
- hosts: all
  become: true
  tasks:
    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present
```

### Q39. [Intermediate] Explain the Ansible architecture.

*Source: Video Q33 · Status: **[Verified]***

- **Inventory** — the hosts being managed (UAT, dev or production servers).
- **Playbook** — your code (like a Chef cookbook); it calls predefined **modules**, and uses **APIs** and **plugins**.
- **Ansible automation engine** — runs a playbook against an inventory (e.g. "install Apache" on the UAT group).
- **CMDB** — can be connected for configuration information about the hosts.

### Q40. [Intermediate] What is the difference between Chef/Ansible/Puppet and Docker?

*Source: Video Q35 · Status: **[Updated]***

**Chef, Ansible, Puppet = configuration management tools.**

**Speaker's real example:** he managed dev, UAT and production, each with 10 servers in different roles (web, backend, DB, redundant clusters). Deployments succeeded, but after start-up things failed in UAT — because environments were **not identical**: someone had changed an Apache file, a Windows registry entry, or a DB memory parameter, and the change was never recorded.

**Fix:** make every change through code — Ansible playbooks, Chef cookbooks, Puppet modules/manifests — stored in version control, and apply it to all environments so they match exactly. Then deployments don't fail because of configuration drift.

**Docker** packages an application with its dependencies into **containers** — a lightweight form of OS-level virtualisation. It gives the same runtime everywhere.

> **Correction:** the speaker said Docker is "used for virtualization". More precisely, Docker is **containerization** (OS-level, shares the host kernel), not hardware virtualization like VMs.

### Q41. [Intermediate] Why is continuous monitoring necessary?

*Source: Video Q40 · Status: **[Verified]***

Continuous monitoring allows **timely identification of problems and weaknesses** in deployed software. It **reduces costs** because issues are found before an incident causes financial or reputational damage — it is **proactive**, not reactive. Solutions cover continuous auditing, monitoring and transaction inspection.

### Q42. [Intermediate] Write a Dockerfile to create a MongoDB image.

*Source: Video Q49 · Status: **[Updated]***

A **Dockerfile** stores all the instructions to build an image; containers are started from that image.

- **`FROM`** — the **base image** (Ubuntu, Red Hat, **Alpine**, Windows…), pulled from **Docker Hub** (public registry).
- **`MAINTAINER`** — author of the image (deprecated, see below).
- **`RUN`** — run commands while building: `apt-get update`, add the MongoDB repository key, add the repo to `/etc/apt/sources.list.d/mongodb.list`, install MongoDB, `mkdir -p /data/db`.
- **`EXPOSE 27017`** — documents the port MongoDB uses; publish it to the host with `-p 27017:27017` when running.
- **`ENTRYPOINT` / `CMD`** — the process to run: `/usr/bin/mongod --port 27017`.

Inside the running container (`docker exec`), you will see essentially **only the mongod process** — that's why containers are lightweight.

> **Updates:** `MAINTAINER` is **deprecated** — use `LABEL org.opencontainers.image.authors="..."`. The old `mongodb-10gen` packages and repo URL are obsolete; in practice use the **official `mongo` image** (`FROM mongo:8`). Note: `EXPOSE` alone does not open the port to the host — `-p` does.

```dockerfile
# Webinar style (updated where needed)
FROM ubuntu:24.04
LABEL org.opencontainers.image.authors="you@example.com"
RUN apt-get update && apt-get install -y gnupg curl \
 && curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg \
 && echo "deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" > /etc/apt/sources.list.d/mongodb-org-8.0.list \
 && apt-get update && apt-get install -y mongodb-org \
 && mkdir -p /data/db
EXPOSE 27017
ENTRYPOINT ["/usr/bin/mongod", "--bind_ip_all", "--port", "27017"]

# Simplest today:
# FROM mongo:8
# docker run -d -p 27017:27017 my-mongo
```

### Q43. [Intermediate] What is Docker Compose?

*Source: Video Q51 · Status: **[Updated]***

A Dockerfile describes **one image/container**. **Docker Compose** lets you define and run **multiple containers together** in one **YAML** file — e.g. a web app container, a Postgres database container and a Redis cache container — and start all three with **one command**.

> **Update:** Compose v2 is now a Docker CLI plugin: use **`docker compose up`** (with a space). The old standalone `docker-compose` (v1) is retired. The file is usually `compose.yaml`, and the top-level `version:` key is no longer needed.

```yaml
# compose.yaml
services:
  web:
    build: .
    ports: ["8080:80"]
    depends_on: [db, cache]
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: example
  cache:
    image: redis:7

# docker compose up -d
```

### Q44. [Intermediate] What is Terraform, and how does it work (plan, apply, state, modules)?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Terraform** is a declarative **Infrastructure as Code** tool: you describe the **desired infrastructure** (VMs, networks, buckets, Kubernetes clusters) in **HCL** files, and Terraform creates or changes the real resources through **providers** (AWS, Azure, GCP, Kubernetes…).

| Step / idea | What it does |
|---|---|
| `terraform init` | Downloads providers and modules |
| `terraform plan` | Shows **what will change** before anything happens |
| `terraform apply` | Makes the changes |
| `terraform destroy` | Removes everything it manages |
| **State file** | Maps your code to the real resources; keep it in a **remote backend** (S3, Terraform Cloud) with **locking** — never edit it by hand or commit it with secrets |
| **Modules** | Reusable building blocks (e.g. one "vpc" module for every environment) |

**Terraform vs Ansible:** Terraform **provisions** infrastructure (creates servers); Ansible **configures** what runs on them (packages, files, services). Many teams use both.

> **Update:** since Aug 2023, new Terraform versions use the **Business Source License (BSL)** — source-available, not open source. **OpenTofu** is the open-source, drop-in fork under the Linux Foundation. HashiCorp is now owned by **IBM** (deal closed Feb 2025).

```hcl
# main.tf
provider "aws" { region = "us-east-1" }

resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"   # example AMI id
  instance_type = "t3.micro"
  tags = { Name = "web-server" }
}
```

### Q45. [Intermediate] Explain the main Kubernetes objects — Pod, Deployment, Service, ConfigMap, Secret — and Helm.

*Source: Added (not in video) · Status: **[Added - not in video]***

| Object | What it is |
|---|---|
| **Pod** | Smallest unit — one or more containers sharing network and storage |
| **Deployment** | Keeps **N replicas** of a Pod running, does **rolling updates** and **rollbacks** |
| **Service** | A **stable name/IP** that load-balances to Pods (ClusterIP, NodePort, LoadBalancer) |
| **Ingress** | HTTP routing from outside into Services |
| **ConfigMap / Secret** | Configuration and sensitive values injected into Pods (Secrets are only base64 — protect them with RBAC/encryption) |
| **Namespace** | Separates teams or environments in one cluster |

**Helm** is the **package manager for Kubernetes**: a **chart** bundles all the YAML for an app with variables (`values.yaml`), so you install or upgrade it with one command (`helm upgrade --install`).

**Debugging a broken Pod:** `kubectl get pods` (status: CrashLoopBackOff, ImagePullBackOff, Pending) → `kubectl describe pod` (events) → `kubectl logs` (app errors).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: web
          image: myrepo/web:1.4.2
          ports: [{ containerPort: 8080 }]
```

### Q46. [Intermediate] Docker in depth — what are image layers, multi-stage builds, and CMD vs ENTRYPOINT?

*Source: Added (not in video) · Status: **[Added - not in video]***

- **Layers:** each Dockerfile instruction creates a **read-only layer** that is **cached**. Put rarely-changing steps (install dependencies) **before** often-changing ones (copy source) so rebuilds are fast.
- **Multi-stage build:** compile in a big "builder" image, then **copy only the result** into a small runtime image → smaller, safer images with no compilers or source code.
- **CMD vs ENTRYPOINT:** `ENTRYPOINT` is the **fixed program** the container runs; `CMD` gives **default arguments** (or the default command) that `docker run … <args>` can override.
- **Good practice:** small base images (alpine, distroless, slim), run as a **non-root user**, `.dockerignore`, pin versions, scan images (Trivy), never bake secrets into images.

```dockerfile
# Multi-stage build for a Java app
FROM maven:3-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B package -DskipTests

FROM eclipse-temurin:21-jre-alpine
RUN adduser -D app
USER app
COPY --from=build /src/target/app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### Q47. [Intermediate] What cloud basics should a DevOps engineer know (AWS example)?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Area | AWS service | Know this |
|---|---|---|
| Compute | **EC2**, Lambda | VMs vs serverless functions; auto scaling |
| Storage | **S3**, EBS | Object storage vs disks; S3 for artifacts, backups, Terraform state |
| Identity | **IAM** | Users, roles, policies; **least privilege**; use roles, not long-lived keys |
| Network | **VPC**, subnets, security groups | Public vs private subnets; firewall rules |
| Containers | **EKS**, ECS, ECR | Managed Kubernetes, container service, image registry |
| Monitoring | CloudWatch | Metrics, logs, alarms |

**Where CI/CD fits:** the pipeline builds an image, pushes it to **ECR**, and deploys to **EKS/ECS** — with infrastructure created by **Terraform/CloudFormation**. Azure and GCP have the same building blocks under other names.

### Q48. [Intermediate] What is an artifact repository, and why do we use one?

*Source: Added (not in video) · Status: **[Added - not in video]***

An **artifact repository** stores the **versioned outputs of builds** — JAR/WAR files, npm/pip packages, Helm charts and **Docker images**. Examples: **Nexus**, **JFrog Artifactory**, and container registries (**Docker Hub, Amazon ECR, GitHub Container Registry**).

**Why:**

- **Build once, deploy many** — dev, QA and prod deploy the **same tested artifact**, never a rebuild.
- **Traceability and rollback** — every version is kept; redeploy an older one in seconds.
- **Dependency proxy/cache** — faster, more reliable builds even if Maven Central or npm is slow.
- **Security** — scan artifacts, control who can publish.

### Q49. [Intermediate] What are the three pillars of observability (logs, metrics, traces)?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Monitoring** tells you **that** something is wrong; **observability** helps you find **why**, from the data the system produces.

| Pillar | What it is | Tools |
|---|---|---|
| **Metrics** | Numbers over time — CPU, latency, error rate, requests/sec | Prometheus, Grafana, CloudWatch |
| **Logs** | Timestamped event records from apps and systems | ELK (Elasticsearch, Logstash, Kibana), Loki |
| **Traces** | The path of **one request across many microservices**, with timing per hop | Jaeger, Grafana Tempo |

**OpenTelemetry** is the vendor-neutral standard (SDKs + collector) to produce and ship all three.

### Q50. [Intermediate] How do you manage secrets in DevOps?

*Source: Added (not in video) · Status: **[Added - not in video]***

- **Never put secrets in Git** — not in code, Dockerfiles or Terraform files. Use **secret scanning** (e.g. GitHub secret scanning, gitleaks) to catch leaks; a leaked key must be **rotated**, not just deleted.
- Store them in a **central secret manager**: **HashiCorp Vault**, **AWS Secrets Manager**, **Azure Key Vault**, GCP Secret Manager.
- In CI/CD use the tool's **credentials store** (Jenkins Credentials, GitHub Actions secrets) — values are masked in logs.
- Prefer **short-lived, automatically issued credentials** (IAM roles, OIDC from CI to cloud, Vault dynamic secrets) over long-lived keys.
- In Kubernetes use Secrets with RBAC and encryption at rest, or sync from a vault (External Secrets Operator, Sealed Secrets).


## Part 3 — Advanced

### Q51. [Advanced] Can a Puppet module be deployed directly on a Puppet agent?

*Source: Video Q36 (audience question) · Status: **[Verified]***

**Yes.** Every module should have a class; the main (default) class has the same name as the module. You can apply that module/class directly to an agent — e.g. assign it to the node, or run it locally with `puppet apply`.

### Q52. [Advanced] For provisioning infrastructure on a cloud, which is better — Puppet or Chef?

*Source: Video Q37 (audience question) · Status: **[Updated]***

Both are equally powerful; it depends on the team's experience and interest (licensing costs are similar). The speaker's view: **Puppet** was common with **OpenStack**, and **Chef** was the default on **AWS** because **AWS OpsWorks** was tightly integrated with Chef — but either works.

> **Update:** **AWS OpsWorks for Chef Automate reached end of life on 5 May 2024**, and **OpsWorks Stacks on 26 May 2024** — so that reason no longer applies. Today cloud provisioning is usually done with **Terraform / OpenTofu, CloudFormation or Pulumi**, and Puppet/Chef/Ansible configure the servers afterwards.

### Q53. [Advanced] Which is better — push or pull configuration management?

*Source: Video Q39 (audience question) · Status: **[Verified]***

**It depends on the case.** **Push** suits **one-time or on-demand** work, such as provisioning servers. **Pull** suits servers that are already running in an environment and must **keep receiving updates** continuously (agents check in and correct drift).

### Q54. [Advanced] How does Nagios work?

*Source: Video Q41 · Status: **[Verified]***

**Nagios** is an open-source monitoring tool with a **central Nagios server** that monitors your applications and servers. The base install contains almost nothing — **everything is done by plugins** (one for CPU, one for disk space, etc.). The server has a **scheduler** that runs plugins on a recurring basis.

**Flow:**

1. Nagios (scheduler) **executes a plugin**.
2. The plugin **checks the status** (local or on a remote host) and gets the result.
3. The plugin **sends the result to Nagios** to process.
4. Nagios **shows it in the web GUI** and **notifies admins** (email/SMS).

For remote hosts you need an extra agent — see NRPE.

If you haven't worked with Nagios, the speaker suggests the short answer: "install the Nagios server with the right plugins; plugins report CPU, memory etc. to the web UI; to monitor remote hosts install the remote plugin executor."

### Q55. [Advanced] What is NRPE (Nagios Remote Plugin Executor)?

*Source: Video Q42 · Status: **[Updated]***

To monitor **remote** Linux/Unix hosts, install **NRPE** on the remote host. The **Nagios server** runs the **`check_nrpe`** plugin, which connects (over **SSL/TLS**) to the NRPE daemon on the remote host. NRPE runs local plugins there — `check_disk`, `check_load`, `check_http`, `check_ftp`… — and returns the results, which Nagios shows in the web interface.

> **Correction:** the speaker reversed the sides at one point — **NRPE runs on the remote host**; **`check_nrpe` runs on the Nagios server**.
>
> **Update:** **NRPE is deprecated** (no new features since 4.0.1); Nagios recommends **NCPA** (Nagios Cross-Platform Agent) for modern systems.

### Q56. [Advanced] When does Nagios check for external commands?

*Source: Video Q43 · Status: **[Verified]***

Nagios checks for external commands:

1. **At regular intervals** set by the **`command_check_interval`** option in the main configuration file (`nagios.cfg`).
2. **Immediately after event handlers are executed** — so it can act at once even if an event handler submits commands to Nagios.

### Q57. [Advanced] What is the difference between active and passive checks in Nagios?

*Source: Video Q44 · Status: **[Verified]***

| Active checks | Passive checks |
|---|---|
| **Initiated by Nagios** | **Performed by an external application/process**, which submits results to Nagios |
| Run on a **regular schedule** | Not tied to a schedule — sent when something happens |
| Normal checks | Useful for **asynchronous** services that can't be polled well, and hosts **behind a firewall** that Nagios can't reach |

### Q58. [Advanced] What is flapping, and how does Nagios detect it?

*Source: Video Q45 · Status: **[Verified]***

**Flapping** happens when a host or service **changes state too often** (red → green → red …), creating many confusing alerts.

**How Nagios detects it:**

1. It stores the results of the **last 21 checks** for the host/service.
2. It analyses those state transitions to calculate a **percent state change**.
3. The host/service **starts flapping** when this percentage first **goes above the high flap threshold**.
4. It **stops flapping** when the percentage **goes below the low flap threshold**.

While flapping, Nagios suppresses notifications for it.

### Q59. [Advanced] Which is better — Nagios or Splunk?

*Source: Video Q46 (audience question) · Status: **[Updated]***

Speaker's view: Nagios is widely used with lots of support, but it is **complicated to install and manage** and needs expertise; **Splunk is easier**. Nagios is popular because it has been there from the beginning (and was used in many OpenStack setups).

> **Note:** they solve different problems — **Nagios** checks whether hosts/services are up (availability monitoring); **Splunk** collects and searches **logs/machine data** (paid). Modern stacks often use **Prometheus + Grafana**, Zabbix, Datadog or the ELK/OpenSearch stack.

### Q60. [Advanced] A large application is broken into microservices, each with its own dependencies. Would you run them in containers or virtual machines?

*Source: Video Q48 · Status: **[Verified]***

**Containers.** With VMs you would need a separate VM for every microservice — lots of CPU and many GB of memory. Containers are **lightweight**: each runs only its one service, with its own dependencies, on shared hardware — even a laptop can run a container per microservice.

### Q61. [Advanced] Explain how Docker is used across the SDLC (consistent environments).

*Source: Video Q50 · Status: **[Verified]***

1. Your code (e.g. an httpd web app) and a **Dockerfile** live in **Git**.
2. The Dockerfile: `FROM ubuntu`, `RUN apt-get update && apt-get install …`, `COPY` your code into the image, start the service.
3. **Jenkins** builds the image after each commit and starts a **test container**; run tests against it (e.g. **Selenium**).
4. The **same Dockerfile/image** is used to start **staging and production** containers.

Because the source is the same everywhere, the environment is **consistent** — "works on my machine" problems disappear. Images come from / are pushed to **Docker Hub** or a private registry.

### Q62. [Advanced] For a LAMP stack, should you use Chef/Puppet or Docker? If you use Docker, why still need tools like Chef/Puppet?

*Source: Video Q52, Q53 (audience questions) · Status: **[Verified]***

**Both work.** LAMP = Linux, Apache (or Nginx), MySQL, PHP.

- **Chef/Puppet:** write a cookbook/manifest that installs all the packages and run it on the node.
- **Docker:** build a LAMP image (or use one from Docker Hub), push it, and teams pull it and run containers — lightweight.

**When CM tools fit better:** not every app suits containers — you may already have dedicated (physical/virtual) servers for Apache, MySQL and PHP; then use Puppet/Chef to manage their packages and configuration.

**Why still use CM tools with Docker?** The container itself needs little CM, but the **host machines** must be provisioned and prepared — Docker engine installed, prerequisites like Git, users, security settings. Chef/Puppet/Ansible do that. **Together they give the best results** at enterprise scale — each has its own purpose.

### Q63. [Advanced] Was DevOps introduced to facilitate microservice architecture?

*Source: Video Q54 (audience question) · Status: **[Verified]***

**Not only for that.** DevOps came up together with configuration management and Infrastructure as Code ideas. It is needed for **any architecture** (including existing service-oriented architectures) for agility and release quality. But for **microservices it is practically mandatory** — you can't run many independently deployed services without DevOps practices.

### Q64. [Advanced] What is Kubernetes and why is it used with Docker?

*Source: Added (not in video) · Status: **[Added - not in video]***

Docker runs containers on one host; **Kubernetes orchestrates containers across a cluster** of machines. It handles **scheduling** (where each container runs), **scaling**, **self-healing** (restarts failed containers), **rolling updates/rollbacks**, **service discovery and load balancing**, and config/secrets. Basic objects: **Pod, Deployment, Service, ConfigMap, Secret, Ingress**. Managed versions: EKS, AKS, GKE.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: web}
spec:
  replicas: 3
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports: [{containerPort: 80}]
```

### Q65. [Advanced] What are Prometheus and Grafana (modern monitoring / observability)?

*Source: Added (not in video) · Status: **[Added - not in video]***

- **Prometheus** — open-source monitoring system that **pulls (scrapes) time-series metrics** from targets, stores them, lets you query with **PromQL**, and sends alerts via **Alertmanager**.
- **Grafana** — **dashboards and visualisation** for Prometheus and many other data sources.
- **Observability** = **metrics + logs + traces** (e.g. Prometheus, Loki/ELK, Jaeger/Tempo, OpenTelemetry). This is the modern successor to the Nagios-style checks in the webinar.

### Q66. [Advanced] What is DevSecOps / shift-left security?

*Source: Added (not in video) · Status: **[Added - not in video]***

**DevSecOps** adds **security to every stage** of the DevOps pipeline instead of checking only at the end ("**shift left**" = test earlier). Typical pipeline checks: **SAST** (code scanning, e.g. SonarQube), **dependency/SCA** scanning, **container image scanning** (e.g. Trivy), **IaC scanning** (e.g. Checkov), **secret scanning**, and **DAST** on running apps. Secrets live in a vault (HashiCorp Vault, AWS Secrets Manager), not in code.

### Q67. [Advanced] What are blue-green and canary deployments?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Strategy | How it works | Benefit |
|---|---|---|
| **Blue-green** | Two identical environments; deploy to the idle one (green), test, then **switch all traffic** from blue to green | Instant rollback — switch back |
| **Canary** | Release the new version to a **small % of users/servers first**, watch metrics, then increase gradually | Limits impact of a bad release |
| **Rolling** | Replace instances a few at a time | No extra environment needed |

### Q68. [Advanced] What is GitOps, and how does Argo CD work?

*Source: Added (not in video) · Status: **[Added - not in video]***

**GitOps** uses **Git as the single source of truth** for what should run in production. You change the system **only by changing Git** (pull request → review → merge).

**Argo CD** (a CNCF graduated project, like Flux) runs **inside the Kubernetes cluster**, **watches the Git repo** of manifests/Helm charts, and **continuously reconciles**: if the live cluster differs from Git ("drift"), it syncs it back.

| Push-based CD (classic) | Pull-based GitOps |
|---|---|
| CI server runs `kubectl apply`/`helm` into the cluster | Agent in the cluster pulls from Git |
| CI needs cluster credentials | Cluster credentials never leave the cluster |
| Drift goes unnoticed | Drift detected and fixed |

**Typical split:** Jenkins/GitHub Actions does **CI** (build, test, push image, update the image tag in the GitOps repo); Argo CD does **CD**. **Rollback = `git revert`.** Argo Rollouts adds canary and blue-green.

### Q69. [Advanced] What are SLI, SLO, SLA and error budgets? How do SRE teams handle incidents?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Term | Meaning | Example |
|---|---|---|
| **SLI** (indicator) | A **measured** number about service health | 99.95% of requests succeeded this month |
| **SLO** (objective) | The **target** the team aims for | 99.9% success per 30 days |
| **SLA** (agreement) | A **contract** with customers, with penalties | Refund if below 99.5% |
| **Error budget** | Allowed failure = 100% − SLO | 0.1% ≈ 43 minutes of errors per 30 days |

If the error budget is left, the team **ships faster**; if it is used up, they **slow releases** and fix reliability.

**Incident response:** detect (alerts) → assign an **incident commander** → **mitigate first** (rollback, scale, feature flag off) → communicate status → find the root cause → write a **blameless postmortem** with action items so it doesn't happen again.

### Q70. [Advanced] Scenario: production is down right after a deployment. What do you do?

*Source: Added (not in video) · Status: **[Added - not in video]***

1. **Confirm and scope** — dashboards and alerts: which service, how many users, since when? Does the start match the deploy time?
2. **Restore service first — roll back.** Redeploy the previous artifact (`kubectl rollout undo`, `helm rollback`, switch blue-green back, turn the feature flag off, or `git revert` in GitOps). Don't debug in production while users are down.
3. **Communicate** — tell the team/stakeholders, update the status page.
4. **Investigate** — compare the release diff, read logs and traces, check config/secret/DB migration changes.
5. **Fix forward safely** — fix, add a **test** that catches it, ship through the normal pipeline.
6. **Blameless postmortem** — why did tests/canary not catch it? Add a guard (canary, smoke tests, health checks).

### Q71. [Advanced] Scenario: design a CI/CD pipeline for a microservice application.

*Source: Added (not in video) · Status: **[Added - not in video]***

**Per microservice (own repo or folder, own pipeline):**

1. **Source:** feature branch → **pull request** → review; webhook triggers CI.
2. **CI:** build → **unit tests** → code quality (SonarQube) → dependency + secret scan → build **Docker image** (multi-stage) → **image scan** (Trivy) → push to **registry** with an immutable tag (git SHA / semver).
3. **CD to dev/staging:** update the image tag in the **GitOps repo**; Argo CD deploys; run **integration and smoke tests**.
4. **Production:** manual approval (**continuous delivery**) or automatic (**continuous deployment**) using **canary or blue-green** with automatic rollback on bad metrics.
5. **Operate:** metrics, logs, traces, alerts; **DORA metrics** to measure the pipeline.

**Infrastructure** (clusters, databases) lives in **Terraform**; **secrets** in a vault; the same artifact is promoted through every environment.


## Important sayings

| # | Speaker | Saying |
|---|---|---|
| 1 | Pradeep | "The ultimate purpose of DevOps is to give faster releases with high quality." |
| 2 | Pradeep | "Agile is a methodology; DevOps is a practice." |
| 3 | Pradeep | "Nightly builds are not continuous integration." |
| 4 | Pradeep | "If the interviewer asks this, he is probably expecting 'push' from you." |
| 5 | Pradeep | "Sometimes you may be wiser than the interviewer, but answer exactly what is being asked." |
| 6 | Pradeep | "Chef and Puppet have their own purpose, Docker has its own purpose — combine them." |

## References

| Type | Mentioned | Where |
|---|---|---|
| Tracking / IDE | Jira (Atlassian), Eclipse, IntelliJ IDEA | SDLC tool stack |
| Version control | Git, SVN (Subversion) | Git questions |
| Build / artifacts | Ant, Maven, Gradle, Nexus | Tool stack, tools-together question |
| Testing | Selenium, JUnit | Tool stack |
| CI | Jenkins, Bamboo (Atlassian); plugins: Git, SSH, Build Pipeline, email-ext, HTML Publisher, Parameterized Trigger, Job DSL, Docker, AWS | CI questions |
| Configuration management | Puppet (Puppet Forge), Chef (knife, cookbooks, Test Kitchen), Ansible, SaltStack, CMDB | CM questions |
| Monitoring | Nagios, NRPE, Splunk, Sensu, New Relic | Monitoring questions |
| Containers | Docker, Docker Hub, Docker Compose, MongoDB, Postgres, Redis, Ubuntu/Alpine images | Container questions |
| Cloud / platforms | AWS (OpsWorks), OpenStack | Puppet vs Chef on cloud |
| Book | Continuous Delivery — Jez Humble & David Farley | CI best practice, nightly build |
| Companies / regions | Netflix (many deployments a day); US, UK, Australia, UAE, Singapore, Hong Kong salaries | Intro and CI/CD |
| Frameworks | Agile, Scrum, ITIL | DevOps vs Agile; asset vs CM |
| Added tools | Terraform, OpenTofu, Kubernetes, Helm, Argo CD, Flux, Nexus, Artifactory, ECR, Vault, AWS Secrets Manager, OpenTelemetry, Jaeger, Loki, Trivy, Kaniko | Added questions (not in video) |
| SRE | SLI, SLO, SLA, error budget, incident commander, blameless postmortem | SRE question |

## Validation table

Checked against official documentation on 2 Dec 2026.

| No. | What the video said | Current correct information | Official source | Date checked |
|---|---|---|---|---|
| 1 | Code deployed 30x more often; 50% fewer failures; salaries $100k–120k; survey percentages | Figures from older State of DevOps reports/surveys; not current — check the latest DORA report and salary data before quoting | <https://dora.dev/research/> | 2 Dec 2026 |
| 2 | Book 'Continuous Integration' by 'Jess Humble' | 'Continuous Delivery' by Jez Humble & David Farley (2010); 'Continuous Integration' is by Paul Duvall | <https://continuousdelivery.com/> | 2 Dec 2026 |
| 3 | Netflix flow (auto-promote to production) = continuous delivery; continuous deployment = deploy to test env | Automatic release to production = continuous deployment; always releasable with approval to prod = continuous delivery | <https://continuousdelivery.com/> | 2 Dec 2026 |
| 4 | Jenkins master / slave; Build Pipeline plugin; Multi-slave config plugin | Terms are controller / agent; pipelines are defined in a Jenkinsfile (Pipeline plugin); configure Jenkins with JCasC | <https://www.jenkins.io/doc/book/pipeline/> | 2 Dec 2026 |
| 5 | 'Project metrics' for per-project access | Project-based Matrix Authorization Strategy | <https://www.jenkins.io/doc/book/security/managing-security/> | 2 Dec 2026 |
| 6 | Backup Jenkins = copy the jobs folder | Back up the whole JENKINS_HOME (config, jobs, plugins, secrets, users) or use a backup plugin; keep config as code | <https://www.jenkins.io/doc/book/system-administration/backing-up/> | 2 Dec 2026 |
| 7 | Puppet master / slave | Puppet server / agent; agents pull catalogs over HTTPS (port 8140), every 30 min by default | <https://www.puppet.com/docs/puppet/8/architecture.html> | 2 Dec 2026 |
| 8 | Chef server pushes configuration to the nodes | chef-client on each node pulls its configuration from the Chef Infra Server (pull model) | <https://docs.chef.io/chef_overview/> | 2 Dec 2026 |
| 9 | Chef 'service' resource: action start is default | service resource default action is :nothing (file → :create, package → :install) | <https://docs.chef.io/resources/service/> | 2 Dec 2026 |
| 10 | SaltStack uses pull | Salt works mainly push (master → minions over an event bus); pull mode optional | <https://docs.saltproject.io/en/latest/topics/about_salt_project.html> | 2 Dec 2026 |
| 11 | Ansible only push (speaker had not seen pull) | Push by default; ansible-pull provides pull mode | <https://docs.ansible.com/ansible/latest/cli/ansible-pull.html> | 2 Dec 2026 |
| 12 | Chef is the default choice on AWS because of OpsWorks | OpsWorks for Chef Automate end of life 5 May 2024; OpsWorks Stacks 26 May 2024 | <https://docs.aws.amazon.com/opsworks/latest/userguide/opscm-eol-faqs.html> | 2 Dec 2026 |
| 13 | NRPE is the way to monitor remote hosts | NRPE is deprecated (since 4.0.1); Nagios recommends NCPA for modern systems | <https://support.nagios.com/kb/article/monitoring-linux-using-the-nagios-remote-plugin-executor-nrpe-941.html> | 2 Dec 2026 |
| 14 | Each container has its own Linux kernel; works via a bootloader | Containers share the host kernel and are isolated with namespaces and cgroups; only VMs have their own kernel | <https://docs.docker.com/get-started/docker-overview/> | 2 Dec 2026 |
| 15 | Docker is used for virtualization | Docker is containerization (OS-level), not hardware virtualization | <https://docs.docker.com/get-started/docker-overview/> | 2 Dec 2026 |
| 16 | Dockerfile with MAINTAINER and mongodb-10gen repo | MAINTAINER is deprecated — use LABEL org.opencontainers.image.authors; use current mongodb-org packages or the official mongo image | <https://docs.docker.com/reference/build-checks/maintainer-deprecated/> | 2 Dec 2026 |
| 17 | Install Docker Compose separately (docker-compose) | Compose v2 is a Docker CLI plugin: docker compose up; v1 standalone is retired | <https://docs.docker.com/compose/> | 2 Dec 2026 |
| 18 | OpenStack uses Nagios as the default monitoring tool | OpenStack has no single default monitoring tool; Nagios was common in older deployments (Prometheus-based stacks are common now) | <https://docs.openstack.org/> | 2 Dec 2026 |
| 19 | (not mentioned) Terraform licence | Terraform 1.6+ is under the Business Source License (source-available); OpenTofu is the open-source fork; IBM completed its HashiCorp acquisition on 27 Feb 2025 | <https://spacelift.io/blog/hashicorps-license-change> | 2 Dec 2026 |
| 20 | (not mentioned) GitOps | Argo CD (CNCF graduated, Dec 2022) runs in the cluster and pulls desired state from Git; CI no longer needs cluster credentials | <https://cncf.io/announcements/2022/12/06/the-cloud-native-computing-foundation-announces-argo-has-graduated> | 2 Dec 2026 |

## Key Takeaways

1. **DevOps** = practice + culture joining dev, QA and ops for **fast, high-quality releases**; areas: SCM, CI, continuous testing, CM/IaC, continuous monitoring.
2. **Agile** is a development methodology (Scrum sprints); **DevOps** covers the whole SDLC including release and operations.
3. Need for DevOps = more deployments, lower failure rate, shorter lead time, faster recovery — measured today by the **DORA metrics**.
4. Typical chain: **Git → Maven → Nexus → Jenkins → Selenium → Ansible/Puppet/Chef or Docker → monitoring**.
5. **Git** is distributed (full repo copy); **SVN** is centralized (workspace only).
6. Git commands: `git revert <hash>` (safe undo of pushed commit), `git diff-tree --no-commit-id --name-only -r <hash>`, `git reset --soft HEAD~N` + commit (squash), `git bisect` (find bad commit).
7. **CI** = every commit builds and tests; nightly builds are **not** CI. **Continuous delivery** = always releasable; **continuous deployment** = auto to production.
8. Jenkins: plugins do the work; **controller + agents** (old: master/slave); secure with global security, LDAP/AD, matrix authorization, audits; back up `JENKINS_HOME`; use a **Jenkinsfile**.
9. CM phases: identification → change control → status accounting → audit. Asset mgmt = money; config mgmt = operations.
10. **Push** (Ansible) vs **pull** (Puppet, Chef). Puppet: facts → catalog → apply → report. Chef: workstation → server ← chef-client **pulls**.
11. Chef applies resources **in order**; default actions: file → `:create`, package → `:install`, service → `:nothing`.
12. Nagios: plugins + scheduler, **NRPE** for remote hosts (now NCPA), active vs passive checks, flapping via **last 21 checks**.
13. Containers **share the host kernel** (namespaces, cgroups) — small and fast; best for microservices. Use `LABEL` not `MAINTAINER`; `docker compose up` for multi-container apps.
14. CM tools and Docker work **together** — CM prepares hosts, Docker packages apps; Kubernetes orchestrates containers.
15. Old webinar facts updated: Jenkins/Puppet naming, AWS OpsWorks retired (2024), NRPE deprecated, Compose v1 retired.
16. **Terraform** provisions infrastructure (init → plan → apply, remote state with locking); Ansible configures it. New Terraform = BSL licence; **OpenTofu** = open-source fork.
17. **Kubernetes:** Pod → Deployment (replicas, rolling updates) → Service; config in ConfigMap/Secret; **Helm** packages it. **GitOps/Argo CD** pulls from Git and reconciles.
18. Ops skills: artifact repositories (build once, deploy many), **logs + metrics + traces** (OpenTelemetry), secrets in a vault, **SLO/error budgets**, and **roll back first** when a deploy breaks production.

## Corrections table

| # | Wrong (transcript) | Correct | Reason |
|---|---|---|---|
| 1 | Jess Humble | Jez Humble | Author of Continuous Delivery |
| 2 | IntelliJD | IntelliJ IDEA | IDE name |
| 3 | GUNIT | JUnit | Java unit-test framework |
| 4 | Sense | Sensu | Monitoring tool |
| 5 | Salstack / Solstack | SaltStack | Tool name |
| 6 | SCN plugin | SVN (Subversion) plugin | Source control plugin |
| 7 | penancy mechanism | dependency mechanism | Upstream/downstream jobs |
| 8 | project metrics | Project-based Matrix Authorization | Jenkins security setting |
| 9 | by set domains | git bisect | Audience question |
| 10 | comment / comments (Git) | commit / commits | Misheard |
| 11 | git diff tree minus R | git diff-tree -r | Command |
| 12 | minus no commit id, minus name only | --no-commit-id --name-only | Options |
| 13 | Git reset minus soft head tilde n | git reset --soft HEAD~N | Command |
| 14 | Git log minus format percentage B minus reverse | git log --format=%B --reverse | Command |
| 15 | CMDD | CMDB | Configuration Management Database |
| 16 | Puppet and Split | Puppet and Chef | Tool names |
| 17 | confile | conf file | Configuration file |
| 18 | where WWHTML | /var/www/html | Document root |
| 19 | Chef inspect | InSpec / ChefSpec | Chef testing tools |
| 20 | kitchen | Test Kitchen | Chef testing tool |
| 21 | settings.nl | settings.ini | File in the example |
| 22 | green is equal to hello world | greeting=hello world | File content |
| 23 | NRP / checkNRP | NRPE / check_nrpe | Nagios remote plugin executor |
| 24 | Nagius | Nagios | Name |
| 25 | OpenToo | Ubuntu | Linux distribution |
| 26 | AP Linux | Alpine Linux | Base image |
| 27 | MKDL | mkdir | Linux command |
| 28 | resource list MongoDB list | /etc/apt/sources.list.d/mongodb.list | APT source file |
| 29 | tendon / tension | 10gen (mongodb-10gen) | Old MongoDB package name |
| 30 | Puppet and civil | Puppet and Ansible | Tool names |
| 31 | DevOps Entry Preparation | DevOps Interview Preparation | Repeated intro |
| 32 | builded | build | IaC definition |
| 33 | ops works | OpsWorks | AWS service |
| 34 | Removed: sponsor ads | - | Mintlify, Monday.com and Whispr Flow ads plus a repeated intro were removed |
