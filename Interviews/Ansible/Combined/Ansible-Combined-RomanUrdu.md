# Ansible — Combined Interview Notes (Roman Urdu)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Ansible (DevOps — configuration management) |
| **Mode** | Combined file — 2 transcripts merged, validated with current official docs |
| **Video 1** | Study with Varsha — Ansible Interview Questions & Answers (100+ questions: basic, intermediate, advanced, scenario) — speaker: Varsha (Study with Varsha) — link: Not provided |
| **Video 2** | Edureka — Ansible Interview Questions (beginner, intermediate, advanced) — speaker: Arvind (Edureka) — link: Not provided |
| **Date checked** | 30 Nov 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance (ek nazar mein)

| Item | Details |
|---|---|
| **Speakers** | Video 1: Varsha (Study with Varsha) · Video 2: Arvind (Edureka) |
| **Interviewer** | Koi nahi — dono Q&A teaching videos hain (speaker khud sawal poochta aur jawab deta hai) |
| **Channel** | Study with Varsha · Edureka (YouTube) |
| **Date / length** | Transcripts mein nahi bataya gaya |
| **Original sawal** | Video 1: 74 · Video 2: 50 (kul 124) |
| **Merge ke baad** | 98 sawal (duplicate mila diye; 10 current docs se add kiye) |
| **Har level ke sawal** | Beginner 28 · Intermediate 39 · Advanced 31 |
| **Validation natija** | Verified 53 · Updated 32 · Wrong in video 3 · Added 10 |
| **Main topics** | Basics aur architecture, inventory, playbooks, modules aur collections, roles, handlers, variables aur facts, Vault, troubleshooting, performance, rolling/zero-downtime deployment, AWS, CI/CD, Tower/AAP, scenario aur real-project sawal |

### Is file ko kaise parhein

- Sawal **Beginner → Intermediate → Advanced** tarteeb mein hain. Har sawal ke saath level aur videos mein original sawal number (jaise *Video 1 Q7*) hai, taa ke recording mein dhoond saken.
- **[Verified]** = aaj bhi durust · **[Updated]** = purana/deprecated tha, durust kiya · **[Wrong in video]** = sahi jawab diya · **[Added - not in videos]** = ahem sawal jo kisi video mein nahi tha.
- Har tabdeeli **Validation table** mein, aur har ghalat suna gaya lafz **Corrections table** mein hai. Transcripts ke andar ke sponsor ads hata diye gaye.

## Overview Table (jaiza)

(Image ke tor par bhi: `Ansible-Combined-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | CI/CD (Continuous Integration aur Continuous Delivery) kya hai? | CI = merge code often + automated build/test; CD = always releasable | `-` | Verified |
| 2 | Beginner | Configuration management kya hai aur yeh organization ki kaise madad karta hai? | Systematic handling of changes; rollback; NYSE example | `-` | Verified |
| 3 | Beginner | Infrastructure as Code (IaC) ka concept samjhayen. | Infra/config defined in machine-readable files, versioned and automated | `-` | Verified |
| 4 | Beginner | Ansible kya hai, yeh baqi tools se behtar kyun hai, aur kya yeh open source hai? | Open-source automation; config mgmt, deployment, orchestration, provisioning; agentless | `ansible --version` | Verified |
| 5 | Beginner | Ansible kaise kaam karta hai? | Control node pushes modules over SSH to managed nodes listed in inventory; agentless | `ansible-playbook site.yml` | Updated |
| 6 | Beginner | Ansible ke main components / basic terminology kya hain? | Control node, managed node, inventory, playbook, play, task, module, role, facts, handlers | `-` | Updated |
| 7 | Beginner | Ansible architecture samjhayen. | Automation engine + inventory, API, modules, plugins, networking, hosts, playbooks, CMDB, cloud | `-` | Updated |
| 8 | Beginner | Ansible mein inventory kya hai? | File/plugin listing hosts (IP/hostname), groups and connection variables | `ansible-inventory -i hosts.ini --graph` | Updated |
| 9 | Beginner | Inventory ki types kya hain? | Static (fixed file) vs dynamic (plugin/script, e.g. aws_ec2) | `ansible-inventory -i aws_ec2.yml --list` | Verified |
| 10 | Beginner | Playbook kya hai (aur is mein YAML ka structure kaisa hota hai)? | YAML file of plays/tasks; lists start with "-"; key-value dictionaries; indentation matters | `ansible-playbook site.yml` | Verified |
| 11 | Beginner | Ansible YAML kyun use karta hai? | Human-readable, key-value, simple to learn and maintain | `-` | Verified |
| 12 | Beginner | Ansible mein module kya hai, aur modules ki types kya hain? | Small reusable program for one job; idempotent; now in collections (builtin / certified / community) | `ansible-doc ansible.builtin.copy` | Updated |
| 13 | Beginner | Ansible collections kya hain aur FQCN kya hota hai? | Package of modules/roles/plugins; namespace.collection.module | `ansible-galaxy collection install community.general` | Added - not in videos |
| 14 | Beginner | Ansible mein task kya hai? | One unit of action that calls one module; tasks run top to bottom | `-` | Updated |
| 15 | Beginner | Idempotency kya hai? | Running the same playbook many times gives the same end state; no change if already correct | `-` | Verified |
| 16 | Beginner | Ansible, Puppet aur Chef mein kya farq hai? | Ansible agentless push + YAML; Puppet/Chef agent-based pull + DSL | `-` | Updated |
| 17 | Beginner | Ansible configuration file kya hai? | ansible.cfg; search order ANSIBLE_CONFIG → ./ansible.cfg → ~/.ansible.cfg → /etc/ansible/ansible.cfg | `ansible-config dump --only-changed` | Verified |
| 18 | Beginner | Ansible ka default port kaun sa hai? | SSH port 22 (WinRM 5985/5986 for Windows) | `ansible_port=2222` | Verified |
| 19 | Beginner | Ansible mein "become" kya hai? | Privilege escalation (sudo/su); become, become_user, become_method | `ansible-playbook site.yml -b -K` | Verified |
| 20 | Beginner | Ad hoc commands kya hain? Misaal dein. | One-line command for a quick task without a playbook (ansible <hosts> -m <module> -a <args>) | `ansible all -m ping` | Updated |
| 21 | Beginner | Ansible control node (server) ki requirements kya hain? | Linux/Unix/macOS (Windows only via WSL); ansible-core 2.20/2.21 needs Python 3.12–3.14; targets Python 3.9+ | `python3 --version` | Updated |
| 22 | Beginner | Ansible kaise install karenge (jaise CentOS / RHEL-family systems par)? | pipx/pip install ansible, or dnf (EPEL / AppStream); verify with ansible --version | `pipx install --include-deps ansible` | Updated |
| 23 | Beginner | Ansible mein doosre devices se connect kaise karte hain / connectivity kaise check karte hain? | Add hosts to inventory, SSH keys, test with ansible all -m ping | `ansible all -m ping` | Updated |
| 24 | Beginner | Ansible mein variables kya hain? | Named values reused in playbooks with {{ var }}; defined in vars, inventory, group_vars, CLI | `ansible-playbook site.yml -e "tomcat_port=8080"` | Verified |
| 25 | Beginner | Ansible Galaxy kya hai? | Hub + CLI to share/install roles and collections (ansible-galaxy) | `ansible-galaxy role install geerlingguy.nginx` | Updated |
| 26 | Beginner | Ansible Tower (ab Ansible Automation Platform) kya hai? | Enterprise web UI/API; Tower renamed automation controller inside Red Hat AAP (2.6 current) | `-` | Updated |
| 27 | Beginner | Ansible aur Terraform mein kya farq hai? Agar Terraform pehle se hai to Ansible kyun? | Terraform = provisioning (EC2, VPC); Ansible = configuration & app deployment; use together | `-` | Verified |
| 28 | Beginner | Kya aap ne pehle Ansible par kaam kiya hai? Apna tajurba batayen. | Be honest; describe real provisioning/config work or related tools | `-` | Verified |
| 29 | Intermediate | Ansible mein roles kya hain, aur yeh playbooks se kaise mukhtalif hain? | Reusable standard structure (tasks, handlers, templates, vars, defaults, files); playbooks call roles | `ansible-galaxy init webserver` | Verified |
| 30 | Intermediate | Handlers kya hain? Service sirf tab restart kaise karein jab uski configuration file badle? | Run only when notified by a changed task; notify + handler; run once at end of play | `notify: Restart nginx` | Updated |
| 31 | Intermediate | Aisa handler kaise likhein jo kai tasks se trigger ho (ya kai handlers ek saath trigger hon)? | Handlers can "listen" to a generic topic; tasks notify the topic | `listen: "restart web services"` | Verified |
| 32 | Intermediate | Ansible mein "register" kya hai? | Saves a task's output (stdout, rc, changed…) into a variable | `register: result` | Verified |
| 33 | Intermediate | "When" condition kya hai? | Conditional task execution based on facts/variables | `when: ansible_facts['os_family'] == 'RedHat'` | Verified |
| 34 | Intermediate | Ansible mein loop kya hai? | Iterate over items one by one (loop / item) | `loop: [git, vim, curl]` | Verified |
| 35 | Intermediate | Include aur import mein kya farq hai (tasks aur roles)? | import_* = static, processed at parse time; include_* = dynamic, processed at run time | `import_tasks / include_tasks / import_role / include_role` | Updated |
| 36 | Intermediate | Ansible mein facts aur fact gathering kya hain? | System info collected by the setup module; ansible_facts; used in conditions | `ansible all -m setup -a "filter=ansible_distribution*"` | Updated |
| 37 | Intermediate | delegate_to kya hai? | Run a task on a different host than the current target (e.g. load balancer, localhost) | `delegate_to: lb01` | Wrong in video |
| 38 | Intermediate | Ansible mein tags kya hain? | Label tasks/roles; run or skip only those with --tags / --skip-tags | `ansible-playbook site.yml --tags git` | Verified |
| 39 | Intermediate | Shell aur command modules mein kya farq hai? | command = no shell (no pipes/redirection, safer); shell = runs via /bin/sh | `ansible all -m shell -a "ps aux \| grep nginx"` | Verified |
| 40 | Intermediate | Template module kya hai aur Jinja2 kya hai? | template copies Jinja2 (.j2) files to nodes with variables filled in | `ansible.builtin.template: src=app.conf.j2 dest=/etc/app.conf` | Verified |
| 41 | Intermediate | "{{ }}" notation kyun use hoti hai, aur variables ko interpolate kaise karte hain? | Double curly braces = Jinja2 expression; not used inside when | `"{{ my_var }}"` | Updated |
| 42 | Intermediate | Ansible Vault kya hai aur kyun use hota hai? | Encrypts secrets (files or single variables, AES256); vault IDs allow multiple passwords | `ansible-vault encrypt secrets.yml` | Updated |
| 43 | Intermediate | Encrypted files kaise banayen / playbook mein password mehfooz tareeqe se kaise use karein? | ansible-vault create file.yml (prompts password, opens editor, default vi) | `ansible-vault create filename.yml` | Verified |
| 44 | Intermediate | Secret data ko output mein dikhne se kaise bachayen (no_log)? | no_log: true hides task arguments/results, even with -v | `no_log: true` | Verified |
| 45 | Intermediate | Ansible mein SSH ko kaise secure karte hain? | SSH key-based authentication; disable password login; least-privilege user | `ssh-copy-id user@host` | Verified |
| 46 | Intermediate | Ansible variable aur environment variable mein kya farq hai? | Ansible vars live in Ansible; env vars are OS shell variables (lookup env / ansible_env / environment keyword) | `{{ lookup('env', 'HOME') }}` | Wrong in video |
| 47 | Intermediate | Kisi khaas task ke liye PATH ya koi aur environment variable kaise set karein? | environment keyword at task or play level | `environment: {PATH: ...}` | Verified |
| 48 | Intermediate | Check mode (dry run) kya hai? | --check predicts changes without making them; --diff shows file differences | `ansible-playbook site.yml --check --diff` | Verified |
| 49 | Intermediate | Playbook ko kisi khaas host ke liye kaise chalayen? | --limit (-l) host or group | `ansible-playbook site.yml --limit webserver1` | Updated |
| 50 | Intermediate | Fail hui playbook ko troubleshoot kaise karein? | -vvv, --syntax-check, --check, logs, --start-at-task, --step, debug module | `ansible-playbook site.yml -vvv` | Updated |
| 51 | Intermediate | Kya aap host machine par Nginx install karne ki simple playbook likh sakte hain? | ssh-keygen → ssh-copy-id → inventory → ping → playbook → run → verify | `ansible-playbook nginx.yml` | Updated |
| 52 | Intermediate | Scenario: 50 EC2 servers hain aur Nginx sirf wahan install karna hai jahan OS Amazon Linux ho. Kaise? | Gather facts + when ansible_facts['distribution'] == 'Amazon' | `when: ansible_facts['distribution'] == 'Amazon'` | Verified |
| 53 | Intermediate | Group ke pehle host ka variable kaise access karein? | hostvars[groups['webservers'][0]] | `{{ hostvars[groups['webservers'][0]]['ansible_facts']['hostname'] }}` | Updated |
| 54 | Intermediate | Template ke andar group ke hosts ki list par loop kaise chalayen? | Loop over groups['dbservers'] in Jinja2; facts must be gathered for those hosts | `{% for host in groups['dbservers'] %}` | Verified |
| 55 | Intermediate | Kisi host ke liye define kiye gaye saare inventory variables kaise dikhayen? | ansible-inventory --host <name> / --list; debug var=hostvars[inventory_hostname] | `ansible-inventory -i hosts.ini --host web1` | Updated |
| 56 | Intermediate | Mukhtalif machines ke liye alag user accounts ya ports kaise handle karein? | Inventory variables ansible_user, ansible_port, ansible_connection; better in group_vars | `ansible_user / ansible_port` | Verified |
| 57 | Intermediate | Multiple environments (dev, QA, prod) kaise manage karte hain? | Separate inventories + group_vars per environment | `ansible-playbook -i inventories/prod site.yml` | Verified |
| 58 | Intermediate | Role mein vars aur defaults mein kya farq hai? | defaults/main.yml = lowest priority (meant to be overridden); vars/main.yml = high priority | `roles/x/defaults/main.yml vs roles/x/vars/main.yml` | Verified |
| 59 | Intermediate | Ansible mein variable precedence kya hai? | 22 levels; role defaults lowest, extra vars (-e) highest | `ansible-playbook site.yml -e "env=prod"` | Added - not in videos |
| 60 | Intermediate | Magic variables (hostvars, groups, inventory_hostname) kya hain? | Built-in variables Ansible sets automatically | `{{ inventory_hostname }}` | Added - not in videos |
| 61 | Intermediate | changed_when, failed_when aur ignore_errors kya hain? | Control when a task counts as changed/failed; continue after errors | `changed_when: false` | Added - not in videos |
| 62 | Intermediate | Ansible Tower (automation controller) ke features kya hain? | Dashboard, real-time jobs, workflows, audit, clustering, notifications, scheduling, cloud inventory sync, RBAC | `-` | Updated |
| 63 | Intermediate | Kya Ansible mein apne modules bana sakte hain? | Yes — usually in Python (any language returning JSON); put in library/ or a collection | `library/my_module.py` | Verified |
| 64 | Intermediate | Ansible mein "AskPass" setting kya hai? | Not a module; --ask-pass (-k) / ask_pass setting, default false | `ansible-playbook site.yml -k` | Wrong in video |
| 65 | Intermediate | Kya target host par files recursively copy kar sakte hain? Kaise? | copy with a directory src (trailing / = contents only); synchronize (rsync) for many files | `ansible.builtin.copy: src=files/app/ dest=/opt/app/` | Updated |
| 66 | Intermediate | Copy karne se pehle remote servers par file ka backup banane ki playbook likhein. | backup: true on copy/template | `backup: true` | Verified |
| 67 | Intermediate | User module ke liye encrypted passwords kaise banayen? | password_hash('sha512') filter; mkpasswd; Python passlib on macOS | `{{ 'MyPass' \| password_hash('sha512') }}` | Updated |
| 68 | Advanced | Large-scale deployments / 100+ servers ko efficiently kaise handle karte hain? | Group inventory, dynamic inventory, roles, tags, parallel execution (forks), serial | `forks = 50` | Verified |
| 69 | Advanced | Playbook mein serial kya hai? | Controls batch execution — how many hosts the whole play runs on at a time | `serial: 2` | Verified |
| 70 | Advanced | Ansible mein strategies kya hain? | linear (default), free, host_pinned, debug | `strategy: free` | Updated |
| 71 | Advanced | Async aur poll kya hain? DB migration jaisa lamba task kaise handle karein? | async = max run time; poll = check interval (0 = fire and forget, then async_status) | `async: 600, poll: 0` | Verified |
| 72 | Advanced | Playbook dheemi hai. Performance kaise behtar / large playbooks kaise optimise karein? | gather_facts false, forks, pipelining, async, serial, tags, roles, fact caching, free strategy | `gather_facts: false` | Verified |
| 73 | Advanced | SSH connection overhead kaise kam karein? | pipelining = True in [ssh_connection]; ControlPersist | `pipelining = True` | Verified |
| 74 | Advanced | Rolling updates / zero-downtime deployment kaise karte hain? | serial + LB deregister (delegate_to) + deploy + health check + re-register + handlers | `serial: 2` | Verified |
| 75 | Advanced | Ansible se blue-green deployment kaise karte hain? | Two identical environments; deploy to idle one, test, switch LB/DNS, keep old for rollback | `-` | Added - not in videos |
| 76 | Advanced | Failures aur rollback kaise handle karte hain (block, rescue, always)? | block = try, rescue = on failure (rollback), always = finally; backups; versioned deploys | `block / rescue / always` | Verified |
| 77 | Advanced | run_once, any_errors_fatal aur max_fail_percentage kya hain? | Run a task once per batch; stop all hosts on any error; failure threshold per batch | `run_once: true` | Added - not in videos |
| 78 | Advanced | Connection plugins kya hain? | Define how Ansible connects — ssh, local, winrm, psrp, docker, network_cli | `ansible_connection=local` | Verified |
| 79 | Advanced | Callback plugins kya hain? | React to events; control output; send results to other tools (e.g. profile_tasks, json) | `callbacks_enabled = ansible.posix.profile_tasks` | Verified |
| 80 | Advanced | Ansible ka andaruni execution flow samjhayen. | Parse inventory → load playbook → gather facts → SSH → push module (AnsiballZ) → execute → remove temp files | `ansible-playbook site.yml -vvv` | Verified |
| 81 | Advanced | Configuration drift kaise handle karte hain? | Idempotent playbooks run on a schedule; --check --diff to compare actual vs desired; compliance playbooks | `ansible-playbook site.yml --check --diff` | Verified |
| 82 | Advanced | Production mein secrets kaise manage karte hain? | Ansible Vault, AWS Secrets Manager / HashiCorp Vault lookups, no_log, controller credentials | `{{ lookup('amazon.aws.aws_secret', 'prod/db') }}` | Verified |
| 83 | Advanced | Agar playbook vault-encrypted files use kare to kya prod environment ki configuration automate ho sakti hai? | Yes — --vault-password-file (file or executable script printing the password) | `ansible-playbook site.yml --vault-password-file ~/.vault_pass` | Verified |
| 84 | Advanced | Jo servers seedhe access nahi hote unke liye jump host (bastion) kaise configure karein? | ansible_ssh_common_args with ProxyJump (-J) or ProxyCommand | `ansible_ssh_common_args='-J user@bastion'` | Updated |
| 85 | Advanced | Kya variable se task ke saare arguments ek saath set karna unsafe hai? | Using a dict variable for all args is possible but a security risk; Ansible warns | `-` | Verified |
| 86 | Advanced | Ansible AWS se kaise connect hota hai, aur kya AWS services support karta hai? | amazon.aws / community.aws collections; boto3 + botocore; AWS credentials/profile/IAM role | `ansible-galaxy collection install amazon.aws` | Updated |
| 87 | Advanced | AWS dynamic inventory kya hai aur EC2 instances dynamically kaise fetch karte hain? | amazon.aws.aws_ec2 inventory plugin; file must end aws_ec2.yml; boto3 + credentials | `ansible-inventory -i inventory.aws_ec2.yml --graph` | Verified |
| 88 | Advanced | EC2 instance start karne ko automate karne ki Ansible playbook likhein. | amazon.aws.ec2_instance (old ec2 module removed); key_name, instance_type, image_id, vpc_subnet_id, network | `amazon.aws.ec2_instance` | Updated |
| 89 | Advanced | Kya Ansible hardware provisioning support karta hai? | Yes, with supporting services (DHCP, PXE, TFTP, OS media, web server) or BMC modules (Redfish/iDRAC) | `-` | Updated |
| 90 | Advanced | Ansible ko CI/CD ke saath kaise integrate karte hain (continuous delivery pipeline mein Ansible ka istemal)? | Jenkins/GitLab pipeline → Terraform creates infra → Ansible configures & deploys | `ansible-playbook -i inventories/prod deploy.yml` | Verified |
| 91 | Advanced | Ansible se LAMP stack bana kar web page kaise deploy karein? | One playbook, 6 tasks — repo, install Apache/MySQL/PHP, start services, create dir, copy index.html | `ansible-playbook lamp.yml -K` | Updated |
| 92 | Advanced | Koi real-time AWS project batayen jis mein aap ne Ansible use kiya. | Terraform provisions EC2 → Ansible installs Java/Tomcat/Docker → dynamic inventory → serial rolling update → Vault for DB creds | `-` | Verified |
| 93 | Advanced | Saikron ya hazaron servers ke liye Ansible architecture kaise design karein? | Strong control node(s), dynamic inventory, roles, more forks, multiple controllers/execution nodes, CI/CD, per-env inventories | `-` | Verified |
| 94 | Advanced | Enterprise environment mein Ansible ko scale kaise karte hain? | Red Hat AAP — execution nodes/mesh, RBAC, central logging, job scheduling, workflow templates | `-` | Verified |
| 95 | Advanced | Execution environments aur ansible-navigator kya hain? | Container image with ansible-core + collections + Python deps; built with ansible-builder, run with ansible-navigator | `ansible-navigator run site.yml -m stdout` | Added - not in videos |
| 96 | Advanced | Ansible code ko test kaise karte hain (ansible-lint, Molecule)? | ansible-lint (best practices), --syntax-check, Molecule (role testing in containers), check mode in CI | `ansible-lint site.yml` | Added - not in videos |
| 97 | Advanced | ansible-pull kya hai? | Pull mode — each node clones a Git repo and runs the playbook on itself (often via cron) | `ansible-pull -U https://github.com/org/config.git local.yml` | Added - not in videos |
| 98 | Advanced | Event-Driven Ansible kya hai? | Rulebooks — sources (events) + conditions + actions (run playbook/job template) | `ansible-rulebook -r rulebook.yml -i inventory` | Added - not in videos |


## Hissa 1 — Beginner

### Q1. [Beginner] CI/CD (Continuous Integration aur Continuous Delivery) kya hai?

*Source: Video 2 Q1 · Status: **[Verified]***

**Continuous Integration (CI)** ek software development practice hai jis mein team ke members apna kaam bar bar integrate karte hain — aam taur par har banda kam az kam rozana, yaani din mein kai integrations hoti hain. Har integration ko ek **automated build (jis mein tests shamil hote hain)** verify karta hai, taa ke integration errors jaldi se jaldi pakray jayen. Is se integration problems bohot kam ho jati hain aur team tezi se mazboot software banati hai.

**Continuous Delivery (CD)** ka matlab hai software ko aise banana ke woh **kisi bhi waqt production mein release** kiya ja sake.

**CI/CD pipeline ka workflow (video ke mutabiq):**

1. Automated build script source code management tool (jaise Git) mein change detect karta hai.
2. Code ek dedicated build server par build hota hai taa ke build fail na ho aur saare unit aur integration tests theek chalein.
3. Build hui application test (pre-production) servers par User Acceptance Testing (UAT) ke liye deploy hoti hai.
4. Aakhir mein application production servers par release ke liye deploy hoti hai (video ke diagram mein yeh step manual hai).

### Q2. [Beginner] Configuration management kya hai aur yeh organization ki kaise madad karta hai?

*Source: Video 2 Q2 · Status: **[Verified]***

Configuration management woh practice hai jis mein **updates aur changes ko systematic tareeqe se handle** kiya jata hai taa ke system waqt ke saath apni integrity (durusti) qaim rakhe. Yeh system ki zaroori updates ka record rakhta hai aur yaqeeni banata hai ke system ka current design aur build state up to date ho aur theek kaam kare.

**Yeh kin challenges ko hal karta hai:**

| # | Challenge |
|---|---|
| 1 | User requirements badalne par kaun se changes karne hain, yeh maloom karna |
| 2 | Pichli implementation ke baad requirements badal jayen to implementation dobara / update karna |
| 3 | Latest version kharab ho to purane version par wapas jana (revert) |
| 4 | Ghalat component replace ho jana kyun ke pata nahi tha kaun sa component badalna hai |

**Asal misaal (New York Stock Exchange):** Software glitch ki wajah se taqreeban **90 minute** trading ruki rahi. Pichli raat **20 mein se 8** trading terminals par naya software install hua tha jo un 8 par fail ho gaya. Ansible aur Puppet jaise configuration management tools se unhon ne **purana software wapas laga diya**. Configuration management na hota to fix mein bohot zyada waqt lagta aur nuqsan bara hota.

> **Interview tip:** Interviewer ko yeh NYSE wali misaal pasand aati hai — is se dikhayen ke aap rollback ki ahmiyat samajhte hain.

### Q3. [Beginner] Infrastructure as Code (IaC) ka concept samjhayen.

*Source: Video 2 Q10 · Status: **[Verified]***

Infrastructure as Code ek process hai jis mein **servers, storage systems, system configurations aur network infrastructure** ko code ke zariye manage aur operate kiya jata hai.

- **Purana tareeqa:** har chhoti configuration change ke liye system admins aur IT support team ko manual kaam karna parta tha.
- **IaC tareeqa:** saari configuration details standard (machine-readable) files mein likh kar rakhi jati hain. System khud infrastructure changes aur configurations apply karta hai, is liye zyada tar manual mehnat khatam ho jati hai.

**Ansible** (configuration) aur **Terraform** (provisioning) jaise tools IaC ke liye use hote hain. Video mein mashwara hai ke interview mein wazahat ke liye kaghaz par simple diagram (code → tool → servers) bana dein.

### Q4. [Beginner] Ansible kya hai, yeh baqi tools se behtar kyun hai, aur kya yeh open source hai?

*Source: Video 1 Q1; Video 2 Q3, Q40 · Status: **[Verified]***

Ansible ek **open-source automation tool** hai jo **configuration management, application deployment, orchestration aur infrastructure provisioning** ke liye use hota hai. Ek lafz mein ise *configuration management tool* kehte hain. Iska maqsad har qism ke automation kaam mein productivity barhana hai.

**Kya yeh open source hai?** Haan. Ansible (ansible-core aur community package) free aur open source (GPL v3) hai. Aap iske modules parh, badal aur apne modules likh sakte hain. Red Hat iske upar ek paid enterprise product (Ansible Automation Platform) bhi deta hai.

**Yeh kyun numayan hai (features):**

| Feature | Matlab |
|---|---|
| Simple | Playbooks asaan, human-readable YAML mein likhe jate hain |
| Agentless | Managed hosts par koi agent software ya extra firewall port nahi chahiye — SSH (Windows ke liye WinRM) use hota hai |
| Powerful & flexible | Poore application environment ko kahin bhi orchestrate kar sakta hai |
| Efficient / extensible | Modules building blocks hain, aap unhein customise ya apne bana sakte hain |

### Q5. [Beginner] Ansible kaise kaam karta hai?

*Source: Video 1 Q2; Video 2 Q4 · Status: **[Updated]***

Ansible mein do qism ki machines hoti hain:

- **Control node (controlling machine):** jahan Ansible install hota hai aur jahan se aap commands/playbooks chalate hain.
- **Managed nodes (hosts):** woh servers jinhein Ansible manage karta hai.

Control node par ek **inventory** hoti hai jis mein managed nodes ki list hoti hai. Jab aap control node par **playbook** (YAML, key–value format) chalate hain to Ansible **SSH** ke zariye managed nodes se connect hota hai, un par chhote programs (**modules**) copy karta hai, unhein chalata hai aur phir hata deta hai.

Ansible **agentless** hai: nodes par connection ke liye koi extra software ya third-party tool nahi chahiye. Yeh **push** model use karta hai (control node changes push karta hai).

> **Correction:** Video 1 mein "eventless" architecture kaha gaya. Sahi lafz **agentless** hai — managed nodes par koi agent install nahi karna parta.

### Q6. [Beginner] Ansible ke main components / basic terminology kya hain?

*Source: Video 1 Q3; Video 2 Q9 · Status: **[Updated]***

Video 1 mein kaha gaya ke agar *components* ya *architecture* poocha jaye to core jawab ek hi hai: **control node, managed node, inventory, playbook aur modules**. Video 2 ne poori terms ki list di:

| Term | Matlab |
|---|---|
| Control (controller) machine | Jis machine par Ansible install hai; yahi baqi servers ko manage karti hai |
| Managed node / host | Linux ya Windows machine jise Ansible automate karta hai |
| Inventory | File (INI ya YAML) ya plugin jis mein hosts, groups aur unke variables hote hain |
| Playbook | YAML file jis mein ek ya zyada plays hote hain |
| Play | Hosts ke group ko tasks ki list se jorta hai (playbook plays ki list hai) |
| Task | Ek action / module ki ek call (jaise package install karna) |
| Module | Chhota reusable program jo ek khaas kaam karta hai (jaise `copy`, `service`, `dnf`) |
| Role | Tasks, handlers, vars, templates, files ko organise aur reuse karne ka standard folder structure |
| Facts | Hosts se jama ki gayi system information (OS, IP, interfaces…) jo variables mein hoti hai |
| Handlers | Khaas tasks jo sirf notify hone par chalte hain (jaise config badalne par service restart) |

> **Corrections:** Video 1 ne module ko "ek qism ka command-line argument" kaha aur Video 2 ne "module tasks ka set hai" — dono ghalat hain: **task module ko call karta hai**; module woh code hai jo kaam karta hai. Video 2 ne play ko "start se finish tak chalne wala task" kaha — asal mein **play** playbook ke andar hosts ko tasks se jorta hai.

### Q7. [Beginner] Ansible architecture samjhayen.

*Source: Video 1 Q50; Video 2 Q6 · Status: **[Updated]***

**Mukhtasar jawab (Video 1):** ek control node → inventory → playbook → SSH connection → managed nodes → module execution.

**Tafseeli jawab (Video 2):** markaz mein **Ansible automation engine** hai. Yeh cloud services, CMDB aur playbooks likhne wale users se baat karta hai. Iske hisse:

| Component | Architecture mein kaam |
|---|---|
| Inventory | Manage hone wale nodes (IPs, servers, databases) ki list |
| API | Public ya private cloud services se communicate karne ke liye |
| Modules | System resources, packages, libraries, files waghera manage karte hain |
| Plugins | Ansible core ko extend karte hain (jaise *action* plugin modules ka front end hai aur pehle controller par chal sakta hai; connection, inventory, callback plugins bhi) |
| Networking | Ansible playbooks/roles se network devices aur services automate kar sakta hai |
| Hosts | Managed Linux ya Windows machines |
| Playbooks | YAML files jin mein chalne wale tasks likhe hote hain |
| CMDB | Configuration Management Database — IT assets aur unke ta'aluqat ka data |
| Cloud | Internet par remote servers jo data store, manage aur process karte hain |

> **Update:** Video 2 ne kaha Ansible "taqreeban 450 modules" deta hai. Yeh bohot purani tadaad hai. Aaj modules **collections** mein aate hain (jaise `ansible.builtin`, `community.general`, `amazon.aws`) aur inki tadaad **hazaron** mein hai.

### Q8. [Beginner] Ansible mein inventory kya hai?

*Source: Video 1 Q4 · Status: **[Updated]***

Inventory ek **file (INI ya YAML) — ya dynamic source/plugin — hai jis mein managed hosts ki list** hoti hai, aam taur par hostname ya IP address se, aur unhein **groups** mein rakha jata hai. Is mein hosts aur groups ke variables bhi ho sakte hain (jaise `ansible_host`, `ansible_user`, `ansible_port`).

> **Correction:** Video 1 mein kaha gaya ke inventory "target path define karti hai". Inventory mein targets ke file paths nahi hote — is mein **hosts, groups aur unke variables** hote hain (jaise connection address `ansible_host`).

```yaml
# hosts.ini (static inventory)
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[dbservers]
db1 ansible_host=192.168.1.20 ansible_user=admin ansible_port=2222
```

### Q9. [Beginner] Inventory ki types kya hain?

*Source: Video 1 Q5 · Status: **[Verified]***

| Type | Kya hai | Misaal |
|---|---|---|
| **Static inventory** | Haath se likhi fixed file (INI/YAML) | `hosts.ini` |
| **Dynamic inventory** | Run time par kisi source (cloud, CMDB) se **inventory plugin** (ya purane scripts) ke zariye khud-ba-khud hosts ki list | `amazon.aws.aws_ec2` plugin |

Dynamic inventory tab use hoti hai jab servers bar bar badalte hon (auto-scaling, cloud).

### Q10. [Beginner] Playbook kya hai (aur is mein YAML ka structure kaisa hota hai)?

*Source: Video 1 Q6; Video 2 Q18 · Status: **[Verified]***

Playbook ek **YAML file hai jo managed nodes par chalne wale tasks define karti hai**. YAML ek human-readable data serialization language hai jo aam taur par configuration files ke liye use hoti hai.

**Playbook ke liye YAML ke usool (Video 2):**

- Taqreeban har Ansible YAML file ek **list** se shuru hoti hai.
- List ka har item **key–value pairs** ka set hota hai jise *hash* ya *dictionary* kehte hain.
- List ke saare members **ek hi indentation level** par hote hain aur dash (`- `) se shuru hote hain.
- Mushkil structures bhi mumkin hain: dictionaries ki list, ya aisi dictionaries jin ki values lists hon.

```yaml
---
- name: Install and start Apache
  hosts: webservers
  become: true
  tasks:
    - name: Install httpd
      ansible.builtin.dnf:
        name: httpd
        state: present
    - name: Start httpd
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```

### Q11. [Beginner] Ansible YAML kyun use karta hai?

*Source: Video 1 Q7 · Status: **[Verified]***

Kyun ke **YAML human-readable hai aur key–value structure follow karti hai**, jis se automation scripts **simple aur maintain karne mein asaan** rehte hain. YAML playbook taqreeban saada English ki tarah parhi jati hai (jaise *name: install httpd, state: present, restart service*), is liye naye users jaldi seekh lete hain — 2–3 dafa practice karein, khud samajh aa jayegi. Shuru karne ke liye koi khaas cheez nahi chahiye.

### Q12. [Beginner] Ansible mein module kya hai, aur modules ki types kya hain?

*Source: Video 1 Q8; Video 2 Q16 · Status: **[Updated]***

Modules **chhote, reusable code units (programs) hain jo ek khaas kaam karte hain** — jaise `dnf`/`yum` (packages), `service`, `copy`. Yeh bohot se kaam automate kar sakte hain aur **idempotent** banaye jate hain (ek hi request bar bar karne ka asar ek dafa karne jaisa hota hai).

**Types — video ne kya kaha vs aaj:**

| Video 2 (purana) | Aaj (current) |
|---|---|
| **Core modules** — core Ansible team maintain karti thi, hamesha Ansible ke saath aate the, issues par zyada priority (repo `ansible-modules-core`) | **`ansible.builtin`** — ansible-core ke andar modules (jaise `copy`, `template`, `service`, `command`) |
| **Extras modules** — Ansible ke saath aate the magar zyada tar community maintain karti thi, baad mein alag ho sakte the, core mein promote ho sakte the (repo `ansible-modules-extras`) | **Collections** jo alag install hoti hain ya `ansible` package mein hoti hain: Red Hat **certified/supported** collections (jaise `amazon.aws`) aur **community** collections (jaise `community.general`) |

> **Update:** Core/extras ki taqseem kai saal pehle khatam ho gayi (Ansible 2.10 ne content collections mein muntaqil kar diya). **FQCN** (Fully Qualified Collection Name) use karein, jaise `ansible.builtin.copy`.

### Q13. [Beginner] Ansible collections kya hain aur FQCN kya hota hai?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

**Collection** ek distribution format hai jo **modules, plugins, roles aur playbooks** ko ek saath package karta hai (jaise `amazon.aws`, `community.general`, `ansible.posix`). Ansible 2.10 se zyada tar modules core ki bajaye collections mein hain.

**FQCN (Fully Qualified Collection Name)** = `namespace.collection.module`, jaise `ansible.builtin.copy`, `amazon.aws.ec2_instance`. FQCN use karne se naam takrate nahi aur yahi recommended tareeqa hai (`ansible-lint` bhi yahi check karta hai).

Collections `ansible-galaxy collection install <name>` se install hoti hain ya `requirements.yml` mein likhi jati hain.

```yaml
# requirements.yml
collections:
  - name: amazon.aws
  - name: community.general
# install:  ansible-galaxy collection install -r requirements.yml
```

### Q14. [Beginner] Ansible mein task kya hai?

*Source: Video 2 Q17 · Status: **[Updated]***

Task play ke andar **ek action ki unit** hai — har task kuch arguments ke saath **ek module** call karta hai, jaise package install karna ya software update karna. Tasks upar se neeche tarteeb se chalte hain. Tasks ko alag files mein rakh kar include/import bhi kiya ja sakta hai, jis se configuration chhoti files mein toot jati hai (jaisa Video 2 ne kaha).

> **Correction:** Video 2 ki misaal "install space package name, comma, update…" asal syntax nahi hai. Task neeche wale code jaisa hota hai.

```yaml
- name: Install latest git
  ansible.builtin.package:
    name: git
    state: latest
```

### Q15. [Beginner] Idempotency kya hai?

*Source: Video 1 Q9 · Status: **[Verified]***

Idempotency ka matlab hai **ek hi playbook ko kai dafa chalane se system nahi badalta agar woh pehle se desired state mein ho**. Pehli dafa change hota hai (`changed`); baad ki runs dekhti hain ke state pehle se theek hai aur kuch nahi karti (`ok`).

**Video 1 ki misaal:** list `1, 2, 3, 4, 4, 5, 5` — result `1, 2, 3, 4, 5`. "4" do dafa likha hai magar dobara add nahi hota kyun ke pehle se mojood hai. Isi tarah agar package pehle se install hai to Ansible dobara install nahi karega.

> Note: `command` aur `shell` modules khud-ba-khud idempotent **nahi** hote — inke saath `creates`/`removes` ya `changed_when` use karein.

> **Interview tip:** Video 1 ke mutabiq yeh sawal interview mein zaroor poocha jata hai.

### Q16. [Beginner] Ansible, Puppet aur Chef mein kya farq hai?

*Source: Video 1 Q11; Video 2 Q5, Q11 · Status: **[Updated]***

| Parameter | Ansible | Puppet | Chef |
|---|---|---|---|
| Architecture | **Agentless**, SSH, **push** | Agent-based (master/agent), zyada tar **pull** | Agent-based (server/client), zyada tar **pull** |
| Language | YAML (Ansible khud Python mein likha hai) | Puppet DSL | Ruby DSL |
| Setup | Asaan | Mushkil | Mushkil |
| Management | Asaan | Itna asaan nahi | Itna asaan nahi |
| Availability | High | High | High |
| Scalability | High | High | High |
| Interoperability | High | High | High |

> **Corrections:** Video 1 ne kaha Chef aur Puppet "event-based" hain aur Ansible "eventless". Sahi farq **agent-based (Chef/Puppet) vs agentless (Ansible)** hai. Video 2 ne kaha "YAML language jo Python mein hai" — YAML data format hai; **Ansible** Python mein likha gaya hai.
>
> **Purana hone ki wajah se hataya:** Video 2 ne node ki qeematein di thin (Ansible $10,000; Puppet $11,200–$19,900; Chef $13,700). Yeh purani list prices thin, aaj durust nahi — ab subscription/node count se pricing hoti hai. Interview mein yeh numbers na batayen.

### Q17. [Beginner] Ansible configuration file kya hai?

*Source: Video 1 Q12 · Status: **[Verified]***

Configuration file **`ansible.cfg`** hai — bohot ahem, yaad rakhein. Is mein defaults set hote hain jaise inventory path, remote user, forks, privilege escalation, SSH pipelining waghera.

**Talash ki tarteeb (jo pehle mile wahi chalegi):**

1. `ANSIBLE_CONFIG` environment variable
2. Current directory mein `ansible.cfg`
3. Home directory mein `~/.ansible.cfg`
4. `/etc/ansible/ansible.cfg`

```yaml
[defaults]
inventory = ./hosts.ini
remote_user = ec2-user
forks = 20

[privilege_escalation]
become = true

[ssh_connection]
pipelining = true
```

### Q18. [Beginner] Ansible ka default port kaun sa hai?

*Source: Video 1 Q13 · Status: **[Verified]***

**Port 22** (SSH). Har host ke liye `ansible_port` se badla ja sakta hai. Windows hosts ke liye Ansible aam taur par **WinRM** (5985 HTTP / 5986 HTTPS) ya SSH use karta hai.

### Q19. [Beginner] Ansible mein "become" kya hai?

*Source: Video 1 Q14 · Status: **[Verified]***

`become` **privilege escalation** ke liye hai — tasks ko kisi doosre user ke tor par chalana, aam taur par **sudo ke zariye root**. Mutaliqa keywords: `become_user` (target user, default root) aur `become_method` (sudo, su waghera). Command line par: `-b` (`--become`) aur `-K` (`--ask-become-pass`).

> Note: purana `sudo:` keyword khatam ho chuka hai — `become:` use karein.

```yaml
- name: Install nginx as root
  ansible.builtin.dnf:
    name: nginx
    state: present
  become: true
```

### Q20. [Beginner] Ad hoc commands kya hain? Misaal dein.

*Source: Video 1 Q15; Video 2 Q13 · Status: **[Updated]***

Ad hoc commands **ek line ki saada commands hain jo playbook likhe baghair jaldi ka kaam karti hain** — ek dafa ke kaam ke liye playbook ka mutabadil.

**Format:** `ansible <host-pattern> -m <module> -a "<arguments>"`

> **Corrections:** Video 1 ki misaal "ansible all -a yum install git -y" mein shell syntax aur Ansible mila hua hai — sahi tareeqa package module ke saath hai (neeche). Video 2 ne server disable karne ke liye NetScaler module ki misaal di; woh module purana hai aur ab aam nahi, is liye saada misaal use karein.

```yaml
ansible all -m ping
ansible webservers -b -m ansible.builtin.dnf -a "name=git state=present"
ansible all -m ansible.builtin.command -a "uptime"
ansible webservers -b -m ansible.builtin.service -a "name=httpd state=restarted"
```

### Q21. [Beginner] Ansible control node (server) ki requirements kya hain?

*Source: Video 2 Q7 · Status: **[Updated]***

- **Operating system:** control node Linux/Unix ya macOS hona chahiye. **Windows** par control node seedha nahi chalta — **WSL** (Windows Subsystem for Linux) ya Linux virtual machine use karein. (Windows managed node *ban* sakta hai.)
- **Control node par Python:** current ansible-core 2.20 aur 2.21 ko **Python 3.12 – 3.14** chahiye.
- **Managed nodes:** SSH aur **Python 3.9 – 3.14** chahiye (Windows nodes ko Python ki jagah PowerShell).

> **Update:** Video 2 ne kaha "Python 2.6 ya us se upar". Yeh bohot purana hai — Python 2 ki support ansible-core 2.16 ke saath khatam ho gayi (control node par is se bhi pehle).

### Q22. [Beginner] Ansible kaise install karenge (jaise CentOS / RHEL-family systems par)?

*Source: Video 2 Q8 · Status: **[Updated]***

**Video 2 ke steps (purana CentOS 7 tareeqa):**

1. **EPEL** repository set karein (Extra Packages for Enterprise Linux — Fedora team ki free community repo jo RHEL, CentOS aur Scientific Linux ke liye packages deti hai), kyun ke Ansible default yum repos mein nahi tha: `sudo rpm -ivh <epel-release-url>`.
2. Install: `yum install ansible -y`.
3. Check karein: `ansible --version`.

**Aaj ka tareeqa:**

- **Kisi bhi OS par (Ansible docs ka mashwara):** `pipx install --include-deps ansible` (ya `python3 -m pip install --user ansible`).
- **RHEL 9/10, Rocky, AlmaLinux:** `sudo dnf install ansible-core` (AppStream) ya `sudo dnf install epel-release && sudo dnf install ansible`.
- **Ubuntu:** `sudo apt install ansible` (ya Ansible PPA).

> **Update:** CentOS Linux 7 ka end of life 2024 mein aur CentOS Linux 8 ka 2021 mein ho gaya — RHEL, Rocky Linux, AlmaLinux ya CentOS Stream use karein. Naye systems par `yum` ki jagah `dnf` hai.

### Q23. [Beginner] Ansible mein doosre devices se connect kaise karte hain / connectivity kaise check karte hain?

*Source: Video 2 Q41 · Status: **[Updated]***

Control node par Ansible install karne ke baad nodes ko **inventory file** mein add karte hain; connection saade **SSH** se hota hai. Connectivity test karne ke liye **ping module** use karein — yeh check karta hai ke Ansible har host par login karke Python chala sakta hai (yeh ICMP ping nahi hai).

> **Correction:** Video 2 ne command "ansible -m ping all" likhi; aam tareeqa host pattern pehle likhna hai: `ansible all -m ping`.

```yaml
ansible all -i hosts.ini -m ping
# web1 | SUCCESS => {"changed": false, "ping": "pong"}
```

### Q24. [Beginner] Ansible mein variables kya hain?

*Source: Video 2 Q14 · Status: **[Verified]***

Ansible mein variables kisi bhi programming language ke variables jaise hain: ek naam ko value di jati hai aur woh value playbooks mein use hoti hai. Variables ke gird conditions bhi laga sakte hain.

**Misaal (Video 2):** `tomcat_port` naam ka variable banayen aur jo port use kar rahe hain woh dein, jaise **8080**, phir playbook mein `{{ tomcat_port }}` likh kar use karein.

Variables yahan define ho sakte hain: playbook `vars`, inventory, `group_vars/` aur `host_vars/`, roles, `register`, facts, ya command line (`-e`).

```yaml
- hosts: appservers
  vars:
    tomcat_port: 8080
  tasks:
    - name: Show the port
      ansible.builtin.debug:
        msg: "Tomcat listens on {{ tomcat_port }}"
```

### Q25. [Beginner] Ansible Galaxy kya hai?

*Source: Video 1 Q40; Video 2 Q12 · Status: **[Updated]***

**Ansible Galaxy** (galaxy.ansible.com) ek website/hub hai jahan community **roles aur collections share** karti hai. `ansible-galaxy` command-line tool inhein Galaxy se ya seedha Git jaise source control se install karta hai. Yeh **naye role ka skeleton** bhi bana sakta hai (`ansible-galaxy init`), installed roles ki list dikha aur hata sakta hai.

> **Update:** Video 2 ne kaha Galaxy "roles aur modules" share karta hai. Aaj modules **collections** ke andar share hote hain, unke liye `ansible-galaxy collection install` use karein.

```yaml
ansible-galaxy role install username.role_name
ansible-galaxy collection install amazon.aws
ansible-galaxy init my_role
ansible-galaxy role list
```

### Q26. [Beginner] Ansible Tower (ab Ansible Automation Platform) kya hai?

*Source: Video 1 Q10; Video 2 Q27 · Status: **[Updated]***

Ansible Tower Ansible ka **enterprise, web-based (GUI) version** tha. Is mein asaan UI aur dashboard hota hai jis mein saare hosts ka status, jaldi deployments aur configurations ki monitoring hoti hai. Yeh **SSH credentials ko dikhaye baghair share** karne deta hai, har job ka log rakhta hai, inventories ko graphically manage karta hai aur bohot se cloud providers se sync karta hai.

**Aaj ka naam:** Tower ka naam badal kar **automation controller** rakha gaya aur yeh **Red Hat Ansible Automation Platform (AAP)** ka hissa hai. AAP 2.6 ek current release hai; is mein automation hub, Event-Driven Ansible, execution environments aur Ansible Lightspeed AI assistant bhi shamil hain. Iska open-source upstream project **AWX** hai.

### Q27. [Beginner] Ansible aur Terraform mein kya farq hai? Agar Terraform pehle se hai to Ansible kyun?

*Source: Video 1 Q37, Q66 · Status: **[Verified]***

| | Terraform | Ansible |
|---|---|---|
| Asal kaam | **Infrastructure provisioning** (EC2, VPC, subnets, load balancers banana…) | **Configuration management aur application deployment** (packages install, services configure, apps deploy) |
| Andaaz | Declarative, **state file** rakhta hai | Tarteeb se procedural tasks, idempotent modules, state file nahi |
| Dry run | `terraform plan` | `--check` mode |

**Trap sawal — "Terraform hai to Ansible kyun?"** Kyun ke dono alag masle hal karte hain: **Terraform servers banata hai (EC2, VPC waghera) aur Ansible un servers ko configure karta hai** aur application deploy karta hai. Dono aksar ek hi pipeline mein saath use hote hain.

### Q28. [Beginner] Kya aap ne pehle Ansible par kaam kiya hai? Apna tajurba batayen.

*Source: Video 2 Q39 · Status: **[Verified]***

**Yahan bilkul sach bolein.** Interviewer aap ka hands-on tajurba check karna chahta hai, aur agar aap bluff karein ge to woh pakar lega, jis se bohot bura asar parta hai.

- Agar aap ne waqai Ansible use kiya hai (projects ya assignments), to batayen is ne **provisioning aur configuration management** mein kaise madad ki.
- Agar Ansible use nahi kiya, to mutaliqa tools ki baat karein jo aap jaante hain, jaise **Git, Jenkins, Puppet, Chef ya SaltStack**.


## Hissa 2 — Intermediate

### Q29. [Intermediate] Ansible mein roles kya hain, aur yeh playbooks se kaise mukhtalif hain?

*Source: Video 1 Q16; Video 2 Q22 · Status: **[Verified]***

Roles **playbooks ko reusable components ke standard structure mein organise** karne ke liye hain. Role ke andar **tasks, handlers, templates, vars, defaults, files** (aur meta) rakhe jate hain. Yeh abstraction ka ek aur level hai — variables, tasks, templates, files aur modules ke ek azad, reusable majmue ka skeleton jo playbook mein khud load ho jata hai.

**Roles vs playbooks:** playbook woh hai jo aap chalate hain; woh **bohot se roles call** kar sakta hai, aur har role ka ek khaas kaam hota hai.

**Misaal (Video 2):** 5 systems par 10 alag kaam karne hain. Ek bara playbook uljhan wala aur ghalatiyon se bhara hoga. Is ki bajaye **10 roles** banayen, har role ek kaam kare, aur playbook mein sirf roles ke naam likh dein.

Video 1 ke mutabiq yeh sawal aksar **3–4 saal** tajurbe walon se poocha jata hai.

```yaml
roles/webserver/
  tasks/main.yml
  handlers/main.yml
  templates/
  files/
  vars/main.yml
  defaults/main.yml
  meta/main.yml

# site.yml
- hosts: webservers
  roles:
    - common
    - webserver
```

### Q30. [Intermediate] Handlers kya hain? Service sirf tab restart kaise karein jab uski configuration file badle?

*Source: Video 1 Q17, Q55; Video 2 Q9 · Status: **[Updated]***

Handlers khaas tasks hain jo **sirf tab chalte hain jab koi doosra task unhein notify kare**, aur sirf tab jab us task ne **changed** report kiya ho. Aam taur par **service restart ya reload** karne ke liye use hote hain. Handlers play ke aakhir mein **ek dafa** chalte hain (chahe kai dafa notify hon). Video 2 ne kaha yeh "service ka status trigger karne, jaise restart ya stop karne" ke liye hain.

**Scenario: sirf config badalne par restart →** **`notify` + handler** use karein.

> **Correction:** Video 1 ne kaha handlers tab use hote hain "jab ek task doosre task par depend kare". Zyada durust yeh hai ke handler **sirf tab chalta hai jab notify karne wale task ne change kiya ho** — isi se restart conditional banta hai.

```yaml
tasks:
  - name: Deploy nginx config
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Restart nginx

handlers:
  - name: Restart nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

### Q31. [Intermediate] Aisa handler kaise likhein jo kai tasks se trigger ho (ya kai handlers ek saath trigger hon)?

*Source: Video 2 Q23 · Status: **[Verified]***

Handlers **generic topics ko listen** kar sakte hain, aur tasks **un topics ko notify** kar sakte hain. Is se ek saath kai handlers trigger karna bohot asaan ho jata hai, aur handlers apne naam se alag ho jate hain, is liye playbooks aur roles mein share karna asaan hota hai.

Video 2 ki misaal: aisa handler jo service sirf tab restart kare jab woh pehle se chal rahi ho — topic ko notify karein, aur sunne wale handler(s) kaam karein.

```yaml
tasks:
  - name: Restart everything
    ansible.builtin.command: echo "config changed"
    notify: "restart web services"

handlers:
  - name: Restart memcached
    ansible.builtin.service:
      name: memcached
      state: restarted
    listen: "restart web services"
  - name: Restart apache
    ansible.builtin.service:
      name: httpd
      state: restarted
    listen: "restart web services"
```

### Q32. [Intermediate] Ansible mein "register" kya hai?

*Source: Video 1 Q18 · Status: **[Verified]***

`register` **task ka output ek variable mein mehfooz** karta hai (jaise `stdout`, `stderr`, `rc`, `changed`, `failed`). Phir woh variable agle tasks mein use ho sakta hai, jaise `when` condition ya `debug` message mein.

```yaml
- name: Check disk usage
  ansible.builtin.command: df -h /
  register: disk
  changed_when: false

- name: Show it
  ansible.builtin.debug:
    var: disk.stdout_lines
```

### Q33. [Intermediate] "When" condition kya hai?

*Source: Video 1 Q19 · Status: **[Verified]***

Kisi bhi programming language ki conditions ki tarah, `when` **conditional task execution** ke liye hai — task sirf tab chalta hai jab condition sach ho. Video 1 ki misaal: `httpd` sirf tab install karein jab package manager yum/dnf ho (RedHat family). Note: `when` ke andar expression **baghair** `{{ }}` ke likhte hain.

```yaml
- name: Install httpd only on RedHat family
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_facts['os_family'] == "RedHat"
```

### Q34. [Intermediate] Ansible mein loop kya hai?

*Source: Video 1 Q20 · Status: **[Verified]***

Loop **items par iterate** karne ke liye hai — list ke har item ke liye wahi task ek ek kar ke chalana. `loop` keyword use karein; current item `{{ item }}` hota hai. (Purana `with_items` ab bhi chalta hai, magar `loop` recommended hai.)

```yaml
- name: Install several packages
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - git
    - vim
    - curl
```

### Q35. [Intermediate] Include aur import mein kya farq hai (tasks aur roles)?

*Source: Video 1 Q21, Q61 · Status: **[Updated]***

| | `import_tasks` / `import_role` | `include_tasks` / `include_role` |
|---|---|---|
| Qism | **Static** | **Dynamic** |
| Kab process hota hai | Jab playbook parse hoti hai (chalne se pehle) | Run time par, jab task tak pohanchte hain |
| Loops | Import par loop nahi chal sakta | `loop` ke saath use ho sakta hai |
| Conditions/tags | Har imported task par lagte hain | Sirf include par lagte hain |
| `--list-tasks` | Imported tasks nazar aate hain | Included tasks nazar nahi aate |

> **Update:** purana saada `include:` keyword **khatam** ho chuka hai — hamesha `include_tasks`, `import_tasks`, `include_role`, `import_role` ya `import_playbook` use karein.

### Q36. [Intermediate] Ansible mein facts aur fact gathering kya hain?

*Source: Video 1 Q26; Video 2 Q9, Q43 · Status: **[Updated]***

**Facts** managed system ki tafseelat hain — OS, distribution, IP addresses, network interfaces, memory, CPU waghera. **Fact gathering** woh amal hai jab Ansible yeh maloomat **`setup` module** se jama karta hai (har play ke shuru mein khud hota hai jab tak `gather_facts: false` na ho).

Facts zyada tar **conditional execution** ke liye use hote hain (jaise `when: ansible_facts['distribution'] == 'Amazon'`) aur system ki ad hoc maloomat ke liye. Inhein `setup` module se dekh sakte hain, aur **filter** se sirf zaroori hissa le sakte hain.

> **Correction:** Video 2 ne kaha facts "global variables" hain aur "system ke baare mein jo naya variable mile woh fact hai". Facts **host-specific variables** hain (har host ka apna set) jo us system se jama hote hain aur `ansible_facts` mein milte hain.

```yaml
ansible all -m ansible.builtin.setup
ansible all -m ansible.builtin.setup -a "filter=ansible_distribution*"
```

### Q37. [Intermediate] delegate_to kya hai?

*Source: Video 1 Q27 · Status: **[Wrong in video]***

`delegate_to` **task ko us host ki bajaye kisi doosre host par chalata hai jis par abhi play chal raha hai**, magar current host ka context/variables use karta hai. Aam istemal: update se pehle web server ko **load balancer** se hatana, **localhost** se API call ya check chalana, ya kisi central server se DNS update karna.

> **Video mein ghalat:** Video 1 ki misaal thi "ek main host aur chaar servers hain, saare servers par task chalane ke liye delegate_to use karein". Yeh iska kaam nahi — saare servers par chalane ke liye bas `hosts:` mein unhein target karein. `delegate_to` **ek task** ko **kisi khaas doosre host** par le jata hai.

```yaml
- name: Take web server out of the load balancer
  ansible.builtin.command: /usr/local/bin/lb-remove {{ inventory_hostname }}
  delegate_to: lb01
```

### Q38. [Intermediate] Ansible mein tags kya hain?

*Source: Video 1 Q28 · Status: **[Verified]***

Tags se aap **tasks (ya roles/plays) par label laga kar playbook ka sirf woh hissa chala** sakte hain, sab kuch nahi.

**Video 1 ki misaal:** playbook bohot si cheezein install karti hai — Git, Jenkins, Java, kai versions. Aap sirf **ek** par kaam karna chahte hain (jaise sirf Git uninstall karna, `state: present` ko `state: absent` kar ke). Poori playbook chalane ki bajaye us task ko tag karein aur sirf woh tag chalayen.

Sirf tagged tasks ke liye `--tags` aur unhein chhorne ke liye `--skip-tags` use karein.

```yaml
- name: Remove git
  ansible.builtin.package:
    name: git
    state: absent
  tags: git

# ansible-playbook site.yml --tags git
# ansible-playbook site.yml --skip-tags java
```

### Q39. [Intermediate] Shell aur command modules mein kya farq hai?

*Source: Video 1 Q29 · Status: **[Verified]***

| `command` | `shell` |
|---|---|
| Command **baghair shell** ke chalata hai | Command **shell ke zariye** chalata hai (`/bin/sh`) |
| Pipes `|`, redirection `>`, `&&`, env variables nahi chalte | **Pipes, redirection, `&&`, wildcards, env vars** chalte hain |
| Zyada mehfooz, default mein yahi behtar | Sirf tab use karein jab shell features chahiye hon |

### Q40. [Intermediate] Template module kya hai aur Jinja2 kya hai?

*Source: Video 1 Q30, Q48 · Status: **[Verified]***

**Jinja2** woh **templating engine hai jo Ansible use karta hai**. **Template module** ek **Jinja2 template file** (aam taur par `.j2`) ko managed nodes par copy karta hai aur har host ke liye **variables, loops aur conditions ko asal values se badal** deta hai. Jab file mein variables chahiye hon to `copy` ki bajaye `template` use karein.

```yaml
# templates/app.conf.j2
server_name {{ inventory_hostname }};
listen {{ app_port }};

- name: Deploy config
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
```

### Q41. [Intermediate] "{{ }}" notation kyun use hoti hai, aur variables ko interpolate kaise karte hain?

*Source: Video 2 Q21 · Status: **[Updated]***

**Double curly braces `{{ }}` Jinja2 expression ki nishani hain** — Ansible ise variable ya expression ki value se badal deta hai. Jab value `{{` se *shuru* ho to YAML mein poori value quotes mein rakhein.

**Usool:** conditionals hamesha Jinja2 se resolve hoti hain, is liye **`when:` mein `{{ }}` use *nahi* karte** — sirf variable ka naam likhein.

> **Correction:** Video 2 ne kaha yeh notation "exception define karne" ke liye hai (shayad *expression* ghalat suna gaya) aur `when` mein "brackets lagane parte hain". Sahi usool ulta hai: **`when` mein braces nahi**.

```yaml
- ansible.builtin.debug:
    msg: "App port is {{ app_port }}"
  when: app_port is defined
```

### Q42. [Intermediate] Ansible Vault kya hai aur kyun use hota hai?

*Source: Video 1 Q22; Video 2 Q25 · Status: **[Updated]***

Har tool ko security ke liye kuch chahiye; Ansible mein yeh **Ansible Vault** hai. Yeh **sensitive data** jaise passwords aur keys ko **encrypt** karta hai, aur encrypted data phir bhi playbooks mein use ho sakta hai.

Yeh **poori files** (vars files, balke poori playbooks) ya **akele variables** (`encrypt_string`) encrypt kar sakta hai. Encryption AES256 hai.

**Aam commands:** `ansible-vault create`, `encrypt`, `decrypt`, `view`, `edit`, `rekey`, `encrypt_string`.

> **Updates:** Video 2 ne kaha Vault sirf "file-level granularity" par kaam karta hai aur "encrypt aur decrypt ke liye ek hi password" hota hai. Aaj aap `encrypt_string` se **akele variables** bhi encrypt kar sakte hain, aur **vault IDs ke saath kai passwords** use kar sakte hain (jaise `--vault-id dev@prompt --vault-id prod@prod-pass`). Video 1 ki command "playbook encrypt password" asal command nahi — `ansible-vault encrypt <file>` use karein.

```yaml
ansible-vault create secrets.yml
ansible-vault encrypt vars/db.yml
ansible-vault view secrets.yml
ansible-vault encrypt_string 'S3cr3t!' --name 'db_password'
ansible-playbook site.yml --ask-vault-pass
```

### Q43. [Intermediate] Encrypted files kaise banayen / playbook mein password mehfooz tareeqe se kaise use karein?

*Source: Video 2 Q26; Video 1 Q56 · Status: **[Verified]***

File ke naam ke saath **`ansible-vault create`** use karein. Aap se **password banane aur dobara likh kar confirm** karne ko kaha jayega. Phir nayi file banti hai aur editor khulta hai (**default editor vi** hai, ya jo `$EDITOR` set ho). Data likhein, save karke exit karein — file encrypted hokar save hoti hai.

Pehle se mojood file ko mehfooz karne ke liye: `ansible-vault encrypt file.yml`. Phir playbook `--ask-vault-pass` ya `--vault-password-file` ke saath chalayen.

```yaml
ansible-vault create filename.yml
ansible-vault encrypt file.yml
ansible-playbook site.yml --ask-vault-pass
```

### Q44. [Intermediate] Secret data ko output mein dikhne se kaise bachayen (no_log)?

*Source: Video 2 Q24 · Status: **[Verified]***

Agar kisi task ki command ya output nahi dikhani — **verbose mode (`-v`)** mein bhi — to **`no_log: true`** lagayen. Is se doosre tasks ka verbose output rehta hai magar sensitive maloomat output dekhne walon se chhup jati hai. `no_log` **poori play** par bhi lag sakta hai.

```yaml
- name: Set DB password (hidden from logs)
  ansible.builtin.command: /opt/app/set-pass {{ db_password }}
  no_log: true
```

### Q45. [Intermediate] Ansible mein SSH ko kaise secure karte hain?

*Source: Video 1 Q23 · Status: **[Verified]***

Passwords ki bajaye **SSH key-based authentication** use karein — Ansible (ya kisi bhi cheez) ko secure karne ka sab se acha tareeqa. Mazeed achi practices: servers par password aur root login band karein, `become` ke saath sudo wala alag user use karein, private keys ki hifazat karein, aur private networks ke liye **bastion/jump host** use karein.

```yaml
ssh-keygen -t ed25519
ssh-copy-id ansible@192.168.1.10
```

### Q46. [Intermediate] Ansible variable aur environment variable mein kya farq hai?

*Source: Video 2 Q15 · Status: **[Wrong in video]***

- **Ansible variables** Ansible ke andar define hote hain (vars, inventory, facts, register…) aur `{{ var }}` se use hote hain.
- **Environment variables** operating system / shell ke hote hain. Ansible mein aap:
  - **control node** par inhein `lookup('env', 'NAME')` se **parhte** hain;
  - **remote host** par facts se **parhte** hain: `ansible_env.NAME`;
  - task ya play ke liye **`environment:`** keyword se **set** karte hain.

> **Video mein ghalat:** Video 2 ka jawab ("variable name banane ke liye strings add karni parti hain", "variable name ke liye IPv4 address use kar sakte hain", "environment variable banane ke liye advanced playbook dekhni parti hai") uljha hua aur ghalat hai. Upar wali wazahat use karein. Sirf ek baat durust hai: remote environment variables `ansible_env.<name>` mein milte hain.

```yaml
- ansible.builtin.debug:
    msg: "Controller HOME={{ lookup('env', 'HOME') }}, remote HOME={{ ansible_env.HOME }}"
```

### Q47. [Intermediate] Kisi khaas task ke liye PATH ya koi aur environment variable kaise set karein?

*Source: Video 2 Q31 · Status: **[Verified]***

**`environment` keyword** use karein. Yeh **ek task ya poori play** ke liye set ho sakta hai.

```yaml
- name: Run with custom PATH
  ansible.builtin.shell: echo $PATH
  environment:
    PATH: "/opt/app/bin:{{ ansible_env.PATH }}"
    JAVA_HOME: /usr/lib/jvm/java-17
```

### Q48. [Intermediate] Check mode (dry run) kya hai?

*Source: Video 1 Q38 · Status: **[Verified]***

Check mode ek **dry run** hai: playbook ko **`--check`** ke saath chalayen taa ke pata chale kya badlega — **asal mein changes kiye baghair** (Terraform mein bhi aisa dry run hai: `terraform plan`). Files mein line by line farq dekhne ke liye **`--diff`** lagayen. Note: kuch modules (jaise `command`/`shell`) check mode mein changes ka andaza nahi laga sakte.

### Q49. [Intermediate] Playbook ko kisi khaas host ke liye kaise chalayen?

*Source: Video 1 Q39 · Status: **[Updated]***

Host name, group ya pattern ke saath **`--limit`** (chhota **`-l`**) use karein.

> **Correction:** Video 1 mein command "ansible-playbook site.yaml -one web server" likhi gayi. Sahi option **`-l` / `--limit`** hai.

```yaml
ansible-playbook site.yml --limit webserver1
ansible-playbook site.yml -l "webservers:&prod"
```

### Q50. [Intermediate] Fail hui playbook ko troubleshoot kaise karein?

*Source: Video 1 Q34 · Status: **[Updated]***

- **`-vvv`** ke saath chalayen (zyada `v` = zyada tafseel; `-vvvv` connection debugging bhi dikhata hai).
- **YAML syntax check** karein: `ansible-playbook site.yml --syntax-check` (aur `ansible-lint`).
- **Logs dekhein** (`ansible.cfg` mein `log_path` set karein).
- `--check --diff` se dry run.
- Fail hone wali jagah se dobara: `--start-at-task "<name>"`, ya `--step` se ek ek step.
- `debug` module se variables print karein; `ansible all -m ping` se connectivity check karein.

### Q51. [Intermediate] Kya aap host machine par Nginx install karne ki simple playbook likh sakte hain?

*Source: Video 2 Q19 · Status: **[Updated]***

Video 2 kehti hai: yeh jawab sirf tab dein jab hands-on tajurba ho; agar kabhi playbook nahi likhi to sach bata dein.

**Steps:**

1. Control node par SSH key banayen: `ssh-keygen`.
2. Public key host par copy karein: `ssh-copy-id user@host`.
3. Inventory mein hosts ke IPs likhein.
4. Connection check karein: `ansible all -m ping`.
5. Playbook file banayen, jaise `vi nginx.yml`. Tasks dictionaries ki list hain jo upar se neeche chalte hain; har task mein `name` aur `become` jaisi keys hoti hain. Ek variable (jaise `server_port: 8080`) se woh TCP port set hota hai jis par Nginx sunta hai.
6. Playbook chalayen: `ansible-playbook nginx.yml`.
7. Check karein ke Nginx install ho kar chal raha hai.

Pehla task package install karta hai; Ansible pehle state check karta hai aur sirf zaroorat par kaam karta hai (idempotency). Agla task Nginx configure karta hai (Nginx mein *context* blocks configuration rakhte hain).

> **Corrections:** "ssh -kgen" → **`ssh-keygen`**. Video 2 ne task key **`sudo`** batayi — woh khatam ho chuki hai; **`become: true`** use karein.

```yaml
---
- name: Install and start Nginx
  hosts: webservers
  become: true
  vars:
    server_port: 8080
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present
    - name: Deploy nginx config
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx
    - name: Start and enable nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
  handlers:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

### Q52. [Intermediate] Scenario: 50 EC2 servers hain aur Nginx sirf wahan install karna hai jahan OS Amazon Linux ho. Kaise?

*Source: Video 1 Q51 · Status: **[Verified]***

**Fact gathering** use karein, phir **Ansible distribution fact par `when` condition** lagayen. Interviewer likhne ko keh sakta hai, is liye yeh yaad rakhein:

```yaml
- hosts: all
  become: true
  gather_facts: true
  tasks:
    - name: Install Nginx on Amazon Linux only
      ansible.builtin.dnf:
        name: nginx
        state: present
      when: ansible_facts['distribution'] == "Amazon"
```

> **Interview tip:** State "present" ka matlab install; "absent" ka matlab hatana.

### Q53. [Intermediate] Group ke pehle host ka variable kaise access karein?

*Source: Video 2 Q20 · Status: **[Updated]***

Magic variables **`groups`** (har group ke hosts) aur **`hostvars`** (har host ke variables) ko mila kar use karein. Video 2 ki misaal `webservers` group ki pehli machine ka hostname nikalti hai. Yeh templates (Jinja2) mein bhi chalta hai. Agar ek dafa nikal kar bar bar use karna ho to **`set_fact`** se save karein.

> **Correction:** transcript mein "setfag" → **`set_fact`**. Doosre hosts ke facts tabhi milte hain jab woh gather (ya cache) hue hon.

```yaml
- ansible.builtin.debug:
    msg: "{{ hostvars[groups['webservers'][0]]['ansible_facts']['hostname'] }}"
```

### Q54. [Intermediate] Template ke andar group ke hosts ki list par loop kaise chalayen?

*Source: Video 2 Q33 · Status: **[Verified]***

Template mein **`groups` dictionary** access karein aur group ke hosts par loop chalayen — config file mein servers ki list bharne ke liye mufeed. Un hosts ke facts (jaise har ek ka IP) use karne ke liye yaqeeni banayen ke unke **facts gather ho chuke hon** — jaise pehle ek play DB servers se baat kare (ya fact caching use karein).

```yaml
{% for host in groups['dbservers'] %}
server {{ hostvars[host]['ansible_facts']['default_ipv4']['address'] }}:5432
{% endfor %}
```

### Q55. [Intermediate] Kisi host ke liye define kiye gaye saare inventory variables kaise dikhayen?

*Source: Video 2 Q34 · Status: **[Updated]***

Inventory se banne wale variables dekhne ke liye **`ansible-inventory`** use karein, ya `debug` module se `hostvars` print karein.

```yaml
ansible-inventory -i hosts.ini --host web1
ansible-inventory -i hosts.ini --list --yaml
ansible web1 -m ansible.builtin.debug -a "var=hostvars[inventory_hostname]"
```

### Q56. [Intermediate] Mukhtalif machines ke liye alag user accounts ya ports kaise handle karein?

*Source: Video 2 Q36 · Status: **[Verified]***

Har host ke liye **inventory variables** set karein: `ansible_user`, `ansible_port`, aur zaroorat ho to connection type `ansible_connection`. Saaf rakhne ke liye inhein **`group_vars`** / **`host_vars`** mein rakhein.

```yaml
[servers]
web1 ansible_host=10.0.0.5 ansible_user=ubuntu   ansible_port=22
db1  ansible_host=10.0.0.9 ansible_user=dbadmin  ansible_port=2222
win1 ansible_host=10.0.0.7 ansible_connection=winrm
```

### Q57. [Intermediate] Multiple environments (dev, QA, prod) kaise manage karte hain?

*Source: Video 1 Q46, Q54 · Status: **[Verified]***

Har environment ke liye **alag inventory files aur `group_vars`** use karein jin mein us environment ki values hon; `-i` se sahi inventory dein. Video 1 ka mashwara: agar waqai kiya hai to haan kahein; warna sach bata dein ke nahi kiya.

```yaml
inventories/
  dev/hosts.ini
  dev/group_vars/all.yml
  qa/hosts.ini
  prod/hosts.ini
  prod/group_vars/all.yml

ansible-playbook -i inventories/prod site.yml
```

### Q58. [Intermediate] Role mein vars aur defaults mein kya farq hai?

*Source: Video 1 Q44 · Status: **[Verified]***

Dono role ke variables define karte hain, magar **priority (precedence)** alag hai:

- **`defaults/main.yml`** — **sab se kam** priority; default values jinhein users asaani se override kar saken.
- **`vars/main.yml`** — **zyada** priority; inventory aur aksar doosre variables ko override karta hai (sirf `set_fact`, task vars aur `-e` extra vars is se upar hain).

### Q59. [Intermediate] Ansible mein variable precedence kya hai?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

Jab ek hi variable kai jagah define ho to Ansible **precedence** ki tarteeb use karta hai (taqreeban 22 levels). Asaan shakal mein, **kam se zyada**:

| Kam → Zyada |
|---|
| 1. Role `defaults` |
| 2. Inventory vars / `group_vars` / `host_vars` |
| 3. Facts |
| 4. Play `vars`, `vars_files` |
| 5. Role `vars` |
| 6. Block / task vars, `include_vars` |
| 7. `set_fact` / registered vars |
| 8. **Extra vars (`-e`) — hamesha jeet-te hain** |

### Q60. [Intermediate] Magic variables (hostvars, groups, inventory_hostname) kya hain?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

Magic variables Ansible khud set karta hai, user inhein set nahi kar sakta:

| Variable | Matlab |
|---|---|
| `inventory_hostname` | Current host ka naam jaisa inventory mein likha hai |
| `hostvars` | Har host ke saare variables ki dictionary |
| `groups` | Saare groups aur unke hosts ki dictionary |
| `group_names` | Current host jin groups mein hai |
| `ansible_play_hosts` | Current play mein abhi active hosts |
| `playbook_dir` / `role_path` | Playbook / role ke paths |

### Q61. [Intermediate] changed_when, failed_when aur ignore_errors kya hain?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

- **`changed_when`** — tay karein task kab *changed* report kare (jaise read-only commands ke liye `changed_when: false` — playbooks idempotent rehti hain).
- **`failed_when`** — tay karein task kab *failed* maana jaye (jaise output text ya return code par).
- **`ignore_errors: true`** — task fail ho tab bhi play jaari rahe.

```yaml
- name: Check app status
  ansible.builtin.command: /opt/app/status
  register: st
  changed_when: false
  failed_when: "'ERROR' in st.stdout"
```

### Q62. [Intermediate] Ansible Tower (automation controller) ke features kya hain?

*Source: Video 2 Q28 · Status: **[Updated]***

| Feature | Kya deta hai |
|---|---|
| Dashboard | Ansible environment ki har cheez — hosts, inventory status, haal hi ki job activity |
| Real-time job updates | Har machine ke plays aur tasks, success ya failure, taa ke pata ho queue mein aage kya hai |
| Multi-playbook workflows | Kitni bhi playbooks ko jor dein, chahe inventories, credentials ya users alag hon |
| Kis ne kaun si job kab chalayi | Saari automation activity mehfooz tareeqe se log hoti hai (audit trail) |
| Clusters se capacity barhana | Kai nodes ko cluster mein jor kar redundancy aur capacity |
| Integrated notifications | Job success ya fail hone par shakhs ya team ko ittila, poori org ya har job ke liye |
| Scheduling | Playbook runs, cloud inventory updates aur source-control updates ko schedule karna |
| Inventory management | Public clouds (AWS, Azure…) se inventory lena aur sync rakhna |
| Credentials & RBAC | Credentials mehfooz rakhna aur kaun kya kar sakta hai control karna |

> **Update:** AAP 2.x mein iska naam **automation controller** hai; scaling **execution nodes** (automation mesh) aur **execution environments** (containers) se hoti hai.

### Q63. [Intermediate] Kya Ansible mein apne modules bana sakte hain?

*Source: Video 2 Q42 · Status: **[Verified]***

**Haan.** Ansible open source hai aur Python par chalta hai, is liye aap **custom modules** likh sakte hain — aam taur par Python mein `AnsibleModule` ke saath, magar koi bhi language jo JSON return kare chal jati hai. Inhein playbook ke saath `library/` folder mein, role mein, ya collection mein rakhein. Video 2 ka kehna: acha module banane ke liye programming achi aani chahiye.

### Q64. [Intermediate] Ansible mein "AskPass" setting kya hai?

*Source: Video 2 Q44 · Status: **[Wrong in video]***

**`ask_pass`** tay karta hai ke playbook chalte waqt Ansible **SSH password poochhe ya nahi**. Command line par yeh **`--ask-pass` (`-k`)** hai; sudo password ke liye **`--ask-become-pass` (`-K`)**. Agar authentication ke liye **SSH keys** use kar rahe hain to iski zaroorat nahi.

> **Video mein ghalat:** Video 2 ne ise "AskPass module" kaha aur kaha "default mein hamesha true hota hai". Yeh **module nahi** — configuration setting / CLI option hai, aur iska **default `false`** hai (password nahi poochta).

### Q65. [Intermediate] Kya target host par files recursively copy kar sakte hain? Kaise?

*Source: Video 2 Q49 · Status: **[Updated]***

**Haan.** **`copy` module** tab recursively copy karta hai jab `src` directory ho: aakhir mein `/` ho to sirf **andar ka content** copy hota hai; `/` na ho to **directory khud** copy hoti hai. Bari directories ke liye **`ansible.posix.synchronize`** use karein, jo rsync par bana hai aur isi kaam ke liye hai.

> **Correction:** Video 2 ne kaha `copy` mein "recursive parameter" hai. Aisa koi `recursive` parameter nahi — jab `src` directory ho to recursion khud hoti hai. Docs ke mutabiq `copy` ki recursive copy saikron files ke liye theek nahi — tab `synchronize` use karein.

```yaml
- name: Copy contents of a folder
  ansible.builtin.copy:
    src: files/app/
    dest: /opt/app/

- name: Sync a big folder
  ansible.posix.synchronize:
    src: files/big_site/
    dest: /var/www/html/
```

### Q66. [Intermediate] Copy karne se pehle remote servers par file ka backup banane ki playbook likhein.

*Source: Video 2 Q50 · Status: **[Verified]***

`copy` (ya `template` / `lineinfile`) ka **`backup: true`** option use karein. Agar content mukhtalif ho to Ansible original file ki time-stamp wali copy rakh kar phir usay replace karta hai.

```yaml
- hosts: webservers
  become: true
  tasks:
    - name: Copy config, keeping a backup of the old one
      ansible.builtin.copy:
        src: ntp.conf
        dest: /etc/ntp.conf
        owner: root
        group: root
        mode: "0644"
        backup: true
```

### Q67. [Intermediate] User module ke liye encrypted passwords kaise banayen?

*Source: Video 2 Q32 · Status: **[Updated]***

Do aam tareeqe:

1. **Ansible khud** — `password_hash` filter use karein (ad hoc command ya playbook mein).
2. Linux par **`mkpasswd`**: `mkpasswd --method=sha-512`.

**macOS** par Python se banayen: pehle **passlib** hashing library install karein, phir SHA-512 hash banayen.

```yaml
ansible localhost -m ansible.builtin.debug -a "msg={{ 'MyPass' | password_hash('sha512') }}"

- name: Create user with hashed password
  ansible.builtin.user:
    name: deploy
    password: "{{ user_pass | password_hash('sha512') }}"

python3 -c "from passlib.hash import sha512_crypt; print(sha512_crypt.hash('MyPass'))"
```


## Hissa 3 — Advanced

### Q68. [Advanced] Large-scale deployments / 100+ servers ko efficiently kaise handle karte hain?

*Source: Video 1 Q31, Q60 · Status: **[Verified]***

- **Inventory mein hosts ke groups** banayen (web, db, app…).
- **Dynamic inventory** use karein taa ke cloud hosts khud aa jayen.
- Code ko **roles** mein organise karein.
- **Tags** se sirf zaroori hissa chalayen.
- **Parallel execution** — `ansible.cfg` mein `forks` barhayen (default 5 hai).
- Batch-wise rollout ke liye `serial`, aur jahan tasks azad hon wahan `strategy: free`.

### Q69. [Advanced] Playbook mein serial kya hai?

*Source: Video 1 Q32 · Status: **[Verified]***

`serial` **batch execution control** karta hai: poori play ek waqt mein mehdood tadaad (ya percentage) hosts par chalti hai, phir agle batch par jati hai. **Rolling updates** ke liye use hota hai. Misaal: `serial: 2`, `serial: "25%"` ya list `[1, 5, "20%"]`. `max_fail_percentage` ke saath mila kar zyada failures par rok dein.

### Q70. [Advanced] Ansible mein strategies kya hain?

*Source: Video 1 Q33, Q70 · Status: **[Updated]***

Strategy **tay karti hai Ansible hosts par tasks kaise chalaye**:

| Strategy | Rawaiya |
|---|---|
| **linear** (default) | Har task saare hosts par chalta hai (`forks` tak parallel) phir agla task shuru hota hai |
| **free** | Har host apne tasks jitni tezi se ho sake chalata hai, doosre hosts ka intezar kiye baghair — performance tuning ke liye |
| **host_pinned** | Free jaisa, magar host play khatam hone tak apni worker slot rakhta hai |
| **debug** | Task fail hone par interactive debugger khulta hai |

Play mein (`strategy: free`) ya `ansible.cfg` mein set karein.

> **Update:** Video 1 ne sirf linear aur free bataye; `host_pinned` aur `debug` bhi built-in hain.

### Q71. [Advanced] Async aur poll kya hain? DB migration jaisa lamba task kaise handle karein?

*Source: Video 1 Q42, Q62 · Status: **[Verified]***

`async` aur `poll` **lambe chalne wale tasks** ke liye hain, taa ke SSH connection time out na ho aur doosra kaam chalta rahe.

- **`async: 600`** — task background mein zyada se zyada 600 second chale.
- **`poll: 10`** — har 10 second baad check karo; **`poll: 0`** — "chala do aur bhool jao": shuru karke aage barho, baad mein **`async_status`** se check karo.

**Scenario — lambi DB migration:** `async: 600` aur `poll: 0` use karein, phir `async_status` se intezar karein.

```yaml
- name: Run DB migration in background
  ansible.builtin.command: /opt/app/migrate.sh
  async: 600
  poll: 0
  register: mig

- name: Wait for migration to finish
  ansible.builtin.async_status:
    jid: "{{ mig.ansible_job_id }}"
  register: job
  until: job.finished
  retries: 60
  delay: 10
```

### Q72. [Advanced] Playbook dheemi hai. Performance kaise behtar / large playbooks kaise optimise karein?

*Source: Video 1 Q41, Q52, Q74 · Status: **[Verified]***

| Tareeqa | Kaise |
|---|---|
| Zaroorat na ho to fact gathering band | `gather_facts: false` (ya sirf kuch facts; fact caching use karein) |
| Parallelism barhayen | `ansible.cfg` mein `forks` |
| SSH pipelining on karein | `pipelining = True` — kam SSH operations |
| Async use karein | Lambe tasks ke liye |
| Serial use karein | Batch deployment ke liye |
| Roles aur tags | Sirf zaroori cheez chalayen; code organise rahe |
| SSH overhead kam karein | Pipelining + ControlPersist (connection dobara use) |
| `strategy: free` | Jab hosts ko ek doosre ka intezar na karna ho |

### Q73. [Advanced] SSH connection overhead kaise kam karein?

*Source: Video 1 Q63 · Status: **[Verified]***

`ansible.cfg` (section `[ssh_connection]`) mein **pipelining** on karein. Phir Ansible pehle files copy karne ki bajaye modules mojooda SSH session par bhejta hai, jis se SSH operations kam ho jate hain. Note: `become` ke saath pipelining ke liye sudoers mein `requiretty` band hona chahiye (aksar naye systems par band hota hai). **ControlPersist** (SSH connection dobara use) bhi madad karta hai.

```yaml
[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

### Q74. [Advanced] Rolling updates / zero-downtime deployment kaise karte hain?

*Source: Video 1 Q43, Q58, Q73 · Status: **[Verified]***

**Rolling update = `serial` + handlers.** **Zero downtime** ke liye:

1. **`serial`** use karein (jaise ek waqt mein **2 servers** par deploy).
2. Node ko **load balancer se deregister** karein (LB par `delegate_to` ya cloud module).
3. Naya version **deploy** karein aur **health check se validate** karein (jaise `uri` / `wait_for`).
4. Node ko wapas load balancer mein **register** karein.
5. `max_fail_percentage` lagayen taa ke kharab release rollout rok de.

> Correction: Video 1 ke aakhir mein "deploy and validate, and deregistered node" kaha — aakhri step node ko **dobara register** karna hai.

```yaml
- hosts: webservers
  serial: 2
  max_fail_percentage: 0
  pre_tasks:
    - name: Remove from LB
      ansible.builtin.command: /usr/local/bin/lb-remove {{ inventory_hostname }}
      delegate_to: lb01
  roles:
    - app_deploy
  post_tasks:
    - name: Health check
      ansible.builtin.uri:
        url: "http://{{ inventory_hostname }}:8080/health"
        status_code: 200
      retries: 10
      delay: 5
    - name: Add back to LB
      ansible.builtin.command: /usr/local/bin/lb-add {{ inventory_hostname }}
      delegate_to: lb01
```

### Q75. [Advanced] Ansible se blue-green deployment kaise karte hain?

*Source: Video 1 Q72 (speaker skipped the answer; answer added) · Status: **[Added - not in videos]***

Video 1 ka mashwara: **agar waqai kiya hai to haan kahein; warna chhor dein** — speaker ne khud yeh sawal chhor diya. Hawale ke liye jawab:

1. Do jaise environments rakhein: **blue** (live) aur **green** (khali).
2. Naya version playbook/roles se **green** par deploy karein.
3. Green par tests aur health checks chalayen.
4. **Traffic switch** karein — load balancer target group ya DNS ko green ki taraf kar dein (Ansible cloud/network modules, ya LB par `delegate_to`).
5. Blue ko waisa hi rehne dein taa ke jaldi **rollback** ho sake (zaroorat par wapas switch).

### Q76. [Advanced] Failures aur rollback kaise handle karte hain (block, rescue, always)?

*Source: Video 1 Q47, Q53 · Status: **[Verified]***

**`block`, `rescue` aur `always`** use karein (try / catch / finally jaisa):

- **block** — asal tasks (jaise naya version deploy karna).
- **rescue** — sirf tab chalta hai jab block mein kuch fail ho → pichle version par **rollback**.
- **always** — har dafa chalta hai (cleanup, notifications).

Is ke ilawa **deployment se pehle backup** rakhein aur **version-based deployment strategy** use karein (jaise release folders + `current` symlink) taa ke wapas ja saken.

```yaml
- block:
    - name: Deploy new version
      ansible.builtin.unarchive:
        src: "app-{{ new_version }}.tar.gz"
        dest: "/opt/app/releases/{{ new_version }}"
    - name: Point current to new version
      ansible.builtin.file:
        src: "/opt/app/releases/{{ new_version }}"
        dest: /opt/app/current
        state: link
  rescue:
    - name: Roll back to old version
      ansible.builtin.file:
        src: "/opt/app/releases/{{ old_version }}"
        dest: /opt/app/current
        state: link
  always:
    - name: Report
      ansible.builtin.debug:
        msg: "Deployment finished"
```

### Q77. [Advanced] run_once, any_errors_fatal aur max_fail_percentage kya hain?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

| Keyword | Istemal |
|---|---|
| `run_once: true` | Task batch ke sirf ek host par chale (jaise DB migration) |
| `any_errors_fatal: true` | Koi bhi host fail ho to saare hosts par play ruk jaye |
| `max_fail_percentage: 20` | Batch ke 20% se zyada fail hon to rollout rok dein |

### Q78. [Advanced] Connection plugins kya hain?

*Source: Video 1 Q49 · Status: **[Verified]***

Connection plugins **tay karte hain Ansible host se kaise connect ho**: `ssh` (default), `local` (control node par chalana), `winrm` / `psrp` (Windows), `docker`, `paramiko_ssh`, aur network devices ke liye `network_cli` / `httpapi`. `ansible_connection` ya play mein `connection:` se set karein.

### Q79. [Advanced] Callback plugins kya hain?

*Source: Video 2 Q45 · Status: **[Verified]***

Callback plugins **events ke jawab mein Ansible mein naya rawaiya** shamil karte hain. Default mein command-line programs chalate waqt jo output nazar aata hai woh zyada tar yahi control karte hain. Yeh extra output, **doosre tools se integration** (logging, Slack, monitoring), ya task timing (jaise `profile_tasks`) bhi de sakte hain.

```yaml
[defaults]
callbacks_enabled = ansible.posix.profile_tasks, ansible.posix.timer
stdout_callback = yaml
```

### Q80. [Advanced] Ansible ka andaruni execution flow samjhayen.

*Source: Video 1 Q69 · Status: **[Verified]***

1. **Inventory parse** hoti hai.
2. **Playbook load** hoti hai (YAML parse, variables resolve, imports).
3. **Facts gather** hote hain (setup module).
4. Har host se **SSH connection** banta hai.
5. **Module remote node par push** hota hai (Python zip, "AnsiballZ", ki shakal mein), temp directory mein.
6. Remote node par Python se **module execute** hota hai; woh JSON wapas karta hai.
7. **Temporary files hata** di jati hain.

Ansible **Python modules remotely** chalata hai (Windows par PowerShell). `-vvv` se yeh steps dekh sakte hain.

### Q81. [Advanced] Configuration drift kaise handle karte hain?

*Source: Video 1 Q71 · Status: **[Verified]***

Configuration drift tab hota hai jab servers dheere dheere desired configuration se hat jate hain (manual changes ki wajah se). Isay aise handle karein:

- **Idempotent playbooks** likhein jo desired state define karein.
- **Ansible jobs schedule par chalayen** (cron, automation controller schedules, `ansible-pull`).
- **Actual vs desired state ka muqabla** — `--check --diff` kuch badle baghair drift batata hai.
- **Compliance playbooks** use karein (jaise CIS hardening checks).

### Q82. [Advanced] Production mein secrets kaise manage karte hain?

*Source: Video 1 Q36, Q64 · Status: **[Verified]***

Sab se behtar options **Ansible Vault** aur koi external secret store jaise **AWS Secrets Manager** (ya HashiCorp Vault, Azure Key Vault) hain. Run time par lookup plugins se secrets layen, `no_log` se chhupayen, aur AAP mein unhein **credentials** ke tor par rakhein. Plain-text secrets kabhi Git mein commit na karein.

```yaml
db_password: "{{ lookup('amazon.aws.aws_secret', 'prod/db_password') }}"
```

### Q83. [Advanced] Agar playbook vault-encrypted files use kare to kya prod environment ki configuration automate ho sakti hai?

*Source: Video 2 Q38 · Status: **[Verified]***

**Haan.** Encrypted files aam taur par password maangti hain, magar automation ke liye Ansible isay **vault password file** se parh sakta hai — password har dafa khud parh kar diya jata hai. Aap ek **alag executable script** bhi use kar sakte hain jo password **standard output** par print kare (jaise secret manager se la kar); script executable honi chahiye. File ko `chmod 600` se mehfooz karein aur kabhi commit na karein.

```yaml
ansible-playbook site.yml --vault-password-file ~/.vault_pass
ansible-playbook site.yml --vault-id prod@get-vault-pass.sh
```

### Q84. [Advanced] Jo servers seedhe access nahi hote unke liye jump host (bastion) kaise configure karein?

*Source: Video 2 Q35 · Status: **[Updated]***

**`ansible_ssh_common_args`** inventory variable mein proxy set karein. Is variable ke saare arguments us host se connect karte waqt **sftp, scp aur ssh** command lines mein shamil ho jate hain. Naya OpenSSH asaan **`ProxyJump` (`-J`)** support karta hai; purana tareeqa `ProxyCommand` hai.

```yaml
[private]
app1 ansible_host=10.0.2.15

[private:vars]
ansible_ssh_common_args='-J ec2-user@bastion.example.com'
# older form:
# ansible_ssh_common_args='-o ProxyCommand="ssh -W %h:%p -q ec2-user@bastion.example.com"'
```

### Q85. [Advanced] Kya variable se task ke saare arguments ek saath set karna unsafe hai?

*Source: Video 2 Q37 · Status: **[Verified]***

Aap task ke saare arguments **dictionary qism ke variable** se set *kar sakte* hain. Dynamic execution ke liye yeh asaan hai, magar yeh **security risk** hai — kisi na-qabil-e-aitbaar source ka variable arguments ghusa sakta hai (jaise paths ya permissions badal de). Isi liye aisa karne par **Ansible warning deta hai**. Arguments ko wazeh tor par likhna behtar hai.

### Q86. [Advanced] Ansible AWS se kaise connect hota hai, aur kya AWS services support karta hai?

*Source: Video 1 Q24; Video 2 Q46 · Status: **[Updated]***

Ansible AWS se **`amazon.aws`** (aur `community.aws`) collections ke zariye connect hota hai, jin ke liye modules chalane wali machine par **boto3 aur botocore** Python SDK, aur **AWS credentials** (environment variables, `~/.aws/credentials` profile, ya IAM role) chahiye.

**AWS support:** saikron modules hain — Auto Scaling groups, CloudFormation, CloudTrail, CloudWatch, DynamoDB, EC2, IAM, Lambda, RDS, security groups, S3, VPC aur bohot kuch.

```yaml
pip install boto3 botocore
ansible-galaxy collection install amazon.aws
```

### Q87. [Advanced] AWS dynamic inventory kya hai aur EC2 instances dynamically kaise fetch karte hain?

*Source: Video 1 Q25, Q59 · Status: **[Verified]***

Dynamic inventory **AWS inventory plugin** `amazon.aws.aws_ec2` ke zariye **instances ki tafseel khud fetch** karti hai. Requirements: **boto3/botocore**, **AWS credentials**, aur plugin ki **config file jiska naam `aws_ec2.yml` par khatam ho**. Instances ko filter aur tags se groups bana sakte hain.

```yaml
# inventory.aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
filters:
  instance-state-name: running
keyed_groups:
  - key: tags.Role
    prefix: role

# ansible-inventory -i inventory.aws_ec2.yml --graph
```

### Q88. [Advanced] EC2 instance start karne ko automate karne ki Ansible playbook likhein.

*Source: Video 2 Q48 · Status: **[Updated]***

Video 2 mein samjhaye gaye parameters (khayal aaj bhi wahi hai):

| Parameter | Matlab |
|---|---|
| AWS access key / secret key | Credentials (behtar: profile ya IAM role, playbook mein nahi) |
| key_name | Login ke liye key pair |
| security group | Instance ke security rules |
| instance_type | Instance ka size, jaise t3.micro |
| image / image_id | Kaun sa AMI start karna hai |
| wait | true/false — instance desired state tak pohanche to aage barho |
| region | Kis region mein instance banega |
| count / exact_count | Instances ki tadaad |
| vpc_subnet_id | Kis subnet mein launch hoga |
| assign public IP | true → VPC mein instance ko public IP milega |

> **Update:** Video 2 ne purana **`ec2` module** use kiya jo deprecated tha (purana boto SDK) aur **amazon.aws 4.0.0 mein hata diya gaya**. **`amazon.aws.ec2_instance`** (boto3 ke saath) use karein. Note: transcript mein "weight" asal mein **`wait`** hai.

```yaml
- name: Launch an EC2 instance
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Start instance
      amazon.aws.ec2_instance:
        name: web-01
        region: us-east-1
        key_name: "{{ key_pair }}"
        instance_type: t3.micro
        image_id: "{{ ami_id }}"
        vpc_subnet_id: "{{ subnet_id }}"
        security_group: web-sg
        network_interfaces:
          - assign_public_ip: true
        exact_count: 1
        wait: true
        state: running
```

### Q89. [Advanced] Kya Ansible hardware provisioning support karta hai?

*Source: Video 2 Q47 · Status: **[Updated]***

**Haan.** Bohot si companies ab bhi physical hardware wale bare data centres chalati hain. Pehle kuch services chahiye: **DHCP, PXE, TFTP, operating-system media, web server** waghera. Ansible inhein configure kar ke boot process chala sakta hai. Aaj server management controllers (jaise **Redfish**, Dell iDRAC, HPE iLO) ke modules bhi hain jo bare-metal servers ko on aur configure karte hain.

> **Correction:** transcript mein "PXC" → **PXE** (Preboot Execution Environment).

### Q90. [Advanced] Ansible ko CI/CD ke saath kaise integrate karte hain (continuous delivery pipeline mein Ansible ka istemal)?

*Source: Video 1 Q35, Q57; Video 2 Q29 · Status: **[Verified]***

**Amli flow (Video 1):** code push → **Jenkins** pipeline trigger → **Terraform EC2 banata hai** → **Ansible EC2 configure karta hai** → application Ansible se deploy hoti hai. (GitLab CI, GitHub Actions ya AAP workflows mein bhi yahi khayal.)

**Concept (Video 2):** DevOps mein development aur operations ka kaam mila hua hota hai. Ansible **dev aur ops dono ko ek mustahkam, yaksan environment** deta hai, jis se delivery pipeline hamwar chalti hai. Jab developers infrastructure ko application ka hissa samajhte hain (**Infrastructure as Code** — physical hardware configuration ya interactive tools ki bajaye machine-readable files se infrastructure manage karna), to stability aur performance aam baat ban jati hai. Sysadmins developers ke saath mil kar kaam karte hain, development tez hoti hai, aur waqt masle hal karne ki bajaye performance tuning aur tajurbaat par lagta hai.

```yaml
// Jenkinsfile (simplified)
stage('Provision') { steps { sh 'terraform apply -auto-approve' } }
stage('Configure')  { steps { sh 'ansible-playbook -i inventory.aws_ec2.yml site.yml' } }
```

### Q91. [Advanced] Ansible se LAMP stack bana kar web page kaise deploy karein?

*Source: Video 2 Q30 · Status: **[Updated]***

**Masla:** **30 systems** par website deploy karni hai; har ek ko base OS, web server, database aur PHP chahiye. Ek playbook se yeh saari cheezein 30 systems par ek saath install karein. Practice ke liye **do VMs** le sakte hain — ek Ansible control node aur ek remote host — aur `index` folder mein ek saada page `index.html` aur `style.css` ke saath.

**Chhe tasks:**

1. MySQL aur PHP ke liye zaroori repository add karein.
2. **Apache2, MySQL server, PHP aur php-mysql** install karein.
3. **Apache** service start karein.
4. **MySQL** service start karein.
5. Host par target directory banayen.
6. `index.html` (aur CSS) control node se host par copy karein.

**Chalayen:** `ansible-playbook lamp.yml -K` (capital **K** sudo/become password poochta hai).

> **Correction:** "LAM stack" → **LAMP** (Linux, Apache, MySQL/MariaDB, PHP).

```yaml
- hosts: webservers
  become: true
  tasks:
    - name: Install Apache, MariaDB, PHP
      ansible.builtin.apt:
        name: [apache2, mariadb-server, php, php-mysql]
        state: present
        update_cache: true
    - name: Start Apache
      ansible.builtin.service: {name: apache2, state: started, enabled: true}
    - name: Start MariaDB
      ansible.builtin.service: {name: mariadb, state: started, enabled: true}
    - name: Create web dir
      ansible.builtin.file: {path: /var/www/html, state: directory}
    - name: Copy site
      ansible.builtin.copy: {src: index/, dest: /var/www/html/}
```

### Q92. [Advanced] Koi real-time AWS project batayen jis mein aap ne Ansible use kiya.

*Source: Video 1 Q45, Q65 · Status: **[Verified]***

**Namoona jawab (3–5 saal tajurbe ke liye mazboot):** "Hamare project mein AWS mein EC2 instances **Terraform** se provision hote the. Provisioning ke baad **Ansible** servers configure karta tha — **Java, Tomcat, Docker** aur application dependencies install karta tha. Hum ne EC2 details ke liye **dynamic inventory** use ki aur **`serial` se rolling updates** kiye. DB credentials ki hifazat ke liye **Ansible Vault** use hua."

**Speaker ka mashwara (Video 1):** agar waqai kiya hai to apna kaam batayen. Agar zyada nahi jaante to saada aur sach rakhein — jaise "meri company mein hum Ansible se kuch packages install karte the", aur ek playbook seekh lein jo Jenkins jaisi service install kare. **Jo nahi kiya uska daawa na karein** — interviewer gehre sawal poochega. (Video 2 ka bhi yahi mashwara hai: sach bolein.)

### Q93. [Advanced] Saikron ya hazaron servers ke liye Ansible architecture kaise design karein?

*Source: Video 1 Q67 · Status: **[Verified]***

- Zyada CPU aur RAM wala **dedicated Ansible control node**.
- **Dynamic inventory** (jaise AWS plugin).
- **Role-based structure**.
- **Parallel execution** — `forks` barhayen; zaroorat ho to load **kai control nodes / execution nodes** par baantein.
- **CI/CD pipeline se integration**.
- **Har environment ki alag inventory**.

Video 1 ka mashwara: yeh jawab sirf tab dein jab 4–5+ saal tajurba ho; warna sach kahein "maine design nahi kiya, mere seniors karte the" — agar nahi kiya to "haan maine kiya hai" na kahein. Yeh trap sawal ho sakta hai.

### Q94. [Advanced] Enterprise environment mein Ansible ko scale kaise karte hain?

*Source: Video 1 Q68 · Status: **[Verified]***

**Red Hat Ansible Automation Platform** use karein: kaam baantne ke liye **execution nodes** (automation mesh), **RBAC** (role-based access control), **central logging**, **job scheduling**, aur jobs jorne ke liye **workflow templates**. Yaksan dependencies ke liye **execution environments** (containers) aur approved content ke liye **automation hub** shamil karein.

### Q95. [Advanced] Execution environments aur ansible-navigator kya hain?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

**Execution environment (EE)** ek **container image** hai jis mein ansible-core, collections aur playbook ki Python/system dependencies hoti hain — taa ke automation har jagah ek jaisi chale (laptop, CI, AAP). EEs **`ansible-builder`** se bante hain aur **`ansible-navigator`** se chalte hain (CLI/TUI jo `ansible-playbook` ki jagah le sakta hai). AAP purane Tower ke Python virtualenvs ki bajaye EEs use karta hai.

### Q96. [Advanced] Ansible code ko test kaise karte hain (ansible-lint, Molecule)?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

- **`ansible-lint`** — playbooks/roles mein errors aur best practices check karta hai (FQCN, purana syntax, khatarnak shell istemal).
- **`--syntax-check`** — jaldi YAML/syntax validation.
- **Molecule** — roles test karta hai: test instances (aksar containers) bana kar role chalata hai, **idempotency** check karta hai (doosri run = koi change nahi) aur results verify karta hai.
- Merge se pehle yeh sab **CI pipeline** mein chalayen.

### Q97. [Advanced] ansible-pull kya hai?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

Ansible aam taur par **push** mode use karta hai. **`ansible-pull`** isay ulat deta hai: har managed node **Git repository clone kar ke playbook khud apne upar chalata hai**, aam taur par schedule (cron) par. Bohot bare fleets ya aise nodes ke liye mufeed jin tak control node hamesha nahi pohanch sakta.

### Q98. [Advanced] Event-Driven Ansible kya hai?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

**Event-Driven Ansible (EDA)** **events ke jawab mein khud-ba-khud automation chalata hai** (monitoring alerts, webhooks, Kafka messages waghera). Aap **rulebooks** likhte hain jin ke teen hisse hain: **sources** (events kahan se aate hain), **rules/conditions**, aur **actions** (jaise playbook ya AAP job template chalana). Misaal: alert aaye ke service band hai → EDA playbook chala kar restart kar de. Yeh AAP ka hissa hai aur upstream mein `ansible-rulebook` ke naam se milta hai.


## Important sayings (ahem baatein)

| # | Speaker | Baat |
|---|---|---|
| 1 | Varsha (Video 1) | "Agar aap ko nahi aata, to keh dein 'I don't know' — jhoot na bolein ke maine yeh sab kiya hai." |
| 2 | Varsha (Video 1) | "Idempotency ka sawal interview mein zaroor aayega." |
| 3 | Varsha (Video 1) | "Why Ansible if we already use Terraform? — yeh trap question hai." |
| 4 | Arvind (Video 2) | "Yahan bilkul honest rahein — bluff karenge to interviewer pakar lega aur bura impression banega." |
| 5 | Arvind (Video 2) | "Agar aap ne kabhi playbook nahi likhi, to is sawal ka jawab dene se saaf inkaar kar dein." |
| 6 | Arvind (Video 2) | "Basic sawalon ke baad sawalon ki complexity thori thori barhti hai — interview ka yahi flow hota hai." |

## References (hawale)

| Type | Mentioned | Where |
|---|---|---|
| Tools compared | Puppet, Chef, Terraform, SaltStack | Q: Ansible vs Puppet/Chef; Ansible vs Terraform |
| CI/CD tools | Jenkins, Git (Jenkins pipeline) | Q: CI/CD integration |
| Cloud | AWS — EC2, VPC, S3, RDS, IAM, Lambda, CloudFormation, CloudTrail, CloudWatch, DynamoDB, Auto Scaling, Secrets Manager | Q: AWS support, dynamic inventory, EC2 playbook |
| Python libraries | boto3 / botocore, passlib | AWS modules; password hashing on macOS |
| Repositories | EPEL (Fedora project) | Q: installing Ansible |
| Products | Ansible Tower → automation controller, Red Hat Ansible Automation Platform, AWX, Ansible Galaxy | Q: Tower, Galaxy |
| Linux commands | ssh-keygen, ssh-copy-id, mkpasswd, rpm, yum/dnf, vi | Install, playbook steps, passwords |
| Network/boot services | DHCP, PXE, TFTP, web server | Q: hardware provisioning |
| Real-world example | New York Stock Exchange glitch (~90 min, 8 of 20 terminals) | Q: configuration management |
| Old module mentioned | NetScaler module (ad hoc example) | Q: ad hoc commands |
| Web stack | Apache2, MySQL, PHP, php-mysql, Nginx, Tomcat, Java, Docker | Scenario questions |
| Official docs used for validation | docs.ansible.com, docs.redhat.com, access.redhat.com | Validation table |

## Validation table (tasdeeq)

Saari cheezein official documentation se check ki gayin, tareekh: 30 Nov 2026.

| No. | What the video said | Current correct information | Official source | Date checked |
|---|---|---|---|---|
| 1 | Ansible works in an 'eventless' architecture; Chef and Puppet are 'event-based' | Ansible is agentless (push over SSH); Chef and Puppet are agent-based (mostly pull) | <https://docs.ansible.com/ansible/latest/getting_started/index.html> | 30 Nov 2026 |
| 2 | A module is 'a kind of command-line argument' / 'a set of tasks' | A module is a small program that does one job; a task calls one module | <https://docs.ansible.com/ansible/latest/module_plugin_guide/modules_intro.html> | 30 Nov 2026 |
| 3 | A play is 'a task executed from start to finish' | A play maps a group of hosts to an ordered list of tasks; a playbook is a list of plays | <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html> | 30 Nov 2026 |
| 4 | Inventory holds IP addresses and the 'target path' | Inventory holds hosts, groups and their variables (e.g. ansible_host) — no target paths | <https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html> | 30 Nov 2026 |
| 5 | Ansible provides around 450 modules; types are core and extras | Content moved to collections (Ansible 2.10+): ansible.builtin plus certified/community collections with thousands of modules; use FQCN | <https://docs.ansible.com/ansible/latest/collections_guide/index.html> | 30 Nov 2026 |
| 6 | Control node needs Python 2.6 or higher | ansible-core 2.20/2.21: control node Python 3.12–3.14, managed nodes Python 3.9–3.14; Windows control node only via WSL | <https://docs.ansible.com/projects/ansible/latest/reference_appendices/release_and_maintenance.html> | 30 Nov 2026 |
| 7 | Install on CentOS with EPEL + 'yum install ansible' | CentOS Linux 7/8 are end-of-life; use pipx/pip, or dnf on RHEL/Rocky/Alma (ansible-core in AppStream, ansible in EPEL) | <https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html> | 30 Nov 2026 |
| 8 | Node pricing: Ansible $10,000, Puppet $11,200–$19,900, Chef $13,700 | Outdated list prices — removed; vendors now sell subscriptions priced by managed nodes | <https://www.redhat.com/en/technologies/management/ansible/pricing> | 30 Nov 2026 |
| 9 | Ansible Tower is the enterprise GUI version | Tower was renamed automation controller inside Red Hat Ansible Automation Platform (AAP 2.6 is a current release); upstream project is AWX | <https://access.redhat.com/node/7015452> | 30 Nov 2026 |
| 10 | Galaxy shares roles and modules | Galaxy shares roles and collections (modules are distributed inside collections) | <https://docs.ansible.com/ansible/latest/galaxy/user_guide.html> | 30 Nov 2026 |
| 11 | Ad hoc: 'ansible all -a yum install git -y'; NetScaler module example | ansible all -b -m ansible.builtin.dnf -a 'name=git state=present' | <https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html> | 30 Nov 2026 |
| 12 | Task key 'sudo' in a playbook | 'sudo:' is removed — use 'become: true' | <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_privilege_escalation.html> | 30 Nov 2026 |
| 13 | Include is dynamic, import is static (plain 'include') | Correct, but the plain 'include:' keyword is removed — use include_tasks / import_tasks / include_role / import_role | <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse.html> | 30 Nov 2026 |
| 14 | delegate_to is used to run a task on all the servers | delegate_to runs one task on a different specific host (e.g. load balancer, localhost) | <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_delegation.html> | 30 Nov 2026 |
| 15 | Use {{ }} 'to define an exception'; in 'when' you must use brackets | {{ }} marks a Jinja2 expression; in 'when' you write the expression WITHOUT {{ }} | <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_conditionals.html> | 30 Nov 2026 |
| 16 | Facts are global variables | Facts are host-specific variables gathered by the setup module (ansible_facts) | <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_vars_facts.html> | 30 Nov 2026 |
| 17 | Variable name vs environment variable (strings, IPv4, advanced playbook) | Ansible vars vs OS env vars: lookup('env') on controller, ansible_env on remote, 'environment:' to set | <https://docs.ansible.com/ansible/latest/playbook_guide/environments.html> | 30 Nov 2026 |
| 18 | Vault works only at file level and uses one password | Vault can also encrypt single variables (encrypt_string) and supports multiple passwords via vault IDs | <https://docs.ansible.com/ansible/latest/vault_guide/vault_using_encrypted_content.html> | 30 Nov 2026 |
| 19 | Run playbook for one host with '-one web server' | Use --limit / -l | <https://docs.ansible.com/ansible/latest/cli/ansible-playbook.html> | 30 Nov 2026 |
| 20 | Strategies are linear and free | Built-in strategies: linear (default), free, host_pinned, debug | <https://docs.ansible.com/ansible/latest/plugins/strategy.html> | 30 Nov 2026 |
| 21 | 'AskPass module' — default always true | Not a module: ask_pass setting / --ask-pass (-k); default is false | <https://docs.ansible.com/ansible/latest/reference_appendices/config.html> | 30 Nov 2026 |
| 22 | copy module has a 'recursive' parameter | No such parameter — a directory src is copied recursively (trailing / = contents only); use ansible.posix.synchronize for many files | <https://docs.ansible.com/projects/ansible-core/devel/collections/ansible/builtin/copy_module.html> | 30 Nov 2026 |
| 23 | Start an EC2 instance with the 'ec2' module (aws_access_key, group, image, wait, count…) | ec2 module removed in amazon.aws 4.0.0 — use amazon.aws.ec2_instance with boto3 | <https://docs.ansible.com/ansible/latest/collections/amazon/aws/docsite/guide_aws.html> | 30 Nov 2026 |
| 24 | Zero downtime: 'deploy and validate, and deregistered node' | Last step is to re-register the node in the load balancer | <https://docs.ansible.com/ansible/latest/playbook_guide/guide_rolling_upgrade.html> | 30 Nov 2026 |

## Key Takeaways (khulasa)

1. Ansible = open-source, **agentless** automation tool (SSH par push, port 22) jo configuration management, deployment, orchestration aur provisioning karta hai.
2. Asal hisse: **control node, managed nodes, inventory, playbook → plays → tasks → modules**, saath roles, facts, handlers, plugins.
3. Inventory **static** (file) ya **dynamic** (plugin jaise `amazon.aws.aws_ec2`) hoti hai.
4. **Idempotency**: dobara chalao → agar desired state pehle se hai to koi change nahi. `command`/`shell` ko `changed_when`/`creates` chahiye.
5. Modules ab **collections** mein hain; inhein **FQCN** se likhein (`ansible.builtin.copy`).
6. **become** = privilege escalation (sudo). `sudo:` keyword aur saada `include:` khatam ho chuke.
7. Reuse: **roles**, `import_*` (static) vs `include_*` (dynamic), **tags**, `notify`/`listen` wale **handlers**.
8. Secrets: **Ansible Vault** (files ya `encrypt_string`, vault IDs), `no_log`, external secret managers.
9. Debug: `-vvv`, `--syntax-check`, `--check --diff`, `--limit`, `--start-at-task`, `ansible-lint`.
10. Scale/raftaar: `forks`, `pipelining`, `gather_facts: false`, `async`/`poll`, `serial`, `strategy: free`.
11. Zero downtime = `serial` + LB se hatana (`delegate_to`) + health check + wapas add; rollback = `block/rescue/always`.
12. **Terraform infrastructure banata hai, Ansible usay configure karta hai** — CI/CD (jaise Jenkins) mein dono saath.
13. Tower ab **Red Hat Ansible Automation Platform** mein **automation controller** hai; EEs, ansible-navigator aur Event-Driven Ansible naye tools hain.
14. Current versions: ansible-core 2.20/2.21 → control node **Python 3.12+**, managed nodes Python 3.9+.
15. Tajurbe ke baare mein **sach** bolein — dono speakers kehte hain bluff foran pakra jata hai.

## Corrections table (durustiyan)

| # | Wrong (transcript) | Correct | Reason |
|---|---|---|---|
| 1 | eventless / event list | agentless | Ansible needs no agent; 'eventless' is a mishearing |
| 2 | Safe | Chef | Tool name Chef (Ansible vs Chef vs Puppet) |
| 3 | rules | roles | Ansible roles |
| 4 | was | vars | Role folder 'vars' |
| 5 | manage node | managed node | Standard term |
| 6 | pseudo | sudo | Privilege escalation via sudo |
| 7 | YAML install Git | yum install git | Package command was misheard as YAML |
| 8 | tax | tags | Ansible tags |
| 9 | cell | shell | shell module |
| 10 | inside to | Jinja2 | Templating engine |
| 11 | reqs queue | rescue | block / rescue / always |
| 12 | sneak / async sneak | async | async and poll |
| 13 | POLL | poll | Keyword is lowercase |
| 14 | ruling updates | rolling updates | Batch-wise deployment |
| 15 | Delegate underscore 2 | delegate_to | Keyword name |
| 16 | CC to | EC2 | AWS EC2 |
| 17 | task field | task failed | A task failed mid-deployment |
| 18 | deregistered mode | deregister node | Remove node from load balancer |
| 19 | -one web server | -l / --limit | Limit option |
| 20 | Ansible -vault | ansible-vault | CLI tool name |
| 21 | ansible -version | ansible --version | Double dash |
| 22 | ssh -kgen | ssh-keygen | SSH key generator |
| 23 | setfag | set_fact | Module name |
| 24 | weight | wait | EC2 module parameter |
| 25 | LAM stack | LAMP stack | Linux, Apache, MySQL, PHP |
| 26 | PXC | PXE | Preboot Execution Environment |
| 27 | MK Password | mkpasswd | Linux command |
| 28 | Get Jenkins | Git, Jenkins | Two separate tools |
| 29 | Salstack | SaltStack | Tool name |
| 30 | commuting | communicating | APIs communicate with cloud services |
| 31 | Ansible rule | Ansible role | Network automation sentence |
| 32 | define an exception | define an expression | Jinja2 expression |
| 33 | yam install | yum install | Package manager |
| 34 | Extra Package for Enterprise Linux | Extra Packages for Enterprise Linux (EPEL) | Official name |
| 35 | BOTO3 | boto3 | Python AWS SDK (lowercase) |
| 36 | CentOS written 'centOS' | CentOS | Name |
| 37 | Removed sponsor ads | - | Both transcripts contained ads (Garobi, immigration lawyer, solar calculator, DataGrip, Monday.com, Bluehost, Whisper Flow, VantagePoint, Azure DevOps) — removed; not part of the lessons |
