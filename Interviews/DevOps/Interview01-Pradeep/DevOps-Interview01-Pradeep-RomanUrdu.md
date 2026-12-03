# DevOps — Interview 01 Notes (Roman Urdu)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | DevOps (general interview preparation) |
| **Mode** | Single interview — validated with current official docs |
| **Video** | Edureka — DevOps Interview Preparation webinar — speaker: Pradeep (Edureka; ~15 years in IT) — link: Not provided |
| **Date checked** | 2 Dec 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance (ek nazar mein)

| Item | Details |
|---|---|
| **Speaker** | Pradeep (Edureka) — IT mein 15 saal, DevOps transformation programmes par kaam |
| **Interviewer** | Koi nahi — webinar jis mein speaker khud sawal poochta aur jawab deta hai, saath live audience ke sawal |
| **Channel** | Edureka (YouTube webinar) |
| **Date / length** | Transcript mein nahi bataya gaya |
| **Original sawal** | 2 intro topics + 54 sawal (audience ke sawal samet) |
| **Is file mein** | 71 sawal (5 mila diye; 20 current practice se add kiye) |
| **Har level ke sawal** | Beginner 15 · Intermediate 35 · Advanced 21 |
| **Validation natija** | Verified 31 · Updated 19 · Wrong in video 1 · Added 20 |
| **Main topics** | DevOps basics, DevOps vs Agile, tool stack, Git, CI/CD aur Jenkins, configuration management (Puppet, Chef, Ansible, push vs pull), IaC, Nagios monitoring, containers aur Docker, Docker Compose; izafa: Terraform, Kubernetes objects aur Helm, Docker gehrai se, cloud basics (AWS), artifact repositories, observability, secrets, GitOps/Argo CD, SRE (SLO, error budgets), scenario sawal |
| **Legacy topics** | Puppet, Chef aur Nagios ab bhi pooche jate hain magar kam use hote hain — inhein Ansible, Terraform, Kubernetes aur Prometheus ke baad seekhein |

### Is file ko kaise parhein

- Sawal **Beginner → Intermediate → Advanced** tarteeb mein hain. Har sawal ke saath level aur video mein original sawal number (jaise *Video Q7*) hai, taa ke recording mein dhoond saken.
- **[Verified]** = aaj bhi durust · **[Updated]** = purana/deprecated, durust kiya · **[Wrong in video]** = sahi jawab diya · **[Added - not in video]** = ahem sawal jo video mein nahi tha.
- Har tabdeeli **Validation table** mein, har ghalat suna gaya lafz **Corrections table** mein. Transcript ke sponsor ads hata diye gaye.

## Overview Table (jaiza)

(Also saved as image: `DevOps-Interview01-Pradeep-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | DevOps ki demand kyun hai (agility, quality, market, salaries, adoption)? | Speed (30x more deployments) + quality (50% fewer failures); growing market and roles | `-` | Updated |
| 2 | Beginner | SDLC ke har phase mein kaun se tools use hote hain (DevOps tool stack)? | Plan→Code→Build→Test→Release→Deploy→Operate→Monitor with a tool per phase | `-` | Updated |
| 3 | Beginner | DevOps kya hai? | Culture + practices joining dev, QA and ops for fast, reliable releases | `-` | Verified |
| 4 | Beginner | DevOps Agile se kaise mukhtalif hai? | Agile = methodology for development (e.g. Scrum sprints); DevOps = end-to-end practice incl. ops | `-` | Verified |
| 5 | Beginner | DevOps ki zaroorat kyun hai? Kya har company ko chahiye? | More deployments, lower failure rate, shorter lead time, faster recovery (MTTR) | `-` | Verified |
| 6 | Beginner | Kuch DevOps tools ke naam batayen aur yeh saath kaise kaam karte hain (agar aap tools chun sakte to kaun se?) | Git → Maven → Nexus → Jenkins → Selenium → Puppet/Chef/Ansible or Docker → monitoring | `-` | Verified |
| 7 | Beginner | DevOps mein Git kya kaam karta hai? | Stores and shares code; every commit can trigger CI build → test → deploy → monitor | `git push origin main` | Verified |
| 8 | Beginner | Git ki distributed architecture samjhayen. Git SVN se kaise mukhtalif hai? | Git = distributed (full repo copy on each machine); SVN = centralized (workspace only) | `git clone <url>` | Verified |
| 9 | Beginner | DevOps mein "build" kya hai, aur yeh release aur deploy se kaise mukhtalif hai? | Turn source code into a deployable artifact (checkout → deps → compile → test → package → store) | `mvn -B clean package` | Added - not in video |
| 10 | Beginner | Continuous Integration (CI) kya hai? | Every commit is integrated into mainline, built and tested automatically with fast feedback | `-` | Updated |
| 11 | Beginner | Continuous Integration, Continuous Delivery aur Continuous Deployment mein kya farq hai? | CI = build+test each commit; Delivery = always releasable (manual approval to prod); Deployment = auto to prod | `-` | Wrong in video |
| 12 | Beginner | Infrastructure as Code (IaC) se aap kya samajhte hain? | Provision and manage dev/test/prod environments from versioned code, not manual work | `terraform apply / ansible-playbook` | Verified |
| 13 | Beginner | Push aur pull configuration management mein kya farq hai? | Push = server sends changes (Ansible); Pull = nodes poll the server (Puppet, Chef, SaltStack minions by default) | `-` | Verified |
| 14 | Beginner | Containers kya hain, aur virtual machines se kaise mukhtalif hain? | App + dependencies packaged; share host kernel; small, fast; VMs have full guest OS | `docker run -d -p 80:80 nginx` | Updated |
| 15 | Beginner | DORA metrics kya hain? | Deployment frequency, lead time for changes, change failure rate, time to restore (+ rework rate) | `-` | Added - not in video |
| 16 | Intermediate | Git mein aisa commit kaise revert karein jo push ho kar public ho chuka ho? | git revert &lt;hash&gt; creates a new commit that undoes it — safe for shared history | `git revert <commit-hash>` | Verified |
| 17 | Intermediate | Kisi khaas commit mein badli hui files ki list kaise nikalein? | git diff-tree -r &lt;hash&gt;; add --no-commit-id --name-only for just file names | `git diff-tree --no-commit-id --name-only -r <hash>` | Verified |
| 18 | Intermediate | Aakhri N commits ko ek commit mein squash kaise karein? Kya isay wapas kar sakte hain? | git reset --soft HEAD~N then git commit (or git rebase -i); undo via reflog | `git reset --soft HEAD~4 && git commit` | Verified |
| 19 | Intermediate | Kya do log remote repository par push kiye baghair Git mein mil kar kaam kar sakte hain? | Possible (push/pull between each other's repos, bundles, patches) but pushing to a shared remote is best | `git pull ../colleague-repo main` | Verified |
| 20 | Intermediate | git bisect kya hai? | Binary search through history to find the commit that introduced a bug | `git bisect start / bad / good` | Verified |
| 21 | Intermediate | Kya nightly build Continuous Integration ka hissa hai? | No — CI means every commit triggers a build | `-` | Verified |
| 22 | Intermediate | Jenkins ke kuch aam plugins batayen. | Git, SSH, Pipeline, Email Extension, HTML Publisher, Parameterized Trigger, Docker, AWS, Job DSL | `-` | Updated |
| 23 | Intermediate | Jenkins ki distributed architecture samjhayen. Iski zaroorat kyun hai? | Controller (master) schedules; agents (slaves) run jobs on different OS/environments | `agent { label 'linux' }` | Updated |
| 24 | Intermediate | Jenkins ko kaise secure karenge? | Enable security, no anonymous access, LDAP/AD, matrix authorization, restrict JENKINS_HOME, audits | `-` | Updated |
| 25 | Intermediate | Jenkins mein backup aur files copy kaise karein (ya Jenkins migrate kaise karein)? | Back up JENKINS_HOME (jobs/ folder etc.); copy/clone to another instance | `tar czf jenkins-backup.tgz $JENKINS_HOME` | Updated |
| 26 | Intermediate | Jenkinsfile (pipeline as code) kya hai? | Text file in the repo defining the pipeline stages (declarative or scripted) | `Jenkinsfile` | Added - not in video |
| 27 | Intermediate | git merge aur git rebase mein kya farq hai? | merge keeps history + merge commit; rebase rewrites commits onto new base for linear history | `git rebase main` | Added - not in video |
| 28 | Intermediate | Git ki kaun si branching strategies aam hain? | Trunk-based (short-lived branches, CI-friendly), GitHub Flow, GitFlow (release/hotfix branches) | `git switch -c feature/login` | Added - not in video |
| 29 | Intermediate | Configuration management ke components (phases) samjhayen. | Identification → change control → status accounting → audit; info stored in CMDB | `-` | Updated |
| 30 | Intermediate | Asset management aur configuration management mein kya farq hai? | Asset = finance/ownership/licensing/lifecycle cost; Config = operations/ITIL, deploy to retire | `-` | Verified |
| 31 | Intermediate | Puppet kaise kaam karta hai? | Agent sends facts over SSL → server compiles catalog → agent applies it → reports back | `puppet agent -t` | Updated |
| 32 | Intermediate | Puppet mein modules aur manifests kya hain? | Manifest = .pp file of Puppet code; module = reusable bundle of manifests, files, templates, facts | `puppet module install puppetlabs-apache` | Verified |
| 33 | Intermediate | Chef ki architecture samjhayen. | Workstation (knife, cookbooks) → Chef Server (central store) ← Nodes run chef-client and pull | `knife cookbook upload apache` | Updated |
| 34 | Intermediate | httpd install kar ke index.html default document root mein copy karne ki Chef recipe likhein. | package → service (enable, start) → file with content; recipe ≈ manifest, cookbook ≈ module | `chef-client --local-mode recipe.rb` | Verified |
| 35 | Intermediate | Chef mein resource ka action na likhein to kya hota hai? Kya package ka default action install hai? | Default action is used — file → :create, package → :install, service → :nothing | `action :create` | Updated |
| 36 | Intermediate | Kya yeh do Chef recipes ek jaisi hain (pehle package phir service vs pehle service phir package)? | No — Chef applies resources in order; must install the package before starting the service | `-` | Verified |
| 37 | Intermediate | Ansible push-based hai ya pull-based CM tool, aur kaise kaam karta hai? | Push over SSH, agentless; inventory lists hosts; ansible-pull exists for pull mode | `ansible-playbook -i inventory site.yml` | Updated |
| 38 | Intermediate | 50 Linux servers SSH se reachable hain aur sab par ek application install karni hai. Kaise? | Put hosts in inventory, write a small playbook, run it once | `ansible-playbook -i hosts.ini apache.yml` | Verified |
| 39 | Intermediate | Ansible architecture samjhayen. | Automation engine runs playbooks (modules, APIs, plugins) against an inventory; CMDB/cloud integration | `-` | Verified |
| 40 | Intermediate | Chef/Ansible/Puppet aur Docker mein kya farq hai? | CM tools keep servers/environments consistent; Docker packages apps into containers | `-` | Updated |
| 41 | Intermediate | Continuous monitoring kyun zaroori hai? | Find problems early, proactively; reduce cost and business/reputation damage | `-` | Verified |
| 42 | Intermediate | MongoDB image banane ki Dockerfile likhein. | FROM base image → RUN install → EXPOSE 27017 → ENTRYPOINT mongod; MAINTAINER deprecated | `docker build -t my-mongo .` | Updated |
| 43 | Intermediate | Docker Compose kya hai? | YAML file defining multiple containers (web + db + cache) started with one command | `docker compose up -d` | Updated |
| 44 | Intermediate | Terraform kya hai, aur yeh kaise kaam karta hai (plan, apply, state, modules)? | Declarative IaC tool (HCL) — write → init → plan → apply; state file maps code to real resources; modules for reuse; OpenTofu = open-source fork | `terraform init && terraform plan && terraform apply` | Added - not in video |
| 45 | Intermediate | Kubernetes ke main objects samjhayen — Pod, Deployment, Service, ConfigMap, Secret — aur Helm. | Pod = smallest unit; Deployment = replicas + rolling updates; Service = stable network address; ConfigMap/Secret = config; Helm = package manager (charts) | `kubectl get pods; kubectl describe pod <name>; kubectl logs <pod>` | Added - not in video |
| 46 | Intermediate | Docker gehrai se — image layers, multi-stage builds, aur CMD vs ENTRYPOINT kya hain? | Each instruction = cached layer; multi-stage = build in one stage, copy only output to a small runtime image; ENTRYPOINT = fixed program, CMD = default args | `docker build -t app:1.0 .` | Added - not in video |
| 47 | Intermediate | DevOps engineer ko cloud ki kaun si buniyadi baatein maloom honi chahiye (AWS misaal)? | Compute (EC2), storage (S3), identity (IAM, least privilege), network (VPC, subnets, security groups), managed containers (EKS/ECS), pay-as-you-go | `aws s3 ls` | Added - not in video |
| 48 | Intermediate | Artifact repository kya hai, aur hum isay kyun use karte hain? | Stores versioned build outputs (JAR, npm, Docker images) — Nexus, Artifactory, ECR, GHCR; build once, deploy many; also a proxy cache for dependencies | `docker push registry.example.com/app:1.4.2` | Added - not in video |
| 49 | Intermediate | Observability ke teen sutoon (logs, metrics, traces) kya hain? | Metrics = numbers over time (Prometheus); logs = event records (ELK, Loki); traces = one request across services (Jaeger, Tempo); OpenTelemetry collects all three | `-` | Added - not in video |
| 50 | Intermediate | DevOps mein secrets kaise manage karte hain? | Never in Git; central vault (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault); CI credentials store; short-lived credentials; rotate; secret scanning | `vault kv get secret/app/db` | Added - not in video |
| 51 | Advanced | Kya Puppet module seedha Puppet agent par deploy ho sakta hai? | Yes — modules hold classes (main class = module name); apply directly, e.g. puppet apply | `puppet apply -e "include apache"` | Verified |
| 52 | Advanced | Cloud par infrastructure provision karne ke liye kaun behtar hai — Puppet ya Chef? | Both capable; choose by team skills; today Terraform/cloud-native tools usually provision | `-` | Updated |
| 53 | Advanced | Kaun behtar hai — push ya pull configuration management? | It depends — push for one-time provisioning/on-demand; pull for continuous enforcement | `-` | Verified |
| 54 | Advanced | Nagios kaise kaam karta hai? | Central server + scheduler runs plugins → plugins check & return results → web UI + alerts | `check_disk / check_load / check_http` | Verified |
| 55 | Advanced | NRPE (Nagios Remote Plugin Executor) kya hai? | Agent on remote host runs local plugins; Nagios server calls it via check_nrpe over TLS; NCPA is the modern agent | `check_nrpe -H host -c check_load` | Updated |
| 56 | Advanced | Nagios external commands kab check karta hai? | At intervals set by command_check_interval, and right after event handlers run | `command_check_interval=-1` | Verified |
| 57 | Advanced | Nagios mein active aur passive checks mein kya farq hai? | Active = Nagios initiates on schedule; Passive = external app submits results (async, behind firewalls) | `-` | Verified |
| 58 | Advanced | Flapping kya hai, aur Nagios isay kaise pakarta hai? | Frequent state changes; Nagios uses last 21 checks → % state change vs high/low thresholds | `enable_flap_detection=1` | Verified |
| 59 | Advanced | Kaun behtar hai — Nagios ya Splunk? | Different jobs — Nagios = availability monitoring (complex setup); Splunk = log analytics (easier, paid) | `-` | Updated |
| 60 | Advanced | Bari application microservices mein toot gayi hai, har ek ki apni dependencies. Containers mein chalayenge ya virtual machines mein? | Containers — lightweight, one service each, no VM per service | `-` | Verified |
| 61 | Advanced | Samjhayen ke Docker poore SDLC mein kaise use hota hai (yaksan environments). | Dockerfile + code in Git → Jenkins builds image → test container → same image to staging/prod | `docker build -t app:1.0 . && docker run app:1.0` | Verified |
| 62 | Advanced | LAMP stack ke liye Chef/Puppet use karein ya Docker? Agar Docker hai to Chef/Puppet jaise tools ki zaroorat kyun? | Both work; Docker for lightweight images; CM tools for existing servers and to prepare Docker hosts — best together | `-` | Verified |
| 63 | Advanced | Kya DevOps microservice architecture ki madad ke liye laya gaya? | Not only — DevOps came from CM/IaC ideas; needed for all architectures, mandatory for microservices | `-` | Verified |
| 64 | Advanced | Kubernetes kya hai aur Docker ke saath kyun use hota hai? | Container orchestration — scheduling, scaling, self-healing, rolling updates, service discovery | `kubectl apply -f deployment.yaml` | Added - not in video |
| 65 | Advanced | Prometheus aur Grafana kya hain (modern monitoring / observability)? | Prometheus pulls time-series metrics + alerting; Grafana dashboards; observability = metrics, logs, traces | `rate(http_requests_total[5m])` | Added - not in video |
| 66 | Advanced | DevSecOps / shift-left security kya hai? | Security built into every pipeline stage — SAST, dependency scan, image scan, IaC scan, secrets | `trivy image app:1.0` | Added - not in video |
| 67 | Advanced | Blue-green aur canary deployments kya hain? | Blue-green = switch all traffic between two identical envs; canary = send a small % first, then increase | `-` | Added - not in video |
| 68 | Advanced | GitOps kya hai, aur Argo CD kaise kaam karta hai? | Git = single source of truth for desired state; an agent in the cluster pulls and reconciles (pull-based); Argo CD / Flux; rollback = git revert | `argocd app sync my-app` | Added - not in video |
| 69 | Advanced | SLI, SLO, SLA aur error budgets kya hain? SRE teams incidents kaise handle karti hain? | SLI = measured metric; SLO = internal target; SLA = contract with penalty; error budget = 100% − SLO; incident → mitigate first → blameless postmortem | `-` | Added - not in video |
| 70 | Advanced | Scenario: deployment ke foran baad production band ho gaya. Aap kya karenge? | Confirm impact → roll back first (previous artifact / helm rollback / revert) → communicate → investigate logs, metrics, diff → fix forward with a test → postmortem | `kubectl rollout undo deployment/web` | Added - not in video |
| 71 | Advanced | Scenario: microservice application ke liye CI/CD pipeline design karein. | PR → build + unit tests + scans → image to registry → deploy to dev/staging (GitOps) → integration/smoke tests → approval or canary → prod → monitor & rollback | `-` | Added - not in video |

## Hissa 1 — Beginner

### Q1. [Beginner] DevOps ki demand kyun hai (agility, quality, market, salaries, adoption)?

*Source: Intro (demands of DevOps) · Status: **[Updated]***

Do asal wajah:

| Wajah | Webinar mein kya kaha |
|---|---|
| **Agility / raftaar** | DevOps practices se code taqreeban **30 guna zyada** deploy hota hai |
| **Reliability / quality** | Naye releases mein taqreeban **50% kam failures** |

**Market:** speaker ne kaha DevOps market taqreeban 20% barh raha hai (unki baat wazeh nahi thi), 2015–2016 se tezi se growth — DevOps professionals ke liye acha mauqa.

**Salaries (webinar ke mutabiq):** US mein shuruati taqreeban **100,000–120,000 USD saalana**; UK aur Australia mein bhi achi; UAE mein UK ke qareeb; Singapore aur Hong Kong mein bhi trend. Roles: DevOps engineer, senior DevOps engineer, DevOps lead, DevOps architect, AWS/cloud engineer, cloud support engineer.

**Adoption (webinar ka survey):** bohot si organizations poori company mein DevOps apna rahi hain; taqreeban **31%** kisi khaas business unit ke liye; kuch projects/teams apne tools ke saath alag se; taqreeban **12%** abhi nahi — magar jaldi apnayengi kyun ke DevOps raftaar, agility aur quality deta hai.

> **Note:** yeh numbers purane webinar/survey ke hain ("30 guna" aur "50%" purani Puppet *State of DevOps* reports se). Market aur salaries har saal badalte hain — interview mein batane se pehle current source (jaise latest DORA report ya salary sites) check karein.

### Q2. [Beginner] SDLC ke har phase mein kaun se tools use hote hain (DevOps tool stack)?

*Source: Intro (SDLC tool stack) · Status: **[Updated]***

SDLC: **plan → code → build → test → release → deploy → operate → monitor**.

| Phase | Tools | Notes |
|---|---|---|
| Kaam track karna | **Jira** (Atlassian) | Issue / defect / requirement tracking; jaise "login screen design" ka task estimate ke saath developer ko diya, woh code kar ke close karta hai. Chhoti teams ke liye free, bari ke liye paid licence |
| Code (IDE) | **Eclipse**, IntelliJ IDEA | Likhna, compile, debug; syntax errors dikhata hai (Java/.NET plugins ke saath) |
| Version control | **Git**, SVN (Subversion) | "Source code management", "version control" — ek hi matlab |
| Build | **Ant**, **Maven**, **Gradle** | Ant = sab se purana; Maven = Java ke liye mashhoor; Gradle = naya, built-in conventions ki wajah se kam code |
| Test | **Selenium** (GUI/functional), **JUnit** (Java unit tests) | |
| CI | **Jenkins** (free, open source), **Bamboo** (Atlassian, licensed) | Build + test (+ deploy) automate |
| Provision / configure / deploy | **Puppet, Chef, Ansible, SaltStack** | Servers yaksan banana aur apps deploy karna |
| Monitor | **Nagios** (open source), Splunk, **Sensu**, New Relic | Kuch ke liye licence chahiye |

> **Update:** aaj is stack mein **GitHub/GitLab, GitHub Actions/GitLab CI, Docker, Kubernetes, Terraform, Prometheus + Grafana, Datadog** bhi aam hain. Speaker ne kaha Gradle mein "Maven ke 100 ki jagah 10 lines" — yeh sirf misaal hai, pakka usool nahi.

### Q3. [Beginner] DevOps kya hai?

*Source: Video Q1 · Status: **[Verified]***

Iski koi ek official definition nahi — har banda apne andaz mein batata hai. Speaker ki definition: **DevOps ek practice hai jo development, operations, testing (aur doosri teams) ko sahi processes, tools aur techniques ke saath mil kar kaam karne par laati hai, taa ke tez aur bharosemand software releases hon.** Asal maqsad **high quality ke saath tez releases** hai — return on investment yahin se aata hai.

**DevOps ke practice areas:**

| Area |
|---|
| Source code management |
| Continuous integration |
| Continuous testing |
| Configuration management (Infrastructure as Code samet) |
| Continuous monitoring |

### Q4. [Beginner] DevOps Agile se kaise mukhtalif hai?

*Source: Video Q2 · Status: **[Verified]***

| | Agile | DevOps |
|---|---|---|
| Kya hai | **Methodology** / framework (jaise **Scrum**) jis ke processes aur rules tay hain | **Practice** (aur culture) |
| Daira | Zyada tar **development** — development ke shuru se aakhir tak, dohraye jane wale **sprints** aur tasks | **Poora SDLC** — development, testing, release, operations aur production support |
| Testing / release / ops | Shamil nahi | Shamil |
| Shakal | Development ko framework mein fit hona parta hai | Har organization apni zaroorat ke mutabiq apni DevOps practices banati hai |

Dono saath ache chalte hain: Agile team ka banane ka tareeqa organise karta hai; DevOps yaqeeni banata hai ke jo bana woh tezi aur bharose se deliver aur chale.

### Q5. [Beginner] DevOps ki zaroorat kyun hai? Kya har company ko chahiye?

*Source: Video Q3, Q12 · Status: **[Verified]***

| Faida | Wazahat |
|---|---|
| **Zyada deployment frequency** | Purani companies saal mein 2–4 release karti thin; aaj market ki tabdeeli par jaldi jawab dena parta hai — har change naya release hai |
| **Naye releases ka kam failure rate** | Zyada releases = zyada risk ho sakta tha; DevOps practices isay bohot kam kar deti hain |
| **Fixes ke darmiyan kam lead time** | Masla jaldi pakro aur jaldi theek karo |
| **Jaldi recovery (MTTR)** | Release ke baad continuous monitoring chhote masle pehle hi pakar leti hai, business ya reputation ko nuqsan se pehle |

**Kya har company ko DevOps chahiye?** Speaker ki raye: haan — market mein tikne ke liye. Jo companies isay "DevOps" nahi kehti, woh bhi aksar iski kuch practices follow karti hain.

### Q6. [Beginner] Kuch DevOps tools ke naam batayen aur yeh saath kaise kaam karte hain (agar aap tools chun sakte to kaun se?)

*Source: Video Q4 · Status: **[Verified]***

Yeh sawal aise bhi aa sakta hai: *"Aap DevOps lead hain aur koi bhi tools aur budget chun sakte hain — kya chunenge?"*

1. **Git** — source code ke liye distributed version control.
2. **Maven** — build aur compile (yahan zyada code Java hai); artifacts sahi tareeqe se rakhta hai.
3. **Nexus** — artifact repository, Maven ke saath acha integrated; bane hue artifacts yahan rakhe jate hain.
4. **Jenkins** — CI server (open source, bohot plugins) jo sab ko jorta hai.
5. **Selenium** — web/functional tests, Jenkins se trigger.
6. **Puppet / Chef / Ansible** — servers provision, application deploy, environments yaksan.
7. **Docker** — microservice apps ke liye: containers poore SDLC mein ek jaisa environment dete hain (yeh ek approach hai, sirf mutabadil nahi).
8. Deployment ke baad **monitoring** (jaise Nagios).

### Q7. [Beginner] DevOps mein Git kya kaam karta hai?

*Source: Video Q5 · Status: **[Verified]***

Planning ke baad developers coding shuru karte hain. Git **code ko repository mein rakhne aur share karne** ke liye use hota hai, unhi saathiyon ke saath jo usi project par hain. Phir Git ko **CI tool se jora** jata hai: har commit par CI server code pull karta hai, **compile, tests, configuration changes aur test server par deploy** karta hai, jahan uski monitoring hoti hai. Yaani Git automated pipeline ka pehla qadam hai.

### Q8. [Beginner] Git ki distributed architecture samjhayen. Git SVN se kaise mukhtalif hai?

*Source: Video Q6 · Status: **[Verified]***

| | Git | SVN (Subversion) |
|---|---|---|
| Qism | **Distributed** version control | **Centralized** (client–server) version control |
| Developer ko kya milta hai | Laptop par **poori repository ki mukammal copy** (saari history) | Sirf **workspace** — zaroori files/branch, poori repository nahi |
| Kaam | Local commit, phir remote par **push**; doosre **pull** karte hain | Seedha central server par commit |
| Offline | Zyada kaam (commit, log, diff, branch) offline hota hai | Aksar operations ke liye server chahiye |

Git mein ek remote/central ("origin") repository hoti hai, magar har collaborator poori repo clone kar ke local kaam aur commit karta hai, phir push karta hai — is liye repository ki **kai copies** hoti hain. "Distributed" ka yahi matlab hai.

### Q9. [Beginner] DevOps mein "build" kya hai, aur yeh release aur deploy se kaise mukhtalif hai?

*Source: Added (not in video — asked in chat) · Status: **[Added - not in video]***

**Build** ka matlab hai **source code ko aisi cheez mein badalna jo chal sake ya deploy ho sake** — jaise JAR/WAR file, `.exe`, ya Docker image. Is output ko **artifact** kehte hain.

**Build ke steps:**

| Step | Kya hota hai | Misaal |
|---|---|---|
| 1. Checkout | Git se latest code lena | `git clone` / `git pull` |
| 2. Dependencies | Zaroori libraries download | Maven `pom.xml`, npm `package.json` |
| 3. Compile | Code ko machine/bytecode shakal mein badalna | `.java` → `.class` |
| 4. Unit tests | Tez automated tests chalana | JUnit, pytest |
| 5. Package | Sab ko ek artifact mein band karna | `app.jar`, `app.war`, Docker image |
| 6. Store | Artifact ko repository mein rakhna | Nexus, Artifactory, Docker Hub / ECR |

**Aam build tools:**

| Language | Tool | Command |
|---|---|---|
| Java | Maven, Gradle (Ant = purana) | `mvn clean package`, `gradle build` |
| JavaScript | npm, yarn | `npm run build` |
| Python | build / pip | `python -m build` |
| .NET | dotnet / MSBuild | `dotnet build` |
| Containers | Docker | `docker build -t app:1.0 .` |

**Pipeline mein jagah:** Code (Git) → **Build** → Test → Artifact store → Deploy (test/staging) → Deploy (prod) → Monitor. CI server (Jenkins, GitHub Actions, GitLab CI) har commit par build khud chalata hai — yahi Continuous Integration hai.

**Build vs release vs deploy:**

| Term | Matlab |
|---|---|
| **Build** | Code se artifact banana (jaise `app-1.4.jar`) |
| **Release** | Kisi khaas build ko version de kar release ke liye approve karna (jaise v1.4) |
| **Deploy** | Us artifact ko kisi server ya environment par install/chalana |

**Acha build:** automated (har commit par), tez (behtar hai ~10 minute se kam), repeatable (ek code → ek jaisa artifact), versioned (build number, taa ke rollback asaan ho), aur **"build once, deploy many"** — wahi artifact test, staging aur production mein jaye; har environment ke liye dobara build na karein.

**Aam agle sawal:** *Build fail ho gaya — kya karenge?* Logs parhein, woh commit dhoondein jis ne toda, theek ya revert karein; toota build theek karna team ki pehli tarjeeh hai. *`mvn clean install` vs `mvn clean package`?* `package` `target/` mein JAR banata hai; `install` use local `~/.m2` repository mein bhi copy karta hai.

```groovy
// Jenkinsfile — build stage
stage('Build') {
  steps {
    sh 'mvn -B clean package'
    archiveArtifacts artifacts: 'target/*.jar'
  }
}
```

> **Interview tip:** "Build once, deploy many" zaroor kahein — interviewer ko pasand aata hai ke wahi artifact har environment mein promote hota hai.

### Q10. [Beginner] Continuous Integration (CI) kya hai?

*Source: Video Q13 · Status: **[Updated]***

CI ka matlab hai **har commit/change foran integrate, compile, build aur test** ho taa ke jaldi feedback (pass/fail) mile.

**"Integration" kyun:** developer feature branch par kaam karta hai aur code uske desktop par theek compile hota hai — magar kya woh **doosre developers ke code** ke saath chalta hai? CI aap ka change sab ke code se jor kar build aur test karta hai.

**Best practice (Jez Humble ke kaam se):** **trunk / main / master** branch par aksar commit karein; main branch CI server (Jenkins, Bamboo) se juri ho jo **har commit par** **build**, phir **automated tests**, aur chahein to **deployment** chalaye.

> **Correction:** speaker ne kaha kitaab "Continuous Integration by Jess Humble" hai. Mashhoor kitaab ***Continuous Delivery*** hai, likhne wale **Jez Humble aur David Farley** (2010). (*Continuous Integration* naam ki alag kitaab Paul Duvall ki hai.)

### Q11. [Beginner] Continuous Integration, Continuous Delivery aur Continuous Deployment mein kya farq hai?

*Source: Video Q20 (audience question) · Status: **[Wrong in video]***

| Term | Matlab |
|---|---|
| **Continuous Integration** | Har commit par build aur tests taa ke jaldi se jaldi feedback mile |
| **Continuous Delivery** | Har kamyab build ek artifact (jaise JAR) banata hai jo khud test/staging par deploy aur test hota hai, is liye **hamesha release ke liye tayyar**; production release **business faisla / manual approval** se hota hai |
| **Continuous Deployment** | Ek qadam aage: jo change saare automated tests pass kare woh **khud-ba-khud production par deploy** hota hai, koi manual step nahi |

**Misaal (webinar):** Netflix jaisa flow — har commit → CI build → artifact → test environment par auto-deploy → automated tests → pass hon to production par promote; fail hon to feedback developer ko wapas.

> **Correction:** webinar mein "continuous deployment" ko *test* environment par deploy karna kaha gaya, aur Netflix wale flow (khud production par) ko "continuous delivery" kaha. Standard definitions ke mutabiq ulta hai: **production par khud release = continuous deployment**; **hamesha release-ready, production approval se = continuous delivery**.

### Q12. [Beginner] Infrastructure as Code (IaC) se aap kya samajhte hain?

*Source: Video Q23 · Status: **[Verified]***

IaC ka matlab hai **environments ko code se shuru kar ke provision aur manage karna**. Dev, test ya production environment banane ke liye code chalayen, aur code environment bana de — infrastructure code ki shakal mein ek central (version-controlled) jagah rakha jata hai.

Webinar ki definition: IaC **IT operations (build, deploy, manage) ki automation hai jo manual process ki bajaye code ke zariye provisioning se hoti hai.**

Speaker ke mutabiq DevOps khud configuration management aur IaC ke usoolon se nikla. Tools: Terraform, CloudFormation (provisioning); Ansible, Puppet, Chef (configuration).

### Q13. [Beginner] Push aur pull configuration management mein kya farq hai?

*Source: Video Q24 · Status: **[Verified]***

Central server saare nodes ki desired configuration rakhta hai (node A, B, C mein kya hona chahiye). Jab kisi node ko change chahiye:

| | Push | Pull |
|---|---|---|
| Kaise | **Central server** change node par **push** karta hai | **Node** baqaida central server ko **check (poll)** kar ke khud update hota hai |
| Tools | **Ansible** | **Puppet, Chef** (agents waqt waqt par check-in karte hain) |

> **Note:** SaltStack ko aksar pull kaha jata hai, magar asal mein yeh zyada tar **push** se kaam karta hai (master message bus par minions ko commands bhejta hai), pull mode optional hai. Ansible bhi `ansible-pull` se pull kar sakta hai.

### Q14. [Beginner] Containers kya hain, aur virtual machines se kaise mukhtalif hain?

*Source: Video Q47 · Status: **[Updated]***

**Virtualization:** ek bari physical machine (bohot CPUs, zyada RAM) ko kai virtual machines mein baantna; har VM ko apna CPU, memory, disk aur **poora guest operating system** chahiye.

**Container:** application ka runtime environment jis mein uski **saari dependencies — libraries, binaries, configuration files — ek package mein** hoti hain. Containerise karne se OS distributions aur infrastructure ke farq khatam ho jate hain.

**Misaal:** host par Red Hat Linux hai magar app ko Ubuntu chahiye. Containers ke baghair alag Ubuntu VM banana parta. Containers ke saath usi host par **Ubuntu-based container** chala dein — host par sirf **container engine** (jaise Docker) chahiye.

| | Container | Virtual machine |
|---|---|---|
| OS | **Host ka kernel share** karta hai | Apne kernel wala poora guest OS |
| Size | MBs (jaise ~10–100 MB images) | Saikron MB se kai GB |
| Start hona | Seconds | Minutes |
| Aam taur par chalata hai | Ek main process/service | Bohot si services |

> **Correction:** speaker ne kaha har container ka "apna Linux kernel" hota hai aur yeh "bootloader" se hota hai. Yeh ghalat hai: containers **host ka kernel share** karte hain aur kernel features (**namespaces aur cgroups**) se alag rakhe jate hain. Sirf VMs ka apna kernel hota hai.

### Q15. [Beginner] DORA metrics kya hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

DORA (DevOps Research and Assessment) metrics **DevOps performance napne** ka standard tareeqa hain — yeh webinar ke "DevOps ki zaroorat" wale fawaid se milte hain:

| Metric | Kya napta hai |
|---|---|
| **Deployment frequency** | Production par kitni dafa deploy (raftaar) |
| **Lead time for changes** | Commit se production tak ka waqt (raftaar) |
| **Change failure rate** | Kitne % deployments failure laate hain (stability) |
| **Time to restore service** (failed deployment recovery time) | Failure se kitni jaldi wapsi (stability) |

Naye DORA reports **rework rate** (masle theek karne ke ghair-mansooba deployments) bhi dekhte hain.


## Hissa 2 — Intermediate

### Q16. [Intermediate] Git mein aisa commit kaise revert karein jo push ho kar public ho chuka ho?

*Source: Video Q7 · Status: **[Verified]***

**`git revert <commit-hash>`** use karein. Har commit ka ek hash hota hai (huroof aur numbers ka majmua). `git revert` ek **naya commit banata hai jo us commit ke changes ulat deta hai**, phir aap push karte hain. Public branches ke liye yeh mehfooz hai kyun ke yeh **history dobara nahi likhta** (`git reset` ke ulat, jo un commits par use na karein jo doosre pull kar chuke hon).

```bash
git commit -m "commit message"
git push origin main
# later, undo that pushed commit:
git revert 3f2a9c1
git push origin main
```

### Q17. [Intermediate] Kisi khaas commit mein badli hui files ki list kaise nikalein?

*Source: Video Q8 · Status: **[Verified]***

**`git diff-tree -r <hash>`** use karein (`-r` = recursive; hash commit ka ID hai). Yeh us commit ke changes dikhata hai. **Sirf files ke naam** — commit ID ya baqi tafseel ke baghair — ke liye `--no-commit-id --name-only` lagayen. (`git show --name-only <hash>` bhi chalta hai.)

```bash
git diff-tree -r 3f2a9c1
git diff-tree --no-commit-id --name-only -r 3f2a9c1
```

### Q18. [Intermediate] Aakhri N commits ko ek commit mein squash kaise karein? Kya isay wapas kar sakte hain?

*Source: Video Q9, Q11 (audience question) · Status: **[Verified]***

**Squashing** = kai commits ko ek bana dena. Purane version control systems history badalne nahi dete; Git deta hai.

**Misaal:** aap ne 4 commits kiye jo ek hone chahiye the (jaise kisi ko ek commit share karna ho). **`git reset --soft HEAD~N`** chalayen — `HEAD` sab se naya commit hai, `~N` matlab aakhri N commits (jaise `HEAD~4` = aakhri 4). Changes staged rehte hain; phir naye message ke saath `git commit` karein. Naye akele commit mein chaaron commits ki saari files hoti hain.

**Purane commit messages rakhne** ke liye naya message unhi se banayen: `git log --format=%B --reverse HEAD..HEAD@{1}` (neeche). Interactive rebase (`git rebase -i HEAD~4`, commits ko `squash` mark karein) bhi aam tareeqa hai.

**Audience sawal — kya squash ulta ho sakta hai / purane commit par wapas ja sakte hain?** Haan: hash se kisi bhi purane commit ko revert ya us par ja sakte hain, aur squash ke foran baad `git reflog` + `git reset` se purane commits wapas la sakte hain.

> Sirf woh commits squash karein jo abhi **push/share nahi hue**, warna shared history badal jayegi.

```bash
git reset --soft HEAD~4
git commit -m "One combined commit"

# keep the old messages:
git reset --soft HEAD~4
git commit --edit -m "$(git log --format=%B --reverse HEAD..HEAD@{1})"

# alternative
git rebase -i HEAD~4
```

### Q19. [Intermediate] Kya do log remote repository par push kiye baghair Git mein mil kar kaam kar sakte hain?

*Source: Video Q10 (audience question) · Status: **[Verified]***

Changes share karne ke liye **kahin na kahin** push ya pull karna parta hai. Central origin ke baghair aap seedha **saathi ki repository** (doosre remote ke tor par add kar ke) se push/pull kar sakte hain, ya `git bundle` / patch files de sakte hain. Mumkin hai magar mushkil aur garbar wala — **sab se behtar shared remote repository par push karna hai**.

### Q20. [Intermediate] git bisect kya hai?

*Source: Video Q18 (audience question) · Status: **[Verified]***

`git bisect` commit history mein **binary search** kar ke **pata lagata hai kis commit ne bug dala**. Aap ek commit ko *bad* aur ek purane ko *good* mark karte hain; Git beech wala commit checkout karta hai, aap test kar ke mark karte hain, aur yeh aadha aadha karta rehta hai jab tak pehla bad commit na mil jaye.

> **Correction:** transcript mein "by set domains" likha tha — yeh **`git bisect`** hai.

```bash
git bisect start
git bisect bad                 # current version has the bug
git bisect good v1.2           # this version was fine
# test each commit Git checks out, then:
git bisect good   # or: git bisect bad
git bisect reset
```

### Q21. [Intermediate] Kya nightly build Continuous Integration ka hissa hai?

*Source: Video Q19 (audience question) · Status: **[Verified]***

**Nahi.** Continuous integration ka matlab hai **har commit par build** (aur tests). Jez Humble ke kaam mein saaf likha hai ke nightly builds CI nahi hain. Taqreeban saari organizations inhi usoolon par chalti hain, aur speaker bhi mutafiq hain: jawab **nahi** hai.

### Q22. [Intermediate] Jenkins ke kuch aam plugins batayen.

*Source: Video Q14 · Status: **[Updated]***

Plugins ke baghair Jenkins sirf khali shell hai — asal kaam ke liye plugins chahiye.

| Plugin | Istemal |
|---|---|
| **Git** (ya Subversion) plugin | Source control se jorna aur changes dekhna — lazmi |
| **SSH** plugin | Remote machines par login, commands chalana, files copy |
| **Build Pipeline** plugin | Upstream/downstream jobs; build → staging → production ka view |
| **Email Extension (email-ext)** | Build ke natije ki notifications |
| **HTML Publisher** | HTML reports publish karna |
| **Multi-slave config** plugin | Admins ko kai agents configure karne dena |
| **Parameterized Trigger** | Parameters ke saath builds trigger |
| Chef / **AWS** / **Docker** plugins | Provisioning, cloud, container builds |
| Environment / release **dashboards** | Jaiza views |
| **Job DSL** | Jobs ko code se define karna — "Jenkins infrastructure as code" |

> **Update:** aaj standard **Pipeline** (`Jenkinsfile`, "pipeline as code") hai, saath **Pipeline / Blue Ocean / Pipeline Stage View**, purane *Build Pipeline* plugin ki jagah. "Slave" ko ab **agent** aur "master" ko **controller** kehte hain. Jenkins ko khud configure karne ke liye **JCasC** (Configuration as Code) use hota hai.

### Q23. [Intermediate] Jenkins ki distributed architecture samjhayen. Iski zaroorat kyun hai?

*Source: Video Q15 · Status: **[Updated]***

Jenkins mein ek **controller (master)** hota hai jis mein saari job configuration hoti hai, aur **agents (slaves/nodes)** jo jobs chalate hain.

**Kyun:** shayad aap ko wahi code Linux box, Windows box, ya kisi aur Linux distribution par build ya deploy karna ho. Manual login ki bajaye har node par Jenkins agent install kar ke wahan jobs chalayen. Har environment agents ka apna set ho sakta hai. Bare paimane par ek controller kaafi nahi — jitne chahein agents add karein (open source, har agent ka kharcha nahi). Is se load bhi bant jata hai.

> **Update:** Jenkins ne **master → controller** aur **slave → agent** naam badal diye. Agents aksar zaroorat par bante hain (Docker ya Kubernetes agents).

### Q24. [Intermediate] Jenkins ko kaise secure karenge?

*Source: Video Q16 · Status: **[Updated]***

| Practice | Tafseel |
|---|---|
| **Global security** on karein | Anonymous users ko rokein |
| **Company directory** se jorein | Active Directory / LDAP (ya SSO) |
| **Project-based Matrix Authorization** on karein | Tay karein kaun kis project tak pohanche |
| Rights automate karein | Custom (version-controlled) script se rights/privileges set |
| Jenkins data tak **physical access** mehdood | Sirf Jenkins user data folder (`JENKINS_HOME`, `jobs/`) tak |
| **Waqt waqt par security audits** | Kis ke paas access hai aur kya badla (manual ya script se) |

Naye izafe: Jenkins aur plugins **update** rakhein, secrets **Credentials** store mein, controller par builds na chalayen, HTTPS use karein.

> **Correction:** transcript mein "project metrics" asal mein **Project-based Matrix Authorization Strategy** hai.

### Q25. [Intermediate] Jenkins mein backup aur files copy kaise karein (ya Jenkins migrate kaise karein)?

*Source: Video Q17 · Status: **[Updated]***

Saari jobs `JENKINS_HOME` ke andar **`jobs` folder** mein hoti hain. Jobs ka backup lene ke liye **jobs folder ki copy** lein, ya Jenkins ko nayi instance par **migrate** karne ke liye usay doosri machine par copy/clone karein. Job ka naam badlein to uska folder bhi badlein.

> **Update:** poore backup ke liye saara **`JENKINS_HOME`** copy karein (config files, `jobs/`, `plugins/`, `secrets/`, `users/`), ya ThinBackup jaisa backup plugin, aur configuration ko code mein rakhein (JCasC + Job DSL / Jenkinsfiles Git mein).

### Q26. [Intermediate] Jenkinsfile (pipeline as code) kya hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Jenkinsfile** project ki Git repository mein rakhi text file hai jo **CI/CD pipeline ko code ki shakal mein define** karti hai — stages jaise checkout, build, test, deploy. Yeh baqi code ki tarah version aur review hoti hai. Do syntax: **declarative** (asaan, recommended) aur **scripted** (Groovy).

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

### Q27. [Intermediate] git merge aur git rebase mein kya farq hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

| `git merge` | `git rebase` |
|---|---|
| Do branches ko **merge commit** se jorta hai | Aap ke commits ko doosri branch ke upar **dobara lagata** hai |
| Poori asal history rakhta hai | **Saaf, seedhi (linear)** history banata hai |
| Shared branches par mehfooz | **History dobara likhta** hai — jo commits doosre pull kar chuke hon unhein rebase na karein |

### Q28. [Intermediate] Git ki kaun si branching strategies aam hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Strategy | Khayal |
|---|---|
| **Trunk-based development** | Sab log chhote changes kam az kam rozana `main` mein merge karte hain; chhoti umar ki branches; CI/CD ke liye behtareen (webinar ke "trunk par commit" mashwaray se milta hai) |
| **GitHub Flow** | `main` se branch → pull request → review + CI → merge → deploy |
| **GitFlow** | `develop`, `feature/*`, `release/*`, `hotfix/*` branches; mukarrar releases ke liye, bhari |

### Q29. [Intermediate] Configuration management ke components (phases) samjhayen.

*Source: Video Q21 · Status: **[Updated]***

Configuration management ka matlab hai **har resource/asset** (jaise server) ki **configuration maloomat** ko sahi tareeqe se manage karna.

| Phase | Matlab |
|---|---|
| **Configuration identification** | Har item ki configuration pehchanna — CPUs, memory, installed packages, config files, maqsad. Pehle yeh **CMDB** (Configuration Management Database) mein hota tha. Ab Chef, Puppet, Ansible jaise tools zyada tar khud central server mein jama karte hain |
| **Change control / management** | Har change sahi deploy ho aur fail hone par **rollback** ho |
| **Configuration status accounting** | Report ke har configuration item theek chal raha hai ya nahi |
| **Configuration audit** | Check ke documentation asal product se milti hai |

Yeh theory hai; asal tools thora mukhtalif kaam karte hain.

> **Correction:** "CMDD" → **CMDB**; "Puppet and Split" → **Puppet and Chef**.

### Q30. [Intermediate] Asset management aur configuration management mein kya farq hai?

*Source: Video Q22 · Status: **[Verified]***

| Asset management | Configuration management |
|---|---|
| **Paise aur logistics** ke baare mein — qeemat, malikana, kharidari/lease, licensing, maintenance | **Operations** (ITIL-based) — items kaise configure hain aur aapas mein kaise jure hain, troubleshooting ke liye |
| Finance ka nazariya | Deployment aur operations ka nazariya; deploy se retirement tak |

### Q31. [Intermediate] Puppet kaise kaam karta hai?

*Source: Video Q25 · Status: **[Updated]***

Puppet mein ek **server (master)** hota hai — saare nodes ki configuration ka central store — aur managed nodes (web, app, DB servers) par **agents (slaves)** install hote hain.

1. Agent server se **SSL** (HTTPS, port 8140) par connect hota hai.
2. Agent apne **facts** bhejta hai — CPU, memory, installed packages aur bohot kuch.
3. Server ek **catalog** compile karta hai — us node par kaun se packages aur configuration honi chahiye — aur agent ko bhejta hai.
4. Agent catalog ko apni maujooda haalat se milata hai; agar farq ho (jaise config file ki ek line), to **change kar deta hai**.
5. Agent natija **wapas report** karta hai, jo Puppet dashboard mein nazar aata hai.

> **Update:** Puppet ab master / slave ki jagah **server / agent** kehta hai. Agents schedule par catalog pull karte hain (default har 30 minute).

### Q32. [Intermediate] Puppet mein modules aur manifests kya hain?

*Source: Video Q26 · Status: **[Verified]***

- **Manifest:** Puppet code ki file (**`.pp` extension**, Puppet ki apni language) jo batati hai node par kya karna hai — jaise Apache install karna.
- **Module:** **manifests aur data** (facts, files, templates) ka **majmua**, ek **tay-shuda directory structure** mein. Jaise Apache, MariaDB aur Tomcat install karne ke manifests ek reusable module mein. Modules code ko organise karte hain aur aap chun sakte hain kaun se manifests use karne hain.

**Puppet Forge** (forge.puppet.com) community site hai jahan log modules share karte hain — apna likhne ki bajaye mojooda module use karein.

```ruby
node 'host2' {
  class { 'apache': }
  apache::vhost { 'example.com':
    port    => 80,
    docroot => '/var/www/html',
  }
}
```

### Q33. [Intermediate] Chef ki architecture samjhayen.

*Source: Video Q27 · Status: **[Updated]***

| Hissa | Kaam |
|---|---|
| **Chef Server** | Saari infrastructure configuration ka central store (Puppet server jaisa) |
| **Chef Node** | Managed server (Apache, aap ki app…), **chef-client** chalata hai |
| **Chef Workstation** | Aap ka desktop/VM jahan code likhte, test karte aur commands chalate hain; local Chef repo aur **knife** tool |

- **Cookbook** configuration rakhti hai (recipes, templates, files), **Chef ki Ruby-based DSL** mein — kaun se packages install, kaun si services start.
- Workstation se **`knife upload`** / `knife cookbook upload` se upload karein.
- Pehle workstation par test karein (**ChefSpec**, **Test Kitchen**, **InSpec**).
- Har node par **chef-client** server se configuration leta hai aur node ko tay-shuda state par **converge** karta hai. chef-client aur knife server se API ke zariye baat karte hain; knife SSH se nodes tak bhi ja sakta hai (jaise bootstrap).

> **Correction:** speaker ne kaha "Chef server nodes par information push karta hai". Default mein yeh **pull** hai: **node par chef-client** server se configuration **pull** karta hai. Saath "Chef inspect" → **InSpec / ChefSpec**; "kitchen" → **Test Kitchen**.

### Q34. [Intermediate] httpd install kar ke index.html default document root mein copy karne ki Chef recipe likhein.

*Source: Video Q28 · Status: **[Verified]***

**Recipe vs cookbook:** **recipe** (Puppet ke *manifest* jaisi) mein woh resources hote hain jo server ko kisi state par laate hain; **cookbook** (Puppet ke *module* jaisi) recipes ko templates, attributes aur files ke saath jorti hai.

- `package 'httpd'` — pehle se bana **resource**; httpd install karta hai.
- `service 'httpd'` — service enable/start/stop karne ka resource; `do … end` brackets kholne/band karne jaisa; `action [:enable, :start]`.
- `file` — `/var/www/html/index.html` mein "Welcome to Apache in Chef" likhta hai.

```ruby
package 'httpd'

service 'httpd' do
  action [:enable, :start]
end

file '/var/www/html/index.html' do
  content '<html>Welcome to Apache in Chef</html>'
end
```

### Q35. [Intermediate] Chef mein resource ka action na likhein to kya hota hai? Kya package ka default action install hai?

*Source: Video Q29, Q38 (audience question) · Status: **[Updated]***

Har resource ka ek **default action** hota hai jo tab chalta hai jab aap action na likhein. Neeche dono snippets ek hi kaam karte hain — `settings.ini` mein "greeting = hello world" banate hain — kyun ke **`file` ka default action `:create`** hai.

**Kya `package` ka default install hai?** Haan — `package` resource ka default action `:install` hai.

> **Correction:** speaker ne kaha `service` ke liye "action start default hai". Chef mein `service` resource ka default action **`:nothing`** hai — `:start` / `:enable` wazeh likhna parta hai.

```ruby
file 'C:\Users\Administrator\chef-repo\settings.ini' do
  content 'greeting=hello world'
end

file 'C:\Users\Administrator\chef-repo\settings.ini' do
  action :create
  content 'greeting=hello world'
end
```

### Q36. [Intermediate] Kya yeh do Chef recipes ek jaisi hain (pehle package phir service vs pehle service phir package)?

*Source: Video Q30 · Status: **[Verified]***

**Nahi.** Chef resources ko **tarteeb se, upar se neeche** lagata hai. Recipe 1 pehle httpd package install karti hai, phir service enable/start — sahi. Recipe 2 pehle service configure/start karne ki koshish karti hai, phir package install — ghalat, fail hogi kyun ke service abhi mojood hi nahi.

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

### Q37. [Intermediate] Ansible push-based hai ya pull-based CM tool, aur kaise kaam karta hai?

*Source: Video Q31, Q34 (audience question) · Status: **[Updated]***

**Push.** Aap apni **playbooks** (version-controlled) Ansible control server par rakhte hain aur Ansible commands chala kar nodes par changes push karte hain. Default mein **SSH** se connect hota hai.

Mashhoor interview point: managed nodes par **koi Ansible agent nahi** — sirf control node par Ansible. Agar server kisi box par SSH kar ke commands chala sakta hai to usay manage kar sakta hai; bas hosts ko **inventory** mein likhein.

**Audience sawal — kya Ansible sirf push karta hai?** Speaker ne "push" kaha kyun ke interviewer yahi expect karta hai aur zyada log aise hi use karte hain.

> **Update:** Ansible built-in **`ansible-pull`** command se pull mode bhi support karta hai (har node Git repo pull kar ke playbook khud chalata hai). Sahi jawab: "**default push; ansible-pull se pull bhi mumkin**."

### Q38. [Intermediate] 50 Linux servers SSH se reachable hain aur sab par ek application install karni hai. Kaise?

*Source: Video Q32 · Status: **[Verified]***

**Ansible** use karein: 50 hosts inventory mein likhein, ek **chhoti playbook** likhein jo app (jaise Apache/httpd) install kare, aur ek dafa chalayen. Ansible SSH se connect ho kar saare hosts par package install karta hai aur status report karta hai. (Ansible *playbooks* ≈ Chef *cookbooks*.)

```yaml
- hosts: all
  become: true
  tasks:
    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present
```

### Q39. [Intermediate] Ansible architecture samjhayen.

*Source: Video Q33 · Status: **[Verified]***

- **Inventory** — manage hone wale hosts (UAT, dev ya production servers).
- **Playbook** — aap ka code (Chef cookbook jaisa); pehle se bane **modules** call karta hai, aur **APIs** aur **plugins** use karta hai.
- **Ansible automation engine** — inventory ke khilaf playbook chalata hai (jaise UAT group par "Apache install").
- **CMDB** — hosts ki configuration maloomat ke liye jora ja sakta hai.

### Q40. [Intermediate] Chef/Ansible/Puppet aur Docker mein kya farq hai?

*Source: Video Q35 · Status: **[Updated]***

**Chef, Ansible, Puppet = configuration management tools.**

**Speaker ki asal misaal:** woh dev, UAT aur production manage karte the, har ek mein 10 servers mukhtalif roles mein (web, backend, DB, redundant clusters). Deployments kamyab hote magar start hone ke baad UAT mein cheezein fail hoti — kyun ke environments **ek jaise nahi** the: kisi ne Apache file, Windows registry entry, ya DB memory parameter badal diya tha aur kahin record nahi hua.

**Hal:** har change code se karein — Ansible playbooks, Chef cookbooks, Puppet modules/manifests — version control mein rakhein, aur saare environments par lagayen taa ke bilkul ek jaise hon. Phir configuration farq ki wajah se deployments fail nahi hote.

**Docker** application aur uski dependencies ko **containers** mein package karta hai — OS-level virtualization ki halki shakal. Har jagah ek jaisa runtime deta hai.

> **Correction:** speaker ne kaha Docker "virtualization ke liye" hai. Zyada durust: Docker **containerization** hai (OS-level, host kernel share), VMs jaisi hardware virtualization nahi.

### Q41. [Intermediate] Continuous monitoring kyun zaroori hai?

*Source: Video Q40 · Status: **[Verified]***

Continuous monitoring deploy hue software ke **masail aur kamzoriyon ko waqt par pakarne** deti hai. Yeh **kharcha kam** karti hai kyun ke masle incident se pehle mil jate hain, is se pehle ke maali ya reputation ka nuqsan ho — yeh **proactive** hai, reactive nahi. Is mein continuous auditing, monitoring aur transaction inspection shamil hain.

### Q42. [Intermediate] MongoDB image banane ki Dockerfile likhein.

*Source: Video Q49 · Status: **[Updated]***

**Dockerfile** mein image banane ki saari hidayaat hoti hain; containers us image se chalte hain.

- **`FROM`** — **base image** (Ubuntu, Red Hat, **Alpine**, Windows…), **Docker Hub** (public registry) se pull.
- **`MAINTAINER`** — image ka banane wala (deprecated, neeche dekhein).
- **`RUN`** — build ke dauran commands: `apt-get update`, MongoDB repository key add, repo ko `/etc/apt/sources.list.d/mongodb.list` mein add, MongoDB install, `mkdir -p /data/db`.
- **`EXPOSE 27017`** — MongoDB ka port batata hai; chalate waqt `-p 27017:27017` se host par khulta hai.
- **`ENTRYPOINT` / `CMD`** — chalne wala process: `/usr/bin/mongod --port 27017`.

Chalte container ke andar (`docker exec`) aap ko taqreeban **sirf mongod process** nazar aayega — isi liye containers halke hain.

> **Updates:** `MAINTAINER` **deprecated** hai — `LABEL org.opencontainers.image.authors="..."` use karein. Purane `mongodb-10gen` packages aur repo URL ab bekaar hain; amal mein **official `mongo` image** (`FROM mongo:8`) use karein. Note: sirf `EXPOSE` host par port nahi kholta — `-p` kholta hai.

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

### Q43. [Intermediate] Docker Compose kya hai?

*Source: Video Q51 · Status: **[Updated]***

Dockerfile **ek image/container** batati hai. **Docker Compose** se aap **kai containers ek saath** ek **YAML** file mein define aur chala sakte hain — jaise web app container, Postgres database container aur Redis cache container — aur teeno ko **ek command** se start karein.

> **Update:** Compose v2 ab Docker CLI ka plugin hai: **`docker compose up`** (space ke saath) use karein. Purana alag `docker-compose` (v1) khatam ho chuka. File aam taur par `compose.yaml` hoti hai, aur upar wali `version:` key ki ab zaroorat nahi.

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

### Q44. [Intermediate] Terraform kya hai, aur yeh kaise kaam karta hai (plan, apply, state, modules)?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Terraform** declarative **Infrastructure as Code** tool hai: aap **chahiye wala infrastructure** (VMs, networks, buckets, Kubernetes clusters) **HCL** files mein likhte hain, aur Terraform **providers** (AWS, Azure, GCP, Kubernetes…) ke zariye asal resources banata ya badalta hai.

| Step / idea | Kya karta hai |
|---|---|
| `terraform init` | Providers aur modules download |
| `terraform plan` | Kuch karne se pehle **kya badlega** dikhata hai |
| `terraform apply` | Changes karta hai |
| `terraform destroy` | Jo manage karta hai sab hata deta hai |
| **State file** | Code ko asal resources se jorti hai; **remote backend** (S3, Terraform Cloud) mein **locking** ke saath rakhein — haath se edit ya secrets ke saath commit kabhi nahi |
| **Modules** | Dobara use hone wale hisse (jaise har environment ke liye ek "vpc" module) |

**Terraform vs Ansible:** Terraform infrastructure **banata** hai (servers create); Ansible un par chalne wali cheezein **configure** karta hai (packages, files, services). Bohot si teams dono use karti hain.

> **Update:** Aug 2023 se Terraform ke naye versions **Business Source License (BSL)** par hain — source-available, open source nahi. **OpenTofu** Linux Foundation ke neeche open-source, drop-in fork hai. HashiCorp ab **IBM** ka hai (deal Feb 2025 mein mukammal).

```hcl
# main.tf
provider "aws" { region = "us-east-1" }

resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"   # example AMI id
  instance_type = "t3.micro"
  tags = { Name = "web-server" }
}
```

### Q45. [Intermediate] Kubernetes ke main objects samjhayen — Pod, Deployment, Service, ConfigMap, Secret — aur Helm.

*Source: Added (not in video) · Status: **[Added - not in video]***

| Object | Kya hai |
|---|---|
| **Pod** | Sab se chhoti unit — ek ya zyada containers jo network aur storage share karte hain |
| **Deployment** | Pod ki **N replicas** chalati rehti hai, **rolling updates** aur **rollbacks** karti hai |
| **Service** | **Pakka naam/IP** jo Pods mein load-balance karta hai (ClusterIP, NodePort, LoadBalancer) |
| **Ingress** | Bahar se Services tak HTTP routing |
| **ConfigMap / Secret** | Pods mein daali jane wali configuration aur hassas values (Secrets sirf base64 hain — RBAC/encryption se bachayen) |
| **Namespace** | Ek cluster mein teams ya environments alag karta hai |

**Helm** **Kubernetes ka package manager** hai: **chart** app ki saari YAML variables (`values.yaml`) ke saath jorta hai, taa ke ek command (`helm upgrade --install`) se install ya upgrade ho.

**Toota Pod debug karna:** `kubectl get pods` (status: CrashLoopBackOff, ImagePullBackOff, Pending) → `kubectl describe pod` (events) → `kubectl logs` (app errors).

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

### Q46. [Intermediate] Docker gehrai se — image layers, multi-stage builds, aur CMD vs ENTRYPOINT kya hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

- **Layers:** Dockerfile ki har instruction ek **read-only layer** banati hai jo **cache** hoti hai. Kam badalne wale steps (dependencies install) aksar badalne walon (source copy) se **pehle** rakhein taa ke rebuild tez ho.
- **Multi-stage build:** bari "builder" image mein compile karein, phir **sirf natija** chhoti runtime image mein copy → chhoti, mehfooz images, compilers ya source code ke baghair.
- **CMD vs ENTRYPOINT:** `ENTRYPOINT` container ka **pakka program** hai; `CMD` **default arguments** (ya default command) deta hai jise `docker run … <args>` badal sakta hai.
- **Achhi practice:** chhoti base images (alpine, distroless, slim), **non-root user** se chalayen, `.dockerignore`, versions pin, images scan (Trivy), secrets image mein kabhi nahi.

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

### Q47. [Intermediate] DevOps engineer ko cloud ki kaun si buniyadi baatein maloom honi chahiye (AWS misaal)?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Shoba | AWS service | Yeh jaanein |
|---|---|---|
| Compute | **EC2**, Lambda | VMs vs serverless functions; auto scaling |
| Storage | **S3**, EBS | Object storage vs disks; artifacts, backups, Terraform state ke liye S3 |
| Identity | **IAM** | Users, roles, policies; **least privilege**; lambi chalne wali keys nahi, roles |
| Network | **VPC**, subnets, security groups | Public vs private subnets; firewall rules |
| Containers | **EKS**, ECS, ECR | Managed Kubernetes, container service, image registry |
| Monitoring | CloudWatch | Metrics, logs, alarms |

**CI/CD kahan fit hota hai:** pipeline image banati hai, **ECR** par push karti hai, aur **EKS/ECS** par deploy — infrastructure **Terraform/CloudFormation** se bana hota hai. Azure aur GCP mein yahi hisse doosre naamon se hain.

### Q48. [Intermediate] Artifact repository kya hai, aur hum isay kyun use karte hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Artifact repository** **builds ke version wale outputs** rakhti hai — JAR/WAR files, npm/pip packages, Helm charts aur **Docker images**. Misalein: **Nexus**, **JFrog Artifactory**, aur container registries (**Docker Hub, Amazon ECR, GitHub Container Registry**).

**Kyun:**

- **Build once, deploy many** — dev, QA aur prod **wahi tested artifact** deploy karte hain, dobara build nahi.
- **Traceability aur rollback** — har version mehfooz; purana version seconds mein dobara deploy.
- **Dependency proxy/cache** — Maven Central ya npm sust ho tab bhi tez, qabil-e-aitbaar builds.
- **Security** — artifacts scan, kaun publish kar sakta hai control.

### Q49. [Intermediate] Observability ke teen sutoon (logs, metrics, traces) kya hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Monitoring** batati hai **ke** kuch ghalat hai; **observability** system ke data se **kyun** dhoondne mein madad karti hai.

| Sutoon | Kya hai | Tools |
|---|---|---|
| **Metrics** | Waqt ke saath numbers — CPU, latency, error rate, requests/sec | Prometheus, Grafana, CloudWatch |
| **Logs** | Apps aur systems ke waqt ke saath events | ELK (Elasticsearch, Logstash, Kibana), Loki |
| **Traces** | **Ek request ka bohot si microservices mein** raasta, har qadam ka waqt | Jaeger, Grafana Tempo |

**OpenTelemetry** vendor-neutral standard hai (SDKs + collector) jo teenon banata aur bhejta hai.

### Q50. [Intermediate] DevOps mein secrets kaise manage karte hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

- **Secrets kabhi Git mein nahi** — code, Dockerfiles ya Terraform files mein nahi. Leak pakarne ke liye **secret scanning** (jaise GitHub secret scanning, gitleaks); leak hui key ko sirf delete nahi, **rotate** karna zaroori hai.
- Inhein **central secret manager** mein rakhein: **HashiCorp Vault**, **AWS Secrets Manager**, **Azure Key Vault**, GCP Secret Manager.
- CI/CD mein tool ka **credentials store** (Jenkins Credentials, GitHub Actions secrets) — values logs mein chhupi rehti hain.
- Lambi chalne wali keys ki bajaye **kam waqt ke, khud jaari hone wale credentials** (IAM roles, CI se cloud tak OIDC, Vault dynamic secrets).
- Kubernetes mein RBAC aur encryption at rest ke saath Secrets, ya vault se sync (External Secrets Operator, Sealed Secrets).


## Hissa 3 — Advanced

### Q51. [Advanced] Kya Puppet module seedha Puppet agent par deploy ho sakta hai?

*Source: Video Q36 (audience question) · Status: **[Verified]***

**Haan.** Har module mein class honi chahiye; main (default) class ka naam module jaisa hota hai. Aap woh module/class seedha agent par laga sakte hain — jaise node ko assign karein, ya `puppet apply` se locally chalayen.

### Q52. [Advanced] Cloud par infrastructure provision karne ke liye kaun behtar hai — Puppet ya Chef?

*Source: Video Q37 (audience question) · Status: **[Updated]***

Dono barabar taqatwar hain; team ke tajurbe aur dilchaspi par munhasir (licensing kharcha bhi milta julta). Speaker ki raye: **Puppet** **OpenStack** ke saath aam tha, aur **AWS** par **Chef** default tha kyun ke **AWS OpsWorks** Chef se jura hua tha — magar dono chalte hain.

> **Update:** **AWS OpsWorks for Chef Automate ka end of life 5 May 2024** aur **OpsWorks Stacks ka 26 May 2024** ko ho gaya — is liye yeh wajah ab nahi rahi. Aaj cloud provisioning aam taur par **Terraform / OpenTofu, CloudFormation ya Pulumi** se hoti hai, aur Puppet/Chef/Ansible baad mein servers configure karte hain.

### Q53. [Advanced] Kaun behtar hai — push ya pull configuration management?

*Source: Video Q39 (audience question) · Status: **[Verified]***

**Halaat par munhasir hai.** **Push** **ek dafa ya zaroorat par** kaam ke liye munasib hai, jaise servers provision karna. **Pull** un servers ke liye munasib hai jo pehle se environment mein chal rahe hon aur unhein **musalsal updates** milte rehne chahiyen (agents check-in kar ke drift theek karte hain).

### Q54. [Advanced] Nagios kaise kaam karta hai?

*Source: Video Q41 · Status: **[Verified]***

**Nagios** open-source monitoring tool hai jis mein **central Nagios server** applications aur servers ko monitor karta hai. Basic install mein taqreeban kuch nahi hota — **sab kaam plugins karte hain** (ek CPU ke liye, ek disk space ke liye waghera). Server mein **scheduler** hota hai jo plugins ko baar baar chalata hai.

**Flow:**

1. Nagios (scheduler) **plugin chalata** hai.
2. Plugin **status check** karta hai (local ya remote host par) aur natija leta hai.
3. Plugin **natija Nagios ko** process ke liye bhejta hai.
4. Nagios **web GUI mein dikhata** hai aur **admins ko ittila** deta hai (email/SMS).

Remote hosts ke liye extra agent chahiye — NRPE dekhein.

Agar Nagios par kaam nahi kiya, speaker ka mashwara mukhtasar jawab: "Nagios server sahi plugins ke saath install karein; plugins CPU, memory waghera web UI ko report karte hain; remote hosts ke liye remote plugin executor install karein."

### Q55. [Advanced] NRPE (Nagios Remote Plugin Executor) kya hai?

*Source: Video Q42 · Status: **[Updated]***

**Remote** Linux/Unix hosts monitor karne ke liye remote host par **NRPE** install karein. **Nagios server** **`check_nrpe`** plugin chalata hai jo remote host ke NRPE daemon se (**SSL/TLS** par) connect hota hai. NRPE wahan local plugins chalata hai — `check_disk`, `check_load`, `check_http`, `check_ftp`… — aur natije wapas karta hai jo Nagios web interface mein dikhata hai.

> **Correction:** speaker ne ek jagah ulta kaha — **NRPE remote host par chalta hai**; **`check_nrpe` Nagios server par**.
>
> **Update:** **NRPE deprecated** hai (4.0.1 ke baad naye features nahi); Nagios naye systems ke liye **NCPA** (Nagios Cross-Platform Agent) ka mashwara deta hai.

### Q56. [Advanced] Nagios external commands kab check karta hai?

*Source: Video Q43 · Status: **[Verified]***

Nagios external commands check karta hai:

1. **Baqaida waqfon par** jo main configuration file (`nagios.cfg`) mein **`command_check_interval`** option se set hon.
2. **Event handlers chalne ke foran baad** — taa ke agar event handler Nagios ko commands bheje to foran amal ho.

### Q57. [Advanced] Nagios mein active aur passive checks mein kya farq hai?

*Source: Video Q44 · Status: **[Verified]***

| Active checks | Passive checks |
|---|---|
| **Nagios shuru karta** hai | **Bahar ki application/process** karti hai aur natije Nagios ko bhejti hai |
| **Baqaida schedule** par | Schedule se bandhe nahi — jab kuch ho tab bheje jate hain |
| Aam checks | **Asynchronous** services ke liye jinhein poll karna mushkil ho, aur **firewall ke peeche** hosts jahan Nagios na pohanch sake |

### Q58. [Advanced] Flapping kya hai, aur Nagios isay kaise pakarta hai?

*Source: Video Q45 · Status: **[Verified]***

**Flapping** tab hota hai jab koi host ya service **bohot jaldi jaldi state badle** (red → green → red …), jis se bohot se uljhan wale alerts aate hain.

**Nagios kaise pakarta hai:**

1. Host/service ke **aakhri 21 checks** ke natije mehfooz karta hai.
2. Un state changes se **percent state change** nikalta hai.
3. Jab yeh percentage pehli dafa **high flap threshold se upar** jaye to host/service **flapping shuru** maani jati hai.
4. Jab percentage **low flap threshold se neeche** aaye to **flapping khatam**.

Flapping ke dauran Nagios uski notifications rok deta hai.

### Q59. [Advanced] Kaun behtar hai — Nagios ya Splunk?

*Source: Video Q46 (audience question) · Status: **[Updated]***

Speaker ki raye: Nagios bohot use hota hai aur support zyada hai, magar **install aur manage karna mushkil** hai aur mahārat chahiye; **Splunk asaan** hai. Nagios is liye mashhoor hai ke shuru se mojood hai (aur bohot se OpenStack setups mein use hua).

> **Note:** dono alag masle hal karte hain — **Nagios** check karta hai hosts/services chal rahe hain ya nahi (availability monitoring); **Splunk** **logs/machine data** jama aur search karta hai (paid). Naye stacks mein aksar **Prometheus + Grafana**, Zabbix, Datadog ya ELK/OpenSearch stack hota hai.

### Q60. [Advanced] Bari application microservices mein toot gayi hai, har ek ki apni dependencies. Containers mein chalayenge ya virtual machines mein?

*Source: Video Q48 · Status: **[Verified]***

**Containers.** VMs ke saath har microservice ke liye alag VM chahiye hoti — bohot CPU aur kai GB memory. Containers **halke** hain: har ek sirf apni ek service apni dependencies ke saath chalata hai, shared hardware par — laptop par bhi har microservice ka container chal sakta hai.

### Q61. [Advanced] Samjhayen ke Docker poore SDLC mein kaise use hota hai (yaksan environments).

*Source: Video Q50 · Status: **[Verified]***

1. Aap ka code (jaise httpd web app) aur **Dockerfile** **Git** mein hain.
2. Dockerfile: `FROM ubuntu`, `RUN apt-get update && apt-get install …`, code ko image mein `COPY`, service start.
3. **Jenkins** har commit ke baad image banata hai aur **test container** chalata hai; us par tests chalayen (jaise **Selenium**).
4. **Wahi Dockerfile/image** **staging aur production** containers chalane ke liye use hoti hai.

Kyun ke har jagah source ek hi hai, environment **yaksan** rehta hai — "meri machine par to chalta hai" wale masle khatam. Images **Docker Hub** ya private registry se aati / wahan push hoti hain.

### Q62. [Advanced] LAMP stack ke liye Chef/Puppet use karein ya Docker? Agar Docker hai to Chef/Puppet jaise tools ki zaroorat kyun?

*Source: Video Q52, Q53 (audience questions) · Status: **[Verified]***

**Dono chalte hain.** LAMP = Linux, Apache (ya Nginx), MySQL, PHP.

- **Chef/Puppet:** cookbook/manifest likhein jo saare packages install kare aur node par chalayen.
- **Docker:** LAMP image banayen (ya Docker Hub se lein), push karein, teams pull kar ke containers chalayen — halka.

**Kab CM tools behtar:** har app containers ke liye munasib nahi — shayad Apache, MySQL aur PHP ke liye pehle se alag (physical/virtual) servers hon; tab Puppet/Chef se unke packages aur configuration manage karein.

**Docker ke saath CM tools kyun?** Container ko khud kam CM chahiye, magar **host machines** provision aur tayyar karni parti hain — Docker engine, Git jaisi zaroori cheezein, users, security settings. Yeh Chef/Puppet/Ansible karte hain. Enterprise level par **dono mil kar behtareen natija** dete hain — har ek ka apna kaam hai.

### Q63. [Advanced] Kya DevOps microservice architecture ki madad ke liye laya gaya?

*Source: Video Q54 (audience question) · Status: **[Verified]***

**Sirf us ke liye nahi.** DevOps configuration management aur Infrastructure as Code ke khayalat ke saath aaya. Yeh **har architecture** (purani service-oriented architectures samet) ke liye agility aur release quality ke liye zaroori hai. Magar **microservices ke liye taqreeban lazmi** hai — DevOps practices ke baghair bohot si alag alag deploy hone wali services nahi chal saktin.

### Q64. [Advanced] Kubernetes kya hai aur Docker ke saath kyun use hota hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

Docker ek host par containers chalata hai; **Kubernetes machines ke cluster par containers ko orchestrate** karta hai. Yeh **scheduling** (kaun sa container kahan chale), **scaling**, **self-healing** (fail container dobara start), **rolling updates/rollbacks**, **service discovery aur load balancing**, aur config/secrets sambhalta hai. Bunyadi objects: **Pod, Deployment, Service, ConfigMap, Secret, Ingress**. Managed versions: EKS, AKS, GKE.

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

### Q65. [Advanced] Prometheus aur Grafana kya hain (modern monitoring / observability)?

*Source: Added (not in video) · Status: **[Added - not in video]***

- **Prometheus** — open-source monitoring system jo targets se **time-series metrics pull (scrape)** karta hai, mehfooz karta hai, **PromQL** se query, aur **Alertmanager** se alerts bhejta hai.
- **Grafana** — Prometheus aur bohot se data sources ke liye **dashboards aur visualisation**.
- **Observability** = **metrics + logs + traces** (jaise Prometheus, Loki/ELK, Jaeger/Tempo, OpenTelemetry). Yeh webinar ke Nagios jaise checks ka naya roop hai.

### Q66. [Advanced] DevSecOps / shift-left security kya hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**DevSecOps** DevOps pipeline ke **har marhale mein security** shamil karta hai, sirf aakhir mein check karne ki bajaye ("**shift left**" = pehle test). Aam pipeline checks: **SAST** (code scanning, jaise SonarQube), **dependency/SCA** scanning, **container image scanning** (jaise Trivy), **IaC scanning** (jaise Checkov), **secret scanning**, aur chalti apps par **DAST**. Secrets vault mein (HashiCorp Vault, AWS Secrets Manager), code mein nahi.

### Q67. [Advanced] Blue-green aur canary deployments kya hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Strategy | Kaise kaam karti hai | Faida |
|---|---|---|
| **Blue-green** | Do ek jaise environments; khali wale (green) par deploy, test, phir **saara traffic** blue se green par | Foran rollback — wapas switch |
| **Canary** | Naya version pehle **thore % users/servers** ko, metrics dekhein, phir dheere dheere barhayen | Kharab release ka asar mehdood |
| **Rolling** | Instances ko thore thore kar ke badalna | Extra environment ki zaroorat nahi |

### Q68. [Advanced] GitOps kya hai, aur Argo CD kaise kaam karta hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**GitOps** production mein kya chalna chahiye is ke liye **Git ko ek hi sachai ka zariya** banata hai. System **sirf Git badal kar** badalte hain (pull request → review → merge).

**Argo CD** (CNCF graduated project, Flux ki tarah) **Kubernetes cluster ke andar** chalta hai, manifests/Helm charts ki **Git repo dekhta** rehta hai, aur **musalsal reconcile** karta hai: agar live cluster Git se mukhtalif ho ("drift"), wapas sync kar deta hai.

| Push-based CD (purana) | Pull-based GitOps |
|---|---|
| CI server cluster mein `kubectl apply`/`helm` chalata hai | Cluster ke andar agent Git se pull karta hai |
| CI ko cluster credentials chahiye | Cluster credentials cluster se bahar nahi jate |
| Drift pata nahi chalta | Drift pakra aur theek hota hai |

**Aam taqseem:** Jenkins/GitHub Actions **CI** (build, test, image push, GitOps repo mein image tag update); Argo CD **CD**. **Rollback = `git revert`.** Argo Rollouts canary aur blue-green deta hai.

### Q69. [Advanced] SLI, SLO, SLA aur error budgets kya hain? SRE teams incidents kaise handle karti hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Istilah | Matlab | Misaal |
|---|---|---|
| **SLI** (indicator) | Service ki sehat ka **napa gaya** number | Is mahine 99.95% requests kamyab |
| **SLO** (objective) | Team ka **hadaf** | Har 30 din mein 99.9% kamyabi |
| **SLA** (agreement) | Customers ke saath **muahida**, jurmane ke saath | 99.5% se kam ho to refund |
| **Error budget** | Ijazat wali nakami = 100% − SLO | 0.1% ≈ har 30 din mein 43 minute errors |

Error budget bacha ho to team **tez release** karti hai; khatam ho jaye to **releases dheeme** kar ke reliability theek karti hai.

**Incident response:** pata chalna (alerts) → **incident commander** muqarrar → **pehle asar kam karein** (rollback, scale, feature flag off) → status batate rahein → asal wajah dhoondein → **blameless postmortem** likhein, action items ke saath taa ke dobara na ho.

### Q70. [Advanced] Scenario: deployment ke foran baad production band ho gaya. Aap kya karenge?

*Source: Added (not in video) · Status: **[Added - not in video]***

1. **Tasdeeq aur daira** — dashboards aur alerts: kaun si service, kitne users, kab se? Kya shuru hone ka waqt deploy se milta hai?
2. **Pehle service bahal karein — rollback.** Pichla artifact dobara deploy (`kubectl rollout undo`, `helm rollback`, blue-green wapas switch, feature flag off, ya GitOps mein `git revert`). Users band hon to production mein debug na karein.
3. **Batayen** — team/stakeholders ko khabar, status page update.
4. **Tehqeeq** — release ka diff, logs aur traces, config/secret/DB migration changes check karein.
5. **Mehfooz fix** — theek karein, aisa **test** jorein jo isay pakre, normal pipeline se release.
6. **Blameless postmortem** — tests/canary ne kyun nahi pakra? Hifazat jorein (canary, smoke tests, health checks).

### Q71. [Advanced] Scenario: microservice application ke liye CI/CD pipeline design karein.

*Source: Added (not in video) · Status: **[Added - not in video]***

**Har microservice (apni repo ya folder, apni pipeline):**

1. **Source:** feature branch → **pull request** → review; webhook CI shuru karta hai.
2. **CI:** build → **unit tests** → code quality (SonarQube) → dependency + secret scan → **Docker image** banayen (multi-stage) → **image scan** (Trivy) → **registry** par na badalne wale tag (git SHA / semver) ke saath push.
3. **Dev/staging tak CD:** **GitOps repo** mein image tag update; Argo CD deploy karta hai; **integration aur smoke tests** chalayen.
4. **Production:** manual approval (**continuous delivery**) ya khud-ba-khud (**continuous deployment**), **canary ya blue-green** ke saath, kharab metrics par khud rollback.
5. **Chalana:** metrics, logs, traces, alerts; pipeline napne ke liye **DORA metrics**.

**Infrastructure** (clusters, databases) **Terraform** mein; **secrets** vault mein; wahi artifact har environment se guzarta hai.


## Important sayings (ahem baatein)

| # | Speaker | Saying |
|---|---|---|
| 1 | Pradeep | "DevOps ka asal maqsad high quality ke saath tez releases dena hai." |
| 2 | Pradeep | "Agile ek methodology hai; DevOps ek practice hai." |
| 3 | Pradeep | "Nightly builds continuous integration nahi hain." |
| 4 | Pradeep | "Agar interviewer yeh poochhe to woh shayad aap se 'push' ka jawab expect kar raha hai." |
| 5 | Pradeep | "Kabhi aap interviewer se zyada jaante hon, phir bhi wahi jawab dein jo poocha gaya hai." |
| 6 | Pradeep | "Chef aur Puppet ka apna kaam hai, Docker ka apna — dono ko mila kar use karein." |

## References (hawale)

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

## Validation table (tasdeeq)

Official documentation se check kiya, tareekh: 2 Dec 2026.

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

## Key Takeaways (khulasa)

1. **DevOps** = practice + culture jo dev, QA aur ops ko **tez, high-quality releases** ke liye jorta hai; areas: SCM, CI, continuous testing, CM/IaC, continuous monitoring.
2. **Agile** development methodology hai (Scrum sprints); **DevOps** release aur operations samet poora SDLC cover karta hai.
3. DevOps ki zaroorat = zyada deployments, kam failure rate, kam lead time, jaldi recovery — aaj **DORA metrics** se napte hain.
4. Aam chain: **Git → Maven → Nexus → Jenkins → Selenium → Ansible/Puppet/Chef ya Docker → monitoring**.
5. **Git** distributed hai (poori repo ki copy); **SVN** centralized (sirf workspace).
6. Git commands: `git revert <hash>` (push hue commit ka mehfooz undo), `git diff-tree --no-commit-id --name-only -r <hash>`, `git reset --soft HEAD~N` + commit (squash), `git bisect` (kharab commit dhoondna).
7. **CI** = har commit par build aur test; nightly builds CI **nahi**. **Continuous delivery** = hamesha release-ready; **continuous deployment** = khud production par.
8. Jenkins: kaam plugins karte hain; **controller + agents** (purana: master/slave); global security, LDAP/AD, matrix authorization, audits se secure; `JENKINS_HOME` ka backup; **Jenkinsfile** use karein.
9. CM phases: identification → change control → status accounting → audit. Asset mgmt = paisa; config mgmt = operations.
10. **Push** (Ansible) vs **pull** (Puppet, Chef). Puppet: facts → catalog → apply → report. Chef: workstation → server ← chef-client **pull** karta hai.
11. Chef resources **tarteeb se** lagata hai; default actions: file → `:create`, package → `:install`, service → `:nothing`.
12. Nagios: plugins + scheduler, remote hosts ke liye **NRPE** (ab NCPA), active vs passive checks, **aakhri 21 checks** se flapping.
13. Containers **host kernel share** karte hain (namespaces, cgroups) — chhote aur tez; microservices ke liye behtareen. `MAINTAINER` ki jagah `LABEL`; multi-container apps ke liye `docker compose up`.
14. CM tools aur Docker **mil kar** kaam karte hain — CM hosts tayyar karta hai, Docker apps package karta hai; Kubernetes containers orchestrate karta hai.
15. Purane webinar ki baatein update: Jenkins/Puppet naam, AWS OpsWorks band (2024), NRPE deprecated, Compose v1 khatam.
16. **Terraform** infrastructure banata hai (init → plan → apply, locking ke saath remote state); Ansible usay configure karta hai. Naya Terraform = BSL licence; **OpenTofu** = open-source fork.
17. **Kubernetes:** Pod → Deployment (replicas, rolling updates) → Service; config ConfigMap/Secret mein; **Helm** package karta hai. **GitOps/Argo CD** Git se pull kar ke reconcile karta hai.
18. Ops skills: artifact repositories (build once, deploy many), **logs + metrics + traces** (OpenTelemetry), secrets vault mein, **SLO/error budgets**, aur deploy se production toote to **pehle rollback**.

## Corrections table (durustiyan)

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
