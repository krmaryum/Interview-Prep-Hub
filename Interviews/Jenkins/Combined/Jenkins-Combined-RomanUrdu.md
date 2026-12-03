# Jenkins — Combined Interview Notes (Roman Urdu)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Jenkins (CI/CD automation server) — interview preparation |
| **Mode** | Combined Mode — 2 videos merged, duplicates removed, validated with current official docs |
| **Video 1** | Edureka — Jenkins Tutorial: Continuous Integration overview with demo — speaker: Edureka trainer (name not stated) — link: https://youtu.be/p2MZdAP2lIg |
| **Video 2** | Edureka — Jenkins Interview Questions — speaker: Arvind (Edureka) — link: https://youtu.be/2AVp9kie6s8 |
| **Date checked** | 2 Dec 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance (ek nazar mein)

| Item | Details |
|---|---|
| **Speakers** | Video 1: Edureka trainer (naam nahi bataya) · Video 2: Arvind (Edureka) |
| **Interviewer** | Koi nahi — slides aur live demos wali Q&A teaching videos (CentOS install, freestyle job, Maven pipeline) |
| **Channel** | Edureka (YouTube) |
| **Date / length** | Transcripts mein nahi bataya gaya |
| **Original sawal** | Video 1 ≈ 30 + Video 2 ≈ 50 sawal |
| **Is file mein** | 60 sawal (dohraye gaye mila diye; 13 current practice se add kiye) |
| **Har level ke sawal** | Beginner 18 · Intermediate 27 · Advanced 15 |
| **Validation natija** | Verified 18 · Updated 23 · Wrong in video 6 · Added 13 |
| **Main topics** | CI ki zaroorat aur fawaid, Jenkins vs Hudson/Bamboo, install aur service, freestyle jobs, plugins, notifications, controller/agent, security, pipelines (scripted vs declarative), Jenkinsfile, post/parameters, Git, triggers aur cron, env vars, JENKINS_HOME backup, Job DSL, multibranch, cloud, Kubernetes, Blue Ocean, CD; izafa: GitHub webhooks, options/when/stash, upstream/downstream, troubleshooting, CLI/REST API, Jenkins vs GitHub Actions/GitLab CI, SonarQube + Docker + K8s wali end-to-end Jenkinsfile, pipelines mein Docker, scaling aur HA |
| **Video mapping** | Links transcript files ke share hone ki tarteeb se jore gaye |

### Is file ko kaise parhein

- Sawal **Beginner → Intermediate → Advanced** tarteeb mein hain. Har sawal ke saath level aur video mein original sawal number (jaise *Video Q7*) hai, taa ke recording mein dhoond saken.
- **[Verified]** = aaj bhi durust · **[Updated]** = purana/deprecated, durust kiya · **[Wrong in video]** = sahi jawab diya · **[Added - not in video]** = ahem sawal jo video mein nahi tha.
- Har tabdeeli **Validation table** mein, har ghalat suna gaya lafz **Corrections table** mein. Transcript ke sponsor ads hata diye gaye.

## Overview Table (jaiza)

(Also saved as image: `Jenkins-Combined-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | Continuous Integration ki zaroorat kyun hai? Is se pehle kya masail thay? | Late integration of many developers' code, slow manual testing/debugging, infrequent releases | `-` | Verified |
| 2 | Beginner | Continuous Integration kya hai, aur kaise kaam karta hai? | Merge every developer's work into the mainline often; each commit triggers automated build + tests + feedback | `-` | Updated |
| 3 | Beginner | CI ke kya fawaid hain? (Amazon aur Adobe ki misaalein) | Faster, frequent releases; automated build/test/deploy; instant notifications; Adobe 60% faster; Amazon deploys very frequently | `-` | Updated |
| 4 | Beginner | Jenkins kya hai? | Open-source automation server written in Java, plugin-based, for CI/CD; MIT licence; runs on any OS | `java -jar jenkins.war` | Updated |
| 5 | Beginner | Jenkins aur Hudson ka kya ta'alluq hai? | Hudson was the earlier name; renamed Jenkins in 2011 after a dispute with Oracle | `-` | Verified |
| 6 | Beginner | Jenkins use karne ke kya fawaid hain? | Catch build failures at integration stage, automatic build reports and notifications, CI/agile/TDD, early bug tracking | `-` | Verified |
| 7 | Beginner | Jenkins use karne ki pre-requisites kya hain? | An accessible source code repository (e.g. Git) and a working build script (e.g. Maven) checked into it | `-` | Verified |
| 8 | Beginner | Jenkins zyada tar kin do components se jura hota hai, aur kaun se SCM tools support karta hai? | Version control (Git, SVN…) and build tools (Maven…); SCM — Git, SVN, Mercurial, Perforce, CVS, ClearCase, AccuRev, RTC | `-` | Updated |
| 9 | Beginner | Jenkins ka workflow (process) samjhayen. Jenkins se CI kaise hasil hota hai? | Commit → Jenkins detects (webhook/poll) → build → notify → deploy to test → automated tests → feedback → prod | `-` | Updated |
| 10 | Beginner | Maven kya hai, aur Maven ko Jenkins ke saath jorne ka kya faida hai? | Build management tool using pom.xml for dependencies and lifecycle; Jenkins runs mvn to build and test automatically | `mvn clean package` | Updated |
| 11 | Beginner | Groovy kya hai? | Apache language for the Java platform; Jenkins' scripting language (Pipeline, script console, Job DSL) | `-` | Verified |
| 12 | Beginner | Jenkins aur Bamboo mein kya farq hai? | Jenkins = free, open source, huge plugin ecosystem and community; Bamboo = Atlassian, paid (per agent), fewer plugins | `-` | Updated |
| 13 | Beginner | Aap kaun se doosre CI tools jaante hain? Kya Jenkins un se behtar hai? | TeamCity, Bamboo, CircleCI, GoCD, Travis CI, GitLab CI, GitHub Actions — each has strengths; no single best | `-` | Updated |
| 14 | Beginner | DevOps kya hai, aur Jenkins is mein kahan fit hota hai? | Dev + Ops practice for fast, continuous delivery; Jenkins automates build, test and deploy (CI/CD stage) | `-` | Verified |
| 15 | Beginner | Jenkins kaise install karte hain? | Install Java 21/25 → add Jenkins repo → install package → start service → open :8080 → unlock with initialAdminPassword → suggested plugins → admin user | `sudo systemctl enable --now jenkins` | Updated |
| 16 | Beginner | Jenkins ko manually start, stop aur restart kaise karte hain? | Windows service — jenkins.exe start/stop/restart; Linux — systemctl; or URLs /safeRestart, /restart | `sudo systemctl restart jenkins` | Updated |
| 17 | Beginner | Jenkins job kaise set up (create) karte hain? Freestyle job ke elements kya hain? | New Item → Freestyle project → SCM, triggers, build steps, post-build (archive, Javadoc, tests), notifications → Build Now → Console Output | `echo "hello from Jenkins"` | Updated |
| 18 | Beginner | Jenkins mein jobs (projects) ki kaun si qismein hain? | Freestyle, Pipeline, Multibranch Pipeline, Folder/Organization folder, Multi-configuration (matrix), Maven project | `-` | Updated |
| 19 | Intermediate | Jenkins mein plugins kya hain? Inhein kaise manage karte hain, aur kaun se mufeed hain? | Jenkins is plugin-based; Manage Jenkins → Plugins (Updates, Available, Installed, Advanced); Git, Pipeline, Maven, Docker, Kubernetes, credentials… | `jenkins-plugin-cli --plugins git workflow-aggregator` | Wrong in video |
| 20 | Intermediate | Jenkins notifications (Mailer) kaise bhejta hai? | Mailer / Email Extension plugin — email on success, failure, unstable; also Slack, Teams, SMS, ITSM | `post { failure { mail to: 'team@x.com', subject: 'Failed', body: env.BUILD_URL } }` | Verified |
| 21 | Intermediate | Jenkins master–slave (controller–agent) architecture samjhayen. Agent kaise add karte hain, aur woh kaise connect hota hai? | Controller schedules, agents run builds; any OS, on-prem or cloud; add via Manage Jenkins → Nodes; connect by SSH or inbound agent.jar | `java -jar agent.jar -url http://jenkins:8080/ -secret <s> -name agent1` | Wrong in video |
| 22 | Intermediate | Manage Jenkins → System (Configure System) mein kya configure kar sakte hain? | Executors, Jenkins URL, admin email, SMTP, global properties/env vars, tool locations | `-` | Updated |
| 23 | Intermediate | Jenkins users ko kaise authenticate aur authorise karta hai (security realms aur authorisation strategies)? | Authentication — Jenkins user DB, servlet container, LDAP/AD (+SAML/OIDC); Authorisation — matrix, project-based matrix, role-based; avoid "anyone can do anything" | `-` | Updated |
| 24 | Intermediate | Aap Jenkins ko kaise secure karenge? | Enable security, company directory (LDAP/SSO), (project) matrix auth, scripted rights, protect JENKINS_HOME, audits, updates, credentials store | `-` | Updated |
| 25 | Intermediate | Jenkins mein pipeline kya hai, aur kis liye use hoti hai? | Series of stages (build, test, package, deploy) as code; durable, can pause for approval, parallel, supports complex CD | `-` | Verified |
| 26 | Intermediate | Scripted aur declarative pipelines mein kya farq hai? Pipeline ki kitni qismein hain? | Both are Groovy-based and can live in a Jenkinsfile; declarative = pipeline {} block, simpler, structured (recommended); scripted = node {} block, full Groovy | `pipeline { agent any; stages { ... } }` | Wrong in video |
| 27 | Intermediate | Jenkinsfile kya hai, aur isay source control mein rakhne ke kya fawaid hain? | Text file with the pipeline definition, checked into Git; code review via PRs, audit trail, single source of truth | `Pipeline script from SCM → Script Path: Jenkinsfile` | Verified |
| 28 | Intermediate | Declarative pipeline mein agent directive aur post section kya hain? | agent = where to run (any, label, docker, none); post = steps after the run with conditions always, success, failure, unstable, changed, fixed, aborted, cleanup | `post { always { junit '**/target/*.xml' } }` | Updated |
| 29 | Intermediate | Jenkins mein parameters kya hain, aur build ke liye inhein kaise define karte hain? | Inputs to a build (string, choice, boolean, file…); "This project is parameterized" or the parameters directive at the top level of a pipeline | `parameters { choice(name: 'SUITE', choices: ['smoke','full']) }` | Wrong in video |
| 30 | Intermediate | Git ko Jenkins se kaise jorein aur job mein repository kaise clone karein? | Git plugin → job Source Code Management → Git → repo URL + credentials + branch (or git/checkout step in a Jenkinsfile) | `git url: 'https://github.com/org/app.git', branch: 'main', credentialsId: 'gh'` | Wrong in video |
| 31 | Intermediate | Build triggers kya hain, aur build kin tareeqon se schedule ho sakta hai? | SCM change (webhook / Poll SCM), Build periodically (cron), after other projects (upstream/downstream), manual, remote API | `triggers { pollSCM('H/5 * * * *') }` | Updated |
| 32 | Intermediate | Build ya SCM polling schedule karne ke liye Jenkins kaun sa syntax use karta hai? (cron) | Five fields MINUTE HOUR DOM MONTH DOW; 59 23 \* \* 1 = Monday 11:59 PM; use H to spread load | `59 23 * * 1` | Wrong in video |
| 33 | Intermediate | Jenkins ke kuch environment variables batayen jo aap ne shell script ya batch file mein use kiye. | JOB_NAME, BUILD_NUMBER, BUILD_URL, JOB_URL, NODE_NAME, WORKSPACE; Git plugin adds GIT_COMMIT, GIT_URL, GIT_BRANCH | `echo "$JOB_NAME` | Verified |
| 34 | Intermediate | Jenkins home directory kya hai? Jenkins ka backup kaise lein (aur jobs copy ya migrate kaise karein)? | JENKINS_HOME holds config XML, jobs, plugins, build history, secrets; back it up regularly; copy a job folder to clone it; ThinBackup / JCasC | `tar czf jenkins-home.tgz -C /var/lib jenkins` | Updated |
| 35 | Intermediate | Toota hua (broken) build dekh kar aap kya karte hain? | Read console output, check recent changes, reproduce locally with a clean workspace, fix or revert | `-` | Verified |
| 36 | Intermediate | Kya Jenkins mein automated tests chala sakte hain? | Yes — unit tests via Maven/Gradle, UI tests via Selenium; Jenkins shows results (JUnit) and notifies | `junit '**/target/surefire-reports/*.xml'` | Verified |
| 37 | Intermediate | Pipeline mein pehli job kamyab hui magar doosri fail. Aap kya karenge? | Fix the cause, then "Restart from Stage" (declarative pipelines) instead of re-running everything | `-` | Updated |
| 38 | Intermediate | Jenkins mein third-party tool kaise use karein? | Install the tool → install its plugin → configure in Manage Jenkins (Tools/System) → use it in jobs/pipelines | `-` | Verified |
| 39 | Intermediate | Jenkins mein credentials aur secrets kaise manage karte hain? | Credentials store (username/password, secret text, SSH key, file), scoped by folder; withCredentials / credentials() in pipelines; masked in logs | `withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) { ... }` | Added - not in video |
| 40 | Intermediate | GitHub webhook kaise set karein taa ke har push Jenkins chalaye? Agar builds trigger na hon to? | GitHub repo → Settings → Webhooks → https://&lt;jenkins&gt;/github-webhook/ ; job → "GitHub hook trigger for GITScm polling"; check Recent Deliveries, URL, reachability | `https://jenkins.example.com/github-webhook/` | Added - not in video |
| 41 | Intermediate | options aur when directives kya karte hain? stash/unstash aur archiveArtifacts mein kya farq hai? | options = timeout, retry, buildDiscarder, disableConcurrentBuilds, timestamps; when = run a stage only if (branch, env, expression); stash = pass files between stages in one run; archiveArtifacts = keep files after the build | `options { timeout(time: 30, unit: 'MINUTES'); buildDiscarder(logRotator(numToKeepStr: '10')) }` | Added - not in video |
| 42 | Intermediate | Ek job se doosri job kaise chalayen aur parameters kaise bhejein (upstream/downstream)? | build job: 'deploy-app', parameters: [string(name: 'VERSION', value: ...)], wait: true/false; or 'Build after other projects are built' trigger | `build job: 'deploy-app', parameters: [string(name: 'VERSION', value: env.BUILD_NUMBER)]` | Added - not in video |
| 43 | Intermediate | Troubleshooting: Jenkins sust hai, disk bhar gayi, agent offline hai, ya build phansa hai. Aap kya check karenge? | Slow → controller executors, heap/CPU, too many plugins/builds; disk → buildDiscarder, cleanWs, old workspaces/artifacts; agent offline → node log, Java version, network/secret; stuck → thread dump, timeout | `df -h /var/lib/jenkins` | Added - not in video |
| 44 | Intermediate | Scripts se builds chalane ke liye Jenkins CLI aur REST API kaise use karte hain? | API token (not password); POST /job/&lt;name&gt;/build or /buildWithParameters; /api/json for status; jenkins-cli.jar -webSocket build &lt;job&gt; | `curl -X POST -u user:API_TOKEN https://jenkins.example.com/job/app/buildWithParameters?VERSION=1.4.2` | Added - not in video |
| 45 | Intermediate | Jenkins vs GitHub Actions vs GitLab CI — aap phir bhi Jenkins kyun chunenge? | Jenkins = self-hosted, any SCM, 1,800+ plugins, full control, on-prem/air-gapped; but you maintain it. Actions/GitLab CI = built into the Git platform, YAML, hosted runners, less upkeep | `-` | Added - not in video |
| 46 | Advanced | Demo: aisi pipeline banayen jo Git se code le, Maven se build kare aur JAR banaye. | New Item → Pipeline → script with Preparation (git) → Build (mvn package, tests) → Results (archive JAR, junit) | `-` | Updated |
| 47 | Advanced | "Pipeline as code" kya hai? Multibranch pipeline aur organization folder kya hain? | Pipeline defined in a Jenkinsfile in the repo; multibranch auto-discovers branches/PRs with a Jenkinsfile; organization folders discover all repos | `-` | Verified |
| 48 | Advanced | Jenkins Job DSL kya hai? | Job DSL plugin — Groovy DSL to describe jobs as code + plugin that creates/updates them | `pipelineJob('app') { definition { cpsScm { ... } } }` | Verified |
| 49 | Advanced | Core plugin ka custom build kaise deploy karte hain? | Stop Jenkins → copy custom .hpi/.jpi to $JENKINS_HOME/plugins → delete expanded directory → (old - create .pinned) → start; or upload via Plugins → Advanced | `cp my-plugin.hpi $JENKINS_HOME/plugins/` | Updated |
| 50 | Advanced | Kya aap cloud computing jaante hain? Jenkins cloud environment mein kaise fit hota hai? | On-demand compute/storage over the internet; Jenkins automates CI/CD to the cloud; plugins for AWS (EC2, ECS), Azure, GCP; cloud agents | `-` | Verified |
| 51 | Advanced | Kubernetes kya hai, aur kya yeh Jenkins ke saath use ho sakta hai? | Container orchestration; Jenkins deploys to K8s (kubectl/Helm/Argo CD) and runs dynamic agents as pods (Kubernetes plugin) | `kubectl apply -f deploy.yaml` | Updated |
| 52 | Advanced | Jenkins mein Blue Ocean kya hai? | Redesigned pipeline UI (visual editor, clear stage view); deprecated July 2026 — use Pipeline Graph View / Stage View | `-` | Updated |
| 53 | Advanced | Continuous testing kya hai? | Automated tests run in every stage of the delivery pipeline for fast feedback on business risk | `-` | Verified |
| 54 | Advanced | Continuous delivery aur continuous deployment mein kya farq hai? | Delivery = always releasable, manual approval to production; deployment = every passing change goes to production automatically | `-` | Verified |
| 55 | Advanced | Jenkins Configuration as Code (JCasC) kya hai? | Define the whole controller configuration (security, agents, tools, credentials refs) in YAML kept in Git | `CASC_JENKINS_CONFIG=/var/jenkins_home/casc.yaml` | Added - not in video |
| 56 | Advanced | Jenkins shared libraries kya hain? | Reusable Groovy pipeline code in a separate Git repo (vars/, src/), loaded with @Library | `@Library('my-shared-lib') _` | Added - not in video |
| 57 | Advanced | Stages parallel kaise chalayen aur manual approval step kaise add karein? | parallel { } block inside a stage; input step / input directive to pause for approval before prod | `input message: 'Deploy to prod?'` | Added - not in video |
| 58 | Advanced | Scenario: end-to-end Jenkinsfile likhein — Git → Maven → SonarQube quality gate → Docker build aur push → Kubernetes par deploy. | checkout → mvn verify (tests) → withSonarQubeEnv + waitForQualityGate → docker build/push with credentials → kubectl/helm deploy (or update GitOps repo) → post notify & cleanup | `waitForQualityGate abortPipeline: true` | Added - not in video |
| 59 | Advanced | Jenkins pipelines mein Docker kaise use karte hain (Docker agents, images banana, Docker-in-Docker)? | agent { docker { image ... } } or dockerfile — clean, reproducible tools per build; build images with docker build or Kaniko/Buildah; host socket vs DinD trade-offs | `agent { docker { image 'maven:3-eclipse-temurin-21' } }` | Added - not in video |
| 60 | Advanced | Jenkins ko scale kaise karein, aur controller band ho jaye to kya hota hai (high availability)? | Scale out with agents (labels, cloud/K8s ephemeral agents), 0 executors on controller, split into several controllers per team; open-source Jenkins has no active-active HA → backups, JCasC, fast rebuild, durable pipelines | `-` | Added - not in video |

## Hissa 1 — Beginner

### Q1. [Beginner] Continuous Integration ki zaroorat kyun hai? Is se pehle kya masail thay?

*Source: Video 1 Q1; Video 2 Q1 (background) · Status: **[Verified]***

**CI ke baghair** (dono videos yahi takleef batati hain):

| Masla | Kya hota tha |
|---|---|
| **Integration** | Kai developers alag components par kaam karte (Developer A 1.0 par, B 1.2, 1.3…). Sab ka code ek sahi release mein jorna sab se bara challenge tha |
| **Bikhra hua workflow** | Log akele code karte, aksar version control se bahar, aur aakhir mein bare changes code base mein daal dete |
| **Kabhi kabhar releases** | Releases mein mahine lagte — jaise product banane, test karne aur bug-free karne mein **6 mahine** |
| **Debugging** | Hazaron lines ek saath merge → pecheeda bugs jo dhoondne mein din, hafte ya mahine lagte |
| **Manual testing** | Alag team haath se test karti; testing mein poora quarter lag jata |
| **Business par asar** | Products waqt par nahi → business ko IT se faida nazar nahi aata, investment par sawal; munafa kam |

CI chhote changes ko aksar integrate kar ke aur build, test aur feedback ko automate kar ke yeh masle hal karta hai.

### Q2. [Beginner] Continuous Integration kya hai, aur kaise kaam karta hai?

*Source: Video 1 Q3, Q4, Q5; Video 2 Q41 · Status: **[Updated]***

**Continuous Integration (CI)** woh practice hai jis mein **saare developers ki working copies ko aksar (din mein kai dafa) ek shared mainline mein merge** kiya jata hai aur **har change khud build aur test** hota hai.

**Kaise kaam karta hai:**

1. Developers code version control mein commit karte hain — **Git, GitHub, GitLab, Bitbucket, SVN**.
2. CI tool (jaise Jenkins) har naye commit par (ya schedule par) **code pull** karta hai.
3. Code ko khud **compile, test aur review** karta hai aur **neeche wale environment** (dev/QA) par deploy kar sakta hai.
4. Developers ko **foran feedback** (success/failure) milta hai. Pipeline set hone ke baad **insani dakhal bohot kam**.

Size ki koi had nahi — hazaron lines din mein kai dafa build ho sakti hain.

> **Corrections:** Video 1 ne kaha CI ki term "1991 mein extreme programming ke hisse ke tor par" aayi. Term **Grady Booch** ne 1991 mein pehli dafa use ki; **Extreme Programming (XP)** ne isay 1990s mein baad mein apnaya aur mashhoor kiya. Video 2 ne kaha CI code "rozana" test karta hai — asal CI **har commit** build aur test karta hai, din mein ek dafa nahi (nightly build CI nahi).

### Q3. [Beginner] CI ke kya fawaid hain? (Amazon aur Adobe ki misaalein)

*Source: Video 1 Q2, Q6 · Status: **[Updated]***

- **Raftaar:** build, package, test aur deploy **ek click se seconds mein**; din mein kai releases parallel.
- Success/failure ki **foran notifications** (email, SMS, ITSM tools, push) — taa ke **bilkul pata** ho build kahan fail hua.
- **Build tools** (Maven, Ant, Gradle) ke saath integration packaging, code review, deployment aur unit testing automate karta hai — jin par developers aadha waqt lagate the.
- Waqt aur mehnat bachti hai, releases aksar hote hain, process hamwar hota hai.

**Case studies (Video 1 ke mutabiq):**

- **Adobe** ko har update mein **6 mahine** tak lagte jab ke competitors aksar release kar ke market share le rahe the. CI apnane ke baad response time behtar hua, har change ke saath updates aaye, aur woh **taqreeban 60% tez** ho gaye.
- **Amazon** ausatan **har 11.6 second** mein code deploy karta hai.

> **Note:** Amazon ka "har 11.6 second" wala number **2011** ki ek talk se hai — aaj Amazon is se kahin zyada deploy karta hai. Adobe ki percentage ko speaker ki misaal samjhein.

### Q4. [Beginner] Jenkins kya hai?

*Source: Video 1 Q7; Video 2 Q1 · Status: **[Updated]***

**Jenkins** ek **open-source automation server hai jo Java mein likha gaya** hai, aur CI ke liye bane **plugins** ke saath. Yeh **software ko musalsal build aur test** karta hai taa ke developers changes asaani se jor saken aur users ko taaza build mile. Bohot se testing aur deployment tools se jur kar yeh **continuous delivery** bhi support karta hai.

- Development, build, testing, packaging aur deployment automate karta hai.
- VCS tools (**Git, Bitbucket, SVN**) aur build tools (**Maven, Ant, Gradle**) ke saath kaam karta hai.
- **MIT licence** ke tehat **free aur open source**; **Windows, Linux aur macOS** par chalta hai.
- Industry ka sab se zyada use hone wala CI tool (competitors: GitLab CI, GitHub Actions, waghera).

> **Corrections:** Video 1 ne kaha Jenkins "Apache Tomcat jaise software par chalta hai" — Jenkins aam taur par apne bundled **Jetty (Winstone)** server ke saath **standalone** chalta hai (`java -jar jenkins.war` ya OS packages). Tomcat optional hai, zyada test nahi hota, aur naye versions ke liye **Tomcat 10.1+** chahiye. "2011 mein pehli dafa release" — Jenkins 2011 mein **Hudson se fork/rename** hua; Hudson khud taqreeban 2004–2005 mein shuru hua. "GitLab Jenkins" → **GitLab CI**.

### Q5. [Beginner] Jenkins aur Hudson ka kya ta'alluq hai?

*Source: Video 2 Q6 · Status: **[Verified]***

**Hudson** Jenkins ka pehla naam aur version tha (Sun Microsystems mein Kohsuke Kawaguchi ne banaya). Oracle ne Sun khareeda to project ke naam aur control par jhagra hua, aur **2011** mein community ne **project ka naam Jenkins** rakh diya. Hudson baad mein band ho gaya.

### Q6. [Beginner] Jenkins use karne ke kya fawaid hain?

*Source: Video 2 Q4 · Status: **[Verified]***

- **Build failures integration ke marhale par hi pakre jate hain.**
- Har source-code change par **khud build report aur notification** banti hai (LDAP/mail server se jur kar developers ko success ya failure batata hai).
- **Continuous integration, agile development aur test-driven development** support karta hai.
- Asaan steps se asal release project automate.
- **Bugs jaldi** development environment mein mil jate hain, production mein nahi.
- Free, plugins ka bara nizam aur community.

### Q7. [Beginner] Jenkins use karne ki pre-requisites kya hain?

*Source: Video 2 Q5 · Status: **[Verified]***

1. **Source code repository** jahan tak Jenkins pohanch sake — jaise Git repository.
2. Us repository mein rakhi **chalti hui build script** — jaise Maven `pom.xml`, Gradle ya Ant script.

(Server ke liye supported **Java** version bhi chahiye — installation wala sawal dekhein.)

### Q8. [Beginner] Jenkins zyada tar kin do components se jura hota hai, aur kaun se SCM tools support karta hai?

*Source: Video 2 Q9, Q12 · Status: **[Updated]***

**Do asal components:**

1. **Version control systems** — Git, SVN.
2. **Build tools** — Apache Maven (Gradle, Ant bhi).

**Supported SCM tools (plugins ke zariye):** **Git, Subversion (SVN), Mercurial, Perforce, CVS, ClearCase, AccuRev, RTC**.

> **Corrections:** "SVM" → **SVN**; "AccuWeb" → **AccuRev**. Aaj Git sab se zyada use hota hai; CVS aur ClearCase purane hain.

### Q9. [Beginner] Jenkins ka workflow (process) samjhayen. Jenkins se CI kaise hasil hota hai?

*Source: Video 1 Q18; Video 2 Q3, Q42 · Status: **[Updated]***

1. Developers shared repository (Git, Bitbucket, SVN — koi bhi VCS) mein **code commit** karte hain.
2. **Jenkins change pakarta hai** — waqfay se repository check kar ke (poll SCM) ya, behtar, **webhook** se.
3. Jenkins **code pull kar ke naya build shuru** karta hai (compile, package, code review…) Jenkins server ya agent (koi bhi OS) par.
4. Build **fail** ho to team ko **ittila** (mailer).
5. **Kamyab** ho to Jenkins **build test/QA server par deploy** karta hai (pehle neeche wala environment — standard practice) aur **automated tests** (jaise Selenium) chalata hai.
6. Jenkins **feedback** bana kar developers ko build aur test ke natije batata hai.
7. Saaf, tested build phir **production** par deploy hota hai.
8. Jenkins repository dekhta rehta hai aur yeh chakkar dohrata hai.

> **Correction:** Video 2 ne kaha build "Selenium jaise test server" par deploy hota hai. Selenium ek **testing tool** hai (Selenium Grid browsers chalata hai), test server nahi.

### Q10. [Beginner] Maven kya hai, aur Maven ko Jenkins ke saath jorne ka kya faida hai?

*Source: Video 2 Q10 · Status: **[Updated]***

**Maven** ek **build management tool** hai. Yeh saada **`pom.xml`** mein code build, test aur run karne ki saari **dependencies** likhta hai, aur project ka **poora build lifecycle** (validate, compile, test, package, install, deploy) sambhalta hai.

**Jenkins ke saath:** Jenkins har change par Maven goals (jaise `mvn clean package`) chalata hai, is liye project **khud build aur saare tests execute** hote hain, aur test reports Jenkins mein dikhti hain.

> **Correction:** transcript mein "Maven web driver" wazeh nahi — Jenkins **Maven** tool / Maven Integration plugin use karta hai (WebDriver Selenium ka hissa hai).

### Q11. [Beginner] Groovy kya hai?

*Source: Video 2 Q15 · Status: **[Verified]***

**Apache Groovy** **Java platform** ki language aur **Jenkins ki asal scripting language** hai — **Pipelines (Jenkinsfile)**, **Script Console**, Job DSL aur shared libraries mein use hoti hai. Groovy-based plugins Jenkins ko achi interfaces aur yaksan, dynamic build reports dete hain.

### Q12. [Beginner] Jenkins aur Bamboo mein kya farq hai?

*Source: Video 2 Q2 · Status: **[Updated]***

| Parameter | Jenkins | Bamboo |
|---|---|---|
| Open source | **Haan** | Nahi (Atlassian, commercial) |
| Qeemat | **Bilkul free** | Paid — build agents ki tadaad par |
| Platforms | Windows, Ubuntu, Red Hat, macOS… | Windows, Linux, Solaris (video ke mutabiq) |
| Plugins | **Bohot zyada** | Kam |
| Community support | **Bari** | Chhoti |
| Integration | Plugins se har tool | Jira aur Bitbucket ke saath gehra |

> **Updates:** video mein browser support (Internet Explorer) purana hai — IE band ho chuka. **Bamboo Server ka end of life February 2024** mein hua; ab sirf **Bamboo Data Center** bikta hai.

### Q13. [Beginner] Aap kaun se doosre CI tools jaante hain? Kya Jenkins un se behtar hai?

*Source: Video 2 Q39 (+ Video 1 competitors) · Status: **[Updated]***

Doosre CI tools: **TeamCity**, **Bamboo**, **CircleCI**, **GoCD** (ThoughtWorks ka), **Travis CI**, Integrity — aur aaj bohot aam **GitHub Actions**, **GitLab CI/CD** aur **Azure Pipelines**.

Aap **yeh nahi keh sakte ke Jenkins bas behtar hai** — har ek ki apni khoobiyan hain. Jaise TeamCity ka .NET support acha magar mushkil aur mehnga; Bamboo tezi se build karta magar free nahi; Travis CI ki documentation achi. Jenkins ki taqat: free, apne server par, aur plugins se bohot extensible.

> **Corrections:** "TeamCT" → **TeamCity**; "Bambu" → **Bamboo**; "Go, ThoughtWorks" → **GoCD (ThoughtWorks)**; Perforce version-control system hai, CI tool nahi. Travis CI **ab aam tor par free nahi** (2020 mein pricing badli).

### Q14. [Beginner] DevOps kya hai, aur Jenkins is mein kahan fit hota hai?

*Source: Video 2 Q38 · Status: **[Verified]***

**DevOps** woh practice hai jo **software development ko IT operations ke saath milati** hai, aur builds, fixes, updates aur features musalsal de kar lifecycle ko **chhota aur asaan** banati hai. **Jenkins** **CI/CD stage** mein ahem kirdar ada karta hai: **build, test aur deployment** automate karta hai, code (Git) ko environments (servers, cloud, Kubernetes) se jorta hai.

### Q15. [Beginner] Jenkins kaise install karte hain?

*Source: Video 1 Q19; Video 2 Q8 · Status: **[Updated]***

**Video 2 (5 steps):** **Java 8** install → **Apache Tomcat 9** install → Tomcat par **Jenkins WAR deploy** → Jenkins kholein → **suggested plugins install** → dashboard.

**Video 1 (CentOS 7 demo):**

1. Java install (`yum install -y java-1.8.0…`).
2. **jenkins.io/download** se **stable (LTS)** release aur apna OS chunein, Jenkins ki **RPM repository** aur key add karein.
3. `yum install -y jenkins`, phir `service jenkins start`.
4. **`http://<server-ip>:8080`** kholein — Jenkins ka **default port 8080** hai (firewall/cloud security group mein khola hona chahiye).
5. **`/var/lib/jenkins/secrets/initialAdminPassword`** wali key se **Jenkins unlock** karein.
6. **Install suggested plugins** chunein (ya apne plugins).
7. **Pehla admin user** banayen, Jenkins URL confirm karein → **Start using Jenkins**.

Jenkins ~95% **web GUI** se manage hota hai; server par kam hi login karte hain.

> **Updates (ahem):**
> - **Java 8 kab ka unsupported hai.** Jenkins **2.555.1 LTS (April 2026) aur baad ke versions ko Java 21 ya Java 25** chahiye; Java 17 ki support khatam.
> - **Tomcat recommended tareeqa nahi** — Jenkins standalone chalayen (packages, `java -jar jenkins.war`, Docker). Agar servlet container use karein to naye Jenkins (Jakarta EE 9) ko **Tomcat 10.1+** chahiye; Tomcat 9 ab nahi chalta.
> - **CentOS 7 end-of-life** hai — RHEL/Rocky/Alma, Ubuntu ya Docker image `jenkins/jenkins:lts-jdk21` use karein; `service` ki jagah **`systemctl`**.
> - Transcript mein "Jenkins 2.2.490.3" → **2.249.3** (2020 ka LTS); hamesha latest LTS chunein.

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

### Q16. [Beginner] Jenkins ko manually start, stop aur restart kaise karte hain?

*Source: Video 2 Q11 · Status: **[Updated]***

**Video 2 (Windows):** Jenkins installation directory mein command prompt khol kar **`jenkins.exe start`**, **`jenkins.exe stop`**, **`jenkins.exe restart`** chalayen.

**Linux (zyada tar servers):** `sudo systemctl start jenkins`, `stop`, `restart`, `status`.

**Browser se:** `http://<jenkins>/safeRestart` (chalte builds khatam hone ka intezar karta hai) ya `/restart`; naye builds rokne ke liye `/quietDown`.

### Q17. [Beginner] Jenkins job kaise set up (create) karte hain? Freestyle job ke elements kya hain?

*Source: Video 1 Q24, Q25; Video 2 Q17 · Status: **[Updated]***

**Banana:** Dashboard → **New Item** → naam (jaise `job1`) → **Freestyle project** → OK. (Jenkins mein item, job aur project ek hi cheez hain.)

**Freestyle job ke elements:**

1. **Optional SCM** — source code kahan hai (Git, SVN…).
2. **Optional build triggers** — Jenkins kab build kare.
3. **Build steps** — asal kaam: shell script, batch command, Maven, Ant…
4. **Optional post-build steps** maloomat jama karne ke liye — **artifacts archive**, **Javadoc** aur **test results** record.
5. **Optional notifications** — email, chat/IM, issue tracker update…

**Demo (Video 1):** build step *Execute shell* → `echo hello from Eduvika` → Save → **Build Now** → build kholein → **Console Output** mein message. Doosri job ne `echo hello; date > /tmp/eduvika` chalaya; file Jenkins server par ban gayi — **jobs waqai Jenkins server (ya agent) par** job ki **workspace** directory (`/var/lib/jenkins/workspace/<job>`) mein chalti hain.

> **Corrections:** "Build a Free Software style project" → **Freestyle project**; "Java talk" → **Javadoc**; "IAMs" → **IMs (instant messages)**.

### Q18. [Beginner] Jenkins mein jobs (projects) ki kaun si qismein hain?

*Source: Video 2 Q45 · Status: **[Updated]***

| Qism | Istemal |
|---|---|
| **Freestyle project** | Saada, GUI se configure jobs |
| **Pipeline** | Code (Jenkinsfile) mein bani pipeline |
| **Multibranch Pipeline** | Har us branch ki pipeline jis mein Jenkinsfile ho |
| **Organization folder** (GitHub organization / Bitbucket team) | Organization ki saari repos dhoondna |
| **Multi-configuration (matrix) project** | Wahi build kai configurations (OS, JDK…) par |
| **Maven project** | Maven ki khaas job (Maven Integration plugin chahiye; aaj Pipeline behtar) |
| **External job** | Jenkins se bahar chalne wale process ki nigrani (purana) |


## Hissa 2 — Intermediate

### Q19. [Intermediate] Jenkins mein plugins kya hain? Inhein kaise manage karte hain, aur kaun se mufeed hain?

*Source: Video 1 Q8, Q23; Video 2 Q7 · Status: **[Wrong in video]***

Jenkins **plugin-based** hai: plugins isay version control systems, build tools, clouds, databases se jorte hain aur features dete hain — unit testing, compiling, packaging, reports, logging, notifications.

**Manage:** **Manage Jenkins → Plugins**, tabs: **Updates**, **Available plugins** (search, jaise "Azure" ya "AWS" bohot se cloud plugins dikhata hai), **Installed plugins** (setup ke "suggested plugins" bhi) aur **Advanced** (plugin file upload, update site). Aap **apna plugin bhi likh** sakte hain; publish aur approve hone ke baad poori community ke liye mil jata hai.

**Mufeed plugins (Video 2):** Maven Integration (purana naam "Maven 2 Project"), **Git**, Amazon EC2, **HTML Publisher**, **Copy Artifact**, Join, Green Balls. Aaj saath: **Pipeline**, **Pipeline Graph View**, **Credentials Binding**, **Docker Pipeline**, **Kubernetes**, **Configuration as Code**, **Role-based Authorization Strategy**, **Email Extension**.

> **Video mein ghalat:** Video 1 ne kaha Jenkins plugins "zyada tar Java ke ilawa languages mein" hote hain. Plugins **Java mein likhe** jate hain (`.hpi`/`.jpi` files), UI ke liye aksar Groovy/Jelly. Join aur Green Balls purane plugins hain jo ab kam use hote hain.

### Q20. [Intermediate] Jenkins notifications (Mailer) kaise bhejta hai?

*Source: Video 1 Q9 · Status: **[Verified]***

**Mailer** component (aur zyada taqatwar **Email Extension (email-ext)** plugin) **email notifications** bhejta hai — jaise build kamyab, fail ya unstable ho — taa ke developer ko pata chale kis code ne toda aur theek kare. SMTP server aur "from" address **Manage Jenkins → System** mein set karein. Plugins se **Slack, Microsoft Teams, SMS, ITSM tools** waghera par bhi. Pipelines mein `post` section ke saath `mail` ya `emailext`.

### Q21. [Intermediate] Jenkins master–slave (controller–agent) architecture samjhayen. Agent kaise add karte hain, aur woh kaise connect hota hai?

*Source: Video 1 Q10, Q11, Q22, Q29; Video 2 Q33 · Status: **[Wrong in video]***

**Kyun:** organization mein bohot si teams apni pipelines chalati hain aur nahi chahti ke unka code kisi aur team ke server par bane. Jenkins server X par chalta hai (**master/controller**), aur doosre servers **slaves/agents** ke tor par jorte hain; pipelines un agents par chalti hain. Is se load bhi bant-ta hai.

- Jenkins **kisi bhi OS** (Windows, Linux, macOS) par chalta hai, aur controller aur agents ke **OS alag ho sakte** hain.
- Agents **on-premises ya cloud VMs** (AWS, Azure, dono) ho sakte hain — tadaad ki koi had nahi, licence ka kharcha nahi.

**Agent add karna:** **Manage Jenkins → Nodes (and Clouds) → New Node** → naam, remote root directory, labels, launch method.

**Connect hone ke tareeqe:**

| Tareeqa | Aam istemal |
|---|---|
| **Launch agents via SSH** | Linux agents — controller SSH se connect karta hai |
| **Inbound agent** ("controller se jor kar agent chalao") — agent par command line se **`agent.jar`** (TCP ya **WebSocket**) | Windows agents, firewall ke peeche agents |
| Controller par command chala kar launch | Khaas setups |
| **Cloud agents** (Docker, Kubernetes, EC2 plugins) | Zaroorat par bante hain |

> **Video mein ghalat:** Video 1 ne kaha "master aur slave ka OS ek hona zaroori hai" — yeh uski apni pehli baat ke khilaf hai; OS **alag ho sakte** hain.
>
> **Updates:** Jenkins ab **controller** aur **agent** kehta hai. Video 2 ka "browser se **JNLP / Java Web Start** se launch" purana hai — Java Web Start Java 11+ se hata diya gaya; **inbound `agent.jar`** tareeqa use karein. Agents ko controller wala **Java version** chahiye (aaj Java 21/25).

### Q22. [Intermediate] Manage Jenkins → System (Configure System) mein kya configure kar sakte hain?

*Source: Video 1 Q20 · Status: **[Updated]***

**Manage Jenkins** mein saara administration hota hai — security, configuration, status information, tools aur actions, Jenkins CLI. **System** (pehle "Configure System") mein global settings badalte hain jaise:

- **Executors ki tadaad** — ek node par kitne builds parallel chalen (2, 3…).
- **Jenkins URL** aur **system admin email address** jo notifications bhejne wala hota hai.
- **Email/SMTP** settings.
- **Global properties** — saari jobs ke liye environment variables.
- Tools (JDK, Maven, Git) ki jagah **Tools** (Global Tool Configuration) mein.

> **Update:** port yahan nahi badalta — service configuration mein set hota hai (jaise `JENKINS_PORT` / `systemctl edit jenkins`). Best practice: **controller (built-in node) par executors 0** rakhein aur builds agents par chalayen.

### Q23. [Intermediate] Jenkins users ko kaise authenticate aur authorise karta hai (security realms aur authorisation strategies)?

*Source: Video 1 Q13, Q21; Video 2 Q34 · Status: **[Updated]***

**Manage Jenkins → Security** mein **authentication** tareeqa (security realm) aur **authorisation** strategy chunte hain.

**Authentication (aap kaun hain?):**

1. **Jenkins ka apna user database** (default).
2. **Servlet container** (application server) ke hawale.
3. **LDAP / Active Directory** — companies mein sab se aam (saath SAML ya OIDC jaise SSO plugins).

**Authorisation (aap kya kar sakte hain?):**

| Strategy | Matlab | Aaj use? |
|---|---|---|
| **Matrix-based security** | Har user/group ko global permissions — jaise user A admin, user B read-only; bareek rights (agent, job, view, SCM…) | Haan |
| **Project-based Matrix Authorization** | Matrix + har job ki permissions — job/pipeline sirf us ki team ke liye | Haan |
| Role-based strategy (plugin) | Roles users/groups se jure | Aam |
| Logged-in users can do anything | Har logged-in user asal mein admin | Recommended nahi |
| Anyone can do anything | Anonymous bhi admin | Kabhi nahi |
| Legacy mode | Purana admin-ya-read-only model | Use nahi hota |

> **Correction:** Video 1 ka "metrics-based" → **matrix-based**.

### Q24. [Intermediate] Aap Jenkins ko kaise secure karenge?

*Source: Video 2 Q19 · Status: **[Updated]***

1. Yaqeeni banayen ke **global security on** ho (anonymous admin access nahi).
2. Mutaliqa plugin se Jenkins ko **company user directory** (LDAP/AD/SSO) se jorein.
3. Access bareeki se tay karne ke liye **matrix / project-based matrix** authorisation on karein.
4. **Rights set karna automate** karein, version-controlled script se (aaj: **Configuration as Code**).
5. Jenkins data aur folders (`JENKINS_HOME`) tak **physical access mehdood** karein.
6. Waqt waqt par **security audits** chalayen.

Naye izafe: **Jenkins aur plugins update** rakhein (security advisories), secrets **Credentials** store mein, **controller par builds na chalayen**, **HTTPS** use karein, aur CSRF protection on rakhein (default on).

### Q25. [Intermediate] Jenkins mein pipeline kya hai, aur kis liye use hoti hai?

*Source: Video 1 Q15; Video 2 Q23 · Status: **[Verified]***

Code deploy karne ke kai steps hain — build, compile, code review, package, deploy. **Pipeline** in **steps ko jor deti** hai taa ke yeh manual ki bajaye ek saath khud chalen. **Pipeline plugin** **stages** ko ek ke baad ek dikhata hai.

**Khoobiyan (Video 2):**

- **Mutaliqa tasks ka silsila** model karti hai; team inhein **review, edit aur behtar** kar sakti hai.
- **Durable** — Jenkins restart ke baad bhi qaim.
- Agle task se pehle **ruk kar insani approval** (`input`) ka intezar kar sakti hai.
- **Extensible** aur kaam **parallel** chala sakti hai.
- **Pecheeda CD zaroorat** support karti hai.

### Q26. [Intermediate] Scripted aur declarative pipelines mein kya farq hai? Pipeline ki kitni qismein hain?

*Source: Video 1 Q16; Video 2 Q36 · Status: **[Wrong in video]***

| | **Declarative** | **Scripted** |
|---|---|---|
| Daur | Naya (recommended) | Purana / asal |
| Upar ka block | **`pipeline { … }`** | **`node { … }`** |
| Andaz | Structured, tay-shuda hisse (`agent`, `stages`, `steps`, `post`, `environment`, `parameters`) — parhna aur validate karna asaan | Azad Groovy code — bohot lachakdar, zyada mushkil |
| Language | Groovy DSL | Groovy |
| Kahan rakhte hain | Jenkinsfile (Git mein) ya job | Jenkinsfile (Git mein) ya job |

**"Pipelines ki qismein" (Video 2):** CI/CD pipeline, scripted pipeline, declarative pipeline — darasal **do syntax** hain (scripted aur declarative); CI/CD pipeline dono mein likhi ja sakti hai.

> **Video mein ghalat:** Video 1 ne kaha "scripted mein syntax sakht tha, jab ke declarative Groovy syntax use karta hai", jaise sirf declarative Groovy ya Git use karta ho. Asal mein **dono** Groovy-based hain aur **dono** Git ki Jenkinsfile mein rakhe ja sakte hain. **Declarative** zyada sakht aur structured hai; scripted zyada lachakdar.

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

### Q27. [Intermediate] Jenkinsfile kya hai, aur isay source control mein rakhne ke kya fawaid hain?

*Source: Video 1 Q17; Video 2 Q24 (Jenkinsfile part) · Status: **[Verified]***

**Jenkinsfile** ek **text file hai jis mein poori pipeline ki definition** hoti hai, project ke **source control** (Git) mein rakhi jati hai. Job mein bas **Git repo ka path** (private repo ke liye credentials) dete hain; Jenkins Jenkinsfile pull kar ke chalata hai — pipelines chalane ka naya tareeqa.

**Fawaid:**

- **Code review / iteration** — Jenkinsfile Git mein hai, is liye saathi **pull requests** se changes chalne se pehle review karte hain.
- **Audit trail** — har change ka version, aur har step ka output log.
- **Ek hi sachai ka zariya** — poori organization ek Jenkinsfile tareeqa follow karti hai, bikhri hui haath ki bani jobs ki bajaye.

### Q28. [Intermediate] Declarative pipeline mein agent directive aur post section kya hain?

*Source: Video 2 Q13, Q24 · Status: **[Updated]***

**`agent`** Jenkins ko batata hai poori pipeline ya ek stage **kahan** chale — `any`, ek **label** (`agent { label 'linux' }`), **Docker image** (`agent { docker { image 'maven:3-eclipse-temurin-21' } }`), Kubernetes, ya `none`.

**`post`** mein woh **izafi steps hote hain jo aakhir mein chalte** hain (pipeline ya stage ke) — notifications, safai, reports publish. Kaun se steps chalen yeh **natije** par condition blocks se tay hota hai:

| Condition | Kab chalta hai |
|---|---|
| `always` | Hamesha |
| `success` / `failure` / `unstable` / `aborted` | Build ka yahi status ho |
| `changed` | Status pichli run se mukhtalif ho |
| `fixed` / `regression` | Wapas success / naya fail |
| `unsuccessful` | Kamyab na ho |
| `cleanup` | Sab post conditions ke baad aakhir mein |

> **Update:** video ne changed, success, always, failure, unstable, aborted bataye; `fixed`, `regression`, `unsuccessful` aur `cleanup` add kiye.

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

### Q29. [Intermediate] Jenkins mein parameters kya hain, aur build ke liye inhein kaise define karte hain?

*Source: Video 2 Q14, Q32 · Status: **[Wrong in video]***

Build **input parameters** le sakta hai. Misaal: kai test suites hain magar sirf ek chalana hai — kaun sa, yeh chunne ke liye **parameter** add karein. Parameters **string, choice, boolean, password, file** waghera ho sakte hain. Phir Jenkins **"Build with Parameters"** dikhata hai.

- **Freestyle job:** **"This project is parameterized"** tick kar ke parameters add karein.
- **Declarative pipeline:** **`parameters`** directive use karein aur values `params.NAME` se parhein.

> **Video mein ghalat:** Video 2 ne kaha parameters "agent section support karta hai aur top level ya kisi stage ke andar define ho sakte hain". Declarative pipelines mein **`parameters` directive sirf ek dafa, `pipeline` block ke top level par** aata hai — stage ya agent section ke andar nahi.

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

### Q30. [Intermediate] Git ko Jenkins se kaise jorein aur job mein repository kaise clone karein?

*Source: Video 1 Q26; Video 2 Q16, Q49 · Status: **[Wrong in video]***

1. Yaqeeni banayen ke **Git plugin** install ho: **Manage Jenkins → Plugins** → "Git" search → install (aam taur par suggested plugins mein shamil; GitHub Branch Source GitHub integration deta hai).
2. Job mein → **Configure** → **Source Code Management → Git**:
   - **Repository URL**.
   - Private repo ke liye **credentials** (username + token, ya SSH key).
   - Build karne wali **branch** (kai bhi de sakte hain).
3. Pipeline mein **`git`** ya **`checkout scm`** step.

> **Video mein ghalat:** Video 2 ne kaha repository clone karne ke liye "Jenkins system ka email aur username daalein, phir job directory mein ja kar `git config` chalayen". `git config` sirf commit author ki pehchan set karta hai — yeh **kuch clone nahi** karta. Cloning upar wali **Git SCM configuration / `git` step** se hoti hai.

### Q31. [Intermediate] Build triggers kya hain, aur build kin tareeqon se schedule ho sakta hai?

*Source: Video 1 Q27, Q28; Video 2 Q22, Q31 · Status: **[Updated]***

**Triggers** tay karte hain **job/pipeline kab aur kaise chale**.

| Tareeqa | Kaise |
|---|---|
| **SCM commits** | **Poll SCM** — Jenkins schedule par repo check karta hai aur **sirf naya commit ho to** build; ya behtar, GitHub/GitLab ka **webhook** foran trigger karta hai |
| **Build periodically** | **Cron** schedule par — har 5 min, har ghante, rozana… |
| **Doosre projects ke baad** | Upstream/downstream — jaise `job2` ke baad `job1` build, **sirf agar `job2` stable** ho (ya unstable/fail bhi) → mutaliqa jobs ki saada pipeline |
| **Manual** | **Build Now** / Build with Parameters |
| **Remote** | URL/token ya REST API se door se build |

> **Update:** Poll SCM ki bajaye **webhooks** behtar hain — polling resources zaya karta hai aur der lagata hai.

### Q32. [Intermediate] Build ya SCM polling schedule karne ke liye Jenkins kaun sa syntax use karta hai? (cron)

*Source: Video 2 Q37 · Status: **[Wrong in video]***

Jenkins **cron syntax** use karta hai: **paanch fields spaces se alag** — **minute, hour (0–23), mahine ka din, mahina, hafte ka din** (0/7 = Sunday, 1 = Monday). Check karne ka tool: **crontab.guru**.

| Expression | Kab chalta hai |
|---|---|
| `59 23 * * 1` | **Har Monday raat 11:59 baje (PM)** |
| `59 11 * * 1` | Har Monday din 11:59 baje (**AM**) |
| `H/15 * * * *` | Har 15 minute (Jenkins ka **`H`** load phailata hai) |
| `H 2 * * 1-5` | Kaam ke dinon mein 02:00–02:59 ke darmiyan ek dafa |

> **Video mein ghalat:** speaker ne "Monday **11:59 PM**" ke liye `59 11 * * 1` likha. Hour field **24 ghante ki ghari** use karta hai, is liye 11 = din ke 11 baje; **raat 11:59 `59 23 * * 1`** hai.

### Q33. [Intermediate] Jenkins ke kuch environment variables batayen jo aap ne shell script ya batch file mein use kiye.

*Source: Video 2 Q40 · Status: **[Verified]***

Har build mein default bohot se environment variables hote hain: **`JOB_NAME`**, **`NODE_NAME`**, **`WORKSPACE`**, **`BUILD_URL`**, **`JOB_URL`**, **`BUILD_NUMBER`**, `BUILD_ID`, `JENKINS_URL`. Plugins add hone par **aur aate** hain — jaise Git plugin **`GIT_COMMIT`**, **`GIT_URL`**, `GIT_BRANCH` deta hai. Poori list `http://<jenkins>/env-vars.html` par; pipeline mein `env.BUILD_NUMBER`.

### Q34. [Intermediate] Jenkins home directory kya hai? Jenkins ka backup kaise lein (aur jobs copy ya migrate kaise karein)?

*Source: Video 2 Q18, Q29, Q30 · Status: **[Updated]***

**`JENKINS_HOME`** (jaise `/var/lib/jenkins`) mein **saari settings, logs aur configuration** hoti hai — jo Manage Jenkins mein set karte hain woh **XML files** ki shakal mein — saath **jobs** (`jobs/`), **agent (node) configurations**, **build history**, **plugins**, **users** aur **secrets**.

**Backup:** waqt waqt par **poora `JENKINS_HOME` backup** karein (Jenkins band kar ke ya consistent snapshot se). **Job clone ya rename** karne ke liye `jobs/` mein uski directory copy ya rename kar ke configuration reload karein.

**Backup plugin (Video 2):** plugin jo ahem settings backup karta hai taa ke failure ke baad zaya na hon.

> **Update:** purana "Backup" plugin ab maintain nahi hota; **ThinBackup**, file-system/volume snapshots use karein, aur configuration ko code mein rakhein (**JCasC**, Git mein Jenkinsfiles) taa ke naya controller jaldi ban sake.

### Q35. [Intermediate] Toota hua (broken) build dekh kar aap kya karte hain?

*Source: Video 2 Q21 · Status: **[Verified]***

1. Toote build ka **Console Output** kholein aur error aur **chhoot jane wali file changes** dekhein.
2. Aakhri achhe build ke baad **kya badla** check karein (Changes, commits ki list).
3. Agar wazeh na ho to **local workspace saaf aur update** kar ke **masla local par dobara banayen**, phir theek karein.
4. Jaldi theek ya revert karein — toota main build poori team ko rok deta hai.

### Q36. [Intermediate] Kya Jenkins mein automated tests chala sakte hain?

*Source: Video 2 Q27 · Status: **[Verified]***

**Haan, asaani se.** **Maven** (Surefire se unit tests) ya **Selenium** (UI/functional) jaise tools se tests chalayen. Tests **schedule** ya har commit par chal sakte hain; Jenkins **test results dikhata** hai (JUnit report, trends) aur developers ko **report bhejta** hai.

### Q37. [Intermediate] Pipeline mein pehli job kamyab hui magar doosri fail. Aap kya karenge?

*Source: Video 2 Q28 · Status: **[Updated]***

Failure ki wajah dhoond kar theek karein, phir **"Restart from Stage"** se **pipeline usi stage se dobara chalayen jahan fail hui** — kamyab stages dobara chalane ki zaroorat nahi.

> **Note:** "Restart from Stage" **declarative** pipelines mein chalta hai (scripted mein nahi), aur pichle stages ka output mojood hona chahiye (jaise `stash`/`preserveStashes` se).

### Q38. [Intermediate] Jenkins mein third-party tool kaise use karein?

*Source: Video 2 Q35 · Status: **[Verified]***

1. **Third-party software install** karein (jaise SonarQube scanner, Maven, Node).
2. Tool ko support karne wala **plugin install** karein.
3. Admin console mein **tool configure** karein (Manage Jenkins → Tools / System — path, server URL, credentials).
4. Build job ya pipeline mein **plugin use** karein.

Har tool ki configuration alag hone ki wajah se steps thore mukhtalif ho sakte hain.

### Q39. [Intermediate] Jenkins mein credentials aur secrets kaise manage karte hain?

*Source: Added (not in videos) · Status: **[Added - not in video]***

Secrets Jenkins ke **Credentials** store (Manage Jenkins → Credentials) mein rakhein, Jenkinsfile mein kabhi nahi. Qismein: **username + password/token**, **secret text**, **SSH private key**, **secret file**, certificate. Credentials folders tak **mehdood (scoped)** ho sakte hain. Pipelines mein **`withCredentials`** ya `environment { X = credentials('id') }`; values console logs mein **chhupi (masked)** rehti hain. Bare setups mein plugins se external vault (HashiCorp Vault, AWS Secrets Manager) jorein.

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

### Q40. [Intermediate] GitHub webhook kaise set karein taa ke har push Jenkins chalaye? Agar builds trigger na hon to?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**Setup:**

1. Jenkins mein **GitHub plugin** install ho (aur Manage Jenkins → System mein Jenkins URL set ho).
2. Job mein **"GitHub hook trigger for GITScm polling"** tick karein (pipeline: `triggers { githubPush() }`). Multibranch pipelines GitHub Branch Source plugin se webhooks par khud react karti hain.
3. GitHub → repo → **Settings → Webhooks → Add webhook** → Payload URL **`https://<jenkins>/github-webhook/`** (aakhir mein slash), content type `application/json`, event **push** (zaroorat ho to pull requests bhi).

**Builds trigger na hon to — check karein:**

- GitHub → webhook → **Recent Deliveries**: response code (200 = theek; 403/404 = ghalat URL ya CSRF/auth; timeout = Jenkins internet se nahi pohanch raha — reverse proxy ya local Jenkins ke liye smee.io jaisa relay).
- Job mein **branch aur repo URL** push se milte hon.
- Trigger option on ho, aur job **ek dafa manual** chal chuki ho taa ke Jenkins repo ko jaane.

### Q41. [Intermediate] options aur when directives kya karte hain? stash/unstash aur archiveArtifacts mein kya farq hai?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**`options`** — pipeline (ya stage) ki settings:

| Option | Istemal |
|---|---|
| `timeout(time: 30, unit: 'MINUTES')` | Phansi hui builds rokna |
| `retry(3)` | Fail par dobara koshish |
| `buildDiscarder(logRotator(numToKeepStr: '10'))` | Sirf haal ki builds → disk bachti hai |
| `disableConcurrentBuilds()` | Ek waqt mein ek run (deploy jobs ke liye achha) |
| `timestamps()`, `skipDefaultCheckout()` | Logs mein waqt; khud-ba-khud checkout skip |

**`when`** — stage **sirf tab** chalayen jab condition sach ho: `branch 'main'`, `environment name: 'DEPLOY', value: 'true'`, `expression { … }`, `changeRequest()` (PRs), `allOf`/`anyOf`/`not` ke saath.

| `stash` / `unstash` | `archiveArtifacts` |
|---|---|
| **Ek hi run** mein stages/agents ke darmiyan files bhejna | **Build ke baad** build page par files rakhna |
| Run khatam hone par mit jati hain | Baad mein download; Copy Artifact plugin dobara use kar sakta hai |
| Sirf chhoti files | Aakhri outputs (JAR, reports) — bari binaries Nexus/Artifactory mein |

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

### Q42. [Intermediate] Ek job se doosri job kaise chalayen aur parameters kaise bhejein (upstream/downstream)?

*Source: Added (not in videos) · Status: **[Added - not in video]***

- **Upstream** job = jo pehle chalti hai; **downstream** job = jise woh chalati hai.
- Pipeline mein **`build`** step: `build job: 'deploy-app', parameters: [string(name: 'VERSION', value: "${env.BUILD_NUMBER}")]`.
  - `wait: true` (default) — downstream ke natije ka intezar, woh fail ho to yeh bhi fail; `wait: false` — chala kar aage; `propagate: false` — upstream fail na ho.
- Downstream job unhi parameter naamon ke saath **parameterized** honi chahiye.
- Freestyle: **"Build after other projects are built"** trigger, ya Parameterized Trigger plugin.
- Files share karne ke liye **archiveArtifacts + Copy Artifact**, ya behtar, artifacts repository mein push.

### Q43. [Intermediate] Troubleshooting: Jenkins sust hai, disk bhar gayi, agent offline hai, ya build phansa hai. Aap kya check karenge?

*Source: Added (not in videos) · Status: **[Added - not in video]***

| Masla | Check / hal |
|---|---|
| **Jenkins sust** | Builds **controller par** chal rahe (executors 0 karein); Java heap/CPU (Manage Jenkins → System Information, monitoring plugin); bohot purani builds ya bhari plugins; bohot si jobs par Poll SCM (webhooks use karein) |
| **Disk bhar gayi** | `df -h` / `du -sh $JENKINS_HOME/jobs/*`; **`buildDiscarder`**, builds ke baad **`cleanWs()`**, purane workspaces aur artifacts delete, bare artifacts Nexus/Artifactory mein |
| **Agent offline** | Node page → **agent log**; agent ka **Java version** controller jaisa (21/25); network/firewall, SSH key ya inbound secret; agent par disk space |
| **Build phansa** | Executor/label ka intezar? `input` step? Atka process → **thread dump**, phir abort; **`timeout`** se bachao |
| **Upgrade ke baad** | **Manage Jenkins → System Log** mein plugin errors; plugins ek saath update, `JENKINS_HOME` ka backup rakhein |

### Q44. [Intermediate] Scripts se builds chalane ke liye Jenkins CLI aur REST API kaise use karte hain?

*Source: Added (not in videos) · Status: **[Added - not in video]***

- **API token** banayen (user → Security → API Token) — password ki jagah yahi use karein.
- **REST API:** data ke liye taqreeban har page ke aakhir mein `/api/json` (jaise `/job/app/lastBuild/api/json` → result, number, duration). Build chalane ke liye **POST** `/job/<name>/build` ya `/buildWithParameters?KEY=value`.
- **CLI:** `https://<jenkins>/jnlpJars/jenkins-cli.jar` se `jenkins-cli.jar` download kar ke `java -jar jenkins-cli.jar -s https://<jenkins>/ -webSocket -auth user:TOKEN build app -p VERSION=1.4.2 -s` chalayen (`-s` natije ka intezar karta hai). Doosri commands: `list-jobs`, `install-plugin`, `safe-restart`.
- Python wale aksar `python-jenkins` library use karte hain.

### Q45. [Intermediate] Jenkins vs GitHub Actions vs GitLab CI — aap phir bhi Jenkins kyun chunenge?

*Source: Added (not in videos) · Status: **[Added - not in video]***

| | **Jenkins** | **GitHub Actions** | **GitLab CI/CD** |
|---|---|---|---|
| Hosting | Self-hosted (aap chalate hain) | GitHub mein shamil; hosted ya self-hosted runners | GitLab mein shamil; SaaS ya self-managed |
| Config | Jenkinsfile (Groovy) | `.github/workflows` mein YAML | `.gitlab-ci.yml` |
| Barhana | 1,800+ plugins, shared libraries | Marketplace actions | Templates, components |
| Dekh bhaal | Controller, plugins, agents **aap** patch karte hain | Kam | Kam (SaaS) |

**Jenkins tab chunein jab:** **on-prem / air-gapped** ya data par sakht control chahiye, **bohot se SCMs** (Git, SVN, Perforce, Bitbucket), pecheeda ya lambi pipelines, khaas hardware agents, ya company ki Jenkins par bari sarmaya kari ho (shared libraries, saikron jobs).
**Actions/GitLab CI tab chunein jab:** code pehle se wahan ho aur **kam dekh bhaal** aur jaldi setup chahiye.

Achha interview jawab: "Tool se zyada practice ahem hai — main code kahan hai, security rules aur kaun maintain karega, is ke mutabiq chunoonga."


## Hissa 3 — Advanced

### Q46. [Advanced] Demo: aisi pipeline banayen jo Git se code le, Maven se build kare aur JAR banaye.

*Source: Video 1 Q30 · Status: **[Updated]***

**Steps (Video 1):** yaqeeni banayen ke **Maven** install/configured hai → **New Item** → naam (jaise `code`) → **Pipeline** → OK → **Pipeline script** mein script paste → Apply → Save → **Build Now**.

Scripted pipeline ke **teen stages** thay:

1. **Preparation** — **Git repository** se code clone (public, is liye credentials nahi chahiye).
2. **Build** — Jenkins mein configured Maven tool se **Maven** (`mvn`) chalaya; Maven ke compiler aur **Surefire** plugins ne code compile kiya aur **6 test cases bina failure** chalaye.
3. **Results** — **artifact (JAR)** package; koi bhi format ban sakta hai (JAR, WAR, ZIP…).

**Stage view** ne har stage dikhaya; **console output** mein clone, compile, tests aur workspace mein JAR nazar aaya. Poori run sirf **seconds** mein hui (speaker ne 2.785 s bataya) — Jenkins ne pull, compile, test aur package sab automate kiya.

> **Correction:** "bin mv" → **`mvn`** command; "main showfire plugin" → **Maven Surefire plugin**; "VCS subversion control system" → code **Git** se aaya. Aaj isay aam taur par repo mein rakhi **declarative** Jenkinsfile ki shakal mein likhte hain.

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

### Q47. [Advanced] "Pipeline as code" kya hai? Multibranch pipeline aur organization folder kya hain?

*Source: Video 2 Q44, Q47 · Status: **[Verified]***

**Pipeline as code** = woh features jin se **pipeline ko code mein likh kar source repository mein version ke saath** rakhte hain. Phir Jenkins bohot si repositories aur branches ke liye jobs **khud dhoond, manage aur chala** sakta hai — **haath se job banane ki zaroorat nahi**.

Shart: project ki repository root mein **`Jenkinsfile`** ho, aur in mein se ek job type configured ho:

- **Multibranch Pipeline** — Jenkins Jenkinsfile wali **branches** (aur pull requests) **khud dhoondta** hai aur har branch ki pipeline bana kar chalata hai; har branch ki Jenkinsfile alag ho sakti hai.
- **Organization Folder** — **GitHub organization ya Bitbucket team/project** scan kar ke saari repositories dhoondta hai aur un ke liye khud multibranch pipelines banata hai.

### Q48. [Advanced] Jenkins Job DSL kya hai?

*Source: Video 2 Q43 · Status: **[Verified]***

**Job DSL plugin** ke do hisse hain:

1. Ek **domain-specific language** (Groovy-based) jis se **jobs ko code mein bayan** karte hain.
2. Ek **Jenkins plugin** jo yeh scripts chala kar bayan ki gayi **jobs banata aur update** karta hai ("seed job").

Is se saikron jobs code ki tarah manage hoti hain — jobs ke liye "Jenkins infrastructure as code".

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

### Q49. [Advanced] Core plugin ka custom build kaise deploy karte hain?

*Source: Video 2 Q20 · Status: **[Updated]***

**Steps (Video 2):**

1. **Jenkins band karein.**
2. **Custom `.hpi`** file **`$JENKINS_HOME/plugins`** mein **copy** karein.
3. **Pehle se expand hui plugin directory delete** karein.
4. **Khali file `<plugin>.hpi.pinned`** banayen taa ke Jenkins usay bundled version se overwrite na kare.
5. **Jenkins start karein.**

> **Update:** "pinning" purane Jenkins 1.x ke bundled plugins ke liye zaroori tha; naya Jenkins plugins ko is tarah bundle/overwrite nahi karta, is liye `.pinned` file ab zaroori nahi. Ab sab se asaan: **Manage Jenkins → Plugins → Advanced → Deploy plugin** (`.hpi` upload), phir restart. Transcript mein "penned" → **pinned**.

### Q50. [Advanced] Kya aap cloud computing jaante hain? Jenkins cloud environment mein kaise fit hota hai?

*Source: Video 2 Q25 · Status: **[Verified]***

**Cloud computing** **computing resources ki zaroorat par dastyabi** hai — khaas taur par storage aur compute power — user ke seedha manage kiye baghair; internet par bohot se users ke liye data centres.

**Misaal — AWS:** cloud services **CI/CD model** se customers tak kaam pohanchati aur musalsal feedback leti hain. **Jenkins CI/CD pipeline automate** karta hai: cloud par build, test aur deploy. AWS services ke liye bohot se plugins hain jaise **Amazon EC2** (zaroorat par build agents) aur **ECS**, saath Azure aur Google Cloud.

### Q51. [Advanced] Kubernetes kya hai, aur kya yeh Jenkins ke saath use ho sakta hai?

*Source: Video 2 Q26 · Status: **[Updated]***

**Kubernetes** **container orchestration** tool hai — cluster par bohot se container instances chala kar **fault tolerance**, scaling aur self-healing deta hai.

**Jenkins ke saath:**

- Pipeline se applications Kubernetes par **deploy** (`kubectl`, Helm, ya Argo CD jaise GitOps tools ke hawale).
- **Kubernetes plugin** se **dynamic build agents pods** ki shakal mein — har build ko naya container milta hai jo baad mein mit jata hai.
- Jenkins khud bhi Kubernetes par chal sakta hai (Helm chart / operator).

> **Update:** video "Kubernetes deploy plugin" (Kubernetes Continuous Deploy) ka zikr karti hai — woh plugin ab maintain nahi hota; `kubectl`/Helm steps ya GitOps use karein.

### Q52. [Advanced] Jenkins mein Blue Ocean kya hai?

*Source: Video 2 Q46 · Status: **[Updated]***

**Blue Ocean** **Jenkins ke user experience ko naye sire se sochne** ka project tha — software delivery ko us maloomat ke saath dikhana jo teams ko chahiye, kam se kam clicks mein, aur extensible rehte hue. Is ne pipeline ka saaf visualisation, har stage ke logs aur visual pipeline editor diya, aur plugin ke tor par classic UI ke saath install hota tha.

> **Update:** video kehti hai Blue Ocean "alpha stage" mein hai — yeh bohot purani baat hai. Blue Ocean ko saalon pehle naye features milna band ho gaye, aur Jenkins docs ke mutabiq yeh **July 2026 se deprecated** hai (aage security fixes ya functionality updates nahi). Is ki jagah **Pipeline Graph View** plugin (active) ya **Pipeline: Stage View** use karein.

### Q53. [Advanced] Continuous testing kya hai?

*Source: Video 2 Q48 · Status: **[Verified]***

**Continuous testing** ka matlab hai **automated tests software delivery pipeline ke hisse ke tor par chalte** hain, taa ke **business risks par jald se jald feedback** mile. Yeh test automation ko barha kar naye development ki pechidgi aur raftaar ke mutabiq banata hai. "Continuous" yani baghair rukawat: DevOps process mein change musalsal **development → testing → deployment** ki taraf chalta hai — code musalsal develop, deliver, test aur deploy hota hai.

### Q54. [Advanced] Continuous delivery aur continuous deployment mein kya farq hai?

*Source: Video 2 Q50 · Status: **[Verified]***

| Continuous delivery | Continuous deployment |
|---|---|
| Software aisa banta hai ke **kisi bhi waqt production mein release** ho sake — musalsal integrate, automated tests, **production jaise environments** mein bhejna | **Har change** jo saare tests pass kare **khud production par deploy** hota hai |
| **Production par manual deployment** (approval) | Production par **automated** deployment |
| Har change deploy karna zaroori nahi | Har change deploy hota hai |
| — | Release ki quality poori tarah **test suite ki quality** par munhasir |

### Q55. [Advanced] Jenkins Configuration as Code (JCasC) kya hai?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**Configuration as Code (JCasC)** plugin se **poore Jenkins controller ki configuration ek YAML file mein** likhte hain — system message, security realm, authorisation, agents/clouds, tools, credentials ke hawale, plugins ki settings. Isay Git mein rakhein; naya controller khud aur bilkul waisa hi ban sakta hai. Jobs ke liye **Job DSL / multibranch** aur plugins ki list ke saath mila kar poora Jenkins code se bana sakte hain.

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

### Q56. [Advanced] Jenkins shared libraries kya hain?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**Shared library** **dobara use hone wale pipeline code** ki alag Git repository hai (folders: global steps ke liye `vars/`, classes ke liye `src/`, `resources/`). Isay Manage Jenkins → System → Global Pipeline Libraries mein configure karein, phir Jenkinsfile mein **`@Library('name') _`** se load karein. Teams Jenkinsfiles chhoti rakhti hain (jaise `buildJavaApp()`) aur logic ek jagah theek karti hain.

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

### Q57. [Advanced] Stages parallel kaise chalayen aur manual approval step kaise add karein?

*Source: Added (not in videos) · Status: **[Added - not in video]***

- **Parallel:** kai stages ko **`parallel { }`** block mein rakhein — jaise unit tests aur integration tests ek saath — taa ke pipeline chhoti ho.
- **Approval:** **`input`** step/directive pipeline ko **rok deta** hai jab tak koi ijazat yafta shakhs *Proceed* na dabaye — production par deploy se pehle aam (continuous delivery). `timeout` lagayen taa ke hamesha intezar na kare, aur intezar ke dauran agent na roke rakhein.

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

### Q58. [Advanced] Scenario: end-to-end Jenkinsfile likhein — Git → Maven → SonarQube quality gate → Docker build aur push → Kubernetes par deploy.

*Source: Added (not in videos) · Status: **[Added - not in video]***

Yeh sab se aam amli sawal hai. Stage ba stage samjhayen:

1. **Checkout** — Git se `checkout scm` (Multibranch).
2. **Build aur test** — `mvn -B verify`; JUnit results publish.
3. **Code quality** — `withSonarQubeEnv('sonar') { sh 'mvn sonar:sonar' }`, phir `timeout` ke andar **`waitForQualityGate abortPipeline: true`**. SonarQube mein `https://<jenkins>/sonarqube-webhook/` ka **webhook** hona zaroori hai.
4. **Image** — commit/build number ke tag ke saath `docker build`, **credentials** se login, `docker push`.
5. **Deploy** — sirf `main` par: `kubectl set image` / `helm upgrade --install`, ya (GitOps) naya tag deploy repo mein commit kar ke Argo CD ko sync karne dein.
6. **post** — fail par notify, `cleanWs()`.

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

### Q59. [Advanced] Jenkins pipelines mein Docker kaise use karte hain (Docker agents, images banana, Docker-in-Docker)?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**1. Build container ke andar chalana (Docker agent)** — **Docker Pipeline** plugin aur agent par Docker chahiye:
`agent { docker { image 'maven:3-eclipse-temurin-21'; args '-v $HOME/.m2:/root/.m2' } }` — har build ko **wahi, saaf toolchain** milti hai; agents par Maven/JDK install karne ki zaroorat nahi. `agent { dockerfile true }` repo ki Dockerfile se image banata hai.

**2. Images bana kar push** — `sh 'docker build …'` + `docker push`, ya `docker.build()` / `docker.withRegistry()` helpers.

**3. `docker build` kahan chalta hai?**

| Tareeqa | Notes |
|---|---|
| Host ka **Docker socket** mount (`/var/run/docker.sock`) | Saada aur tez, magar job ko asal mein **host par root** mil jata hai |
| **Docker-in-Docker (DinD)** | Alag daemon, magar `--privileged` chahiye |
| **Kaniko / Buildah / BuildKit rootless** | **Docker daemon ke baghair** images — Kubernetes agents par behtar |

### Q60. [Advanced] Jenkins ko scale kaise karein, aur controller band ho jaye to kya hota hai (high availability)?

*Source: Added (not in videos) · Status: **[Added - not in video]***

**Scaling:**

- Bara controller nahi, **agents se phailayen**: **labels** wale static agents, saath **ephemeral cloud agents** (Kubernetes plugin pods, EC2 plugin) jo har build ke liye bante aur baad mein mit jate hain.
- Controller par **0 executors**; polling ki jagah webhooks; build history mehdood.
- Bohot bari organizations ek bare controller ki bajaye **kai controllers** (har team ya business unit) mein baant deti hain.

**High availability:**

- Open-source Jenkins mein **ek controller hai aur built-in active-active HA nahi**. Band ho jaye to **naye builds shuru nahi hote**; agents par chalte builds jari reh sakte hain aur restart ke baad **durable pipelines wahin se chalti** hain.
- **Jaldi bahali** ki tayyari: `JENKINS_HOME` ke regular backups/snapshots, Git mein **JCasC** + Job DSL/Jenkinsfiles, plugins ki pinned list → controller minuton mein dobara (jaise Kubernetes par persistent volume ke saath, khud restart).
- Commercial **CloudBees CI** zyada HA options deta hai.


## Important sayings (ahem baatein)

| # | Speaker | Saying |
|---|---|---|
| 1 | Video 1 trainer | "Jenkins DevOps ka dil hai — yeh pipeline ke saare tools ko jorta hai." |
| 2 | Video 1 trainer | "CI mein har commit build aur test hota hai, is liye pata chalta hai kis commit ne code toda." |
| 3 | Arvind | "Sirf plugins ke naam na ginwayen — interviewer ko batayen har ek kya karta hai." |
| 4 | Arvind | "Toota build dekhein to pehle console output kholein." |
| 5 | Arvind | "Pipeline as code ka matlab haath se job banana nahi — repo ki Jenkinsfile kaafi hai." |

## References (hawale)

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

## Validation table (tasdeeq)

Official documentation se check kiya, tareekh: 2 Dec 2026.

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

## Key Takeaways (khulasa)

1. **CI** = code aksar shared repo mein merge; har commit khud build aur test → bugs jaldi milte hain, tez feedback.
2. **Jenkins** = Java mein likha open-source automation server (2011 mein Hudson se fork), 1,800+ plugins; DevOps ka CI/CD engine.
3. Aaj Jenkins ko **Java 21 ya 25** chahiye (LTS 2.555.1+); package/service, Docker image `jenkins/jenkins:lts-jdk21` ya `java -jar jenkins.war` se chalayen — Tomcat 9 par nahi.
4. Jobs: **Freestyle** (UI), **Pipeline**, **Multibranch**, Organization Folder; Maven job ko Maven Integration plugin chahiye.
5. **Controller/agent** (purana: master/slave): controller schedule karta hai, agents build; koi bhi OS mila sakte hain; SSH ya inbound `agent.jar` se connect (Java Web Start nahi). Controller par **0 executors**.
6. Security: realm (Jenkins DB, LDAP/AD, SSO) + authorisation (**matrix**, project-based matrix, role-based); 'anyone can do anything' kabhi nahi.
7. Pipelines: **declarative** `pipeline {}` (recommended, structured) vs **scripted** `node {}` — dono Groovy, dono Git ki **Jenkinsfile** mein.
8. Declarative hisse: `agent`, `stages/steps`, `environment`, **`parameters` (sirf top level)**, `post` (always/success/failure/unstable/changed/fixed/cleanup).
9. Triggers: **webhook** (behtareen), Poll SCM, cron (`59 23 * * 1` = Monday raat 11:59, `H` use karein), upstream jobs, manual, remote.
10. `JENKINS_HOME` mein config XML, jobs, plugins, history, secrets → backup (ThinBackup/snapshots) aur config code mein (**JCasC**).
11. Secrets **Credentials** store mein (`withCredentials`), Jenkinsfile mein kabhi nahi.
12. Advanced: **Job DSL**, multibranch aur org folders, **shared libraries**, `parallel` + `input` approval, Kubernetes dynamic agents.
13. **Blue Ocean deprecated** hai (July 2026) — Pipeline Graph View / Stage View use karein.
14. **Continuous delivery** = hamesha release ke qabil, prod par manual; **continuous deployment** = har green change khud prod par.
15. Webhook URL `https://<jenkins>/github-webhook/`; pipeline ki safai: `options` (timeout, buildDiscarder, disableConcurrentBuilds), `when { branch 'main' }`, `stash` vs `archiveArtifacts`.
16. End-to-end: checkout → `mvn verify` → SonarQube + `waitForQualityGate` → Docker build/push → K8s deploy (ya GitOps) → `post` notify/cleanup. Agents se scale; built-in HA nahi → backups + JCasC.

## Corrections table (durustiyan)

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
