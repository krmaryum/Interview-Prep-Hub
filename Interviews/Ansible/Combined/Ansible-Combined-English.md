# Ansible — Combined Interview Notes (English)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Ansible (DevOps — configuration management) |
| **Mode** | Combined file — 2 transcripts merged, validated with current official docs |
| **Video 1** | Study with Varsha — Ansible Interview Questions & Answers (100+ questions: basic, intermediate, advanced, scenario) — speaker: Varsha (Study with Varsha) — link: Not provided |
| **Video 2** | Edureka — Ansible Interview Questions (beginner, intermediate, advanced) — speaker: Arvind (Edureka) — link: Not provided |
| **Date checked** | 30 Nov 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance

| Item | Details |
|---|---|
| **Speakers** | Video 1: Varsha (Study with Varsha) · Video 2: Arvind (Edureka) |
| **Interviewer** | None — both are Q&A teaching videos (the speaker asks and answers each question) |
| **Channel** | Study with Varsha · Edureka (YouTube) |
| **Date / length** | Not stated in the transcripts |
| **Original questions** | Video 1: 74 · Video 2: 50 (124 in total) |
| **After merging** | 98 questions (duplicates merged; 10 added from current docs) |
| **Questions per level** | Beginner 28 · Intermediate 39 · Advanced 31 |
| **Validation result** | Verified 53 · Updated 32 · Wrong in video 3 · Added 10 |
| **Main topics** | Basics & architecture, inventory, playbooks, modules & collections, roles, handlers, variables & facts, Vault, troubleshooting, performance, rolling/zero-downtime deployment, AWS, CI/CD, Tower/AAP, scenario & real-project questions |

### How to read this file

- Questions go **Beginner → Intermediate → Advanced**. Each shows its level and the original question number(s) in the videos (e.g. *Video 1 Q7*), so you can find it in the recording.
- **[Verified]** = still correct today · **[Updated]** = was old/deprecated, corrected · **[Wrong in video]** = corrected answer · **[Added - not in videos]** = important question none of the videos covered.
- Every change is listed in the **Validation table**; every misheard word in the **Corrections table**. Sponsor ads inside the transcripts were removed.

## Overview Table

(Also saved as image: `Ansible-Combined-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | What is CI/CD (Continuous Integration and Continuous Delivery)? | CI = merge code often + automated build/test; CD = always releasable | `-` | Verified |
| 2 | Beginner | What is configuration management and how does it help an organization? | Systematic handling of changes; rollback; NYSE example | `-` | Verified |
| 3 | Beginner | Explain the concept of Infrastructure as Code (IaC). | Infra/config defined in machine-readable files, versioned and automated | `-` | Verified |
| 4 | Beginner | What is Ansible, what makes it stand out, and is it open source? | Open-source automation; config mgmt, deployment, orchestration, provisioning; agentless | `ansible --version` | Verified |
| 5 | Beginner | How does Ansible work? | Control node pushes modules over SSH to managed nodes listed in inventory; agentless | `ansible-playbook site.yml` | Updated |
| 6 | Beginner | What are the main components of Ansible / basic terminology? | Control node, managed node, inventory, playbook, play, task, module, role, facts, handlers | `-` | Updated |
| 7 | Beginner | Explain the Ansible architecture. | Automation engine + inventory, API, modules, plugins, networking, hosts, playbooks, CMDB, cloud | `-` | Updated |
| 8 | Beginner | What is an inventory in Ansible? | File/plugin listing hosts (IP/hostname), groups and connection variables | `ansible-inventory -i hosts.ini --graph` | Updated |
| 9 | Beginner | What are the types of inventory? | Static (fixed file) vs dynamic (plugin/script, e.g. aws_ec2) | `ansible-inventory -i aws_ec2.yml --list` | Verified |
| 10 | Beginner | What is a playbook (and how is YAML structured in it)? | YAML file of plays/tasks; lists start with "-"; key-value dictionaries; indentation matters | `ansible-playbook site.yml` | Verified |
| 11 | Beginner | Why does Ansible use YAML? | Human-readable, key-value, simple to learn and maintain | `-` | Verified |
| 12 | Beginner | What is a module in Ansible, and what types of modules are there? | Small reusable program for one job; idempotent; now in collections (builtin / certified / community) | `ansible-doc ansible.builtin.copy` | Updated |
| 13 | Beginner | What are Ansible collections and what is an FQCN? | Package of modules/roles/plugins; namespace.collection.module | `ansible-galaxy collection install community.general` | Added - not in videos |
| 14 | Beginner | What is a task in Ansible? | One unit of action that calls one module; tasks run top to bottom | `-` | Updated |
| 15 | Beginner | What is idempotency? | Running the same playbook many times gives the same end state; no change if already correct | `-` | Verified |
| 16 | Beginner | How is Ansible different from Puppet and Chef? | Ansible agentless push + YAML; Puppet/Chef agent-based pull + DSL | `-` | Updated |
| 17 | Beginner | What is the Ansible configuration file? | ansible.cfg; search order ANSIBLE_CONFIG → ./ansible.cfg → ~/.ansible.cfg → /etc/ansible/ansible.cfg | `ansible-config dump --only-changed` | Verified |
| 18 | Beginner | What is the default port used by Ansible? | SSH port 22 (WinRM 5985/5986 for Windows) | `ansible_port=2222` | Verified |
| 19 | Beginner | What is "become" in Ansible? | Privilege escalation (sudo/su); become, become_user, become_method | `ansible-playbook site.yml -b -K` | Verified |
| 20 | Beginner | What are ad hoc commands? Give an example. | One-line command for a quick task without a playbook (ansible <hosts> -m <module> -a <args>) | `ansible all -m ping` | Updated |
| 21 | Beginner | What are the requirements for an Ansible control node (server requirements)? | Linux/Unix/macOS (Windows only via WSL); ansible-core 2.20/2.21 needs Python 3.12–3.14; targets Python 3.9+ | `python3 --version` | Updated |
| 22 | Beginner | How would you install Ansible (e.g. on CentOS / RHEL-family systems)? | pipx/pip install ansible, or dnf (EPEL / AppStream); verify with ansible --version | `pipx install --include-deps ansible` | Updated |
| 23 | Beginner | How do you connect to other devices / check connectivity in Ansible? | Add hosts to inventory, SSH keys, test with ansible all -m ping | `ansible all -m ping` | Updated |
| 24 | Beginner | What are variables in Ansible? | Named values reused in playbooks with {{ var }}; defined in vars, inventory, group_vars, CLI | `ansible-playbook site.yml -e "tomcat_port=8080"` | Verified |
| 25 | Beginner | What is Ansible Galaxy? | Hub + CLI to share/install roles and collections (ansible-galaxy) | `ansible-galaxy role install geerlingguy.nginx` | Updated |
| 26 | Beginner | What is Ansible Tower (now Ansible Automation Platform)? | Enterprise web UI/API; Tower renamed automation controller inside Red Hat AAP (2.6 current) | `-` | Updated |
| 27 | Beginner | What is the difference between Ansible and Terraform? Why use Ansible if we already use Terraform? | Terraform = provisioning (EC2, VPC); Ansible = configuration & app deployment; use together | `-` | Verified |
| 28 | Beginner | Have you worked with Ansible before? Share your experience. | Be honest; describe real provisioning/config work or related tools | `-` | Verified |
| 29 | Intermediate | What are roles in Ansible, and how are they different from playbooks? | Reusable standard structure (tasks, handlers, templates, vars, defaults, files); playbooks call roles | `ansible-galaxy init webserver` | Verified |
| 30 | Intermediate | What are handlers? How do you restart a service only if its configuration file changes? | Run only when notified by a changed task; notify + handler; run once at end of play | `notify: Restart nginx` | Updated |
| 31 | Intermediate | How do you write an Ansible handler that is triggered by multiple tasks (or trigger multiple handlers)? | Handlers can "listen" to a generic topic; tasks notify the topic | `listen: "restart web services"` | Verified |
| 32 | Intermediate | What is "register" in Ansible? | Saves a task's output (stdout, rc, changed…) into a variable | `register: result` | Verified |
| 33 | Intermediate | What is the "when" condition? | Conditional task execution based on facts/variables | `when: ansible_facts['os_family'] == 'RedHat'` | Verified |
| 34 | Intermediate | What is a loop in Ansible? | Iterate over items one by one (loop / item) | `loop: [git, vim, curl]` | Verified |
| 35 | Intermediate | What is the difference between include and import (tasks and roles)? | import_* = static, processed at parse time; include_* = dynamic, processed at run time | `import_tasks / include_tasks / import_role / include_role` | Updated |
| 36 | Intermediate | What are facts and fact gathering in Ansible? | System info collected by the setup module; ansible_facts; used in conditions | `ansible all -m setup -a "filter=ansible_distribution*"` | Updated |
| 37 | Intermediate | What is delegate_to? | Run a task on a different host than the current target (e.g. load balancer, localhost) | `delegate_to: lb01` | Wrong in video |
| 38 | Intermediate | What are tags in Ansible? | Label tasks/roles; run or skip only those with --tags / --skip-tags | `ansible-playbook site.yml --tags git` | Verified |
| 39 | Intermediate | What is the difference between the shell and command modules? | command = no shell (no pipes/redirection, safer); shell = runs via /bin/sh | `ansible all -m shell -a "ps aux \| grep nginx"` | Verified |
| 40 | Intermediate | What is the template module and what is Jinja2? | template copies Jinja2 (.j2) files to nodes with variables filled in | `ansible.builtin.template: src=app.conf.j2 dest=/etc/app.conf` | Verified |
| 41 | Intermediate | Why is the "{{ }}" notation used, and how do you interpolate variables? | Double curly braces = Jinja2 expression; not used inside when | `"{{ my_var }}"` | Updated |
| 42 | Intermediate | What is Ansible Vault and why is it used? | Encrypts secrets (files or single variables, AES256); vault IDs allow multiple passwords | `ansible-vault encrypt secrets.yml` | Updated |
| 43 | Intermediate | How do you create encrypted files / use a secure password in a playbook? | ansible-vault create file.yml (prompts password, opens editor, default vi) | `ansible-vault create filename.yml` | Verified |
| 44 | Intermediate | How do you keep secret data out of the output (no_log)? | no_log: true hides task arguments/results, even with -v | `no_log: true` | Verified |
| 45 | Intermediate | How do you secure SSH in Ansible? | SSH key-based authentication; disable password login; least-privilege user | `ssh-copy-id user@host` | Verified |
| 46 | Intermediate | What is the difference between an Ansible variable and an environment variable? | Ansible vars live in Ansible; env vars are OS shell variables (lookup env / ansible_env / environment keyword) | `{{ lookup('env', 'HOME') }}` | Wrong in video |
| 47 | Intermediate | How do you set PATH or any other environment variable for a particular task? | environment keyword at task or play level | `environment: {PATH: ...}` | Verified |
| 48 | Intermediate | What is check mode (dry run)? | --check predicts changes without making them; --diff shows file differences | `ansible-playbook site.yml --check --diff` | Verified |
| 49 | Intermediate | How do you run a playbook for a specific host? | --limit (-l) host or group | `ansible-playbook site.yml --limit webserver1` | Updated |
| 50 | Intermediate | How do you troubleshoot a failed playbook? | -vvv, --syntax-check, --check, logs, --start-at-task, --step, debug module | `ansible-playbook site.yml -vvv` | Updated |
| 51 | Intermediate | Can you write a simple playbook to install Nginx on a host machine? | ssh-keygen → ssh-copy-id → inventory → ping → playbook → run → verify | `ansible-playbook nginx.yml` | Updated |
| 52 | Intermediate | Scenario: You have 50 EC2 servers and must install Nginx only where the OS is Amazon Linux. How? | Gather facts + when ansible_facts['distribution'] == 'Amazon' | `when: ansible_facts['distribution'] == 'Amazon'` | Verified |
| 53 | Intermediate | How would you access a variable of the first host in a group? | hostvars[groups['webservers'][0]] | `{{ hostvars[groups['webservers'][0]]['ansible_facts']['hostname'] }}` | Updated |
| 54 | Intermediate | How do you loop over a list of hosts in a group inside a template? | Loop over groups['dbservers'] in Jinja2; facts must be gathered for those hosts | `{% for host in groups['dbservers'] %}` | Verified |
| 55 | Intermediate | How can you display all the inventory variables defined for a host? | ansible-inventory --host <name> / --list; debug var=hostvars[inventory_hostname] | `ansible-inventory -i hosts.ini --host web1` | Updated |
| 56 | Intermediate | How can you handle different machines needing different user accounts or ports to log in? | Inventory variables ansible_user, ansible_port, ansible_connection; better in group_vars | `ansible_user / ansible_port` | Verified |
| 57 | Intermediate | How do you manage multiple environments (dev, QA, prod)? | Separate inventories + group_vars per environment | `ansible-playbook -i inventories/prod site.yml` | Verified |
| 58 | Intermediate | What is the difference between vars and defaults (in a role)? | defaults/main.yml = lowest priority (meant to be overridden); vars/main.yml = high priority | `roles/x/defaults/main.yml vs roles/x/vars/main.yml` | Verified |
| 59 | Intermediate | What is variable precedence in Ansible? | 22 levels; role defaults lowest, extra vars (-e) highest | `ansible-playbook site.yml -e "env=prod"` | Added - not in videos |
| 60 | Intermediate | What are magic variables (hostvars, groups, inventory_hostname)? | Built-in variables Ansible sets automatically | `{{ inventory_hostname }}` | Added - not in videos |
| 61 | Intermediate | What are changed_when, failed_when and ignore_errors? | Control when a task counts as changed/failed; continue after errors | `changed_when: false` | Added - not in videos |
| 62 | Intermediate | What are the features of Ansible Tower (automation controller)? | Dashboard, real-time jobs, workflows, audit, clustering, notifications, scheduling, cloud inventory sync, RBAC | `-` | Updated |
| 63 | Intermediate | Is it possible to build your own modules in Ansible? | Yes — usually in Python (any language returning JSON); put in library/ or a collection | `library/my_module.py` | Verified |
| 64 | Intermediate | What is the "AskPass" setting in Ansible? | Not a module; --ask-pass (-k) / ask_pass setting, default false | `ansible-playbook site.yml -k` | Wrong in video |
| 65 | Intermediate | Can you copy files recursively onto a target host? How? | copy with a directory src (trailing / = contents only); synchronize (rsync) for many files | `ansible.builtin.copy: src=files/app/ dest=/opt/app/` | Updated |
| 66 | Intermediate | Write a playbook to create a backup of a file on remote servers before copying. | backup: true on copy/template | `backup: true` | Verified |
| 67 | Intermediate | How can you generate encrypted passwords for the user module? | password_hash('sha512') filter; mkpasswd; Python passlib on macOS | `{{ 'MyPass' \| password_hash('sha512') }}` | Updated |
| 68 | Advanced | How do you handle large-scale deployments / 100+ servers efficiently? | Group inventory, dynamic inventory, roles, tags, parallel execution (forks), serial | `forks = 50` | Verified |
| 69 | Advanced | What is serial in a playbook? | Controls batch execution — how many hosts the whole play runs on at a time | `serial: 2` | Verified |
| 70 | Advanced | What are strategies in Ansible? | linear (default), free, host_pinned, debug | `strategy: free` | Updated |
| 71 | Advanced | What are async and poll? How do you handle a long-running task such as a DB migration? | async = max run time; poll = check interval (0 = fire and forget, then async_status) | `async: 600, poll: 0` | Verified |
| 72 | Advanced | Your playbook is slow. How do you improve / optimise playbook performance (including large playbooks)? | gather_facts false, forks, pipelining, async, serial, tags, roles, fact caching, free strategy | `gather_facts: false` | Verified |
| 73 | Advanced | How do you reduce SSH connection overhead? | pipelining = True in [ssh_connection]; ControlPersist | `pipelining = True` | Verified |
| 74 | Advanced | How do you do rolling updates / zero-downtime deployment? | serial + LB deregister (delegate_to) + deploy + health check + re-register + handlers | `serial: 2` | Verified |
| 75 | Advanced | How do you implement blue-green deployment using Ansible? | Two identical environments; deploy to idle one, test, switch LB/DNS, keep old for rollback | `-` | Added - not in videos |
| 76 | Advanced | How do you handle failures and rollback (block, rescue, always)? | block = try, rescue = on failure (rollback), always = finally; backups; versioned deploys | `block / rescue / always` | Verified |
| 77 | Advanced | What are run_once, any_errors_fatal and max_fail_percentage? | Run a task once per batch; stop all hosts on any error; failure threshold per batch | `run_once: true` | Added - not in videos |
| 78 | Advanced | What are connection plugins? | Define how Ansible connects — ssh, local, winrm, psrp, docker, network_cli | `ansible_connection=local` | Verified |
| 79 | Advanced | What are callback plugins? | React to events; control output; send results to other tools (e.g. profile_tasks, json) | `callbacks_enabled = ansible.posix.profile_tasks` | Verified |
| 80 | Advanced | Explain the Ansible execution flow internally. | Parse inventory → load playbook → gather facts → SSH → push module (AnsiballZ) → execute → remove temp files | `ansible-playbook site.yml -vvv` | Verified |
| 81 | Advanced | How do you handle configuration drift? | Idempotent playbooks run on a schedule; --check --diff to compare actual vs desired; compliance playbooks | `ansible-playbook site.yml --check --diff` | Verified |
| 82 | Advanced | How do you manage secrets in production? | Ansible Vault, AWS Secrets Manager / HashiCorp Vault lookups, no_log, controller credentials | `{{ lookup('amazon.aws.aws_secret', 'prod/db') }}` | Verified |
| 83 | Advanced | Can configuring the prod environment be automated when the playbook uses vault-encrypted files? | Yes — --vault-password-file (file or executable script printing the password) | `ansible-playbook site.yml --vault-password-file ~/.vault_pass` | Verified |
| 84 | Advanced | How do you configure a jump host (bastion) to reach servers you can't access directly? | ansible_ssh_common_args with ProxyJump (-J) or ProxyCommand | `ansible_ssh_common_args='-J user@bastion'` | Updated |
| 85 | Advanced | Is it unsafe to bulk-set task arguments from a variable? | Using a dict variable for all args is possible but a security risk; Ansible warns | `-` | Verified |
| 86 | Advanced | How does Ansible connect to AWS, and does it support AWS services? | amazon.aws / community.aws collections; boto3 + botocore; AWS credentials/profile/IAM role | `ansible-galaxy collection install amazon.aws` | Updated |
| 87 | Advanced | What is AWS dynamic inventory and how do you fetch EC2 instances dynamically? | amazon.aws.aws_ec2 inventory plugin; file must end aws_ec2.yml; boto3 + credentials | `ansible-inventory -i inventory.aws_ec2.yml --graph` | Verified |
| 88 | Advanced | Write an Ansible playbook to automate starting an EC2 instance. | amazon.aws.ec2_instance (old ec2 module removed); key_name, instance_type, image_id, vpc_subnet_id, network | `amazon.aws.ec2_instance` | Updated |
| 89 | Advanced | Does Ansible support hardware provisioning? | Yes, with supporting services (DHCP, PXE, TFTP, OS media, web server) or BMC modules (Redfish/iDRAC) | `-` | Updated |
| 90 | Advanced | How do you integrate Ansible with CI/CD (how is Ansible used in a continuous delivery pipeline)? | Jenkins/GitLab pipeline → Terraform creates infra → Ansible configures & deploys | `ansible-playbook -i inventories/prod deploy.yml` | Verified |
| 91 | Advanced | How can you create a LAMP stack and deploy a web page using Ansible? | One playbook, 6 tasks — repo, install Apache/MySQL/PHP, start services, create dir, copy index.html | `ansible-playbook lamp.yml -K` | Updated |
| 92 | Advanced | Explain a real-time AWS project where you used Ansible. | Terraform provisions EC2 → Ansible installs Java/Tomcat/Docker → dynamic inventory → serial rolling update → Vault for DB creds | `-` | Verified |
| 93 | Advanced | How do you design an Ansible architecture for hundreds or thousands of servers? | Strong control node(s), dynamic inventory, roles, more forks, multiple controllers/execution nodes, CI/CD, per-env inventories | `-` | Verified |
| 94 | Advanced | How do you scale Ansible in an enterprise environment? | Red Hat AAP — execution nodes/mesh, RBAC, central logging, job scheduling, workflow templates | `-` | Verified |
| 95 | Advanced | What are execution environments and ansible-navigator? | Container image with ansible-core + collections + Python deps; built with ansible-builder, run with ansible-navigator | `ansible-navigator run site.yml -m stdout` | Added - not in videos |
| 96 | Advanced | How do you test Ansible code (ansible-lint, Molecule)? | ansible-lint (best practices), --syntax-check, Molecule (role testing in containers), check mode in CI | `ansible-lint site.yml` | Added - not in videos |
| 97 | Advanced | What is ansible-pull? | Pull mode — each node clones a Git repo and runs the playbook on itself (often via cron) | `ansible-pull -U https://github.com/org/config.git local.yml` | Added - not in videos |
| 98 | Advanced | What is Event-Driven Ansible? | Rulebooks — sources (events) + conditions + actions (run playbook/job template) | `ansible-rulebook -r rulebook.yml -i inventory` | Added - not in videos |


## Part 1 — Beginner

### Q1. [Beginner] What is CI/CD (Continuous Integration and Continuous Delivery)?

*Source: Video 2 Q1 · Status: **[Verified]***

**Continuous Integration (CI)** is a software development practice where team members integrate their work frequently — usually each person at least daily, so there are many integrations per day. Every integration is verified by an **automated build that includes tests**, so integration errors are found as quickly as possible. Teams find this greatly reduces integration problems and lets them build cohesive software faster.

**Continuous Delivery (CD)** means building software in such a way that it **can be released to production at any time**.

**CI/CD pipeline workflow (as explained in the video):**

1. An automated build script detects a change in the source code management tool (e.g. Git).
2. The code is built on a dedicated build server to make sure the build does not fail and all unit and integration tests pass.
3. The built application is deployed to test (pre-production) servers for User Acceptance Testing (UAT).
4. Finally, the application is deployed to the production servers for release (in the video's diagram this last step is manual).

### Q2. [Beginner] What is configuration management and how does it help an organization?

*Source: Video 2 Q2 · Status: **[Verified]***

Configuration management is the practice of **handling updates and changes systematically** so that a system keeps its integrity over time. It keeps track of all updates a system needs and makes sure the current design and build state of the system is up to date and working correctly.

**Challenges it solves:**

| # | Challenge |
|---|---|
| 1 | Finding out what changes need to be made when user requirements change |
| 2 | Redoing / updating an implementation because requirements changed since the last implementation |
| 3 | Reverting to an older version of a component because the latest version is flawed |
| 4 | Replacing the wrong component because you could not tell which component needed replacing |

**Real example (New York Stock Exchange):** A software glitch stopped trading for about **90 minutes**. The night before, new software had been installed on **8 of its 20** trading terminals, and it failed on those 8. Using configuration management tools such as Ansible and Puppet, they **reverted to the old software**. Without configuration management it would have taken much longer to fix and caused a much bigger loss.

> **Interview tip:** Interviewers like this NYSE example — use it to show you understand why rollback matters.

### Q3. [Beginner] Explain the concept of Infrastructure as Code (IaC).

*Source: Video 2 Q10 · Status: **[Verified]***

Infrastructure as Code is a process for managing and operating **servers, storage systems, system configurations and network infrastructure** through code.

- **Traditional way:** every small configuration change needed manual work by system admins and the IT support team.
- **IaC way:** all configuration details are written and stored in standard (machine-readable) definition files. The system applies infrastructure changes and configurations automatically, so most manual effort is removed.

Tools such as **Ansible** (configuration) and **Terraform** (provisioning) are used to implement IaC. The video suggests you can draw a simple diagram (code → tool → servers) on paper in the interview for clarity.

### Q4. [Beginner] What is Ansible, what makes it stand out, and is it open source?

*Source: Video 1 Q1; Video 2 Q3, Q40 · Status: **[Verified]***

Ansible is an **open-source automation tool** used for **configuration management, application deployment, orchestration and infrastructure provisioning**. In one word, it is mainly known as a *configuration management tool*. It aims to give large productivity gains across many kinds of automation work.

**Is it open source?** Yes. Ansible (ansible-core and the community package) is free and open source (GPL v3). You can read, change and write your own modules. Red Hat sells a supported enterprise product on top of it (Ansible Automation Platform).

**Why it stands out (features):**

| Feature | Meaning |
|---|---|
| Simple | Playbooks are written in easy, human-readable YAML |
| Agentless | No agent software or extra firewall ports on the managed hosts — it uses SSH (WinRM for Windows) |
| Powerful & flexible | Can orchestrate a whole application environment wherever it runs |
| Efficient / extensible | Modules are the building blocks and you can customise or write your own |

### Q5. [Beginner] How does Ansible work?

*Source: Video 1 Q2; Video 2 Q4 · Status: **[Updated]***

Ansible has two kinds of machines:

- **Control node (controlling machine):** where Ansible is installed and where you run commands/playbooks.
- **Managed nodes (hosts):** the servers Ansible manages.

The control node has an **inventory** that lists the managed nodes. When you run a **playbook** (written in YAML, key–value format) on the control node, Ansible connects to the managed nodes over **SSH**, copies small programs called **modules** to them, runs them, and removes them afterwards.

Ansible is **agentless**: no extra software or third-party tool has to run on the nodes to make the connection. It uses a **push** model (control node pushes the changes).

> **Correction:** Video 1 said Ansible works in an "eventless" architecture. The correct term is **agentless** — it does not need an agent installed on the managed nodes.

### Q6. [Beginner] What are the main components of Ansible / basic terminology?

*Source: Video 1 Q3; Video 2 Q9 · Status: **[Updated]***

Video 1 said that if you are asked about *components* or *architecture*, the core answer is the same: **control node, managed node, inventory, playbook and modules**. Video 2 added the full list of terms:

| Term | Meaning |
|---|---|
| Control (controller) machine | Machine where Ansible is installed; it provisions/manages the other servers |
| Managed node / host | A Linux or Windows machine that Ansible automates |
| Inventory | File (INI or YAML) or plugin listing the hosts and groups you manage, plus their variables |
| Playbook | YAML file containing one or more plays |
| Play | Maps a group of hosts to a list of tasks (a playbook is a list of plays) |
| Task | A single action / one call to a module (e.g. install a package) |
| Module | A small reusable program that does one specific job (e.g. `copy`, `service`, `dnf`) |
| Role | Standard folder structure to organise and reuse tasks, handlers, vars, templates, files |
| Facts | System information gathered from hosts (OS, IP, interfaces…) stored as variables |
| Handlers | Special tasks that run only when notified (e.g. restart a service after a config change) |

> **Corrections:** Video 1 called a module "a kind of command-line argument" and Video 2 said "a module is a set of tasks" — both are inaccurate: a **task calls a module**; a module is the code that does the work. Video 2 said a play is "a task executed from start to finish" — a **play** is actually a mapping of hosts to tasks inside a playbook.

### Q7. [Beginner] Explain the Ansible architecture.

*Source: Video 1 Q50; Video 2 Q6 · Status: **[Updated]***

**Short answer (Video 1):** one control node → inventory → playbook → SSH connection → managed nodes → module execution.

**Detailed answer (Video 2):** the centre is the **Ansible automation engine**. It talks to cloud services, a CMDB and the users who write playbooks. Its parts:

| Component | Role in the architecture |
|---|---|
| Inventory | List of nodes (IPs, servers, databases) to be managed |
| API | Used to communicate with cloud services, public or private |
| Modules | Manage system resources, packages, libraries, files etc. |
| Plugins | Extend Ansible's core (e.g. *action* plugins act as the front end to modules and can run on the controller first; also connection, inventory, callback plugins) |
| Networking | Ansible can automate network devices and services with playbooks/roles |
| Hosts | The managed Linux or Windows machines |
| Playbooks | YAML files describing the tasks to run |
| CMDB | Configuration Management Database — stores data about IT assets and their relationships |
| Cloud | Remote servers on the internet to store, manage and process data |

> **Update:** Video 2 said Ansible ships "around 450 modules". That number is very old. Today modules are delivered in **collections** (e.g. `ansible.builtin`, `community.general`, `amazon.aws`) and there are **thousands** of them.

### Q8. [Beginner] What is an inventory in Ansible?

*Source: Video 1 Q4 · Status: **[Updated]***

An inventory is a **file (INI or YAML) — or a dynamic source/plugin — that lists the managed hosts**, usually by hostname or IP address, organised into **groups**. It can also hold variables for those hosts and groups (e.g. `ansible_host`, `ansible_user`, `ansible_port`).

> **Correction:** Video 1 said the inventory "defines the target path". An inventory does not hold file paths to targets — it holds **hosts, groups and their variables** (such as the connection address `ansible_host`).

```yaml
# hosts.ini (static inventory)
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[dbservers]
db1 ansible_host=192.168.1.20 ansible_user=admin ansible_port=2222
```

### Q9. [Beginner] What are the types of inventory?

*Source: Video 1 Q5 · Status: **[Verified]***

| Type | What it is | Example |
|---|---|---|
| **Static inventory** | A fixed file you write by hand (INI/YAML) | `hosts.ini` |
| **Dynamic inventory** | Host list fetched automatically at run time from a source (cloud, CMDB) using an **inventory plugin** (or older scripts) | `amazon.aws.aws_ec2` plugin |

Dynamic inventory is used when servers change often (auto-scaling, cloud).

### Q10. [Beginner] What is a playbook (and how is YAML structured in it)?

*Source: Video 1 Q6; Video 2 Q18 · Status: **[Verified]***

A playbook is a **YAML file that defines the tasks to be executed on the managed nodes**. YAML is a human-readable data serialization language, commonly used for configuration files.

**YAML rules for playbooks (Video 2):**

- Almost every Ansible YAML file starts with a **list**.
- Each item in the list is a set of **key–value pairs**, called a *hash* or *dictionary*.
- All members of a list are lines at the **same indentation level** starting with a dash (`- `).
- More complex structures are possible: lists of dictionaries, or dictionaries whose values are lists.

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

### Q11. [Beginner] Why does Ansible use YAML?

*Source: Video 1 Q7 · Status: **[Verified]***

Because **YAML is human-readable and follows a key–value structure**, which keeps automation scripts **simple and maintainable**. A YAML playbook reads almost like plain English (e.g. *name: install httpd, state: present, restart service*), so new users learn it quickly — practise 2–3 times and you get it. Nothing special is needed to start using it.

### Q12. [Beginner] What is a module in Ansible, and what types of modules are there?

*Source: Video 1 Q8; Video 2 Q16 · Status: **[Updated]***

Modules are **small, reusable units of code (programs) that perform a specific task** — e.g. `dnf`/`yum` (packages), `service`, `copy`. They can automate a wide range of tasks and are designed to be **idempotent** (making the same request many times has the same effect as making it once).

**Types — what the video said vs today:**

| Video 2 (old) | Today (current) |
|---|---|
| **Core modules** — maintained by the core Ansible team, always shipped with Ansible, higher priority for issues (repo `ansible-modules-core`) | **`ansible.builtin`** — modules inside ansible-core (e.g. `copy`, `template`, `service`, `command`) |
| **Extras modules** — shipped with Ansible but maintained mostly by the community, may be shipped separately later, may be promoted to core (repo `ansible-modules-extras`) | **Collections** installed separately or via the `ansible` package: Red Hat **certified/supported** collections (e.g. `amazon.aws`) and **community** collections (e.g. `community.general`) |

> **Update:** The core/extras split ended years ago (Ansible 2.10 moved content into collections). Use the **FQCN** (Fully Qualified Collection Name), e.g. `ansible.builtin.copy`.

### Q13. [Beginner] What are Ansible collections and what is an FQCN?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

A **collection** is a distribution format that packages **modules, plugins, roles and playbooks** together (e.g. `amazon.aws`, `community.general`, `ansible.posix`). Since Ansible 2.10 most modules live in collections instead of the core.

**FQCN (Fully Qualified Collection Name)** = `namespace.collection.module`, e.g. `ansible.builtin.copy`, `amazon.aws.ec2_instance`. Using the FQCN avoids name clashes and is the recommended practice (and `ansible-lint` checks for it).

Collections are installed with `ansible-galaxy collection install <name>` or listed in a `requirements.yml`.

```yaml
# requirements.yml
collections:
  - name: amazon.aws
  - name: community.general
# install:  ansible-galaxy collection install -r requirements.yml
```

### Q14. [Beginner] What is a task in Ansible?

*Source: Video 2 Q17 · Status: **[Updated]***

A task is **a single unit of action** in a play — each task calls **one module** with some arguments, e.g. install a package or update software. Tasks run in order from top to bottom. Tasks can also be put into separate files and included/imported, which lets you break configuration into smaller files (as Video 2 said).

> **Correction:** Video 2's example "install space package name, comma, update…" is not real syntax. A task looks like the code below.

```yaml
- name: Install latest git
  ansible.builtin.package:
    name: git
    state: latest
```

### Q15. [Beginner] What is idempotency?

*Source: Video 1 Q9 · Status: **[Verified]***

Idempotency means **running the same playbook multiple times does not change the system if it is already in the desired state**. The first run makes the change (`changed`); later runs see the state is already correct and do nothing (`ok`).

**Video 1's example:** a list `1, 2, 3, 4, 4, 5, 5` — the result is `1, 2, 3, 4, 5`. "4" is written twice but is not added again because it is already there. In the same way, if a package is already installed, Ansible will not install it again.

> Note: `command` and `shell` modules are **not** automatically idempotent — use `creates`/`removes` or `changed_when` with them.

> **Interview tip:** Video 1 says you will definitely be asked this question.

### Q16. [Beginner] How is Ansible different from Puppet and Chef?

*Source: Video 1 Q11; Video 2 Q5, Q11 · Status: **[Updated]***

| Parameter | Ansible | Puppet | Chef |
|---|---|---|---|
| Architecture | **Agentless**, SSH, **push** | Agent-based (master/agent), mainly **pull** | Agent-based (server/client), mainly **pull** |
| Language | YAML (Ansible itself is written in Python) | Puppet DSL | Ruby DSL |
| Ease of setup | Easy | Harder | Harder |
| Management | Easy | Not as easy | Not as easy |
| Availability | High | High | High |
| Scalability | High | High | High |
| Interoperability | High | High | High |

> **Corrections:** Video 1 said Chef and Puppet are "event-based" and Ansible is "eventless". The correct contrast is **agent-based (Chef/Puppet) vs agentless (Ansible)**. Video 2 said "YAML language, which is in Python" — YAML is a data format; it is **Ansible** that is written in Python.
>
> **Removed as outdated:** Video 2 compared node prices (Ansible $10,000; Puppet $11,200–$19,900; Chef $13,700). These were old list prices and are not valid today — vendors now price by subscription/node count. Don't quote them in an interview.

### Q17. [Beginner] What is the Ansible configuration file?

*Source: Video 1 Q12 · Status: **[Verified]***

The configuration file is **`ansible.cfg`** — very important, keep it in mind. It sets defaults such as inventory path, remote user, forks, privilege escalation, SSH pipelining, etc.

**Search order (first found wins):**

1. `ANSIBLE_CONFIG` environment variable
2. `ansible.cfg` in the current directory
3. `~/.ansible.cfg` in the home directory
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

### Q18. [Beginner] What is the default port used by Ansible?

*Source: Video 1 Q13 · Status: **[Verified]***

**Port 22** (SSH). It can be changed per host with `ansible_port`. For Windows hosts Ansible usually uses **WinRM** (5985 HTTP / 5986 HTTPS) or SSH.

### Q19. [Beginner] What is "become" in Ansible?

*Source: Video 1 Q14 · Status: **[Verified]***

`become` is used for **privilege escalation** — running tasks as another user, usually **root via sudo**. Related keywords: `become_user` (target user, default root) and `become_method` (sudo, su, etc.). On the command line: `-b` (`--become`) and `-K` (`--ask-become-pass`).

> Note: the old `sudo:` keyword is removed — use `become:`.

```yaml
- name: Install nginx as root
  ansible.builtin.dnf:
    name: nginx
    state: present
  become: true
```

### Q20. [Beginner] What are ad hoc commands? Give an example.

*Source: Video 1 Q15; Video 2 Q13 · Status: **[Updated]***

Ad hoc commands are **simple one-line commands to perform a quick task without writing a playbook** — an alternative to playbooks for one-off jobs.

**Format:** `ansible <host-pattern> -m <module> -a "<arguments>"`

> **Corrections:** Video 1's example "ansible all -a yum install git -y" mixes shell syntax with Ansible — the correct form uses the package module (below). Video 2 showed a NetScaler module example to disable a server; that module is old and no longer common, so use a simple example instead.

```yaml
ansible all -m ping
ansible webservers -b -m ansible.builtin.dnf -a "name=git state=present"
ansible all -m ansible.builtin.command -a "uptime"
ansible webservers -b -m ansible.builtin.service -a "name=httpd state=restarted"
```

### Q21. [Beginner] What are the requirements for an Ansible control node (server requirements)?

*Source: Video 2 Q7 · Status: **[Updated]***

- **Operating system:** the control node must be Linux/Unix or macOS. On **Windows** you cannot run the control node natively — use **WSL** (Windows Subsystem for Linux) or a Linux virtual machine. (Windows *can* be a managed node.)
- **Python on the control node:** current ansible-core 2.20 and 2.21 need **Python 3.12 – 3.14**.
- **Managed nodes:** need SSH and **Python 3.9 – 3.14** (Windows nodes need PowerShell instead).

> **Update:** Video 2 said "Python 2.6 or higher". That is long outdated — Python 2 support ended with ansible-core 2.16 (control node support even earlier).

### Q22. [Beginner] How would you install Ansible (e.g. on CentOS / RHEL-family systems)?

*Source: Video 2 Q8 · Status: **[Updated]***

**Video 2's steps (older CentOS 7 style):**

1. Set up the **EPEL** repository (Extra Packages for Enterprise Linux — a free, community repo from the Fedora team that adds packages for RHEL, CentOS and Scientific Linux), because Ansible was not in the default yum repos: `sudo rpm -ivh <epel-release-url>`.
2. Install: `yum install ansible -y`.
3. Verify: `ansible --version`.

**Current way:**

- **Any OS (recommended by Ansible docs):** `pipx install --include-deps ansible` (or `python3 -m pip install --user ansible`).
- **RHEL 9/10, Rocky, AlmaLinux:** `sudo dnf install ansible-core` (AppStream) or `sudo dnf install epel-release && sudo dnf install ansible`.
- **Ubuntu:** `sudo apt install ansible` (or the Ansible PPA).

> **Update:** CentOS Linux 7 reached end of life in 2024 and CentOS Linux 8 in 2021 — use RHEL, Rocky Linux, AlmaLinux or CentOS Stream instead. `yum` is replaced by `dnf` on current systems.

### Q23. [Beginner] How do you connect to other devices / check connectivity in Ansible?

*Source: Video 2 Q41 · Status: **[Updated]***

After installing Ansible on the control node, you add the nodes to the **inventory file**; the connection is made over plain **SSH**. To test connectivity, use the **ping module** — it checks Ansible can log in and run Python on each host (it is not an ICMP ping).

> **Correction:** Video 2 wrote the command as "ansible -m ping all"; the normal form puts the host pattern first: `ansible all -m ping`.

```yaml
ansible all -i hosts.ini -m ping
# web1 | SUCCESS => {"changed": false, "ping": "pong"}
```

### Q24. [Beginner] What are variables in Ansible?

*Source: Video 2 Q14 · Status: **[Verified]***

Variables in Ansible are like variables in any programming language: a name is assigned a value, and the value is used in playbooks. You can also use conditions around variables.

**Example (Video 2):** define a variable `tomcat_port` with the port you use, e.g. **8080**, and use it in the playbook as `{{ tomcat_port }}`.

Variables can be defined in: playbook `vars`, inventory, `group_vars/` and `host_vars/`, roles, `register`, facts, or the command line (`-e`).

```yaml
- hosts: appservers
  vars:
    tomcat_port: 8080
  tasks:
    - name: Show the port
      ansible.builtin.debug:
        msg: "Tomcat listens on {{ tomcat_port }}"
```

### Q25. [Beginner] What is Ansible Galaxy?

*Source: Video 1 Q40; Video 2 Q12 · Status: **[Updated]***

**Ansible Galaxy** (galaxy.ansible.com) is a website/hub where the community **shares roles and collections**. The `ansible-galaxy` command-line tool installs them from Galaxy or directly from a source control system such as Git. It can also **create a new role skeleton** (`ansible-galaxy init`), list and remove installed roles.

> **Update:** Video 2 said Galaxy shares "roles and modules". Today modules are shared inside **collections**, so use `ansible-galaxy collection install` for those.

```yaml
ansible-galaxy role install username.role_name
ansible-galaxy collection install amazon.aws
ansible-galaxy init my_role
ansible-galaxy role list
```

### Q26. [Beginner] What is Ansible Tower (now Ansible Automation Platform)?

*Source: Video 1 Q10; Video 2 Q27 · Status: **[Updated]***

Ansible Tower was the **enterprise, web-based (GUI) version of Ansible**. It gives an easy UI and dashboard with the status of all hosts, quick deployments, and monitoring of configurations. It lets you **share SSH credentials without exposing them**, logs every job, manages inventories graphically and syncs them with many cloud providers.

**Current name:** Tower was renamed **automation controller** and is part of **Red Hat Ansible Automation Platform (AAP)**. AAP 2.6 is a current release; it also includes automation hub, Event-Driven Ansible, execution environments and the Ansible Lightspeed AI assistant. The open-source upstream project is **AWX**.

### Q27. [Beginner] What is the difference between Ansible and Terraform? Why use Ansible if we already use Terraform?

*Source: Video 1 Q37, Q66 · Status: **[Verified]***

| | Terraform | Ansible |
|---|---|---|
| Main job | **Infrastructure provisioning** (create EC2, VPC, subnets, load balancers…) | **Configuration management & application deployment** (install packages, configure services, deploy apps) |
| Style | Declarative, keeps a **state file** | Procedural tasks in order, idempotent modules, no state file |
| Dry run | `terraform plan` | `--check` mode |

**Trap question — "Why Ansible if we already use Terraform?"** Because they solve different problems: **Terraform creates the servers (EC2, VPC etc.) and Ansible configures those servers** and deploys the application. They are commonly used together in one pipeline.

### Q28. [Beginner] Have you worked with Ansible before? Share your experience.

*Source: Video 2 Q39 · Status: **[Verified]***

**Be very honest here.** The interviewer wants to check your hands-on experience, and if you bluff they will figure it out, which creates a very bad impression.

- If you have genuinely used Ansible (projects or assignments), explain how it helped you with **provisioning and configuration management**.
- If you have not used Ansible, talk about related tools you know, such as **Git, Jenkins, Puppet, Chef or SaltStack**.


## Part 2 — Intermediate

### Q29. [Intermediate] What are roles in Ansible, and how are they different from playbooks?

*Source: Video 1 Q16; Video 2 Q22 · Status: **[Verified]***

Roles are used to **organise playbooks into a standard structure of reusable components**. Inside a role you keep **tasks, handlers, templates, vars, defaults, files** (and meta). They are another level of abstraction — a skeleton for an independent, reusable collection of variables, tasks, templates, files and modules that are loaded automatically into a playbook.

**Roles vs playbooks:** a playbook is what you run; it can **call many roles**, and each role has one specific function.

**Example (Video 2):** you want to do 10 different jobs on 5 systems. One giant playbook would be confusing and error-prone. Instead create **10 roles**, each doing one job, and just list the role names in the playbook.

Video 1 notes this question is commonly asked to people with **3–4 years** of experience.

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

### Q30. [Intermediate] What are handlers? How do you restart a service only if its configuration file changes?

*Source: Video 1 Q17, Q55; Video 2 Q9 · Status: **[Updated]***

Handlers are special tasks that **run only when notified by another task**, and only if that task reported **changed**. They are commonly used to **restart or reload a service**. Handlers run **once**, at the end of the play (even if notified many times). Video 2 described them as used "to trigger the status of a service, such as restarting or stopping a service".

**Scenario: restart only if config changes →** use **`notify` + handler**.

> **Correction:** Video 1 said handlers are used "when one task depends on another task". More precisely, a handler runs **only if the notifying task made a change** — that is what makes the restart conditional.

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

### Q31. [Intermediate] How do you write an Ansible handler that is triggered by multiple tasks (or trigger multiple handlers)?

*Source: Video 2 Q23 · Status: **[Verified]***

Handlers can **listen to generic topics**, and tasks can **notify those topics**. This makes it much easier to trigger multiple handlers at once, and it decouples handlers from their names, so handlers are easier to share among playbooks and roles.

Video 2's example: a handler that restarts a service only if it is already running — notify a topic, and the listening handler(s) act.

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

### Q32. [Intermediate] What is "register" in Ansible?

*Source: Video 1 Q18 · Status: **[Verified]***

`register` **stores the output of a task in a variable** (e.g. `stdout`, `stderr`, `rc`, `changed`, `failed`). You can then use that variable in later tasks, e.g. in a `when` condition or a `debug` message.

```yaml
- name: Check disk usage
  ansible.builtin.command: df -h /
  register: disk
  changed_when: false

- name: Show it
  ansible.builtin.debug:
    var: disk.stdout_lines
```

### Q33. [Intermediate] What is the "when" condition?

*Source: Video 1 Q19 · Status: **[Verified]***

Just like conditions in any programming language, `when` is used for **conditional task execution** — the task runs only if the condition is true. Example from Video 1: install `httpd` only when the package manager is yum/dnf (RedHat family). Note: inside `when` you write the expression **without** `{{ }}`.

```yaml
- name: Install httpd only on RedHat family
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_facts['os_family'] == "RedHat"
```

### Q34. [Intermediate] What is a loop in Ansible?

*Source: Video 1 Q20 · Status: **[Verified]***

A loop is used to **iterate over items** — execute the same task one by one for each item in a list. Use the `loop` keyword; the current item is `{{ item }}`. (Older `with_items` still works, but `loop` is recommended.)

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

### Q35. [Intermediate] What is the difference between include and import (tasks and roles)?

*Source: Video 1 Q21, Q61 · Status: **[Updated]***

| | `import_tasks` / `import_role` | `include_tasks` / `include_role` |
|---|---|---|
| Type | **Static** | **Dynamic** |
| When processed | When the playbook is parsed (before running) | At run time, when the task is reached |
| Loops | Cannot loop over an import | Can be used with `loop` |
| Conditions/tags | Applied to every imported task | Applied to the include itself |
| `--list-tasks` | Imported tasks are shown | Included tasks are not shown |

> **Update:** the old plain `include:` keyword is **removed** — always use `include_tasks`, `import_tasks`, `include_role`, `import_role` or `import_playbook`.

### Q36. [Intermediate] What are facts and fact gathering in Ansible?

*Source: Video 1 Q26; Video 2 Q9, Q43 · Status: **[Updated]***

**Facts** are details about a managed system — OS, distribution, IP addresses, network interfaces, memory, CPU etc. **Fact gathering** is when Ansible collects this information using the **`setup` module** (done automatically at the start of each play unless `gather_facts: false`).

Facts are mainly used for **conditional execution** (e.g. `when: ansible_facts['distribution'] == 'Amazon'`) and for ad hoc information about a system. You can view them with the `setup` module, and use a **filter** to get only the part you need.

> **Correction:** Video 2 said facts are "global variables" and "when any new variable about the system has been discovered, it is considered a fact". Facts are **host-specific variables** (one set per host) gathered from that system, available under `ansible_facts`.

```yaml
ansible all -m ansible.builtin.setup
ansible all -m ansible.builtin.setup -a "filter=ansible_distribution*"
```

### Q37. [Intermediate] What is delegate_to?

*Source: Video 1 Q27 · Status: **[Wrong in video]***

`delegate_to` **runs a task on a different host from the one currently being processed**, while still using the current host's context/variables. Typical uses: remove a web server from the **load balancer** before updating it, run an API call or a check from **localhost**, or update DNS from a central server.

> **Wrong in video:** Video 1's example said "you have one main host and four servers, and to execute a task on all servers you use delegate_to". That is not what it does — to run on all servers you just target them with `hosts:`. `delegate_to` moves **one task** to **another specific host**.

```yaml
- name: Take web server out of the load balancer
  ansible.builtin.command: /usr/local/bin/lb-remove {{ inventory_hostname }}
  delegate_to: lb01
```

### Q38. [Intermediate] What are tags in Ansible?

*Source: Video 1 Q28 · Status: **[Verified]***

Tags let you **label tasks (or roles/plays) and run only the tagged part** of a playbook instead of everything.

**Video 1's example:** a playbook installs many things — Git, Jenkins, Java, several versions. You want to act on only **one** of them (e.g. uninstall only Git by changing `state: present` to `state: absent`). Instead of running the whole playbook, you tag that task and run just that tag.

Use `--tags` to run only tagged tasks and `--skip-tags` to skip them.

```yaml
- name: Remove git
  ansible.builtin.package:
    name: git
    state: absent
  tags: git

# ansible-playbook site.yml --tags git
# ansible-playbook site.yml --skip-tags java
```

### Q39. [Intermediate] What is the difference between the shell and command modules?

*Source: Video 1 Q29 · Status: **[Verified]***

| `command` | `shell` |
|---|---|
| Runs the command **without a shell** | Runs the command **through a shell** (`/bin/sh`) |
| No pipes `|`, redirection `>`, `&&`, env variable expansion | Supports **pipes, redirection, `&&`, wildcards, env vars** |
| Safer and preferred by default | Use only when you need shell features |

### Q40. [Intermediate] What is the template module and what is Jinja2?

*Source: Video 1 Q30, Q48 · Status: **[Verified]***

**Jinja2** is the **templating engine used by Ansible**. The **template module** copies a **Jinja2 template file** (usually `.j2`) to the managed nodes, **replacing variables, loops and conditions** with real values for each host. Use `template` (not `copy`) whenever a file needs variables.

```yaml
# templates/app.conf.j2
server_name {{ inventory_hostname }};
listen {{ app_port }};

- name: Deploy config
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
```

### Q41. [Intermediate] Why is the "{{ }}" notation used, and how do you interpolate variables?

*Source: Video 2 Q21 · Status: **[Updated]***

The **double curly braces `{{ }}` mark a Jinja2 expression** — Ansible replaces it with the value of the variable or expression. When a value *starts* with `{{`, put the whole value in quotes in YAML.

**Rule:** conditionals are always run through Jinja2 to resolve the expression, so in a **`when:` clause you do *not* use `{{ }}`** — just write the variable name.

> **Correction:** Video 2 said this notation is used "to define an exception" (probably misheard for *expression*) and that in `when` "we have to use brackets". The right rule is the opposite: **no braces in `when`**.

```yaml
- ansible.builtin.debug:
    msg: "App port is {{ app_port }}"
  when: app_port is defined
```

### Q42. [Intermediate] What is Ansible Vault and why is it used?

*Source: Video 1 Q22; Video 2 Q25 · Status: **[Updated]***

Every tool needs something for security; in Ansible it is **Ansible Vault**. It **encrypts sensitive data** such as passwords and keys, and you can still use the encrypted data in playbooks.

It can encrypt **entire files** (vars files, even whole playbooks) or **single variables** (`encrypt_string`). Encryption is AES256.

**Common commands:** `ansible-vault create`, `encrypt`, `decrypt`, `view`, `edit`, `rekey`, `encrypt_string`.

> **Updates:** Video 2 said Vault works only "with file-level granularity" and "uses the same password for encrypting and decrypting". Today you can also encrypt **individual variables** with `encrypt_string`, and you can use **multiple passwords with vault IDs** (e.g. `--vault-id dev@prompt --vault-id prod@prod-pass`). Video 1's command "playbook encrypt password" is not a real command — use `ansible-vault encrypt <file>`.

```yaml
ansible-vault create secrets.yml
ansible-vault encrypt vars/db.yml
ansible-vault view secrets.yml
ansible-vault encrypt_string 'S3cr3t!' --name 'db_password'
ansible-playbook site.yml --ask-vault-pass
```

### Q43. [Intermediate] How do you create encrypted files / use a secure password in a playbook?

*Source: Video 2 Q26; Video 1 Q56 · Status: **[Verified]***

Use **`ansible-vault create`** with the file name. You will be asked to **create a password and confirm it**. Then a new file is created and an editor opens (**default editor is vi**, or whatever `$EDITOR` is set to). Add your data, save and exit — the file is stored encrypted.

To protect an existing file: `ansible-vault encrypt file.yml`. Then run the playbook with `--ask-vault-pass` or `--vault-password-file`.

```yaml
ansible-vault create filename.yml
ansible-vault encrypt file.yml
ansible-playbook site.yml --ask-vault-pass
```

### Q44. [Intermediate] How do you keep secret data out of the output (no_log)?

*Source: Video 2 Q24 · Status: **[Verified]***

If a task should not show its command or output — even in **verbose mode (`-v`)** — add **`no_log: true`**. This keeps verbose output for other tasks but hides sensitive information from anyone who can see the output. `no_log` can also be applied to an **entire play**.

```yaml
- name: Set DB password (hidden from logs)
  ansible.builtin.command: /opt/app/set-pass {{ db_password }}
  no_log: true
```

### Q45. [Intermediate] How do you secure SSH in Ansible?

*Source: Video 1 Q23 · Status: **[Verified]***

Use **SSH key-based authentication** instead of passwords — it is the best way to secure Ansible (or anything). Extra good practices: disable password and root login on the servers, use a dedicated user with sudo through `become`, protect private keys, and use a **bastion/jump host** for private networks.

```yaml
ssh-keygen -t ed25519
ssh-copy-id ansible@192.168.1.10
```

### Q46. [Intermediate] What is the difference between an Ansible variable and an environment variable?

*Source: Video 2 Q15 · Status: **[Wrong in video]***

- **Ansible variables** are defined inside Ansible (vars, inventory, facts, register…) and used with `{{ var }}`.
- **Environment variables** belong to the operating system / shell. In Ansible you:
  - **read** them on the **control node** with `lookup('env', 'NAME')`;
  - **read** them on a **remote host** from facts: `ansible_env.NAME`;
  - **set** them for a task or play with the **`environment:`** keyword.

> **Wrong in video:** Video 2's answer ("you need to add strings to create variable names", "for a variable name we can use IPv4 address", "to create an environment variable we must refer to an advanced playbook") is confused and not correct. Use the explanation above. The one correct part: remote environment variables are available as `ansible_env.<name>`.

```yaml
- ansible.builtin.debug:
    msg: "Controller HOME={{ lookup('env', 'HOME') }}, remote HOME={{ ansible_env.HOME }}"
```

### Q47. [Intermediate] How do you set PATH or any other environment variable for a particular task?

*Source: Video 2 Q31 · Status: **[Verified]***

Use the **`environment` keyword**. It can be set for **a single task or an entire play**.

```yaml
- name: Run with custom PATH
  ansible.builtin.shell: echo $PATH
  environment:
    PATH: "/opt/app/bin:{{ ansible_env.PATH }}"
    JAVA_HOME: /usr/lib/jvm/java-17
```

### Q48. [Intermediate] What is check mode (dry run)?

*Source: Video 1 Q38 · Status: **[Verified]***

Check mode is a **dry run**: run the playbook with **`--check`** to see what *would* change **without actually executing** the changes (Terraform has a similar dry run: `terraform plan`). Add **`--diff`** to see the exact line changes in files. Note: some modules (e.g. `command`/`shell`) cannot predict changes in check mode.

### Q49. [Intermediate] How do you run a playbook for a specific host?

*Source: Video 1 Q39 · Status: **[Updated]***

Use **`--limit`** (short **`-l`**) with a host name, group or pattern.

> **Correction:** in Video 1 the command was transcribed as "ansible-playbook site.yaml -one web server". The correct option is **`-l` / `--limit`**.

```yaml
ansible-playbook site.yml --limit webserver1
ansible-playbook site.yml -l "webservers:&prod"
```

### Q50. [Intermediate] How do you troubleshoot a failed playbook?

*Source: Video 1 Q34 · Status: **[Updated]***

- Run with **`-vvv`** (more `v` = more detail; `-vvvv` adds connection debugging).
- **Validate YAML syntax**: `ansible-playbook site.yml --syntax-check` (and `ansible-lint`).
- **Check logs** (set `log_path` in `ansible.cfg`).
- Dry run with `--check --diff`.
- Re-run from the failing point: `--start-at-task "<name>"`, or step through with `--step`.
- Print variables with the `debug` module; check connectivity with `ansible all -m ping`.

### Q51. [Intermediate] Can you write a simple playbook to install Nginx on a host machine?

*Source: Video 2 Q19 · Status: **[Updated]***

Video 2 says: answer this only if you have hands-on experience; if you have never written a playbook, say so honestly.

**Steps:**

1. Generate an SSH key on the control node: `ssh-keygen`.
2. Copy the public key to the host: `ssh-copy-id user@host`.
3. List the host IPs in the inventory.
4. Check the connection: `ansible all -m ping`.
5. Create the playbook file, e.g. `vi nginx.yml`. Tasks are a list of dictionaries executed top to bottom; each task has keys like `name` and `become`. A variable (e.g. `server_port: 8080`) can set the TCP port Nginx listens on.
6. Run the playbook: `ansible-playbook nginx.yml`.
7. Check that Nginx is installed and running.

The first task installs the package; Ansible checks the state first and only acts if needed (idempotency). The next task configures Nginx (in Nginx, *context* blocks hold the configuration).

> **Corrections:** "ssh -kgen" → **`ssh-keygen`**. Video 2 mentioned a task key **`sudo`** — that is removed; use **`become: true`**.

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

### Q52. [Intermediate] Scenario: You have 50 EC2 servers and must install Nginx only where the OS is Amazon Linux. How?

*Source: Video 1 Q51 · Status: **[Verified]***

Use **fact gathering**, then a **`when` condition based on the Ansible distribution fact**. Interviewers may ask you to write it, so remember this:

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

> **Interview tip:** State "present" means install; "absent" means remove.

### Q53. [Intermediate] How would you access a variable of the first host in a group?

*Source: Video 2 Q20 · Status: **[Updated]***

Combine the magic variables **`groups`** (hosts in each group) and **`hostvars`** (variables of every host). Video 2's example gets the hostname of the first machine in the `webservers` group. This works in templates too (Jinja2). If you need to compute it once and reuse it, store it with **`set_fact`**.

> **Correction:** "setfag" in the transcript → **`set_fact`**. Facts of other hosts are only available if they were gathered (or cached).

```yaml
- ansible.builtin.debug:
    msg: "{{ hostvars[groups['webservers'][0]]['ansible_facts']['hostname'] }}"
```

### Q54. [Intermediate] How do you loop over a list of hosts in a group inside a template?

*Source: Video 2 Q33 · Status: **[Verified]***

Access the **`groups` dictionary** in the template and iterate over the hosts in a group — useful to fill a config file with a list of servers. To use facts of those hosts (e.g. each one's IP), make sure **facts have been gathered** for them — e.g. have a play that talks to the DB servers first (or use fact caching).

```yaml
{% for host in groups['dbservers'] %}
server {{ hostvars[host]['ansible_facts']['default_ipv4']['address'] }}:5432
{% endfor %}
```

### Q55. [Intermediate] How can you display all the inventory variables defined for a host?

*Source: Video 2 Q34 · Status: **[Updated]***

Use **`ansible-inventory`** to see the variables resulting from your inventory, or the `debug` module to print `hostvars`.

```yaml
ansible-inventory -i hosts.ini --host web1
ansible-inventory -i hosts.ini --list --yaml
ansible web1 -m ansible.builtin.debug -a "var=hostvars[inventory_hostname]"
```

### Q56. [Intermediate] How can you handle different machines needing different user accounts or ports to log in?

*Source: Video 2 Q36 · Status: **[Verified]***

Set **inventory variables** per host: `ansible_user`, `ansible_port`, and if needed the connection type `ansible_connection`. To make it cleaner, keep them in **`group_vars`** / **`host_vars`**.

```yaml
[servers]
web1 ansible_host=10.0.0.5 ansible_user=ubuntu   ansible_port=22
db1  ansible_host=10.0.0.9 ansible_user=dbadmin  ansible_port=2222
win1 ansible_host=10.0.0.7 ansible_connection=winrm
```

### Q57. [Intermediate] How do you manage multiple environments (dev, QA, prod)?

*Source: Video 1 Q46, Q54 · Status: **[Verified]***

Use **separate inventory files per environment and `group_vars`** for environment-specific values; pass the right inventory with `-i`. Video 1's advice: if you have actually done this, say yes; otherwise honestly say you haven't.

```yaml
inventories/
  dev/hosts.ini
  dev/group_vars/all.yml
  qa/hosts.ini
  prod/hosts.ini
  prod/group_vars/all.yml

ansible-playbook -i inventories/prod site.yml
```

### Q58. [Intermediate] What is the difference between vars and defaults (in a role)?

*Source: Video 1 Q44 · Status: **[Verified]***

Both define variables for a role, but with different **priority (precedence)**:

- **`defaults/main.yml`** — **lowest** priority; meant as default values that users can easily override.
- **`vars/main.yml`** — **high** priority; overrides inventory and most other variables (only things like `set_fact`, task vars and `-e` extra vars beat it).

### Q59. [Intermediate] What is variable precedence in Ansible?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

When the same variable is defined in several places, Ansible uses an order of **precedence** (about 22 levels). Simplified, from **low to high**:

| Low → High |
|---|
| 1. Role `defaults` |
| 2. Inventory vars / `group_vars` / `host_vars` |
| 3. Facts |
| 4. Play `vars`, `vars_files` |
| 5. Role `vars` |
| 6. Block / task vars, `include_vars` |
| 7. `set_fact` / registered vars |
| 8. **Extra vars (`-e`) — always win** |

### Q60. [Intermediate] What are magic variables (hostvars, groups, inventory_hostname)?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

Magic variables are set by Ansible automatically and cannot be set by the user:

| Variable | Meaning |
|---|---|
| `inventory_hostname` | Name of the current host as written in the inventory |
| `hostvars` | Dictionary of all variables of every host |
| `groups` | Dictionary of all groups and their hosts |
| `group_names` | Groups the current host belongs to |
| `ansible_play_hosts` | Hosts still active in the current play |
| `playbook_dir` / `role_path` | Paths of the playbook / role |

### Q61. [Intermediate] What are changed_when, failed_when and ignore_errors?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

- **`changed_when`** — decide when a task reports *changed* (e.g. `changed_when: false` for read-only commands — keeps playbooks idempotent).
- **`failed_when`** — decide when a task counts as *failed* (e.g. based on output text or return code).
- **`ignore_errors: true`** — continue the play even if the task fails.

```yaml
- name: Check app status
  ansible.builtin.command: /opt/app/status
  register: st
  changed_when: false
  failed_when: "'ERROR' in st.stdout"
```

### Q62. [Intermediate] What are the features of Ansible Tower (automation controller)?

*Source: Video 2 Q28 · Status: **[Updated]***

| Feature | What it gives |
|---|---|
| Dashboard | Shows everything in your Ansible environment — hosts, inventory status, recent job activity |
| Real-time job updates | Plays and tasks broken down per machine, success or failure, so you know what is next in the queue |
| Multi-playbook workflows | Chain any number of playbooks, even with different inventories, credentials or users |
| Who ran what job and when | All automation activity is securely logged (audit trail) |
| Scale capacity with clusters | Connect multiple nodes into a cluster for redundancy and capacity across the enterprise |
| Integrated notifications | Notify a person or team when a job succeeds or fails, org-wide or per job |
| Scheduling | Schedule playbook runs, cloud inventory updates and source-control updates |
| Inventory management & tracking | Pull inventory from public clouds (AWS, Azure…) and keep it in sync |
| Credentials & RBAC | Store credentials securely and control who can do what |

> **Update:** In AAP 2.x the product is called **automation controller**; scaling is done with **execution nodes** (automation mesh) and **execution environments** (containers).

### Q63. [Intermediate] Is it possible to build your own modules in Ansible?

*Source: Video 2 Q42 · Status: **[Verified]***

**Yes.** Ansible is open source and works on Python, so you can write **custom modules** — usually in Python using `AnsibleModule`, though any language that returns JSON works. Put them in a `library/` folder next to your playbook, inside a role, or in a collection. Video 2's remark: you need good programming skills to do it well.

### Q64. [Intermediate] What is the "AskPass" setting in Ansible?

*Source: Video 2 Q44 · Status: **[Wrong in video]***

**`ask_pass`** controls whether Ansible **prompts for the SSH password** when a playbook runs. On the command line it is **`--ask-pass` (`-k`)**; for the sudo password it is **`--ask-become-pass` (`-K`)**. If you use **SSH keys** for authentication, you don't need it.

> **Wrong in video:** Video 2 called it "the AskPass module" and said "by default it is always set to true". It is **not a module** — it is a configuration setting / CLI option, and its **default is `false`** (no password prompt).

### Q65. [Intermediate] Can you copy files recursively onto a target host? How?

*Source: Video 2 Q49 · Status: **[Updated]***

**Yes.** The **`copy` module** copies a directory recursively when `src` is a directory: with a trailing `/` only the **contents** are copied; without it, the **directory itself** is copied. For large trees use **`ansible.posix.synchronize`**, a wrapper around rsync made for this.

> **Correction:** Video 2 said `copy` "has a recursive parameter". There is no `recursive` parameter — recursion happens automatically when `src` is a directory. The docs note that `copy`'s recursive copy does not scale to hundreds of files — use `synchronize` then.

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

### Q66. [Intermediate] Write a playbook to create a backup of a file on remote servers before copying.

*Source: Video 2 Q50 · Status: **[Verified]***

Use the **`backup: true`** option of `copy` (or `template` / `lineinfile`). Ansible keeps a timestamped copy of the original file before replacing it, if the content differs.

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

### Q67. [Intermediate] How can you generate encrypted passwords for the user module?

*Source: Video 2 Q32 · Status: **[Updated]***

Two common ways:

1. **Ansible itself** — use the `password_hash` filter (can be used in an ad hoc command or a playbook).
2. **`mkpasswd`** on Linux: `mkpasswd --method=sha-512`.

On **macOS**, generate it with Python: first install the **passlib** hashing library, then generate a SHA-512 hash.

```yaml
ansible localhost -m ansible.builtin.debug -a "msg={{ 'MyPass' | password_hash('sha512') }}"

- name: Create user with hashed password
  ansible.builtin.user:
    name: deploy
    password: "{{ user_pass | password_hash('sha512') }}"

python3 -c "from passlib.hash import sha512_crypt; print(sha512_crypt.hash('MyPass'))"
```


## Part 3 — Advanced

### Q68. [Advanced] How do you handle large-scale deployments / 100+ servers efficiently?

*Source: Video 1 Q31, Q60 · Status: **[Verified]***

- **Group hosts in the inventory** (web, db, app…).
- Use **dynamic inventory** so cloud hosts are fetched automatically.
- Organise code into **roles**.
- Use **tags** to run only what is needed.
- **Parallel execution** — increase `forks` in `ansible.cfg` (default is 5).
- Use `serial` for batch-wise rollouts, and `strategy: free` where tasks are independent.

### Q69. [Advanced] What is serial in a playbook?

*Source: Video 1 Q32 · Status: **[Verified]***

`serial` **controls batch execution**: the whole play runs on a limited number (or percentage) of hosts at a time, then moves to the next batch. Used for **rolling updates**. Example: `serial: 2`, `serial: "25%"` or a list like `[1, 5, "20%"]`. Combine with `max_fail_percentage` to stop if too many fail.

### Q70. [Advanced] What are strategies in Ansible?

*Source: Video 1 Q33, Q70 · Status: **[Updated]***

A strategy **defines how Ansible executes tasks across hosts**:

| Strategy | Behaviour |
|---|---|
| **linear** (default) | Each task runs on all hosts (in parallel up to `forks`) before the next task starts |
| **free** | Each host runs through its tasks as fast as it can, without waiting for other hosts — used for performance tuning |
| **host_pinned** | Like free, but a host keeps its worker slot until it finishes the play |
| **debug** | Opens an interactive debugger when a task fails |

Set it in the play (`strategy: free`) or in `ansible.cfg`.

> **Update:** Video 1 mentioned only linear and free; `host_pinned` and `debug` are also built-in.

### Q71. [Advanced] What are async and poll? How do you handle a long-running task such as a DB migration?

*Source: Video 1 Q42, Q62 · Status: **[Verified]***

`async` and `poll` are used for **long-running tasks**, so the SSH connection does not time out and other work can continue.

- **`async: 600`** — let the task run in the background for up to 600 seconds.
- **`poll: 10`** — check every 10 seconds; **`poll: 0`** — "fire and forget": start it and move on, then check later with **`async_status`**.

**Scenario — long DB migration:** use `async: 600` and `poll: 0`, then wait for it with `async_status`.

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

### Q72. [Advanced] Your playbook is slow. How do you improve / optimise playbook performance (including large playbooks)?

*Source: Video 1 Q41, Q52, Q74 · Status: **[Verified]***

| Technique | How |
|---|---|
| Disable fact gathering if not needed | `gather_facts: false` (or gather a subset; use fact caching) |
| Increase parallelism | `forks` in `ansible.cfg` |
| Enable SSH pipelining | `pipelining = True` — fewer SSH operations |
| Use async | For long-running tasks |
| Use serial | For batch deployment |
| Use roles and tags | Run only what is needed; keep code organised |
| Reduce SSH overhead | Pipelining + ControlPersist (connection reuse) |
| Use `strategy: free` | When hosts don't need to wait for each other |

### Q73. [Advanced] How do you reduce SSH connection overhead?

*Source: Video 1 Q63 · Status: **[Verified]***

Enable **pipelining** in `ansible.cfg` (section `[ssh_connection]`). Ansible then sends modules over the existing SSH session instead of copying files first, which reduces the number of SSH operations. Note: with `become`, pipelining needs `requiretty` to be disabled in sudoers (it is on most modern systems). **ControlPersist** (SSH connection reuse) also helps.

```yaml
[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

### Q74. [Advanced] How do you do rolling updates / zero-downtime deployment?

*Source: Video 1 Q43, Q58, Q73 · Status: **[Verified]***

**Rolling update = `serial` + handlers.** For **zero downtime**:

1. Use **`serial`** (e.g. deploy **2 servers at a time**).
2. **Deregister** the node from the **load balancer** (`delegate_to` the LB or use the cloud module).
3. **Deploy** the new version and **validate with a health check** (e.g. `uri` / `wait_for`).
4. **Register** the node back into the load balancer.
5. Use `max_fail_percentage` so a bad release stops the rollout.

> Correction: Video 1 ended with "deploy and validate, and deregistered node" — the last step should be **re-register** the node.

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

### Q75. [Advanced] How do you implement blue-green deployment using Ansible?

*Source: Video 1 Q72 (speaker skipped the answer; answer added) · Status: **[Added - not in videos]***

Video 1's advice: **if you have really done it, say yes; otherwise skip it** — the speaker skipped this one herself. Answer for reference:

1. Keep two identical environments: **blue** (live) and **green** (idle).
2. Deploy the new version to **green** with your playbook/roles.
3. Run tests and health checks on green.
4. **Switch traffic** — update the load balancer target group or DNS to point to green (Ansible cloud/network modules, or `delegate_to` the LB).
5. Keep blue untouched for a fast **rollback** (switch back if needed).

### Q76. [Advanced] How do you handle failures and rollback (block, rescue, always)?

*Source: Video 1 Q47, Q53 · Status: **[Verified]***

Use **`block`, `rescue` and `always`** (like try / catch / finally):

- **block** — the main tasks (e.g. deploy the new version).
- **rescue** — runs only if something in the block fails → **roll back** to the previous version.
- **always** — runs every time (cleanup, notifications).

Also **keep a backup before deployment** and use a **version-based deployment strategy** (e.g. release folders + a `current` symlink) so you can switch back.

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

### Q77. [Advanced] What are run_once, any_errors_fatal and max_fail_percentage?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

| Keyword | Use |
|---|---|
| `run_once: true` | Run a task on only one host of the batch (e.g. a DB migration) |
| `any_errors_fatal: true` | If any host fails, stop the play on all hosts |
| `max_fail_percentage: 20` | Abort the rollout if more than 20% of a batch fails |

### Q78. [Advanced] What are connection plugins?

*Source: Video 1 Q49 · Status: **[Verified]***

Connection plugins **define how Ansible connects to a host**: `ssh` (default), `local` (run on the control node), `winrm` / `psrp` (Windows), `docker`, `paramiko_ssh`, and `network_cli` / `httpapi` for network devices. Set with `ansible_connection` or `connection:` in a play.

### Q79. [Advanced] What are callback plugins?

*Source: Video 2 Q45 · Status: **[Verified]***

Callback plugins **add new behaviour when Ansible responds to events**. By default they control most of the output you see when running the command-line programs. They can also add extra output, **integrate with other tools** (logging, Slack, monitoring), or measure task timing (e.g. `profile_tasks`).

```yaml
[defaults]
callbacks_enabled = ansible.posix.profile_tasks, ansible.posix.timer
stdout_callback = yaml
```

### Q80. [Advanced] Explain the Ansible execution flow internally.

*Source: Video 1 Q69 · Status: **[Verified]***

1. **Parse the inventory**.
2. **Load the playbook** (parse YAML, resolve variables, imports).
3. **Gather facts** (setup module).
4. **Establish the SSH connection** to each host.
5. **Push the module** to the remote node (packaged as a Python zip, "AnsiballZ"), into a temp directory.
6. **Execute the module** with Python on the remote node; it returns JSON.
7. **Remove the temporary files**.

Ansible executes **Python modules remotely** (or PowerShell on Windows). You can watch these steps with `-vvv`.

### Q81. [Advanced] How do you handle configuration drift?

*Source: Video 1 Q71 · Status: **[Verified]***

Configuration drift is when servers slowly move away from the desired configuration (manual changes). Handle it by:

- Writing **idempotent playbooks** that define the desired state.
- **Running Ansible jobs on a schedule** (cron, automation controller schedules, `ansible-pull`).
- **Comparing actual vs desired state** — `--check --diff` reports drift without changing anything.
- Using **compliance playbooks** (e.g. CIS hardening checks).

### Q82. [Advanced] How do you manage secrets in production?

*Source: Video 1 Q36, Q64 · Status: **[Verified]***

The best options are **Ansible Vault** and an external secret store such as **AWS Secrets Manager** (or HashiCorp Vault, Azure Key Vault). Fetch secrets at run time with lookup plugins, hide them with `no_log`, and in AAP store them as **credentials**. Never commit plain-text secrets to Git.

```yaml
db_password: "{{ lookup('amazon.aws.aws_secret', 'prod/db_password') }}"
```

### Q83. [Advanced] Can configuring the prod environment be automated when the playbook uses vault-encrypted files?

*Source: Video 2 Q38 · Status: **[Verified]***

**Yes.** Encrypted files normally prompt for a password, but for automation Ansible can read it from a **vault password file** — the password is read and supplied automatically each time. You can also use a **separate executable script** that prints the password to **standard output** (e.g. fetching it from a secret manager); make sure the script is executable. Protect the file with `chmod 600` and never commit it.

```yaml
ansible-playbook site.yml --vault-password-file ~/.vault_pass
ansible-playbook site.yml --vault-id prod@get-vault-pass.sh
```

### Q84. [Advanced] How do you configure a jump host (bastion) to reach servers you can't access directly?

*Source: Video 2 Q35 · Status: **[Updated]***

Set a proxy in the **`ansible_ssh_common_args`** inventory variable. All arguments in this variable are added to the **sftp, scp and ssh** command lines when connecting to the relevant host. Modern OpenSSH supports the simpler **`ProxyJump` (`-J`)**; the older way is `ProxyCommand`.

```yaml
[private]
app1 ansible_host=10.0.2.15

[private:vars]
ansible_ssh_common_args='-J ec2-user@bastion.example.com'
# older form:
# ansible_ssh_common_args='-o ProxyCommand="ssh -W %h:%p -q ec2-user@bastion.example.com"'
```

### Q85. [Advanced] Is it unsafe to bulk-set task arguments from a variable?

*Source: Video 2 Q37 · Status: **[Verified]***

You *can* set all of a task's arguments from a **dictionary-typed variable**. It is handy for dynamic execution, but it is a **security risk** — a variable from an untrusted source could inject arguments (e.g. change paths or permissions). That is why **Ansible issues a warning** when you do it. Prefer passing arguments explicitly.

### Q86. [Advanced] How does Ansible connect to AWS, and does it support AWS services?

*Source: Video 1 Q24; Video 2 Q46 · Status: **[Updated]***

Ansible connects to AWS using the **`amazon.aws`** (and `community.aws`) collections, which need the **boto3 and botocore** Python SDK on the machine running the modules, plus **AWS credentials** (environment variables, `~/.aws/credentials` profile, or an IAM role).

**AWS support:** there are hundreds of modules — Auto Scaling groups, CloudFormation, CloudTrail, CloudWatch, DynamoDB, EC2, IAM, Lambda, RDS, security groups, S3, VPC and more.

```yaml
pip install boto3 botocore
ansible-galaxy collection install amazon.aws
```

### Q87. [Advanced] What is AWS dynamic inventory and how do you fetch EC2 instances dynamically?

*Source: Video 1 Q25, Q59 · Status: **[Verified]***

Dynamic inventory **fetches instance details automatically** using the **AWS inventory plugin** `amazon.aws.aws_ec2`. Requirements: **boto3/botocore**, **AWS credentials**, and a plugin **config file whose name ends in `aws_ec2.yml`**. You can filter instances and build groups from tags.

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

### Q88. [Advanced] Write an Ansible playbook to automate starting an EC2 instance.

*Source: Video 2 Q48 · Status: **[Updated]***

Parameters explained in Video 2 (still the same ideas today):

| Parameter | Meaning |
|---|---|
| AWS access key / secret key | Credentials (better: profile or IAM role, not in the playbook) |
| key_name | Key pair used to log in |
| security group | Security rules of the instance |
| instance_type | Instance size, e.g. t3.micro |
| image / image_id | AMI to start |
| wait | true/false — wait until the instance reaches the desired state |
| region | Region where the instance is created |
| count / exact_count | Number of instances |
| vpc_subnet_id | Subnet to launch in |
| assign public IP | true → instance gets a public IP in the VPC |

> **Update:** Video 2 used the old **`ec2` module**, which was deprecated (it used the old boto SDK) and **removed in amazon.aws 4.0.0**. Use **`amazon.aws.ec2_instance`** (with boto3). Also note: "weight" in the transcript is **`wait`**.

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

### Q89. [Advanced] Does Ansible support hardware provisioning?

*Source: Video 2 Q47 · Status: **[Updated]***

**Yes.** Many companies still run large data centres with physical hardware. You first need some services: **DHCP, PXE, TFTP, operating-system media, a web server**, etc. Ansible can configure those and drive the boot process. Today there are also modules for server management controllers (e.g. **Redfish**, Dell iDRAC, HPE iLO) to power on and configure bare-metal servers.

> **Correction:** "PXC" in the transcript → **PXE** (Preboot Execution Environment).

### Q90. [Advanced] How do you integrate Ansible with CI/CD (how is Ansible used in a continuous delivery pipeline)?

*Source: Video 1 Q35, Q57; Video 2 Q29 · Status: **[Verified]***

**Practical flow (Video 1):** code push → **Jenkins** pipeline is triggered → **Terraform creates EC2** → **Ansible configures the EC2** → the application is deployed by Ansible. (Same idea with GitLab CI, GitHub Actions or AAP workflows.)

**Concept (Video 2):** in DevOps, development and operations work are integrated. Ansible gives **a stable, consistent environment to both dev and ops**, which makes the delivery pipeline smooth. When developers treat infrastructure as part of the application (**Infrastructure as Code** — managing infrastructure through machine-readable definition files instead of physical hardware configuration or interactive tools), stability and performance become normal. Sysadmins work closely with developers, development speed improves, and more time goes to performance tuning and experimenting instead of fixing problems.

```yaml
// Jenkinsfile (simplified)
stage('Provision') { steps { sh 'terraform apply -auto-approve' } }
stage('Configure')  { steps { sh 'ansible-playbook -i inventory.aws_ec2.yml site.yml' } }
```

### Q91. [Advanced] How can you create a LAMP stack and deploy a web page using Ansible?

*Source: Video 2 Q30 · Status: **[Updated]***

**Problem:** deploy a website on **30 systems**; each needs a base OS, a web server, a database and PHP. Use one playbook to install these prerequisites on all 30 at once. For practice you can use **two VMs** — one as the Ansible control node and one as the remote host — and a simple static page in a folder `index` with `index.html` and `style.css`.

**Six tasks:**

1. Add the repository needed for MySQL and PHP.
2. Install **Apache2, MySQL server, PHP and php-mysql**.
3. Start the **Apache** service.
4. Start the **MySQL** service.
5. Create the target directory on the host.
6. Copy `index.html` (and CSS) from the control node to the host.

**Run:** `ansible-playbook lamp.yml -K` (capital **K** asks for the sudo/become password).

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

### Q92. [Advanced] Explain a real-time AWS project where you used Ansible.

*Source: Video 1 Q45, Q65 · Status: **[Verified]***

**Sample answer (strong for 3–5 years' experience):** "In our project, **Terraform** was used to provision EC2 instances in AWS. After provisioning, **Ansible** configured the servers — installing **Java, Tomcat, Docker** and application dependencies. We used **dynamic inventory** to fetch EC2 details and implemented **rolling updates with `serial`**. **Ansible Vault** was used to secure the DB credentials."

**Speaker's advice (Video 1):** if you have really done this, describe your own work. If you don't know much, keep it simple and true — e.g. "in my company we used Ansible to install some packages", and learn one playbook that installs a service like Jenkins. **Don't claim things you haven't done** — the interviewer will ask deeper questions. (Video 2 gives the same advice: be honest.)

### Q93. [Advanced] How do you design an Ansible architecture for hundreds or thousands of servers?

*Source: Video 1 Q67 · Status: **[Verified]***

- A **dedicated Ansible control node** with high CPU and RAM.
- **Dynamic inventory** (e.g. the AWS plugin).
- A **role-based structure**.
- **Parallel execution** — increase `forks`; spread load over **multiple control nodes / execution nodes** if needed.
- **Integrate with the CI/CD pipeline**.
- **Separate inventories per environment**.

Video 1's advice: give this answer only if you have 4–5+ years of experience; otherwise say honestly "I haven't designed it; my seniors handled it" — don't say "yes, I have done that" if you haven't. This can be a trap question.

### Q94. [Advanced] How do you scale Ansible in an enterprise environment?

*Source: Video 1 Q68 · Status: **[Verified]***

Use **Red Hat Ansible Automation Platform**: **execution nodes** (automation mesh) to spread the work, **RBAC** (role-based access control), **central logging**, **job scheduling**, and **workflow templates** to chain jobs. Add **execution environments** (containers) for consistent dependencies and **automation hub** for approved content.

### Q95. [Advanced] What are execution environments and ansible-navigator?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

An **execution environment (EE)** is a **container image** that contains ansible-core, the collections and the Python/system dependencies a playbook needs — so automation runs the same everywhere (laptop, CI, AAP). EEs are built with **`ansible-builder`** and run with **`ansible-navigator`** (a CLI/TUI that can replace `ansible-playbook`). AAP uses EEs instead of the old Python virtualenvs of Tower.

### Q96. [Advanced] How do you test Ansible code (ansible-lint, Molecule)?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

- **`ansible-lint`** — checks playbooks/roles for errors and best practices (FQCN, deprecated syntax, risky shell use).
- **`--syntax-check`** — quick YAML/syntax validation.
- **Molecule** — tests roles by creating test instances (often containers), running the role, checking **idempotency** (second run = no changes) and verifying results.
- Run these in the **CI pipeline** before merging.

### Q97. [Advanced] What is ansible-pull?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

Ansible normally uses **push** mode. **`ansible-pull`** inverts it: each managed node **clones a Git repository and runs the playbook locally on itself**, usually on a schedule (cron). Useful for very large fleets or nodes that are not always reachable from a control node.

### Q98. [Advanced] What is Event-Driven Ansible?

*Source: Added (not in videos) · Status: **[Added - not in videos]***

**Event-Driven Ansible (EDA)** runs automation **automatically in response to events** (monitoring alerts, webhooks, Kafka messages, etc.). You write **rulebooks** with three parts: **sources** (where events come from), **rules/conditions**, and **actions** (e.g. run a playbook or an AAP job template). Example: an alert says a service is down → EDA runs a playbook to restart it. It is part of AAP and available upstream as `ansible-rulebook`.


## Important sayings

| # | Speaker | Saying |
|---|---|---|
| 1 | Varsha (Video 1) | "If you don't know, say 'I don't know' — don't claim you did all of this." |
| 2 | Varsha (Video 1) | "You are definitely going to get the idempotency question in the interview." |
| 3 | Varsha (Video 1) | "'Why Ansible if we already use Terraform?' — that is a trap question." |
| 4 | Arvind (Video 2) | "Be very honest here — if you bluff, the interviewer will figure it out and it creates a very bad impression." |
| 5 | Arvind (Video 2) | "If you have not worked with Ansible before, clearly decline to answer this question." |
| 6 | Arvind (Video 2) | "After the basic questions, the complexity slowly increases — that is the normal flow of an interview." |

## References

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

## Validation table

All items checked against official documentation on 30 Nov 2026.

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

## Key Takeaways

1. Ansible = open-source, **agentless** automation tool (push over SSH, port 22) for configuration management, deployment, orchestration and provisioning.
2. Core parts: **control node, managed nodes, inventory, playbook → plays → tasks → modules**, plus roles, facts, handlers, plugins.
3. Inventory can be **static** (file) or **dynamic** (plugin such as `amazon.aws.aws_ec2`).
4. **Idempotency**: run again → no change if already in the desired state. `command`/`shell` need `changed_when`/`creates`.
5. Modules now live in **collections**; write them with the **FQCN** (`ansible.builtin.copy`).
6. **become** = privilege escalation (sudo). `sudo:` keyword and plain `include:` are removed.
7. Re-use: **roles**, `import_*` (static) vs `include_*` (dynamic), **tags**, **handlers** with `notify`/`listen`.
8. Secrets: **Ansible Vault** (files or `encrypt_string`, vault IDs), `no_log`, external secret managers.
9. Debug: `-vvv`, `--syntax-check`, `--check --diff`, `--limit`, `--start-at-task`, `ansible-lint`.
10. Scale/speed: `forks`, `pipelining`, `gather_facts: false`, `async`/`poll`, `serial`, `strategy: free`.
11. Zero downtime = `serial` + LB deregister (`delegate_to`) + health check + re-register; rollback = `block/rescue/always`.
12. **Terraform creates infrastructure, Ansible configures it** — they work together in CI/CD (e.g. Jenkins).
13. Tower is now **automation controller** in **Red Hat Ansible Automation Platform**; EEs, ansible-navigator and Event-Driven Ansible are the modern tools.
14. Current versions: ansible-core 2.20/2.21 → control node **Python 3.12+**, managed nodes Python 3.9+.
15. Be **honest** about experience — both speakers say bluffing is easily caught.

## Corrections table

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
